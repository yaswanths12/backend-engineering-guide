# Part 7: Middleware

So far we've followed the request through routing, into the handler, validation, and back out as a response. Middleware is the **plumbing between those steps** — the optional functions that run *before* a request reaches the handler, *after* it produces a response, or both.

## Where middleware lives in the request lifecycle

```
client request
     │
     ▼
┌────────────────┐
│ entry point    │  ← OS forwards request to your server's port
└────────────────┘
     │
     ▼
┌────────────────┐  ── middleware can run here ──┐
│ middleware A   │                                │
└────────────────┘                                │
     │                                            │
     ▼                                            │
┌────────────────┐                                │
│ routing        │  match URL → handler           │  every boundary between
└────────────────┘                                │  components is a place
     │                                            │  middleware can run
     ▼                                            │
┌────────────────┐                                │
│ middleware B   │                                │
└────────────────┘                                │
     │                                            │
     ▼                                            │
┌────────────────┐                                │
│ handler        │  controller → service → repo   │
└────────────────┘                                │
     │                                            │
     ▼                                            │
┌────────────────┐                                │
│ middleware C   │  ─────────────────────────────┘
└────────────────┘
     │
     ▼
client response
```

Middlewares are **optional** — your server may have none or many. They sit at the boundaries between components and can be added or removed without touching handler code.

## What middleware actually is

Three things every middleware receives from the runtime (regardless of language):

1. The **request** object.
2. The **response** object.
3. A **`next`** function.

```python
async def my_middleware(request, call_next):    # call_next is "next"
    log("incoming", request.url)
    start = time.time()

    response = await call_next(request)         # hand off to the next layer

    response.headers["X-Response-Time"] = f"{(time.time() - start)*1000:.0f}ms"
    return response
```

`next` is what passes execution **to the next thing in the chain** — another middleware, the routing layer, the handler, or the response writer. Whatever's next.

```
Request ──▶ middleware A ──▶ middleware B ──▶ middleware C ──▶ handler
                                                                    │
Response ◀── middleware A ◀── middleware B ◀── middleware C ◀──────┘
```

Each middleware can:

- **Inspect or modify the request** before it's processed.
- **Inspect or modify the response** on the way back out.
- **Short-circuit** — return a response without calling `next` (useful for 401, 429, 503, cached responses, CORS preflights).
- **Raise an exception** that an upstream error handler catches.

Every framework implements the same idea: Express `(req, res, next) => ...`, FastAPI/Starlette `@app.middleware("http")`, Flask `before_request`/`after_request`, Django middleware classes, Gin `func(c *gin.Context)`, Spring filters/interceptors, Rails Rack middleware. Different shape, same concept.

## Why middleware exists

Same reason functions exist: **avoid duplication.**

A serious backend handles thousands or millions of requests across hundreds of endpoints. Many of those endpoints need the same things done — authentication, logging, security headers, rate limiting, compression. Without middleware, every handler would either repeat those lines or remember to call shared functions.

Middleware moves cross-cutting concerns into one place that runs automatically:

- Pull it out of every handler → less code, less duplication.
- Apply consistently → harder to forget on one endpoint.
- Reject bad requests early → save server resources.

> **Test:** if you'd write the same 5 lines at the top of 50 handlers, that's middleware.

Don't put in middleware: anything specific to one route; heavy work only some routes need; per-action authorization decisions (those belong per-route or in service-layer guards — see [Part 5](./part-05-auth.md)).

## Order matters

The request flows in **one direction** through the chain, then the response flows back. Where you put each middleware decides what it can see.

```
1.  Request ID / tracing       ← every log line below has a correlation ID
2.  Logging                    ← record the request as soon as we know
3.  Error handler              ← wraps everything below; converts exceptions to responses
4.  Compression                ← compress the eventual response
5.  CORS                       ← preflights short-circuit; must precede auth
6.  Security headers
7.  Body parsing
8.  Authentication             ← who is the user
9.  Rate limiting              ← per-user limits need authn first
10. Authorization (per-route)
11. Validation (per-route, schema-driven)
12. Route handler
```

Get it wrong and you create real bugs:

- **Auth before logging** — failed auth attempts aren't logged. You can't see attacks.
- **Body parsing before rate limiting** — attackers DoS by sending huge bodies; reject before parsing.
- **CORS after auth** — `OPTIONS` preflights have no credentials; auth rejects them; browsers break.
- **Error handler not at the top of the chain** — an exception in any middleware *below* it bypasses it; the user sees a raw 500 with a stack trace.

Rule of thumb: **most general / defensive outermost; most specific / expensive innermost.**

## Common middleware

### CORS

CORS is the browser's same-origin policy. Your server tells the browser which origins are allowed to talk to it. CORS is usually the **first** middleware so cross-origin preflights and disallowed origins get rejected immediately, before any work.

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],   # NOT "*" in prod
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    max_age=86400,
)
```

Detail in [Part 2](./part-02-http.md).

### Security headers

Sets response headers that protect the browser: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`. Use `secweb` (Python), `helmet` (Node), or your reverse proxy.

### Authentication

Reads the token, verifies it, attaches the user to the **request context** ([Part 8](./part-08-request-context.md)). On failure, short-circuit with `401`.

```python
async def auth(request, call_next):
    token = request.headers.get("authorization", "").removeprefix("Bearer ").strip()
    if not token:
        return JSONResponse({"error": "unauthenticated"}, status_code=401)
    try:
        claims = verify_jwt(token)
    except JWTError:
        return JSONResponse({"error": "invalid_token"}, status_code=401)
    request.state.user = User(id=claims["sub"], email=claims.get("email"))
    return await call_next(request)
```

Handlers downstream just read `request.state.user`. For mixed public/private apps, prefer a per-route dependency so unauthenticated routes don't pass through.

### Rate limiting

Caps requests per user/IP/API key per window. Production rate limiters live in **Redis** so multiple server instances share state.

```python
async def rate_limit(request, call_next):
    key = f"rl:{request.client.host}"
    count = await redis.incr(key)
    if count == 1:
        await redis.expire(key, 60)
    if count > 100:
        return JSONResponse({"error": "rate_limited"}, status_code=429,
                            headers={"Retry-After": "60"})
    return await call_next(request)
```

Always return `Retry-After`. Better: also set `X-RateLimit-Limit/Remaining/Reset` so well-behaved clients self-pace. Algorithms (fixed window, sliding window, token bucket, leaky bucket) and detail in [Part 19](./part-19-security.md).

### Logging and monitoring

Log structured records of every request: method, path, status, duration, user, request ID, error class. Bind the request ID first so every log line below it correlates.

```python
async def access_log(request, call_next):
    rid = request.headers.get("x-request-id") or str(uuid.uuid4())
    start = time.time()
    response = None
    error = None
    try:
        response = await call_next(request)
    except Exception as e:
        error = repr(e)
        raise
    finally:
        log.info("http", extra={
            "request_id": rid,
            "method": request.method, "path": request.url.path,
            "status": response.status_code if response else 500,
            "duration_ms": int((time.time() - start) * 1000),
            "user_id": getattr(request.state, "user", None) and request.state.user.id,
            "error": error,
        })
    response.headers["X-Request-Id"] = rid
    return response
```

`try/finally` ensures we log even when the handler raises. Deeper coverage in [Part 17](./part-17-observability.md).

### Global error handling — must be last to register, first to run

A catch-all that maps uncaught exceptions to a predictable response. **It needs to wrap everything below it** — if you put it in the middle of the chain, an exception in any middleware after it will bypass it and the client gets a raw 500.

```python
async def error_handler(request, call_next):
    try:
        return await call_next(request)
    except ValidationError as e:
        return JSONResponse({"error": "validation_failed",
                             "details": e.errors()}, status_code=422)
    except AuthError:
        return JSONResponse({"error": "unauthenticated"}, status_code=401)
    except NotFoundError:
        return JSONResponse({"error": "not_found"}, status_code=404)
    except Exception:
        log.exception("unhandled exception")
        return JSONResponse({"error": "internal_server_error"}, status_code=500)
```

Two principles: **map known exceptions to known status codes**; **never leak internals** — stack traces, SQL, file paths stay in logs. Philosophy in [Part 15](./part-15-error-handling.md).

### Compression, body parsing, validation/transformation

These can all be middleware too:

- **Compression** — gzip/Brotli the response when the client supports it ([Part 2](./part-02-http.md)). Most reverse proxies do this; skip the app-level middleware if so.
- **Body parsing** — read the body and parse based on `Content-Type` (JSON → dict, multipart → fields + files). Modern frameworks (FastAPI) parse implicitly when you declare a typed parameter.
- **Validation and transformation** — can be a global middleware that runs against a per-route schema, or per-route dependencies in modern frameworks. Detail in [Part 6](./part-06-validation.md).

### Tracing

Generates or propagates a trace ID and span ID for distributed tracing (OpenTelemetry, Jaeger, Honeycomb). When request A on service X calls service Y, the trace ID flows in headers (`traceparent`) so you can reconstruct the whole story. More in [Part 17](./part-17-observability.md).

## Performance tips

Middleware runs on every request. Slow middleware multiplies latency by QPS.

- **Cheapest first.** Reject obvious bad requests before expensive work.
- **No blocking I/O in async middleware.** Sync DB calls stall the event loop.
- **Cache repeated work.** API key lookups, JWT JWKS — fetch once, cache for hours.
- **Be careful reading the body.** If you read it in middleware (e.g., signature verification), the handler may see an empty body unless the framework rebuffers. Verify on bytes, then leave the parsed body for the handler.
- **Run heavy middleware only where needed.** Scope to the relevant route group.

## Framework gotcha

In Starlette/FastAPI, `add_middleware` registers in *reverse* — the last one added runs first on incoming requests. Different frameworks do this differently; always read your framework's ordering rules and document the intent.

## Common mistakes

- **Order chaos.** Auth after logging means failed logins don't log. CORS after auth breaks browsers. Pin and document the order.
- **Reading the body without putting it back.** Handler sees empty body. Use the framework's rebuffering helper.
- **Heavy sync work in async middleware.** Blocks the event loop.
- **Catching exceptions silently.** Always log or re-raise.
- **Per-route logic in global middleware.** `if request.path.startswith("/admin")` is a smell. Use route-specific middleware or dependencies.
- **Trusting `X-Forwarded-For` blindly.** Clients set it freely. Only trust it if your reverse proxy strips the user-supplied value.

## Exercises

1. Take a fresh small FastAPI/Express/Flask app and add middleware in this order: request-id, access logging, error handling, CORS, auth. Deliberately fail authentication and observe what's logged. Then raise an exception in the handler. Did your error handler catch it? Did the log capture the failure?

2. Why must CORS run *before* auth in the chain? What happens to a browser-initiated cross-origin POST if you reverse the order?

3. Sketch a middleware implementing a simple "circuit breaker" for an external dependency: if the last 10 calls had >50% errors, short-circuit incoming requests with `503` for 30 seconds. What state must be shared across requests, and where would you store it (in-process? Redis?)?

When ready, head to [Part 8: Request Context](./part-08-request-context.md).
