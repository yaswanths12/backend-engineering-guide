# Part 9: Handlers, Controllers, and the MVC Pattern

The request has been routed, validated, authenticated, and decorated with context. Now it reaches the **handler** (or **controller** — the terms are used loosely): the place where you actually produce the response.

This part covers the three-layer pattern handlers belong to — handler → service → repository — and what each layer should and shouldn't do. The companion topic, **how to design the API itself** (REST conventions, CRUD shapes, pagination, custom actions, status codes), lives in [Part 26](./part-26-openapi.md).

## The three-layer pattern

A typical production backend splits a request's processing into three layers:

```
┌───────────────────────────────────────────────┐
│ Handler / Controller                           │
│   HTTP concerns: bind, validate, transform,    │
│   call the service, format the response        │
└───────────────────────────────────────────────┘
                       │
                       ▼
┌───────────────────────────────────────────────┐
│ Service                                        │
│   Business logic. Orchestrates repositories,   │
│   external APIs, emails, notifications.        │
│   Knows nothing about HTTP.                    │
└───────────────────────────────────────────────┘
                       │
                       ▼
┌───────────────────────────────────────────────┐
│ Repository                                     │
│   Database access. One method = one query.     │
│   Knows nothing about HTTP or business rules.  │
└───────────────────────────────────────────────┘
```

This is **not strictly required.** You can do everything in one handler function. But once your codebase grows past a few endpoints, splitting responsibilities like this makes it easier to scale, maintain, debug, and test. It's a design pattern, not a rule.

This is the modern descendant of MVC — Model–View–Controller, originally from 1970s Smalltalk. In a JSON API, View collapses into the response serializer ([Part 4](./part-04-serialization.md)) and Model splits into the service + repository layers above.

## What happens inside the server (request lifecycle)

```
client                                                            client
  │                                                                 ▲
  ▼                                                                 │
entry point ──▶ routing ──▶ middleware chain ──▶ handler           │
                                                   │                │
                                                   ▼                │
                                                 service            │
                                                   │                │
                                                   ▼                │
                                                 repository ──▶ DB  │
                                                   │                │
                                                   ▼                │
                                                 service            │
                                                   │                │
                                                   ▼                │
                                                 handler ───────────┘
                                                  (response)
```

Each layer has a clear, narrow job. Let's walk through them.

## The handler / controller

A handler is **thin**. Its job is HTTP, not business logic.

A handler in any language receives at least two things from the runtime: the **request** object and the **response** object. (In FastAPI, the framework wires these for you; in Express you write `(req, res, next)`; in Go you receive `http.ResponseWriter, *http.Request`.) From those, the handler does five things in order:

1. **Take data out of the request.** Path params, query params, body, headers, cookies — depending on the HTTP method. `GET` typically uses query params; `POST`/`PUT`/`PATCH`/`DELETE` may use a body.

2. **Bind (deserialize) the body to the language's native format.** JSON came in over the wire ([Part 4](./part-04-serialization.md)). Most languages can't operate on raw JSON, so the framework "binds" it: into a Python dict or Pydantic class, a Go struct, a Rust struct, a Java POJO. In Node/Express this is a middleware (`express.json()`); in FastAPI it happens automatically when you declare a typed parameter; in Go you call `json.Unmarshal` yourself. **If binding fails — malformed JSON, wrong types — return `400 Bad Request` and stop.**

3. **Validate and transform.** Was the data syntactically and semantically correct? Cast strings to numbers where needed; apply defaults to optional fields. Detail in [Part 6](./part-06-validation.md). On failure, `400` (or `422`) and stop.

4. **Call the service** with clean, validated data plus any auth context (user ID, role) pulled from `request.state` ([Part 8](./part-08-request-context.md)).

5. **Map the result to a response.** Pick the status code (`200`, `201`, `204`, etc.), serialize the response body, set headers, return it. On a failure raised by the service, the global error handler ([Part 7](./part-07-middleware.md)) maps the exception to a status code.

A handler with 200 lines of business logic means you've skipped the service layer.

```python
@app.post("/v1/orders", response_model=OrderResponse, status_code=201)
def create_order(req: CreateOrderRequest, user: User = Depends(current_user)):
    order = order_service.create(user_id=user.id, request=req)
    return OrderResponse.from_domain(order)
```

Validated input, current user, call service, return a typed response. The handler doesn't know how an order is saved, what taxes apply, or how stock is reserved.

What a handler should *not* do:

- Database queries directly. Use repositories or services.
- Complex business rules. Push them down to the service.
- Cross-handler state mutation (singletons, module globals). Use the database or cache.
- Long-running work. If it takes more than a few hundred ms, queue it ([Part 13](./part-13-task-queues.md)).

## The service layer

The service layer is where the actual work happens. **It must not know about HTTP.** A good test: if you read a service function out of context, you should not be able to tell it's used in an API. No request objects, no response codes, no headers. Just inputs and outputs.

A service typically:

- Takes the validated data and any required identity from the handler.
- Calls one or more repository methods for DB work.
- Optionally calls external APIs, sends emails, queues notifications.
- **Orchestrates** — combines results from multiple repositories, transforms them, applies business rules.
- Returns a domain object (or raises a meaningful exception).

```python
def create_order(user_id: int, request: CreateOrderRequest) -> Order:
    if not request.items:
        raise ValidationError("order must have at least one item")

    products = product_repo.find_many([i.sku for i in request.items])
    if len(products) != len(request.items):
        raise ProductNotFound()

    order = order_repo.insert(user_id=user_id, items=request.items)
    inventory_repo.reserve(order.id, request.items)
    notification_service.send_order_confirmation(user_id, order.id)
    return order
```

Notice: no status codes, no JSON, no `request.state`. Just plain function calls. That makes the service trivial to test (no HTTP setup) and reusable (a CLI or a background job can call it directly).

## The repository layer

The repository (or "data access layer") is the **only** layer that talks to the database. It takes data, builds a query, returns the result.

The cardinal rule: **one repository method does one thing.** If you have a method that returns a single book when you pass an `id`, and all books when you pass nothing, you've broken this rule. Split it:

```python
# GOOD
def find_book(book_id: int) -> Book | None: ...
def find_all_books(*, sort: str, limit: int, offset: int) -> list[Book]: ...

# BAD — branching on optional input
def find_books(book_id: int | None = None) -> Book | list[Book]: ...
```

The service layer is what composes multiple repositories together. The repository stays simple.

A repository method typically takes a small set of inputs (filters, the row to insert, the ID to delete), constructs the SQL/ORM call, and returns the typed result. Detail on databases, ORMs, transactions, and connection pools in [Part 10](./part-10-databases.md).

## Reducing duplication with middleware and dependencies

If you write the same code at the top of every handler — load user, check permissions, start a transaction — that's a job for middleware (or a per-route dependency).

```python
# FastAPI
def admin_only(user: User = Depends(current_user)) -> User:
    if not user.is_admin:
        raise HTTPException(403)
    return user

@app.get("/admin/users", dependencies=[Depends(admin_only)])
def list_users(): ...
```

```javascript
// Express
app.get("/admin/users", requireAdmin, (req, res) => { ... });
```

Spring: interceptors, `@PreAuthorize("hasRole('ADMIN')")`. Universal principle: **anything you'd have to remember at the top of every handler should be enforced by something other than the handler.**

## Centralized error handling

Service functions raise meaningful exceptions; an error-handling middleware ([Part 7](./part-07-middleware.md)) maps them to HTTP.

```python
class OrderNotFound(LookupError): pass
class InsufficientStock(ValueError): pass

def get_order(order_id):
    order = repo.find_order(order_id)
    if not order:
        raise OrderNotFound(order_id)
    return order

EXC_TO_STATUS = {
    OrderNotFound: 404,
    InsufficientStock: 409,
    PermissionDenied: 403,
    ValidationError:  422,
}

async def err_mw(request, call_next):
    try:
        return await call_next(request)
    except tuple(EXC_TO_STATUS) as e:
        return JSONResponse({"error": type(e).__name__, "message": str(e)},
                            status_code=EXC_TO_STATUS[type(e)])
    except Exception:
        log.exception("unhandled")
        return JSONResponse({"error": "internal_server_error"}, status_code=500)
```

The handler becomes:

```python
@app.get("/v1/orders/{order_id}")
def get_order(order_id: int):
    return order_service.get(order_id)
```

No try/except. The exception types are the API. Detail in [Part 15](./part-15-error-handling.md).

## Response shapes — one rule

The *shape* of responses matters more than contents once you have hundreds of endpoints. Two non-negotiable habits:

- **Same top-level shape on every error** (e.g., `{ "error", "message", "details", "request_id" }`). Clients write one parser.
- **Status codes match the envelope.** `200 OK` with `{"error": "..."}` breaks every monitoring tool.

The deeper conversation about response shapes, list/pagination metadata, and error envelopes is in [Part 26](./part-26-openapi.md).

## Where the rest lives

This chapter is intentionally narrow — it's about *how* handlers, services, and repositories cooperate to process a request. Companion topics:

- **API design — CRUD endpoint shapes, pagination, sorting, filtering, custom actions, REST conventions, status codes** → [Part 26](./part-26-openapi.md).
- **Per-request HTTP caching with ETag / `If-None-Match` / `304`** → [Part 2](./part-02-http.md) (HTTP semantics) and [Part 12](./part-12-caching.md) (caching strategy).
- **Database access details — ORMs, transactions, connection pools, indexes** → [Part 10](./part-10-databases.md).
- **Service-layer patterns and business rules** → [Part 11](./part-11-business-logic.md).
- **Error mapping in middleware** → [Part 7](./part-07-middleware.md) and [Part 15](./part-15-error-handling.md).

## Common mistakes

- **Fat handlers.** Hundreds of lines of business logic in a route function. Move to a service.
- **Service layer that knows about HTTP.** Status codes, headers, or `Request` objects in service code mean the layers are leaking. Strip them.
- **Repository methods that branch on optional inputs** to return either a single row or a list. Split into two methods.
- **Trusting `user_id` from the request body** instead of from the auth-populated context. Security boundary — see [Part 8](./part-08-request-context.md).
- **Inconsistent error envelopes.** Some endpoints return `{"data": ...}`, others return the resource directly. Pick one.
- **try/except in every handler.** Centralize the mapping — exceptions raised by the service layer become the API.

## Exercises

1. Pick a CRUD resource you've worked with (orders, posts, users — anything). Sketch the handler, service, and repository signatures for create / read-one / list / update / delete. For each function, write a one-line description of what it does. Are any of them doing more than one thing?

2. You have a repository method `find_books(book_id=None, author=None)` that returns a single book if `book_id` is set, or a list filtered by `author` otherwise. Refactor it. How many methods do you end up with? Where does the branching logic that used to live in this method now go?

3. A service function `create_order` raises `ProductNotFound`, `InsufficientStock`, and `PermissionDenied`. Sketch the error-handling middleware that maps each to the correct HTTP status. Why is this better than handling errors in each handler?

When ready, continue to [Part 10: Databases](./part-10-databases.md).
