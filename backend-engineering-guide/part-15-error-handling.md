# Part 15: Error Handling

Errors are routine, not exceptional. The question isn't whether they happen — it's how your system responds.

> This chapter is more mindset than tools. Fault-tolerant design means naming every class of failure ahead of time, and deciding what should happen when each one fires.

---

## Types of errors you'll actually see

### Logic errors

The sneakiest category. The code doesn't crash — it just does the wrong thing. An e-commerce backend applies a discount twice and produces negative shipping costs. The platform loses money silently for weeks until someone notices a revenue dip.

Common causes:

- **Misunderstood requirements** — sprint planning was ambiguous; you built what you heard, not what was intended.
- **Incorrect algorithms** — one flipped sign in a pricing rule; one off-by-one in a pagination offset.
- **Missed edge cases** — "What if the cart is empty?" "What if the coupon is expired?" "What if both a percent and fixed discount apply?"

Defensive checks (assertions, schema validation, invariants, domain types) convert some logic errors into loud runtime errors. Tests catch others. Logic errors are an engineering-culture problem as much as a code one.

### Database errors

- **Connection errors** — app can't reach the DB. Network blip, overloaded DB, pool exhausted. Everything downstream returns 500s.
- **Constraint violations** — duplicate email hits a `UNIQUE` constraint; `orders` row references a missing `customer_id` (FK violation); `NOT NULL` field left null. Your validation layer should catch most before the DB call (see [Part 6](./part-06-validation.md)), but uniqueness can only be definitively checked by the DB — translate those into clean user-facing errors, not 500s.
- **Query errors and deadlocks** — malformed SQL, query timeout, or two transactions waiting on each other's locks. Deadlocks usually auto-resolve: one transaction is killed with "deadlock detected" and you're expected to retry.

### External service errors

Modern backends depend on services you don't control: payment processors, email providers, object storage, auth providers, third-party APIs. Plan for each to fail.

- **Network issues** — connection timeouts, DNS failures, network partitions.
- **Authentication errors** — expired tokens, bad credentials, insufficient permissions. Using a third-party auth provider doesn't make *your* backend secure — you still mediate tokens and can still leak data through logs or error responses.
- **Rate limiting** — most providers return `429 Too Many Requests`. Handle with **exponential backoff**: 1 min → 2 min → 4 min → 8 min. Respect `Retry-After` if present.
- **Service outages** — inevitable. Fall back to cached data, disable non-essential features, or queue work for later.

### Input validation errors

Users send bad data — malformed emails, numbers out of range, missing required fields, strings too long. A strong validation layer at the entry point rejects malformed requests with `400 Bad Request` and field-level errors; everything behind it can trust its inputs. See [Part 6](./part-06-validation.md).

### Configuration errors

You added `OPENAI_API_KEY` to your local `.env`, the PR merged, the deploy ran — and you forgot to set the variable in production.

- **Best case** — your app validates required config at startup and refuses to boot. In a blue/green deploy the new pods never become healthy, the old deployment keeps serving, and nobody notices (until your alert fires).
- **Worst case** — your app starts happily, then 500s the first time a handler tries to read the missing key.

> **Always validate required config at startup.** Crash fast, crash loud, before the server accepts traffic. More in [Part 16](./part-16-configuration.md).

### Bugs vs operational errors

- **Bugs (programmer errors)** — `KeyError`, `AttributeError`, `IndexError`, NPE. The code is wrong. Crash loudly, fix, ship.
- **Operational errors** — network timeouts, disk full, DB unavailable, third-party rate limit. The code is correct; the world is misbehaving. Handle, retry, degrade, or report.

A common failure mode: catching `KeyError` because "the user might send malformed input" hides a bug that should have been caught in validation. Catching *everything* masks real bugs that look like network errors.

---

## Error handling strategies

Four canonical strategies. A real system uses all of them.

### Fail-fast

When something is wrong, stop. Right for **bugs and invariant violations** and for startup: if `DATABASE_URL` is missing, crash on boot, not on the first request.

```python
def transfer_funds(from_account, to_account, amount):
    if amount <= 0:
        raise ValueError("amount must be positive")
    if from_account.balance < amount:
        raise InsufficientFunds()
    # ...
```

### Fail-safe (graceful degradation)

Continue in a degraded mode. Right for **non-essential functionality** — recommendations, "trending now," personalization.

```python
def home_feed(user_id):
    posts = posts_service.get_recent(user_id)
    try:
        recommendations = recommender.get(user_id, timeout=200)
    except (TimeoutError, ServiceUnavailable):
        recommendations = []  # degrade: no recommendations, but feed still works
        logger.warning("recommender failed, serving empty list", user_id=user_id)
    return {"posts": posts, "recommendations": recommendations}
```

> Don't degrade silently when you should fail loudly. If the user clicked "Apply Coupon" and the coupon service is down, the user needs to know.

### Fail-secure (fail-closed)

In security contexts, **failure means deny**. Always fail closed for permissions, payments, and anything where the wrong outcome is dangerous.

```python
def can_access(user_id, resource):
    try:
        return authz.check(user_id, resource)
    except AuthzServiceDown:
        return False  # fail closed: deny by default
```

### Prevention

The cheapest error is the one you prevent. Use types. Validate at boundaries. Make illegal states unrepresentable.

```python
class Money:
    def __init__(self, amount: int, currency: str):
        if amount < 0:
            raise ValueError("amount must be non-negative")
        if currency not in ALLOWED_CURRENCIES:
            raise ValueError(f"unknown currency: {currency}")
        self.amount = amount
        self.currency = currency

    def add(self, other: "Money") -> "Money":
        if self.currency != other.currency:
            raise CurrencyMismatch(self.currency, other.currency)
        return Money(self.amount + other.amount, self.currency)
```

You can't accidentally add USD to EUR or hold a negative amount. Many bugs become impossible.

---

## Recoverable vs non-recoverable

**Recoverable errors** — transient failures where retrying later is likely to succeed: network blip, temporary rate limit, pool exhausted, brief provider outage.

- Retry with backoff (1 s, 2 s, 4 s + jitter, bounded).
- For provider outages: exponential backoff in minutes (1, 2, 4, 8).
- Don't add stress to an already-stressed system — that's how a brief outage becomes a self-inflicted thundering herd.

**Non-recoverable errors** — the operation can't succeed no matter how many retries: user over plan limit, resource deleted, invalid credentials.

- Fail quickly with a clean error message.
- Contain the blast radius — don't let one failed feature take down the whole page.
- Degrade gracefully where the core product can still work.

---

## Prevent errors before they happen

### Validate config at startup

Check every required env var, remote secret, and external-service credential before your server binds a port. If anything is missing or malformed, crash and log which one. See [Part 16](./part-16-configuration.md).

### Health checks

Expose endpoints your orchestrator and monitoring can poll:

- **Liveness** — "is the process alive?" A dumb `GET /health` returning 200.
- **Readiness** — "can I serve traffic?" DB reachable, critical external services responsive, caches populated. If readiness fails, the load balancer stops sending traffic to this instance.
- **Deep health** — optional, periodic: run a representative DB query, send a test email, request a test token from the auth provider. Verifies components are actually *working*, not just running.

See [Part 17: Observability](./part-17-observability.md) for the full treatment.

---

## Best practices

### Catch errors at the boundary

```
[HTTP layer]       ← catches everything; converts to 4xx/5xx response
     │
[service layer]    ← raises domain exceptions; doesn't know HTTP
     │
[repository layer] ← raises DB exceptions; doesn't know HTTP or domain
```

Each layer raises and lets things bubble; the outermost presents the error. See [Part 11](./part-11-business-logic.md).

### Don't swallow errors

```python
try:
    risky_thing()
except Exception:
    pass   # nope
```

One of the highest-bug-density patterns in any codebase. If you catch broadly, **log with stack trace** and re-raise. If you decide not to re-raise, comment why it's safe.

```python
try:
    risky_thing()
except Exception:
    logger.exception("risky_thing failed")
    raise
```

### Catch the narrowest exception possible

```python
# bad
try:
    user = users.get(user_id)
except Exception:
    user = None

# good
try:
    user = users.get(user_id)
except UserNotFound:
    user = None
```

Narrow lets unexpected errors (DB connection broken, query timeout) bubble up. Broad hides them.

### Define custom exception types

```python
class AppError(Exception):
    """Base class for all application errors."""

class NotFoundError(AppError): ...
class ConflictError(AppError): ...
class ValidationError(AppError): ...
class AuthError(AppError): ...

class UserNotFound(NotFoundError):
    def __init__(self, user_id):
        super().__init__(f"user {user_id} not found")
        self.user_id = user_id
```

```python
@app.errorhandler(NotFoundError)
def handle_not_found(e):
    return {"error": str(e)}, 404

@app.errorhandler(ValidationError)
def handle_validation(e):
    return {"error": str(e), "details": e.details}, 400
```

> Antipattern: distinguishing cases by parsing exception messages (`if "not found" in str(e)`). Make types do the work.

### Log errors with stack traces and context

```python
try:
    process_payment(user_id, amount)
except PaymentDeclined as e:
    logger.warning("payment declined",
                   user_id=user_id, amount=amount,
                   reason=e.reason, request_id=ctx.request_id)
    raise
except Exception:
    logger.exception("unexpected error processing payment",
                     user_id=user_id, amount=amount,
                     request_id=ctx.request_id)
    raise
```

A bare `logger.error("something failed")` is useless during an incident. You need the full trace, the inputs, and a correlation ID. More in [Part 17](./part-17-observability.md).

---

## Global error handlers — the final safety net

Every framework supports a top-level handler. Wire one up early.

```python
# FastAPI
@app.exception_handler(AppError)
async def app_error_handler(request, exc):
    return JSONResponse(status_code=error_to_status(exc), content={"error": str(exc)})

@app.exception_handler(Exception)
async def fallback_handler(request, exc):
    logger.exception("unhandled", request_id=request.state.request_id)
    return JSONResponse(status_code=500, content={
        "error": "Internal server error",
        "request_id": request.state.request_id
    })
```

### Mapping error types to responses

Walk through a `POST /books` endpoint on a Goodreads-style platform:

| Where it originates | What happened | Global handler returns |
|---|---|---|
| Handler (validation) | `name` is 700 characters (max 500) | **400 Bad Request** with field-level error details |
| Repository (DB) | Unique constraint: book with this name already exists | **409 Conflict** with `"error_code": "book_already_exists"` |
| Repository (DB) | `GET /books/123` — no rows returned | **404 Not Found** with `"Book 123 does not exist"` |
| Repository (DB) | FK violation: `author_id` doesn't reference an existing author | **404 Not Found** for the missing author (or **400** if treated as bad input) |

### Why centralize

1. **Robustness** — you can't forget to handle something. A new exception type without a handler falls through to the generic 500 with a logged stack trace.
2. **Reduced redundancy** — error-formatting code isn't scattered across every repository method and handler. Change the JSON shape once, the whole API updates.

Centralization also ensures no bare exception reaches the framework's default 500 page (which often leaks stack traces and internals), consistent JSON shape across every endpoint (see [Part 26](./part-26-openapi.md)), and a request ID the user can quote.

---

## Security in error handling

### Don't leak internals in error responses

Many frameworks include the exception message verbatim in unhandled-exception responses — which for DB errors contains table names, constraint names, and query fragments. For code errors, it contains file paths, line numbers, and library versions. All useful to an attacker.

The fallback for unknown exceptions should return a **generic** message:

```python
return JSONResponse(status_code=500, content={
    "error": "Internal server error",
    "request_id": ctx.request_id
})
```

No stack trace, no DB internals, no library names. The request ID lets support reconstruct the real error from server-side logs.

### Don't leak account existence in auth errors

A login endpoint that returns "User not found" on a wrong email and "Invalid password" on a wrong password lets attackers **enumerate valid accounts**. Always return the same message:

```json
{"error": "Invalid email or password"}
```

Same response for unknown email and wrong password. Same timing if you can — don't short-circuit before the password hash check. The OWASP Authentication Cheat Sheet has the canonical treatment.

### Don't log PII or secrets

Never log:

- Passwords, API keys, session tokens, JWTs.
- Full credit card numbers, CVVs, bank account numbers.
- Full emails, phone numbers, government IDs (unless clearly needed and retention is bounded).

Log instead: user ID (opaque), request ID, correlation ID, and the non-sensitive shape of the event (`"payment declined, reason=insufficient_funds"`). If you need to correlate to an email for debugging, hash it.

---

## User-facing error messages

**For end users:**

- **Specific where you can** — "The email address is already registered" beats "Validation failed."
- **Vague where you must** — "Invalid email or password" — never "User not found."
- **Actionable** — "Your card was declined. Try a different card or contact your bank."
- **Plain language** — not `ERR_E0042_PAYMENT_GATEWAY_TIMEOUT`. Save codes for logs.

**For API consumers**, return a stable error code plus a human message, relevant details, and a `request_id`:

```json
{
  "error": "User with this email already exists",
  "error_code": "user_already_exists",
  "details": {"field": "email"},
  "request_id": "req_a8e2f193"
}
```

> Stable codes matter more than messages — consumers branch on them. You can change the wording freely; never change the code.

---

## Monitoring and logging

**Centralized logging** — all logs flow into one searchable system: ELK, Loki + Grafana, Datadog Logs, Splunk, CloudWatch. For errors, log severity, stack trace, request ID, user ID (where non-sensitive), service name, version, UTC timestamp.

**Error tracking** — Sentry, Rollbar, Bugsnag, GlitchTip. Trackers automatically group identical errors into one issue, alert on new types or spikes, capture request/user/breadcrumbs, and link to release versions ("appeared in v2.4.1").

```python
import sentry_sdk
sentry_sdk.init(dsn=SENTRY_DSN, environment="production", release=APP_VERSION)

# Most exceptions are captured automatically by framework integrations.
# Capture explicitly when needed:
try:
    risky_thing()
except Exception as e:
    sentry_sdk.capture_exception(e)
    raise
```

> **Every error in production should be visible somewhere a human will look.**

**Don't only track error rates.** Latency degradation, queue depth, memory growth — these are leading indicators that surface problems before they turn into errors.

**Alert channels** — Slack/Teams for "look in business hours"; PagerDuty/Opsgenie for "wake someone up, this is a production incident"; email for digests. A 3 AM page for "one user got a 500" is alert fatigue. A 3 AM page for "5xx error rate jumped 10×" is a saved customer. More in [Part 17](./part-17-observability.md).

---

## Errors across distributed systems

In microservices, an error in service A often manifests as confusing errors in service B.

- **Propagate request IDs** through every service call.
- **Distinguish your own errors from upstream errors** in metrics and alerts. A 503 because *your DB* is down is a different incident from a 503 because a *partner* is down.
- **Use circuit breakers** for external dependencies. After N consecutive failures, stop calling, fail fast, retry after a cooldown.
- **Time out aggressively.** An infinite hang is worse than a fast failure. Every external call gets a timeout (see [Part 8](./part-08-request-context.md)).
- **Decouple with queues.** A failing notification service shouldn't take down checkout. Route cross-service work through message queues where it makes sense (see [Part 13](./part-13-task-queues.md)).

---

## Recovery strategies

**Automatic recovery** — restart a crashed process, clear a corrupted cache entry, fail over to a replica, fall back to a secondary provider. Design carefully: naive automation can worsen things (auto-restart on a crash loop, auto-retry on a poison message).

**Manual recovery** — for incidents requiring human judgment, write and test **runbooks**: how to roll back a deploy, drain a queue, promote a replica to primary. Rehearse them on the non-live environment. An untested runbook is wishful thinking.

**Data recovery** — take backups at regular intervals and before risky operations. Verify backups restore cleanly (an untested backup is not a backup). Keep write-ahead logs long enough to replay after an incident.

---

## Common mistakes

- **Catching `Exception` and continuing.** Hides bugs. Catch narrowly. Re-raise unexpected.
- **Returning 500 with no body and no log.** No path forward, no record. Always log; always return a request ID.
- **Returning 200 with `{"success": false}`.** HTTP clients, proxies, and monitoring won't know it's an error.
- **Leaking stack traces or DB internals in production responses.** Tells attackers your file paths, library versions, table names, and constraint names.
- **Logging PII.** Emails, passwords, API keys, cards in logs — breach vectors waiting to happen.
- **Distinguishing errors by message text.** A wording change breaks consumers. Use stable codes.
- **Treating bugs and operational errors the same.** Don't retry on `KeyError`. Don't crash on a network timeout.
- **Not validating config at startup.** Silent 500s at runtime instead of a loud refusal to boot.
- **No alerting on errors.** Bug ships, errors triple, nobody notices for two weeks.
- **Alerting on every error.** Alert fatigue is worse than no alerts. Tune to spike detection.
- **Releasing without watching.** Always check error rates after a deploy.
- **Believing absence of errors means health.** Silent failures exist — data corruption, slow responses, queues backing up.

---

## Exercises

**1. `charge_card` function** — Write `charge_card(user_id, amount_cents)` calling Stripe. List four distinct failure modes and the right handling for each (retry, degrade, fail-fast, alert, log only). Write the function with appropriate try/except blocks, exception types, and logging.

**2. Incident investigation** — A user reports "An error occurred." Their request ID is `req_a8e2f193`. Walk through how you'd investigate: structured logs, error tracker, metrics. Where do you start, what do you search, what do you hope to find?

**3. Error handler critique** — Read your team's (or a personal project's) most recent unhandled-exception handler. Critique it: enough context? Stable structure? Information leak? Right people alerted? Sketch one improvement.

**4. Global handler dispatch table** — Sketch the dispatch table for a `POST /orders` endpoint. List at least six distinct error types from validation, service layer, DB, or external payment API — and the HTTP status code, body, and log level for each.

When you're ready, continue to [Part 16: Configuration Management](./part-16-configuration.md).
