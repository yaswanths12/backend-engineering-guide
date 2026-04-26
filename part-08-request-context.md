# Part 8: Request Context

The middleware chain in [Part 7](./part-07-middleware.md) is a series of execution boundaries — auth, logging, rate limit, handler, response. Each layer often needs to share information with the ones after it: who the user is, what the request ID is, which tenant this belongs to. **Request context** is the shared state that lets layers talk to each other without being tightly coupled.

## What request context is

A per-request data bag. Two simultaneous requests have completely separate contexts. Created when the request enters; destroyed when the response goes out.

```
Request enters ──▶ context created
                        │
                        ▼
        ┌─────────────────────────────────────────┐
        │   middleware A (reads/writes context)   │
        │       │                                 │
        │       ▼                                 │
        │   middleware B (reads/writes context)   │
        │       │                                 │
        │       ▼                                 │
        │   handler (reads context)               │
        │       │                                 │
        │       ▼                                 │
        │   service (reads context)               │
        │       │                                 │
        │       ▼                                 │
        │   data access (reads context)           │
        └─────────────────────────────────────────┘
                        │
                        ▼
Response leaves ──▶ context destroyed
```

Most frameworks give you one:

- **Flask**: `g` (per-request) and `request`.
- **FastAPI / Starlette**: `request.state`.
- **Express**: `req`, `res`, `res.locals`.
- **Gin (Go)**: `c.Set` / `c.Get` on `*gin.Context`.
- **ASP.NET**: `HttpContext.Items`.

The implementation differs but the idea is universal: a key/value store scoped to one request, accessible to every layer that processes it.

## Why context exists

Imagine the auth middleware figures out the user ID. The handler needs it to insert a record. Without context you have three options:

1. **Pass it through every function.** Every signature gets a `user_id` parameter. Misery — pure data plumbing.
2. **Use a global variable.** Two simultaneous requests overwrite each other. Catastrophe.
3. **Use a per-request store.** A "global-looking" variable that's actually per-request:

   ```python
   request_id = contextvars.ContextVar("request_id")
   request_id.set("abc-123")        # in middleware
   value = request_id.get()         # anywhere later in the same request
   ```

That third option is what frameworks do under the hood. Python: `contextvars`. Go: explicit `context.Context` first argument. Node: `AsyncLocalStorage`.

The result: **layers stay loosely coupled.** Middleware writes; handler reads; neither has to know about the other.

## What lives in the context

- **Identity and access**: authenticated user, role, scopes, session ID, API key.
- **Cross-cutting metadata**: request ID, trace/span IDs, locale, tenant ID, per-request feature flags.
- **Service-injected helpers**: scoped DB session/transaction, scoped logger pre-bound with this request's IDs.
- **HTTP basics** (the framework already populates these): method, URL, parsed query, headers, source IP.

What does **not** belong: handler-specific data (just pass it as a parameter), loaded business objects, anything you'd be embarrassed about every layer reading.

## Lifecycle

1. **Created** when the request arrives. Framework populates basics.
2. **Augmented** by middleware: auth attaches the user, tracing attaches the trace ID.
3. **Read** by the handler and deeper layers.
4. **Cleaned up** when the response goes out — transactions commit/rollback, resources release.

```python
@app.middleware("http")
async def db_session(request, call_next):
    request.state.db = SessionLocal()
    try:
        return await call_next(request)
    finally:
        request.state.db.close()
```

The `finally` matters. Skip it and you leak connections, file handles, memory.

## Use cases

### Authentication propagation — and why this is a security boundary

The auth middleware verifies the token, extracts the user ID and role, and stores them in the context. Every downstream layer reads them from the context.

```python
async def auth(request, call_next):
    claims = verify_jwt(extract_token(request))
    request.state.user_id = claims["sub"]
    request.state.role    = claims["role"]
    return await call_next(request)

# Handler — POST /books
def create_book(req: CreateBookRequest, ctx):
    return book_service.create(
        title  = req.title,
        author = req.author,
        user_id = ctx.user_id,    # from context, not from req
    )
```

Notice what we're **not** doing: trusting a `user_id` field in the request body. A malicious client could send another user's ID and create books on their behalf. The `user_id` we trust is the one the auth middleware verified and put in the context — anything in the body is suspect. This pattern (auth populates context, handlers read from context) is one of the most important security boundaries in any backend.

### Request ID propagation across services

Generate (or accept) a UUID at the edge and attach it to the context. Every log line carries it; every outgoing call to another service forwards it as `X-Request-ID`.

```python
async def request_id_mw(request, call_next):
    rid = request.headers.get("x-request-id") or str(uuid.uuid4())
    request.state.request_id = rid
    response = await call_next(request)
    response.headers["X-Request-Id"] = rid
    return response

# Anywhere downstream, when calling another microservice:
async def call_inventory(ctx, sku):
    async with httpx.AsyncClient() as client:
        return await client.get(
            f"http://inventory/items/{sku}",
            headers={"X-Request-Id": ctx.request_id},
        )
```

Now when something goes wrong, you can grep your logs across **every service** for the same ID and reconstruct the entire request path. This is the foundation of distributed tracing — see [Part 17](./part-17-observability.md).

### Request-scoped logging

Bind the request ID once; every log line carries it without you having to remember.

```python
@app.middleware("http")
async def logging_ctx(request, call_next):
    rid = request.state.request_id
    request.state.log = logger.bind(request_id=rid,
                                    user_id=getattr(request.state, "user_id", None))
    return await call_next(request)

def deep_function(ctx):
    ctx.log.info("computed thing", x=42)
    # logs: {"request_id": "...", "user_id": "...", "x": 42, "msg": "computed thing"}
```

### Multi-tenancy

For B2B SaaS, every request belongs to one customer org. Tenant ID lives in context; every query filters by it.

```python
def find_orders(ctx):
    return db.orders.find({
        "tenant_id":   ctx.tenant_id,
        "customer_id": ctx.user_id,
    })
```

A common defense: have the data access layer require a `ctx` and refuse to query without `tenant_id`. Cross-tenant data leaks are a class of bug worth designing out, not relying on review to catch.

### Per-request transactions

```python
@app.middleware("http")
async def tx(request, call_next):
    async with db.transaction() as txn:
        request.state.tx = txn
        return await call_next(request)
        # commit on normal exit; rollback on exception
```

The handler doesn't have to remember to commit. More in [Part 10](./part-10-databases.md).

## Cancellation, timeouts, and deadlines

A 60-second request from a user who already closed their tab still holds a connection, a DB session, and a worker thread. A hundred of those and your server is dead doing useless work. Context is also where **stop signals** are propagated.

The pattern: the request context carries a deadline (or a cancellation signal) that flows into every downstream call. If the user disconnects, or your overall budget is exceeded, the cancellation fires and downstream operations abort.

**Go** does this best — `context.Context` is mandatory and standard-library I/O respects it:

```go
ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
defer cancel()

result, err := db.QueryContext(ctx, "SELECT ...")
if err != nil {
    if errors.Is(err, context.Canceled) {
        // client disconnected, don't bother continuing
    }
    if errors.Is(err, context.DeadlineExceeded) {
        // log slow query
    }
}
```

**Python (asyncio)** uses `asyncio.wait_for` and per-client timeouts:

```python
try:
    result = await asyncio.wait_for(slow_operation(), timeout=5)
except asyncio.TimeoutError:
    log.warning("operation timed out")

async with httpx.AsyncClient(timeout=2.0) as client:
    profile = await client.get(f"/profile/{user_id}")
```

**Threaded models** (Java, classic Python WSGI) can't generally interrupt running threads — best you get is **cooperative** cancellation: pass a flag and check it.

The principle: **every external call must have a timeout.** Multiple layers exist (client → load balancer → server → handler → DB query), and the shortest one wins. Pick them based on your SLO; set everything downstream tighter than the layer above.

## Best practices

**Keep it lightweight.** Identity, trace metadata, scoped resources — yes. Loaded business objects — no. Bloated context becomes a coupling vector: layer A puts something in, layer Z reads it, and now you can't refactor either.

**Treat it as read-only after middleware.** Past setup, don't mutate from service-layer functions — leads to confusing tests and surprising side effects.

**Always release scoped resources.** `try/finally`, `async with`, or `defer` around DB sessions, file handles, locks.

**Don't share context-derived values across requests.** If you cache something keyed by a context value, include user/tenant/scope in the key. Otherwise you can serve user A's data to user B.

```python
# BAD: cache key has no per-user scope
@cache
def get_dashboard(): ...

# GOOD: cache key includes user
def get_dashboard(user_id):
    return cache.get_or_set(f"dashboard:{user_id}", lambda: ...)
```

**In Go, accept `context.Context` first** in every public function that does I/O. Linters yell if you forget. Uniform timeout/cancellation propagation — one of Go's better design decisions.

**In Python and JS, use the framework's context.** Flask's `g`, FastAPI's `request.state`, Express's `req`. Don't roll your own.

## Common mistakes

- **Context as a kitchen sink.** Same anti-pattern as global variables.
- **Forgetting cleanup.** Always wrap in `try/finally` or `async with`.
- **Trusting client-supplied identity** instead of the verified value in context. Always read `user_id` from context, never from the request body.
- **Plain global instead of `ContextVar`** in Python. Works for one request; fails subtly under load.
- **No timeouts on downstream calls.** A slow dependency takes your service down.
- **Putting business objects on context.** Pass them. Context is for *who* and *where*, not *what*.
- **Trusting the trace ID from the client without scrutiny.** An attacker can correlate your logs with their attack. Use it for correlation, treat it as untrusted.

## Exercises

1. Add `tenant_id` to the request context for a multi-tenant SaaS. Auth populates it from the user's organization. Sketch a database access function that lists a user's orders and refuses to run if `tenant_id` is missing. Why is this defense better than expecting every handler to pass `tenant_id`?

2. In Python, demonstrate the difference between a plain global variable and `contextvars.ContextVar` for the current request ID when two coroutines run concurrently. Write a small async script that simulates two parallel requests and prints the value each one sees.

3. A handler has a 5-second total budget and calls three downstream services in series, each taking 1–3 seconds. Sketch how to distribute the budget. What changes if the calls are independent and could run concurrently?

When ready, continue to [Part 9: Handlers, Controllers, and the MVC Pattern](./part-09-handlers-mvc.md).
