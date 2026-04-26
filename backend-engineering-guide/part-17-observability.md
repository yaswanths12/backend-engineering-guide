# Part 17: Logging, Monitoring, and Observability

Calm teams during incidents aren't more talented — they have better instrumentation. The flailing teams are guessing.

> **This is a spectrum, not a checklist.** No real system implements every practice perfectly. Start with request IDs, structured logs in prod, and a small RED dashboard — then grow from there.

---

## Logging vs monitoring vs observability vs tracing

Four terms used interchangeably and shouldn't be:

- **Logging** — recording discrete events ("payment failed") with metadata (user ID, latency, route). Your backend's journal: *what happened, when, and in what context*.
- **Tracing** — following one request through a distributed system, from edge to middleware to services to database.
- **Metrics** — numerical measurements at regular intervals (RPS, p99 latency, memory, queue depth).
- **Monitoring** — watching metrics for known conditions and alerting. ~10–15 seconds of lag by design.
- **Observability** — the *property* of a system: how well you can answer questions about its internal state from external outputs, without shipping new code.

Monitoring tells you **when** something is wrong. Observability lets you figure out **why**. The "three pillars": logs, metrics, and traces.

---

## Logs

A record of something that happened. The most flexible form of telemetry.

### Types of logs

- **System logs** — OS/kernel: process starts, OOM kills, disk events.
- **Application logs** — your code: requests, business events, errors.
- **Access logs** — web servers/proxies: every HTTP request with method, path, status, latency.
- **Security logs** — logins, permission denials, audit trails.

### Log levels

| Level | When to use |
|---|---|
| `DEBUG` | Detailed diagnostics. Off in production. |
| `INFO` | Normal events worth recording — request received, user signed up. |
| `WARN` | Unexpected but recoverable — fallback used, retry succeeded. |
| `ERROR` | Operation failed; user-visible impact possible. |
| `FATAL` | Process is about to die; data may be lost. |

```python
logger.debug("computed user score", user_id=u, score=s)
logger.info("user signed up", user_id=u, plan="basic")
logger.warning("slow query", query=q, duration_ms=820)
logger.error("payment failed", user_id=u, error=str(e))
logger.critical("database connection pool exhausted")
```

Production filters at `INFO`. `DEBUG` in production buries signal and costs storage.

### Structured vs unstructured

Unstructured:

```
2026-04-26 12:00:01 INFO User signed up: id=42 email=ada@example.com plan=basic
```

Structured (JSON):

```json
{"timestamp": "2026-04-26T12:00:01Z", "level": "INFO", "message": "user signed up", "user_id": 42, "email": "ada@example.com", "plan": "basic"}
```

With structured logs you can filter by field, aggregate distinct values, build dashboards, and skip regex sorcery.

**Use structured logging.** Every modern language has a library: `structlog` (Python), `slog` (Go 1.21+), `pino`/`winston` (Node), `zap`/`zerolog` (Go), `slf4j`/`logback` with a JSON encoder (Java).

```python
import structlog
log = structlog.get_logger()
log.info("user signed up", user_id=42, email="ada@example.com", plan="basic")
```

Switch format by environment — JSON is hostile to read in a terminal at 9 PM:

```python
import os, logging, structlog

is_prod = os.environ.get("APP_ENV") == "production"

structlog.configure(
    processors=[
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer()          # machine-parseable
        if is_prod else
        structlog.dev.ConsoleRenderer(colors=True),  # human-readable, colored
    ],
)
```

- **Dev** — colored, aligned, easy to scan. Missing data jumps out.
- **Prod** — JSON. Aggregators (ELK, Loki, Datadog) parse it cheaply and let you query by field. Regex-parsing free-form text at scale is slow, fragile, and loses structured fields like `user_id`.

### What to log (and not log)

**Log:**

- Every incoming request (access log).
- Significant business events (signup, purchase, cancellation).
- Errors and exceptions with stack traces.
- External calls (slow DB queries, third-party API calls).
- Background jobs starting/finishing/failing.
- Configuration loaded at startup.

**Do not log:**

- Passwords, tokens, secret keys, session cookies.
- PII beyond what's necessary.
- Credit card numbers, SSNs, government IDs.
- Full bodies of large requests (truncate or hash).
- Anything covered by HIPAA/PCI/GDPR without explicit thought.

> A common bug: logging the request body for debugging, accidentally including a signup password, storing it unencrypted in a third-party log service. **Filter sensitive fields at the logging library level** so this can't happen by accident.

### Request IDs and correlation

Tag every log line with a **request ID**:

```
INFO request received       request_id=req_a8e2f193 method=POST path=/orders
INFO authenticated          request_id=req_a8e2f193 user_id=42
DEBUG db query              request_id=req_a8e2f193 duration_ms=8
WARN payment slow           request_id=req_a8e2f193 duration_ms=2400
ERROR payment failed        request_id=req_a8e2f193 error="card_declined"
INFO request completed      request_id=req_a8e2f193 status=402 duration_ms=2812
```

Searching `request_id:req_a8e2f193` reconstructs the whole story. Indispensable for debugging.

Middleware generates or extracts the ID, stores it in [request context](./part-08-request-context.md), and the logger picks it up automatically. In distributed systems, propagate via `X-Request-Id` or W3C `traceparent`.

### Centralized logging

Common stacks:

- **ELK / Elastic Stack** — Elasticsearch + Logstash/Beats + Kibana.
- **OpenSearch** — AWS's ELK fork.
- **Loki + Grafana** — indexes only labels; cheap log content.
- **Datadog**, **Splunk**, **New Relic**, **Honeycomb** — managed SaaS.
- **Cloud-native** — CloudWatch, Cloud Logging, Azure Monitor.

Pipeline:

```
[App] → [stdout/stderr] → [shipper: Filebeat/Fluentd/Vector] → [aggregator] → [storage + search]
```

12-factor: **write logs to stdout/stderr.** Let the orchestrator capture and route.

### Retention

Tiered storage:

- **Hot** (7–30 days): fully indexed, searchable.
- **Warm** (30–90 days): less indexed, cheaper.
- **Cold/archive** (90+): S3-like, slow but cheap. Often required for compliance.

Define a retention policy explicitly. PCI requires at least 1 year; HIPAA, 6 years for security logs.

---

## Metrics

Numbers measured at intervals. Cheaper than logs, easier to aggregate, but they lose detail.

### Types

- **Counter** — only increases (or resets on restart). Total requests, total errors.
- **Gauge** — goes up and down. Memory in use, queue length, active connections.
- **Histogram / Summary** — distribution with percentiles. Request latency, response size.

### What to measure

The **RED** method (request-driven services):

- **Rate** — requests per second.
- **Errors** — error rate.
- **Duration** — p50/p95/p99 latency.

The **USE** method (resources):

- **Utilization** — % busy (CPU, disk).
- **Saturation** — extra work queued (load average, queue length).
- **Errors** — failed operations.

Every service: RED. Every resource: USE.

### Why percentiles, not averages

Averages **lie**. If 99 requests take 50 ms and 1 takes 10 s, the average is 149 ms — looks fine, but 1% of users had a terrible experience.

```
Latency (ms)
p50:  12     ← typical
p95:  45     ← most users
p99: 280     ← worst ~1%
p99.9: 2300  ← edge cases
```

A jump in p99 is often the first sign of trouble (slow queries, saturated thread pool, GC pauses). Use histograms (Prometheus, OpenTelemetry) so percentiles can be computed across nodes and time windows.

### Tools

- **Prometheus** — pull-based, the de facto standard. Apps expose `/metrics`; Prometheus scrapes.
- **Grafana** — visualization on top.
- **Datadog**, **New Relic**, **CloudWatch**, **AppDynamics** — managed.
- **StatsD** — push-based, often used as an aggregator.
- **OpenTelemetry** — open standard backing many vendors.

```python
from prometheus_client import Counter, Histogram

REQUESTS = Counter("http_requests_total", "Total HTTP requests", ["method", "path", "status"])
LATENCY = Histogram("http_request_duration_seconds", "HTTP request duration", ["method", "path"])

@app.middleware("http")
async def metrics_mw(request, call_next):
    with LATENCY.labels(request.method, request.url.path).time():
        response = await call_next(request)
    REQUESTS.labels(request.method, request.url.path, response.status_code).inc()
    return response
```

> Watch **label cardinality**: `path="/users/42"` and `path="/users/43"` are different labels. User IDs in a label crash Prometheus. Use the route pattern (`/users/:id`), not the actual path.

---

## Traces

A trace is the story of one request. Each step is a **span** with start, end, and metadata. Spans nest:

```
Trace: req_a8e2f193 (total 412 ms)
└─ POST /orders                     412 ms
   ├─ auth.verify_token              12 ms
   ├─ orders.create                 380 ms
   │  ├─ db.insert                   18 ms
   │  ├─ payment.charge             298 ms     ← suspect
   │  └─ inventory.reserve           60 ms
   └─ response.serialize             20 ms
```

A trace immediately tells you where the time went. Tools: **Jaeger** (Uber), **Zipkin** (Twitter), **Tempo** (Grafana), **Datadog APM**, **Honeycomb**, **Lightstep**.

### Instrumentation and OpenTelemetry

- **Instrumentation** — measuring things from inside your code: starting/ending spans, attaching attributes, recording errors, emitting metrics. A system isn't observable until it's instrumented.
- **OpenTelemetry (OTel)** — an **open, vendor-neutral standard** with SDKs and auto-instrumentation for every major language. Your app speaks OTel; an OTel Collector ships to Jaeger, Tempo, Datadog, New Relic, Honeycomb, or whatever backend you choose.

> **Instrument with OpenTelemetry.** Switching backends shouldn't require re-instrumenting your application.

### What instrumentation looks like in practice

```python
def create_todo(ctx: Context, user_id: int, title: str, priority: str | None) -> Todo:
    tx = ctx.trace.current_span()
    tx.set_attribute("user.id", user_id)
    tx.set_attribute("todo.title", title)
    if priority:
        tx.set_attribute("todo.priority", priority)

    log.info("creating todo", user_id=user_id, title=title)

    try:
        todo = todo_repo.insert(user_id=user_id, title=title, priority=priority)
    except DBError as e:
        tx.record_exception(e)
        tx.set_status(Status.ERROR)
        log.error("create todo failed", user_id=user_id, error=str(e))
        raise

    log.debug("todo created", todo_id=todo.id)
    log.info("business.todo.created", todo_id=todo.id, user_id=user_id, title=title)
    return todo
```

What's happening:

1. Incoming-request middleware already started the root span and stashed it in [request context](./part-08-request-context.md). Every layer pulls the current span from context.
2. The service layer adds **business attributes** (`user.id`, `todo.title`) — the detail you'd want while debugging a specific incident.
3. **Logs ride alongside the trace.** The logger pulls `trace_id` and `span_id` from context so every log line is searchable by trace. One click in the UI goes log → trace → every other log in that request.
4. On failure, the exception is recorded **on the span** and **in the log**. The span's status flips to `ERROR`, which dashboards roll up into error rate.
5. A separate `business.todo.created` log is a common pattern: business events end up in the same pipeline as operational logs, queryable the same way.

---

## Monitoring: alerting and dashboards

### Three monitoring layers

- **Infrastructure** — hosts, containers, disks, networks. CPU, memory, I/O.
- **APM** — your application code. RED metrics, traces, performance breakdowns.
- **Uptime** — synthetic checks from outside (Pingdom, UptimeRobot, BetterStack). Alerts when users see the site as down.

Infra says the box is unhealthy; APM says which code path is slow; uptime says what users experience.

### Alerting

```
alert: HighErrorRate
expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.01
for: 5m
labels: { severity: warning }
annotations:
  summary: "Error rate above 1% for 5 minutes"
  runbook: "https://wiki/runbooks/high-error-rate"
```

Good alerts are:

- **Symptom-based, not cause-based.** "Error rate > 1%" matters; "CPU > 80%" often doesn't.
- **Actionable.** If "no action needed," it shouldn't be an alert.
- **Linked to a runbook.** First thing to check; first thing to try.
- **Tunable severity.** Page now vs. notify-in-Slack vs. record-only.
- **De-duplicated.** 100 services failing should produce one incident, not 100 pages.

### Avoiding alert fatigue

Constant alerts mean engineers stop reading them and miss the real ones.

- Tune thresholds to actual baselines, not guesses.
- Alert on persistent conditions (`for: 5m`), not transient blips.
- Distinguish "respond now" from "look in the morning."
- Periodically audit alerts; delete or fix noisy ones.
- Every new alert needs an updated runbook.

### Dashboards

Build dashboards around **questions you'll ask during an incident**:

- "Is anything wrong overall?" → service-level RED dashboard.
- "What's wrong with payments?" → payment service RED + dependencies.
- "Is the database OK?" → DB USE metrics, slow queries, lock waits.

A good first-line HTTP dashboard: request rate per route, error rate per route/status class, p50/p95/p99 latency per route, recent deploys as annotations.

> Within 30 seconds of a page, the on-call should see "errors spiked 4 minutes ago, aligned with the deploy. Roll back."

---

## SLIs, SLOs, SLAs

- **SLI** — a measurable property: "fraction of requests returning within 300 ms with non-5xx status."
- **SLO** — your target for an SLI: "99.9% of requests in the last 30 days meet the SLI."
- **SLA** — a contractual commitment to a customer, with consequences (refunds) if violated.

Always have SLOs (internal), even without SLAs. If meeting the SLO, ship features. If missing it, fix reliability.

The complement of an SLO is the **error budget**: 99.9% reliability means 0.1% of requests can fail. Under budget, ship; over budget, slow down.

---

## Three pillars together

Each pillar answers different questions:

- **Logs**: "Exactly what happened in this request?"
- **Metrics**: "How much, how often, how fast?"
- **Traces**: "Where did the time go?"

A real investigation uses all three:

1. **Alert** fires: error rate spiked at 14:32 (metric).
2. **Dashboard** shows errors concentrated in payments (metric).
3. **Trace** shows requests stuck 30s in `payment.charge` (trace).
4. **Logs** show `error=connection_refused` to the gateway (log).
5. **Conclusion**: gateway is down; communicate to users.

---

## Managed vs self-hosted

**Self-hosted, open-source** — the "Grafana stack": Prometheus (metrics), Loki (logs), Tempo or Jaeger (traces), Grafana (dashboards), Alertmanager (alerts). Pros: no per-GB pricing, data stays in your infra, very flexible. Cons: you run it.

**Managed SaaS** — **Datadog**, **New Relic**, **Honeycomb**, **Grafana Cloud**, **Chronosphere**, cloud-native options (CloudWatch, Cloud Logging). Pros: one dashboard, agent-based auto-instrumentation, no infra to run. Cons: cost scales alarmingly with log volume and host count, vendor lock-in if you didn't instrument via OTel.

- **Small team, no SRE headcount** → managed. Pay the bill, ship features.
- **Large-scale or cost-sensitive** → self-hosted (or hybrid: managed APM, self-hosted log archives).
- **Either way, instrument via OpenTelemetry** so switching is an infra change, not a code change.

---

## Security and compliance of logs

Logs are sensitive: user IDs, IPs, sometimes PII. Many engineers can read them; they flow through external services.

- **Encrypt** in transit (TLS to aggregator) and at rest.
- **Restrict access** by service or role.
- **Audit log access** — who searched for what.
- **Mask PII** in an automated pipeline before indexing.
- **Comply with retention** — GDPR's "right to be forgotten" extends to logs.
- **Separate security logs** (logins, denials, sensitive access) into a more restricted system.

---

## Observability is a shared responsibility

- **Developers** — instrument the code. Emit structured logs, create spans, set attributes, propagate request IDs, pick the right log level, define the SLIs that matter for their service.
- **Platform / DevOps / SRE** — run the collection pipeline. Ship logs to the aggregator, scrape metrics, host dashboards, wire alerts to on-call, set retention and cost budgets.

> A beautifully instrumented app with no collector emits into the void; a world-class Grafana setup with uninstrumented services shows only CPU graphs. Treat it as a joint effort from day one.

---

## Common mistakes

- **DEBUG in production.** Floods storage, hides signal. Default to INFO; flip on temporarily.
- **Unstructured logs.** Can't filter, aggregate, or graph. Use JSON.
- **No request ID propagation.** Every incident becomes a treasure hunt.
- **Logging secrets/PII.** A search-indexed archive of credit cards is career-ending.
- **Alerting on causes, not symptoms.** "CPU > 80%" pages constantly; "p99 > 1s" pages when users hurt.
- **No runbooks.** Every page becomes research-from-scratch.
- **Averages, not percentiles.** Tail latency hides.
- **High-cardinality labels.** User IDs as Prometheus labels destroy the system.
- **Wallpaper dashboards.** Fifty graphs no one reads. Build small focused ones.
- **"We'll add observability later."** It never gets added. Instrument as you write.

---

## Exercises

1. **Audit one error log** — for a single error, can you identify: user, request, parameters, stack trace, deploy, concurrent context? Note what's missing.

2. **Define a checkout SLO** — pick an SLI (specific measurement), a target (e.g., 99.9%), and a 30-day window. Calculate the error budget in failed requests for 1M checkouts/month.

3. **Sketch a one-screen dashboard** — list the panels, what each measures, what "fine" vs "incident" looks like. What's the first thing you check when paged?

4. **Instrument a service method** — rewrite a recent method (`create_order`, `send_invite`) with span, business attributes, exception recording, correct log levels, and request ID propagation. Compare debuggability before and after.

When ready, continue to [Part 18: Graceful Shutdown](./part-18-graceful-shutdown.md).
