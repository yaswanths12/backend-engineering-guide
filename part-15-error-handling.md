# Part 15: Error Handling

Errors are routine, not exceptional. Your database queries will sometimes fail. Your external APIs will time out. Users will send bad data. Your business logic will meet edge cases you didn't imagine. The question isn't whether errors happen — it's how your system responds when they do.

This chapter is more mindset than tools. Fault-tolerant design means naming, ahead of time, every class of failure your system can face, and deciding what should happen when each one fires.

## Types of errors you'll actually see

A practical taxonomy — organized not by language semantics, but by where the failure comes from.

### Logic errors

The sneakiest category. The code doesn't crash, it just does the wrong thing. An e-commerce backend applies a discount twice and produces negative shipping costs. Your platform loses money silently on every order — possibly for weeks — until someone notices a dip in revenue or a user emails support.

They usually come from:

- **Misunderstood requirements.** Sprint planning was ambiguous; you built what you heard, not what was intended.
- **Algorithms implemented incorrectly.** One sign flipped in a pricing rule; one off-by-one in a pagination offset.
- **Missed edge cases.** "What if the cart is empty?" "What if the coupon is expired?" "What if the user has both a percent discount and a fixed discount?"

Defensive checks (assertions, schema validation, invariants, domain types) convert some logic errors into loud runtime errors, where monitoring can catch them. Tests catch others. Neither is a silver bullet — logic errors are an engineering-culture problem as much as a code one.

### Database errors

Most backends live and die by their database. The errors break down into three shapes:

- **Connection errors.** App can't talk to the DB. Network blip, DB overloaded, connection pool exhausted. Everything downstream dies — your handlers return 500s and your UI goes blank.
- **Constraint violations.** The database refuses the write because it breaks a rule: duplicate email hits a `UNIQUE` constraint; an `orders` row references a `customer_id` that doesn't exist (foreign-key violation); a `NOT NULL` field was left null. Your validation layer should catch most of these *before* the DB call (see [Part 6](./part-06-validation.md)), but some — like uniqueness — can only be definitively checked by the DB. Those need to be translated into clean user-facing errors instead of 500s.
- **Query errors and deadlocks.** A malformed SQL (typo in a table name), a query that's too slow and times out, or two transactions waiting on each other's locks (deadlock). Deadlocks usually auto-resolve — one transaction is killed with a "deadlock detected" error and you're expected to retry.

### External service errors

Modern backends depend on many services you don't control: payment processors, email providers (Resend, Mailgun, SendGrid), object storage (S3, GCS), auth providers (Auth0, Clerk), third-party APIs. Each is a failure point outside your blast radius. Plan for each to fail.

Common shapes:

- **Network issues.** Connection timeouts, DNS failures, network partitions. The internet is not uniformly reliable.
- **Authentication errors.** Expired tokens, bad credentials, insufficient permissions. Note that using a third-party auth provider doesn't automatically make *your* backend secure — you still mediate the tokens and you can still leak sensitive data through logs or error responses.
- **Rate limiting.** Most providers return `429 Too Many Requests` when you exceed their limits. Handle with **exponential backoff**: wait 1 minute after the first 429, 2 minutes after the next, then 4, then 8 — until you stop getting throttled. Respect `Retry-After` if present.
- **Service outages.** Inevitable. Major clouds and SaaS providers go down occasionally for maintenance or incidents. Your backend has to degrade gracefully: fall back to cached data, disable the non-essential feature, or queue work for later — whichever protects the core user experience.

### Input validation errors

Users send bad data — malformed emails, numbers out of range, missing required fields, strings too long, arrays too big. These are the *easiest* errors to handle because you define the rules. A strong validation layer at the entry point rejects malformed requests with `400 Bad Request` and a list of field errors, and everything behind it can trust its inputs. See [Part 6: Validation](./part-06-validation.md).

### Configuration errors

These bite when you move between development, staging, and production. You added `OPENAI_API_KEY` to your local `.env`, the PR got merged, the deploy ran — and you forgot to set the variable in production. Two outcomes:

- **Best case:** your app validates required config at startup and refuses to boot. In a blue/green deployment the new pods never become healthy, the old deployment keeps serving, and nobody notices (until your alert fires).
- **Worst case:** your app starts happily, then 500s the first time a handler tries to read the missing key. Real users hit real errors.

**Always validate required config at startup.** Crash fast, crash loud, before the server accepts traffic. More in [Part 16: Configuration Management](./part-16-configuration.md).

### Bugs vs operational errors

Cutting across the categories above, it's also worth distinguishing:

- **Bugs (programmer errors)** — `KeyError`, `AttributeError`, `IndexError`, NPE. The code is wrong. Crash loudly, fix, ship.
- **Operational errors** — network timeouts, disk full, DB unavailable, third-party rate limit. The code is correct; the world is misbehaving. Handle, retry, degrade, or report.

A common failure mode is treating them the same. Catching `KeyError` because "the user might send malformed input" hides a bug that should have been caught in validation. Catching *everything* because "what if the network fails" masks real bugs that look like network errors.

## Error handling strategies

Four canonical strategies. A real system uses all of them.

### Fail-fast

When something is wrong, stop. Don't continue with bad state. Right for **bugs and invariant violations** and for startup: if `DATABASE_URL` is missing, crash on boot, not on the first request.

```python
def transfer_funds(from_account, to_account, amount):
    if amount <= 0:
        raise ValueError("amount must be positive")
    if from_account.balance < amount:
        raise InsufficientFunds()
    # ...
```

### Fail-safe (graceful degradation)

Continue in a degraded mode. Right for **non-essential functionality** — recommendations, "trending now," personalization. The user still gets the core experience.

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

The mistake: degrading **silently** when you should fail. If the user clicked "Apply Coupon" and the coupon service is down, fail loudly enough that the user knows.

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

## Recoverable vs non-recoverable: how to respond

Once an error happens, the response depends on whether you can recover.

**Recoverable errors** — transient failures where retrying later is likely to succeed. Network blip, temporary rate limit, pool exhausted, brief provider outage. Handling:

- Retry with backoff (1s, 2s, 4s + jitter, bounded).
- For provider outages, exponential backoff in minutes (1, 2, 4, 8).
- Be careful not to add stress to an already-stressed system — that's how you turn a brief outage into a self-inflicted thundering herd.

**Non-recoverable errors** — the operation can't succeed no matter how many times you retry. User is over their plan limit, resource deleted, invalid credentials. Handling:

- Fail quickly with a clean error message.
- Contain the blast radius — don't let one failed feature take down the whole page.
- Degrade gracefully where the core product can still work without the failed component.

## Prevent errors before they happen

The strongest error-handling strategy is to catch problems before they cause damage. Two habits help:

### Validate config at startup

Any required environment variable, remote secret, or external-service credential should be checked before your server binds a port. If anything is missing or malformed, crash and log which one. See [Part 16](./part-16-configuration.md) for the pattern.

### Health checks

Expose endpoints your orchestrator and monitoring can poll:

- **Liveness** — "is the process alive?" A dumb `GET /health` returning 200.
- **Readiness** — "can I serve traffic?" This is where the real check lives: DB reachable, critical external services responsive, caches populated. If readiness fails, the load balancer stops sending traffic to this instance until it recovers.
- **Deep health** — optional, periodic: run a representative DB query, send a test email to an internal address, request a test token from the auth provider. Verifies components are actually *working*, not just running.

A response code alone tells you the process is up. Deep checks tell you the service is functional. See [Part 17: Observability](./part-17-observability.md) for the full treatment.

## Best practices

### Catch errors at the boundary

The best place to handle an error is the place that knows what to do. The next-best is *as close to the source as possible*. The worst is "deep in the call stack with no context."

```
[HTTP layer]       ← catches everything; converts to 4xx/5xx response
     │
[service layer]    ← raises domain exceptions; doesn't know HTTP
     │
[repository layer] ← raises DB exceptions; doesn't know HTTP or domain
```

Each layer raises and lets things bubble; the outermost presents the error. See [Part 11](./part-11-business-logic.md): keep services free of HTTP; translate at the controller.

### Don't swallow errors

```python
try:
    risky_thing()
except Exception:
    pass   # nope
```

One of the highest-bug-density patterns in any codebase. If you must catch broadly, **log with stack trace** and re-raise. If you decide not to re-raise, comment why it's safe.

```python
try:
    risky_thing()
except Exception:
    logger.exception("risky_thing failed")
    raise  # re-raise unless you genuinely want to continue
```

### Catch the narrowest exception possible

Narrow lets unexpected errors (DB connection broken, query timeout) bubble up. Broad hides them.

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

### Define custom exception types

Built-ins are fine for low-level errors. For your domain, define a hierarchy and let the boundary handler dispatch on type:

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

Antipattern: distinguishing cases by parsing exception messages (`if "not found" in str(e)`). Make types do the work.

### Log errors with stack traces and context

A bare `logger.error("something failed")` is useless during an incident. You need the full trace, the inputs (user ID, request ID, parameters), and a correlation ID.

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

More in [Part 17](./part-17-observability.md).

## Global error handlers — the final safety net

Every framework has a way to register a top-level handler. Wire one up early — it's the single biggest lever for error-handling quality in a codebase.

### How it works

Errors from any layer — handler, service, repository — bubble up. The global handler inspects the exception type and turns it into an appropriate HTTP response.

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

Walk through a `POST /books` endpoint on a Goodreads-style platform. Four distinct failures, all converging on the same handler:

| Where it originates | What happened | Global handler returns |
|---|---|---|
| Handler (validation) | `name` is 700 characters (max 500) | **400 Bad Request** with field-level error details |
| Repository (DB) | Unique constraint: book with this name already exists | **409 Conflict** (or 400) with `"error_code": "book_already_exists"` |
| Repository (DB) | `GET /books/123` — no rows returned for that ID | **404 Not Found** with `"Book 123 does not exist"` |
| Repository (DB) | Foreign-key violation: `author_id` doesn't reference an existing author | **404 Not Found** for the missing author (or **400** if you treat it as bad input) |

Each lower-level exception (`ValidationError`, `DuplicateKeyError`, `NotFoundError`, `ForeignKeyViolation`) has its own handler; unknown errors fall through to the generic 500.

### Why centralize

Two concrete wins compared to letting each layer format its own response:

1. **Robustness.** You can't forget to handle something — if you add a new exception type and don't wire a handler, it falls through to the generic 500 with a logged stack trace. A safety net by construction.
2. **Reduced redundancy.** Error-formatting code isn't scattered across every repository method and handler. Change the JSON shape once, the whole API updates.

It also ensures no bare exception bubbles to the framework's default 500 page (which often leaks stack traces and framework internals — a real security issue), a consistent JSON shape across every endpoint (see [Part 26](./part-26-openapi.md)), every unexpected error logged with context, and a request ID the user can quote.

## Security in error handling

Errors are a surprisingly common source of security incidents. Two rules that matter most.

### Don't leak internals in error responses

The default response for an unhandled exception in many frameworks includes the exception message verbatim — which for a database error contains table names, constraint names, and sometimes query fragments. For an unexpected code error, it contains file paths, line numbers, and library versions. All of this is useful to an attacker planning SQL injection or probing your stack.

In your global handler, the fallback for unknown exceptions should return a **generic** message:

```python
return JSONResponse(status_code=500, content={
    "error": "Internal server error",
    "request_id": ctx.request_id
})
```

No stack trace, no DB internals, no library names. The request ID lets support reconstruct the real error from your server-side logs.

### Don't leak account existence in auth errors

A login endpoint that returns "User not found" on a wrong email and "Invalid password" on a wrong password lets attackers **enumerate valid accounts** — first brute-forcing the email space, then the password space for each valid hit. Always return the same message:

```json
{"error": "Invalid email or password"}
```

Same response for unknown email and wrong password. Same timing if you can (at minimum, don't short-circuit before the password hash check). The OWASP Authentication Cheat Sheet has the canonical treatment.

### Don't log PII or secrets

Logs leave your machine. Log-aggregation providers get breached; junior staff rotate off and leave accounts alive; backup disks escape. Every major SaaS has at one point shipped PII into its logs and had to scramble.

Never log:

- Passwords, API keys, session tokens, JWTs.
- Full credit card numbers, CVVs, bank account numbers.
- Full emails, phone numbers, government IDs (unless clearly needed and retention is bounded).

Log instead: user ID (opaque), request ID, correlation ID, and the non-sensitive shape of the event ("payment declined, reason=`insufficient_funds`"). If you need to correlate to an email for debugging, hash it.

## User-facing error messages

Two audiences: end users and API consumers.

For end users:

- **Specific where you can**: "The email address is already registered" beats "Validation failed."
- **Vague where you must**: "Invalid email or password" — never "User not found."
- **Actionable**: "Your card was declined. Try a different card or contact your bank."
- **Plain language**: not "ERR_E0042_PAYMENT_GATEWAY_TIMEOUT." Save those for logs.

For API consumers, return a stable error code (`"error_code": "user_already_exists"`) plus a human message, relevant details, and a `request_id` for bug reports.

```json
{
  "error": "User with this email already exists",
  "error_code": "user_already_exists",
  "details": {"field": "email"},
  "request_id": "req_a8e2f193"
}
```

Stable codes matter more than messages — consumers branch on them. You can change the wording freely; you should never change the code.

## Monitoring and logging

**Centralized logging** — all logs flow into one searchable system: ELK, Loki + Grafana, Datadog Logs, Splunk, CloudWatch. For errors, log severity, stack trace, request ID, user ID (where non-sensitive), service name, version, UTC timestamp.

**Error tracking** — Sentry, Rollbar, Bugsnag, GlitchTip. Logs are linear; errors deserve grouping. Trackers automatically group identical errors (same trace) into one issue, alert on new types or spikes, capture request/user/breadcrumbs, and link to release versions ("appeared in v2.4.1").

```python
import sentry_sdk
sentry_sdk.init(dsn=SENTRY_DSN, environment="production", release=APP_VERSION)

# Most exceptions are captured automatically by framework integrations.
# You can also capture explicitly:
try:
    risky_thing()
except Exception as e:
    sentry_sdk.capture_exception(e)
    raise
```

**Every error in production should be visible somewhere a human will look.**

**Don't only track error rates.** Latency degradation, queue depth, memory growth — these are leading indicators that surface problems before they turn into errors. A service getting slower often predicts the service going down.

**Alert channels** — Slack/Teams ("look in business hours"), PagerDuty/Opsgenie ("wake someone up; this is a production incident"), email (digests). A 3 AM page for "one user got a 500" is alert fatigue. A 3 AM page for "5xx error rate jumped 10×" is a saved customer. More in [Part 17](./part-17-observability.md).

## Errors across distributed systems

In microservices, an error in service A often manifests as confusing errors in service B. Habits that help:

- **Propagate request IDs** through every service call.
- **Distinguish your own errors from upstream errors** in metrics and alerts. A 503 because *your DB* is down is a different incident from a 503 because a *partner* is down.
- **Use circuit breakers** for external dependencies. After N consecutive failures, stop calling, fail fast, retry after a cooldown.
- **Time out aggressively.** An infinite hang is worse than a fast failure. Every external call gets a timeout (see [Part 8](./part-08-request-context.md)).
- **Decouple with queues.** A failing notification service shouldn't take down checkout. Route cross-service work through message queues where it makes sense (see [Part 13](./part-13-task-queues.md)).

## Recovery strategies

Once an error has happened, sometimes automation can resolve it, sometimes only a human can.

**Automatic recovery** — restart a crashed process (your orchestrator does this), clear a corrupted cache entry, fail over to a replica, fall back to a secondary provider. Design carefully: naive automation can make things worse (auto-restart on a crash loop, auto-retry on a poison message).

**Manual recovery** — for incidents needing human judgment, write and test **runbooks**. Document the steps: how to roll back a deploy, how to drain a queue, how to promote a replica to primary. Rehearse them on the non-live environment. A runbook you've never tested is not a runbook — it's wishful thinking.

**Data recovery** — the most precious thing your system holds. Take backups at regular intervals and before risky operations. Verify backups restore cleanly (an untested backup is not a backup). Keep write-ahead logs long enough to replay after an incident. Have a plan for the worst case before you need it.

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
- **Believing absence of errors means health.** Silent failures exist too — data corruption, slow responses, queues backing up.

## Exercises

1. Write `charge_card(user_id, amount_cents)` that calls Stripe. List four distinct failure modes and the right handling for each: retry, degrade, fail-fast, alert, log only. Write the function with the appropriate try/except blocks, exception types, and logging.

2. A user reports a confusing error message: "An error occurred." Their request ID is `req_a8e2f193`. Walk through how you'd investigate, given structured logs, an error tracker, and metrics. Where do you start, what do you search for, and what do you hope to find?

3. Read your team's (or a personal project's) most recent unhandled-exception handler. Critique it: enough context? Stable structure? Information leak? Right people alerted? Sketch one improvement.

4. Sketch the global-error-handler dispatch table for a `POST /orders` endpoint. List at least six distinct error types that could bubble up from validation, the service layer, the DB, or an external payment API — and the HTTP status code, body, and log level for each.

When you're ready, continue to [Part 16: Configuration Management](./part-16-configuration.md).
