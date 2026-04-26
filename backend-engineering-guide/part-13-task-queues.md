# Part 13: Task Queuing and Scheduling

A user clicks "Sign up." Behind that click your system might create the user, send a verification email, generate a thumbnail, push to analytics, sync a CRM, run a fraud check. Doing all of it inside the request handler means an 8-second spinner — and if the email provider is down, the whole signup fails.

The fix: do the essential work synchronously, push the rest into a **queue**, return fast. A separate **worker** picks tasks off the queue and runs them, with retries, isolation, and observability of its own.

---

## The sync sign-up problem

The handler validates, hashes the password, writes the user row, then calls an external email provider. What happens during a 30-second provider hiccup?

- **Option A — no error handling.** Exception bubbles up. Signup returns 500. User's account was created, but they see an error. Frontend may retry, creating duplicates.
- **Option B — swallow the error.** Signup returns 200, shows "we sent you an email" — but no email was sent. User waits, hits "Resend," which also fails.

Either way the request is tied to a third party we don't control. The fix:

```
[Signup handler]                      [Email worker]
      │                                     │
      │  1. create user                     │
      │  2. enqueue("send_verify", ...)     │
      │  3. return 200 OK            ▶──────│
      │                                     │  4. dequeue task
      │                                     │  5. call email provider API
      │                                     │  6. on failure → retry
```

Signup responds in 50 ms regardless of provider health. If the provider is down, the worker retries with backoff.

---

## Synchronous vs asynchronous

> **Rule of thumb: do synchronously what the user must see in the response. Everything else, async.**

For signup: sync = create user, hash password, set session. Async = welcome email, thumbnail, analytics, CRM sync, fraud check.

If you find yourself adding `time.sleep`, calling a third party, or doing >100 ms of work in a handler, ask whether the user really needs to wait.

---

## Use cases for task queues

- **Email and notifications** — slow, flaky, network-bound (verification emails, password resets, welcome emails).
- **Image and video processing** — resize into multiple resolutions, encode into multiple bitrates. CPU-bound, seconds to hours.
- **Generating reports** — weekly/monthly PDF reports, CSV exports of a year of data.
- **Push notifications** — your backend calls APNs or Firebase Cloud Messaging, who relay to the device.
- **Third-party APIs** — payments, shipping, geocoding. Queues let you retry, back off, and isolate.
- **Heavy computation** — ML inference, recommendations, large aggregations.
- **Batch processing** — nightly jobs, monthly reports, exports.
- **Fan-out** — one event triggers many effects (notify followers, update search index, run moderation, push to analytics).
- **Buffering bursts** — 1,000 signups in 10 seconds: the queue absorbs the spike, workers drain steadily.

## Use cases for scheduling

- Database backups at 2 AM.
- Daily/weekly digest emails.
- Hourly partner-API syncs.
- **Cleanup jobs** — delete expired sessions, prune orphaned records, vacuum soft-deleted rows. (Storing sessions in Postgres? A nightly job removing rows where `last_seen < NOW() - INTERVAL '90 days'` keeps the table small without you noticing.)
- Polling external systems that don't offer webhooks.
- Cache warmups, log rotation.

Most queue systems run scheduled and on-demand tasks on the same workers.

---

## Components of a task queue

A task queue is a producer–consumer pipeline — a to-do list for your backend. The web app adds items, workers pick them up.

```
[Producer]  ──enqueues──▶  [Broker / Queue]  ──delivers──▶  [Consumer / Worker]
                                                                    │
                                                                    ▼
                                                              [Result backend]
```

**Producer** — your web app pushes the task:

```python
# In a request handler, after the user signs up
from tasks import send_welcome_email
send_welcome_email.delay(user.id)
return {"ok": True}
```

The producer serializes task arguments (typically to JSON) and pushes them onto the queue.

**Broker** — holds tasks until a worker is ready:

- **Redis** — fast, simple. Used by Celery, RQ, BullMQ, Sidekiq.
- **RabbitMQ** — AMQP, with priorities, routing, dead-letter exchanges.
- **Amazon SQS** — managed, durable, multi-region. FIFO queues for ordering.
- **Apache Kafka** — log-based; not strictly a task queue but used as one.
- **Postgres / MySQL with `SELECT FOR UPDATE SKIP LOCKED`** — your DB can be a queue. Underrated for low volume.

For most apps, Redis or SQS is enough.

**Consumer / worker** — a separate process that pulls and executes tasks:

```python
# tasks.py
from celery import Celery
app = Celery("myapp", broker="redis://localhost:6379/0")

@app.task(bind=True, max_retries=3, default_retry_delay=30)
def send_welcome_email(self, user_id):
    user = db.get_user(user_id)
    try:
        email_provider.send(to=user.email, template="welcome")
    except TemporaryError as e:
        raise self.retry(exc=e)
```

```bash
celery -A tasks worker --concurrency=8 --loglevel=info
```

Scale workers horizontally and independently of web servers. Dedicate pools per queue (2 workers for email; 16 GPU workers for image processing).

Frameworks by language:
- **Python** — Celery (full-featured), RQ (simpler), Dramatiq, Arq (asyncio).
- **Node.js** — BullMQ, Bee-Queue, Kue.
- **Go** — Asynq, machinery.
- **Ruby** — Sidekiq, Resque.
- **Java/Kotlin** — Spring's `@Async`, JMS queues, Quartz for scheduling.

**Result backend** — optional store for task status. Most tasks are fire-and-forget.

```python
result = generate_report.delay(user_id)
if result.ready():
    pdf_url = result.get()
```

---

## Sync-from-async pattern

```python
def handle_request():
    job = generate_report.delay(user_id)
    result = job.get(timeout=30)  # blocks until done or timeout
    return {"pdf_url": result}
```

Trades decoupling for worker isolation. Use sparingly. Cleaner pattern for long jobs: enqueue and return a job ID; the frontend polls `GET /jobs/{id}` or opens a WebSocket (see [Part 23](./part-23-real-time.md)).

---

## Acknowledgments and visibility timeouts

When a worker pulls a task, the broker marks it **in-flight** for a **visibility timeout** (e.g. 30 s). Two outcomes:

1. Worker finishes, sends an **acknowledgment** → broker deletes the task.
2. No ack within the timeout (worker crashed, network died, task hung) → broker makes the task visible again.

This is **at-least-once delivery**: tasks survive worker crashes. The cost is occasional duplicate runs — which is why idempotency matters.

> **Set the visibility timeout longer than your task's worst case.** A 10 s timeout on a task that occasionally takes 60 s will spawn duplicate executions and confuse you for hours.

---

## Types of background tasks

### One-off

A single function triggered by an event. The vast majority of tasks.

- User signs up → send verification email.
- Payment succeeds → send receipt.
- Comment posted → notify the parent author.
- Password reset requested → send reset link.

Maps to a single `task.delay(args)` from the handler.

### Recurring (scheduled)

Run on a clock, not on an event.

- Daily digest at 8 AM in the user's timezone.
- Weekly report every Monday at 9 AM.
- Monthly billing roll-up on the 1st.
- **Cleanup jobs** — every night, delete sessions older than 30 days; every Sunday, prune cancelled subscriptions older than a year. These keep your tables small without you noticing.

Implemented with Celery Beat, RQ Scheduler, sidekiq-cron, or external (Kubernetes CronJobs, Airflow, Temporal).

### Chained (parent–child / DAG)

One task's output is another's input; some must finish before others can start.

Example — a learning platform. An instructor uploads a video:

```
                    ┌──▶  generate thumbnails  ──▶  resize thumbnails for devices
upload video  ──▶ encode video ─┤
                    └──▶  generate audio transcript (subtitles)
```

Encoding must finish before thumbnails or transcripts (they read frames/audio from the encoded output). Once encoding is done, thumbnails and transcripts run in parallel — they don't depend on each other.

```python
from celery import chain, group, chord

workflow = chain(
    encode_video.s(video_id),
    group(
        chain(generate_thumbnails.s(), resize_thumbnails.s()),
        generate_transcript.s(),
    ),
)
workflow()
```

For complex DAGs, reach for a workflow engine (Airflow, Prefect, Dagster, Temporal) instead of stitching primitives.

### Batch (fan-out)

A single trigger expands into many tasks.

Example — "Delete my account." A long-tenured user might have thousands of files in object storage, comments across millions of rows, references in shards across regions. The handler can't block on this. It enqueues a single `delete_account` task and returns 200. The frontend logs the user out or starts a 7-day grace period.

```python
@app.task
def delete_account(user_id):
    delete_user_files.delay(user_id)
    delete_user_comments.delay(user_id)
    delete_user_subscriptions.delay(user_id)
    anonymize_audit_logs.delay(user_id)
    notify_email.delay(user_id, template="account_deleted")
```

Each child runs independently with its own retries. If "delete files" fails, "delete comments" still succeeds.

Another batch shape: at midnight, enqueue 10,000 "send weekly report" tasks, one per active user.

---

## Errors, retries, and idempotency

### Idempotency

A task is **idempotent** if running it twice has the same effect as once.

```python
# NOT idempotent
@app.task
def add_credits(user_id, amount):
    user = db.get_user(user_id)
    user.credits += amount
    db.save(user)

# Idempotent (using a deduplication key)
@app.task
def add_credits(user_id, amount, transaction_id):
    if db.exists("credit_transactions", id=transaction_id):
        return  # already applied
    with db.transaction():
        user = db.get_user(user_id)
        user.credits += amount
        db.insert("credit_transactions", id=transaction_id, user_id=user_id, amount=amount)
```

> **Queues guarantee at-least-once, not exactly-once.** A worker can finish the work, crash before acking, and the broker redelivers. Without idempotency, you double-charge a customer.

Make tasks idempotent by:
- Passing a unique transaction/event ID and checking before acting.
- Using DB unique constraints to make a duplicate insert error out.
- Using `Idempotency-Key` headers with external APIs (Stripe, PayPal).
- Preferring upserts over inserts.
- Setting state to a value rather than incrementing.
- Wrapping the task body in a transaction — on retry the worker re-runs from scratch.

### Retry strategies

Retry transient errors (network, 5xx, rate limit); don't retry permanent ones (404, 400, validation — drop or DLQ).

```python
@app.task(bind=True,
          autoretry_for=(TimeoutError, ConnectionError),
          retry_backoff=True,           # exponential backoff
          retry_backoff_max=600,        # cap at 10 minutes
          retry_jitter=True,            # randomize to avoid herd
          max_retries=5)
def call_partner_api(self, payload):
    response = requests.post(PARTNER_URL, json=payload, timeout=10)
    response.raise_for_status()
```

**Exponential backoff with jitter.** Without backoff you DDoS the failing service. Without jitter, herd retries land at the same instant.

Start at 1–10 s for short outages; scale up (1 min → 2 min → 4 min → 8 min) for providers that may be down for minutes.

### Dead-letter queues

After N retries, send to a **DLQ** — don't silently discard. Alert on DLQ size; inspect and replay after fixing.

```python
@app.task(bind=True, max_retries=3)
def process(self, payload):
    try:
        do_work(payload)
    except RecoverableError as e:
        raise self.retry(exc=e, countdown=30)
    except Exception as e:
        dead_letter_queue.send({"task": "process", "payload": payload, "error": str(e)})
        raise  # so it shows up in error tracking too
```

---

## Task prioritization

Password resets ship in seconds; newsletters can wait an hour. Use **multiple queues**:

```
queue: high    → password resets, payment confirmations
queue: default → most things
queue: low     → newsletters, analytics rollups
```

```bash
celery worker -Q high,default,low  # consumes high first
```

RabbitMQ supports priorities *within* a queue; most teams find separate queues clearer.

---

## Rate limiting

When tasks call a rate-limited service, throttle at the worker level:

- **Per-task** — Celery's `@app.task(rate_limit="10/s")`.
- **Token bucket** — Redis counter workers consume; sleep when empty.
- **Single-worker queue** — route all calls through one worker.
- **Backpressure on retries** — on 429, retry with longer backoff respecting `Retry-After`.

---

## Scheduling: cron-style tasks

```python
# Celery Beat schedule
app.conf.beat_schedule = {
    "nightly-backup": {
        "task": "tasks.run_backup",
        "schedule": crontab(hour=2, minute=0),
    },
    "hourly-sync": {
        "task": "tasks.sync_partner",
        "schedule": crontab(minute=0),
    },
    "cleanup-expired-sessions": {
        "task": "tasks.purge_old_sessions",
        "schedule": crontab(hour=3, minute=30),
    },
    "every-30-seconds": {
        "task": "tasks.poll_status",
        "schedule": 30.0,
    },
}
```

> **Only one scheduler instance must run** or your nightly backup runs four times. For HA, use leader election (often via Redis). For larger systems: Airflow (data pipelines), Temporal (durable workflows), Kubernetes CronJobs (ops).

---

## Observability

Background work is invisible unless you instrument it.

- **Queue depth** — a growing queue is the canary for a brewing outage.
- **Oldest unprocessed task age** — if a task has been waiting 10 minutes, workers can't keep up.
- **Task throughput** — tasks/s by queue.
- **Success / failure / retry rates** by task name.
- **DLQ size** — should be near zero. If it's growing, something is broken.
- **Worker count and health** — workers crashing is a problem you want to find before users do.

Standard stack: **Prometheus** scraping worker/broker metrics, **Grafana** for dashboards, alerts on queue depth or DLQ growth. Logs to Elasticsearch/OpenSearch (or Loki, Datadog) so you can grep failures by task name. See [Part 17: Observability](./part-17-observability.md).

---

## Event-driven vs queue-driven

|                  | Task queue                               | Event stream                             |
|------------------|------------------------------------------|------------------------------------------|
| Producer thinks of | a task to do                           | an event that happened                   |
| Consumer model   | competing consumers (one runs each task) | broadcast (all subscribers see all)      |
| Replay           | rare                                     | first-class                              |
| Ordering         | not usually                              | partitioned ordering                     |
| Durability       | until ack                                | days/weeks/forever                       |

The line blurs — many companies use Kafka as both. **Heuristic**: to *do work*, queue. To *publish for many consumers, possibly replayable*, stream.

---

## Best practices

- **Keep tasks small and focused.** One task, one responsibility. If one of ten things fails, all ten retry — wasted work and harder debugging. Split into a chain or fan-out.
- **Avoid long-running tasks.** Tasks taking minutes block workers, hurt throughput, and complicate visibility timeouts. Break into chunks or a workflow.
- **Make tasks idempotent.** Always assume at-least-once delivery.
- **Robust error handling and logging.** Every catch should log task name, args, attempt count, and error for later debugging.
- **Monitor queue depth and worker health.** Alert before users notice. A linearly growing queue is an outage in slow motion.
- **Bound retries and route to a DLQ.** Infinite retries are a worse failure mode than dropping; the DLQ gives you a chance to inspect and replay.
- **Centralize task definitions.** Group `@app.task` decorators in `tasks/` so you can audit them.

---

## Common mistakes

- **Non-idempotent tasks.** A network blip duplicates execution; the customer is charged twice.
- **No DLQ.** A poison message retries forever or silently disappears.
- **Synchronous calls inside tasks that should be tasks.** A worker calling 100 APIs serially blocks. Enqueue 100 child tasks.
- **Huge payloads on the queue.** Don't shove a 50 MB file into args. Upload to object storage; put the URL on the queue.
- **One queue for everything.** Newsletter floods block password resets. Split by priority.
- **No observability.** Queue depth, oldest unprocessed task, retry rates, DLQ size — instrument them.
- **Long visibility timeouts on short tasks.** Slows recovery from worker crashes.
- **Visibility timeout shorter than the task.** Spawns spurious duplicate executions.
- **Using a queue when a transaction would do.** Operations that must succeed together belong in a transaction.
- **Trusting "exactly once."** Distributed exactly-once is very hard. Design for at-least-once.
- **Two beat schedulers running.** Doubles all scheduled tasks. Use leader election.

---

## Exercises

1. **Image upload pipeline** — on upload: store original in S3, generate three thumbnails, run NSFW detection, post-process EXIF, push to search index, notify followers. Design the task graph — what's sync, what's a single task, what's a chain, what's a group? Where does failure handling go?

2. **Idempotency fix** — a junior writes `@app.task def credit_user(user_id, amount): db.execute("UPDATE users SET credits = credits + %s WHERE id = %s", amount, user_id)`. Identify the failure mode after worker crash + redelivery. Rewrite to be idempotent and explain the schema change needed.

3. **Partner API rate limiting** — partner API limited to 5 req/s, fed by 20 workers. Sketch two enforcement approaches — one application-level, one infrastructure-level. Trade-offs? What happens at peak when the queue feeds faster than the partner can drain?

4. **Async account deletion** — "Delete my account" times out for users with >5,000 records. Redesign as a batch task with a 7-day grace period. What does the API return immediately? How do you let the user cancel within 7 days? What stops a worker crash from leaving the user half-deleted?

When you're ready, continue to [Part 14: Search with Elasticsearch](./part-14-elasticsearch.md).
