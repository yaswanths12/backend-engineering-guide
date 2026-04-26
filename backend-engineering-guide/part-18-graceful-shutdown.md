# Part 18: Graceful Shutdown

**Graceful shutdown** means: when a process must stop, it finishes what it's doing before exiting. Without it, every restart drops in-flight requests, abandons jobs, leaves transactions open, and delivers 502s or half-charged payments.

Backend processes are killed and restarted constantly — deploys, autoscaling, orchestrator reshuffles. In a healthy system this happens hundreds of times a day unnoticed, because processes shut down gracefully.

---

## Why it matters

Cases where a process gets terminated:

- **Deploys** — orchestrator stops old pods.
- **Autoscaling** — traffic dips; pods removed mid-request.
- **Spot/preemptible instances** — provider gives 30 seconds notice.
- **Pod churn in Kubernetes** — node maintenance, rebalancing.
- **Long-running jobs** — a 5-minute video transcode meets a deploy.
- **Tests and dev** — Ctrl-C should leave the port free.

Economic case: 100 pods, 50 active connections each, two deploys per day with no graceful shutdown drops 10,000 user requests per day.

---

## Unix signals

The OS communicates termination intent via **signals**. A process registers **signal handlers** — callbacks that run cleanup logic when a signal arrives.

- **SIGTERM (15)** — "please terminate." Sent by Kubernetes, ECS, Nomad, `docker stop`, systemd, PM2. **Catch this.**
- **SIGINT (2)** — Ctrl-C. Same intent as SIGTERM, different sender. Handle identically.
- **SIGKILL (9)** — cannot be caught or ignored. The kernel terminates immediately. **You cannot make SIGKILL graceful.**
- **SIGHUP (1)** — historically "terminal disconnected"; many daemons use it for config reload.

Standard orchestrator pattern (Kubernetes, ECS, Nomad, `docker stop`):

1. Send `SIGTERM`.
2. Wait a configurable **grace period** (Kubernetes default: 30 s).
3. If still alive, send `SIGKILL`.

Your job: receive `SIGTERM`, clean up, exit before the grace period expires.

---

## The steps of a graceful shutdown

Same shape in any language or framework:

1. **Capture the signal.** Mark the process as "shutting down"; don't exit yet.
2. **Stop accepting new work.** HTTP: stop accepting connections; mark unready so the LB stops routing. Worker: stop pulling new jobs.
3. **Drain in-flight requests.** Wait for current work to finish, with a deadline.
4. **Close external resources.** DB pool, log flushers, file handles, pub/sub.
5. **Exit cleanly** with code 0 before the grace period elapses.

```
t=0    SIGTERM arrives → shutting_down=true; stop accepting new connections
t=0    Notify LB "I'm not ready" via readiness probe
t=0–N  In-flight requests finish (ms to seconds)
t=N    Close DB pool; flush logs; close other resources
t=N    sys.exit(0)
t=N+δ  orchestrator observes process exit
t=30   if still alive, SIGKILL
```

---

## Draining in-flight requests

**Connection draining** — the server stops accepting new connections while existing ones finish.

Each component has a different "stop":

- **HTTP server** — stop the TCP listener (`Server.Shutdown()` in Go, `server.close()` in Node, Uvicorn's `--timeout-graceful-shutdown`).
- **Database pool** — stop new checkouts; finish or roll back open transactions before closing sockets.
- **WebSocket / long-poll** — send a close frame; client reconnects to another pod. Can't wait for an idle WebSocket.
- **Worker** — stop pulling from the queue; let the current job finish (or checkpoint).

> **The timeout is a design decision, not a default.** Too short cuts off legitimate requests. Too long makes deploys crawl. 30 seconds works for most HTTP services; for background workers with multi-minute jobs, shrink jobs or support cooperative cancellation.

---

## Resource cleanup

**Clean up resources in reverse acquisition order.** If startup was `connect_db → connect_redis → start_workers → bind_http_port`, shutdown should be `stop_http → stop_workers → close_redis → close_db`.

Two reasons:

1. **Dependency safety.** In-flight HTTP requests still need DB and Redis. Closing DB first collapses every in-flight request.
2. **Ownership.** Later-acquired resources may depend on earlier ones. Reverse order respects the chain.

Typical teardown order:

```
SIGTERM
 ⇣
1. Flip readiness to 503        (tell LB "stop routing here")
2. Stop HTTP listener            (no new requests)
3. Drain in-flight requests      (with a deadline)
4. Stop background workers       (wait for current jobs)
5. Close Redis / cache pool
6. Close database pool           (commit or roll back open tx)
7. Flush logs / metrics / tracing
8. exit(0)
```

---

## Code examples

### Python — ASGI (FastAPI / Starlette / Uvicorn)

```python
import asyncio
import logging
from contextlib import asynccontextmanager
from fastapi import FastAPI

log = logging.getLogger(__name__)

@asynccontextmanager
async def lifespan(app: FastAPI):
    db_pool = await create_db_pool()
    redis_client = await create_redis_client()
    app.state.db = db_pool
    app.state.redis = redis_client
    log.info("startup complete")

    yield

    log.info("shutdown initiated")
    try:
        await asyncio.wait_for(_drain_background_tasks(), timeout=15)
    except asyncio.TimeoutError:
        log.warning("background tasks did not drain in time")
    await db_pool.close()
    await redis_client.close()
    log.info("shutdown complete")

app = FastAPI(lifespan=lifespan)
```

Uvicorn/Gunicorn catches SIGTERM, drains, then triggers `lifespan.shutdown`. Set timeout slightly under the orchestrator's grace period:

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --timeout-graceful-shutdown 25
```

### Python — long-running worker

```python
import signal
import threading

shutting_down = threading.Event()

def _signal_handler(signum, _frame):
    print(f"received signal {signum}, shutting down")
    shutting_down.set()

signal.signal(signal.SIGTERM, _signal_handler)
signal.signal(signal.SIGINT, _signal_handler)

def run_worker():
    while not shutting_down.is_set():
        job = queue.get(timeout=1)
        if job is None:
            continue
        try:
            process_job(job)
            queue.ack(job)
        except Exception:
            log.exception("job failed")
            queue.nack(job)
    log.info("worker exiting; cleaning up")
    queue.close()
    db.close()
```

The current `process_job` finishes before the worker exits. Keep jobs small enough to fit in the grace period, or support cooperative cancellation.

### Python — cooperative cancellation in a long task

```python
def process_video(video_id):
    chunks = list_chunks(video_id)
    for i, chunk in enumerate(chunks):
        if shutting_down.is_set():
            log.info("cancelled mid-task; will resume", video_id=video_id, chunk=i)
            checkpoint(video_id, last_chunk=i-1)
            return CANCELLED
        process_chunk(chunk)
        checkpoint(video_id, last_chunk=i)
    return DONE
```

On next run, the job resumes from the last checkpoint.

### Go — HTTP server

```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    srv := &http.Server{
        Addr:    ":8080",
        Handler: routes(),
    }

    go func() {
        if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatalf("server error: %v", err)
        }
    }()

    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)
    <-quit
    log.Println("shutdown initiated")

    ctx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
    defer cancel()

    if err := srv.Shutdown(ctx); err != nil {
        log.Printf("forced shutdown: %v", err)
    }

    db.Close()
    log.Println("shutdown complete")
}
```

`http.Server.Shutdown` stops accepting new connections, waits for in-flight up to the deadline, then cancels.

### Node.js — Express

```javascript
const express = require("express");
const app = express();
app.get("/", (req, res) => res.send("hi"));

const server = app.listen(8080);

let shuttingDown = false;
function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`${signal} received, shutting down`);
  server.close(async () => {
    await db.close();
    console.log("shutdown complete");
    process.exit(0);
  });
  setTimeout(() => {
    console.error("shutdown timed out");
    process.exit(1);
  }, 25_000).unref();
}

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));
```

`server.close()` stops accepting new connections; the callback fires when current ones finish.

---

## Health checks: the orchestrator's view

Graceful shutdown needs cooperation from the LB/orchestrator via **health probes**.

Kubernetes has three:

- **Liveness** — "is the process alive and not deadlocked?" Failure → restart.
- **Readiness** — "ready to serve traffic?" Failure → stop sending new traffic.
- **Startup** — "finished starting?" For slow-starting apps.

For graceful shutdown, the **readiness probe** is key:

1. Process flips a flag: "shutting down."
2. Readiness endpoint returns 503.
3. LB stops routing new traffic.
4. New traffic goes elsewhere; in-flight finishes.
5. Process exits.

```python
@app.get("/healthz/ready")
def ready():
    if shutting_down:
        return Response(status_code=503)
    return {"status": "ok"}
```

Without this, the LB keeps sending requests right up to the moment the process dies.

The Kubernetes **preStop hook** addresses the same race:

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "sleep 10"]
```

preStop runs *before* SIGTERM. A 10-second sleep gives the LB time to mark the pod gone.

---

## Connection-level concerns

### Keep-alive

HTTP/1.1 keep-alive and HTTP/2 multiplexing carry many requests per TCP connection. "Stop accepting new connections" doesn't stop new requests on existing ones.

A truly graceful HTTP server sets `Connection: close` on responses during shutdown. Most modern servers (Uvicorn, Go `net/http`, Node `http`) do this automatically.

### Long polls and WebSockets

A WebSocket might be open for hours. Send a close frame so the client reconnects to another pod, set a tighter deadline for these connections, and design the client to reconnect transparently.

### Database connections

```python
async def shutdown():
    await db_pool.close()
```

Most pools have a `close()` / `dispose()` that stops new checkouts, waits for in-flight queries, then closes sockets.

### Background tasks

Metrics flushers, token refreshers, uploaders — each needs a final flush:

```python
metrics_flusher.stop()
metrics_flusher.flush_now()
metrics_flusher.join()
```

---

## Worker queues: at-least-once is your friend

From [Part 13](./part-13-task-queues.md): queues guarantee at-least-once delivery.

- A worker is mid-job when SIGTERM arrives.
- The worker either finishes (small job) or aborts without acking (large job).
- The broker re-delivers after the visibility timeout.

This works as long as jobs are **idempotent**. For long jobs that can't fit in the grace period, use checkpoint-and-resume.

---

## What can't be made graceful

- **SIGKILL** — no opportunity to clean up.
- **Hardware failure** — no signal at all.
- **OOM kill** — Linux's OOM killer sends SIGKILL.
- **Network partition** — can't reach the LB to deregister.
- **Power loss** — anything in RAM is gone.

> Design *for* graceful shutdown but also *for* ungraceful termination. Idempotency, transactions, persistent queues, and "DB is the source of truth" handle the violent case. The graceful path is the optimization; the ungraceful path must still be safe.

---

## Operational checklist

For a production HTTP service:

- [ ] Process catches SIGTERM and SIGINT.
- [ ] Readiness probe returns 503 immediately when shutting down.
- [ ] Readiness probe is configured in the orchestrator.
- [ ] Server stops accepting new connections on SIGTERM.
- [ ] In-flight requests finish, with a deadline shorter than the orchestrator's grace period.
- [ ] DB/Redis/other pools are closed cleanly.
- [ ] Background tasks flush.
- [ ] Process exits with code 0 on clean shutdown.
- [ ] Tested! Send SIGTERM under load and verify zero failures.

For workers:

- [ ] Worker checks `shutting_down` between jobs.
- [ ] Long jobs support cooperative cancellation.
- [ ] Jobs are idempotent.
- [ ] Visibility timeout set so re-delivery happens after the grace period.

---

## Common mistakes

- **Not handling SIGTERM at all.** Default action is "die immediately." Always install a handler.
- **Long-running blocking operations during shutdown.** A 60s shutdown with a 30s grace period gets SIGKILLed mid-cleanup. Time-box every step.
- **Forgetting the readiness probe.** "Stopped accepting" doesn't help if the LB hasn't noticed.
- **Closing the DB pool first.** In-flight requests can't query and fail. Order: stop accepting → drain → close.
- **Trying to handle SIGKILL.** You can't. Make ungraceful termination safe by other means.
- **Catching signals in worker threads.** In many languages signals only arrive on the main thread. Set a flag; let workers check it.
- **Treating any exit code as "done."** Exit code 1 = crash. Distinguish clean exits from crashes in monitoring.
- **Tasks too big for the grace period.** A 5-minute job can't drain in 30s. Split with checkpoints, or accept re-queueing.
- **"It's the framework's job."** Maybe — but you have your own pools and threads. Verify and add what's missing.
- **Never testing it.** Test under continuous load and verify zero failed requests.

---

## Exercises

1. **Add graceful shutdown to an HTTP server** — SIGTERM handler, failing readiness probe, request drain with deadline, fake DB pool close. Hit with `wrk` while sending SIGTERM; verify zero failures.

2. **Worker grace period design** — your worker takes 4 minutes per job; Kubernetes grace period is 30s. List three strategies: change the job, change the grace period, change the architecture. Which would you ship?

3. **Diagnose 502s during rollout** — 0.3% of requests return 502 during a deploy. Walk through graceful-shutdown root causes in order. What changes would you propose?

When ready, continue to [Part 19: Security](./part-19-security.md).
