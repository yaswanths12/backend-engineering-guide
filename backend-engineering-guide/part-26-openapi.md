# Part 26: REST API Design and OpenAPI

Designing APIs is not about writing code — it's about **designing the interface** that clients (frontend, partner servers, mobile apps) use to talk to your service. The implementation comes after.

---

## Why standards matter

The same questions keep coming up:

- Should the path be plural (`/books`) or singular (`/book`)?
- For an update, `PATCH` or `PUT`?
- For a non-CRUD action like "archive an organization," which method?
- Which status code for "not found in a list"? "Created"? "Soft-deleted"?

> The goal: extract a consistent set of guidelines and stick to them. Spend design energy on business logic, not bikeshedding.

The benefit isn't aesthetic — everyone integrating your API has one prior to learn, not your personal conventions.

---

## A short history of REST

**1990** — Tim Berners-Lee starts the World Wide Web. He invents:

1. **URI** — Uniform Resource Identifier
2. **HTTP** — the protocol clients and servers speak ([Part 2](./part-02-http.md))
3. **HTML** — the markup language for pages
4. The first **web server**
5. The first **web browser**
6. The first **WYSIWYG HTML editor** (built into the browser)

We still use evolved versions of all six.

**~1993** — The web grows exponentially, heading toward breakdown. **Roy Fielding** (co-founder of the Apache HTTP server project) proposes six **architectural constraints** that let the web scale:

1. **Client–server.** UI and data/logic separated; they evolve independently.
2. **Uniform interface.** Standardized component communication: resource identification, manipulation through representations, self-descriptive messages, HATEOAS.
3. **Layered system.** Hierarchical layers; each only sees the one below. Enables load balancers, proxies, gateways, CDNs without breaking anything.
4. **Cache.** Responses declare cacheability; clients avoid redundant network calls.
5. **Stateless.** Every request carries everything the server needs. No per-client context between requests — lets you route requests round-robin across 10 servers.
6. **Code on demand** *(optional)*. Servers can send executable code (e.g., JavaScript).

Fielding worked with Berners-Lee on **HTTP/1.1**.

**2000** — Fielding's PhD dissertation names this architectural style **REST: Representational State Transfer**.

---

## What "REST" actually means

**Representational.** Resources can have different representations — a `User` might be JSON for an API client and HTML for a browser. Resource and representation are distinct.

**State.** Each resource has a **state** — current attribute values. A shopping cart has items, quantities, a total.

**Transfer.** Client and server transfer representations using **HTTP methods** — GET, POST, PUT, PATCH, DELETE (and OPTIONS, HEAD).

---

## URL structure

```
https :// api.example.com / v1 / books / 123 ? sort=name # section
─────   ────────────────   ──   ─────   ───   ─────────   ───────
scheme   authority         ver  resource id    query       fragment
                                                params
```

**Subdomain.** APIs live on `api.example.com`, not `example.com/api/`. Cleaner separation, easier independent scaling.

**Versioning in the path.** `/v1/`, `/v2/`. URI versioning is most common — see [Part 3](./part-03-routing.md).

**Resource names are plural nouns**, lowercase, even for single-resource endpoints:

```
GET  /v1/books         ← list
GET  /v1/books/123     ← still plural even for one
POST /v1/books         ← create
```

The URL identifies which collection you're operating against; the path parameter narrows to one row. Mixing singular and plural forces consumers to memorize which form each endpoint uses.

**`/` means hierarchy.**

```
/v1/organizations/42/projects/7/tasks/100
   └─ all orgs       └─ that org's projects   └─ that project's tasks
```

**Slugs.** For human-readable identifiers:
- **Lowercase only.** OSes treat case differently.
- **Hyphens, not underscores or spaces.** "Harry Potter" → `harry-potter`, never `harry_potter` or `harry%20potter`.

**Query parameters** carry pagination, filters, sorting. Reserved for `GET` because `GET` has no body.

---

## HTTP methods and idempotency

A method is **idempotent** if calling it once and calling it many times produces the same server-side effect. About side effects, not response bodies.

| Method | Side effect | Idempotent? | Used for |
|---|---|---|---|
| `GET` | none — read only | ✅ | Fetching data |
| `PATCH` | partial update | ✅ | Updating *some* fields |
| `PUT` | full replacement | ✅ | Replacing the *entire* resource |
| `DELETE` | removes the resource | ✅ | Deleting a resource |
| `POST` | creates a new resource | ❌ | Creating; anything that doesn't fit elsewhere |

> **`DELETE` is idempotent even though the second call returns 404.** The server-side effect happened on the first call; the second changed nothing. The 404 is a notification, not a state change.

**`PATCH` vs `PUT`.** `PATCH` updates only the fields you send; `PUT` replaces the entire resource. In SPA-style apps you almost always want `PATCH`. Using them interchangeably is fine for internal APIs; it breaks consumer expectations on public ones.

**`POST` is the open-ended one.** The only non-idempotent standard method. The spec leaves it open for "actions that don't fit anywhere else."

---

## The API design workflow

Design the interface *before* writing code:

```
1. Wireframes / Figma / product spec
        │  what does the user see and do?
        ▼
2. Identify resources (the nouns)
        │  every noun in the spec is a candidate resource
        ▼
3. Database schema design
        │  one table per resource, mostly
        ▼
4. API interface design          ◄── this chapter
        │  routes, methods, payloads, responses
        ▼
5. Implementation
        │  handlers, services, repositories — Part 9
```

**Identifying resources.** Every noun is a candidate resource. For a project-management SaaS: `organizations`, `users`, `projects`, `tasks`, `tags`, `comments`.

**Identifying actions.** For each resource, list what clients need to do. Most will be plain CRUD; a few will be custom actions like "archive an organization" or "clone a project."

---

## CRUD endpoint patterns

| Action | Method | URL | Success status |
|---|---|---|---|
| List | `GET` | `/v1/books` | 200 |
| Create | `POST` | `/v1/books` | 201 Created |
| Get one | `GET` | `/v1/books/{id}` | 200 |
| Update (partial) | `PATCH` | `/v1/books/{id}` | 200 |
| Update (full replace) | `PUT` | `/v1/books/{id}` | 200 / 204 |
| Delete | `DELETE` | `/v1/books/{id}` | 204 No Content |
| Custom action | `POST` | `/v1/books/{id}/{action}` | 200 / 201 / 202 |

Method + URL together identify the operation.

### Create — `POST /resources`

```
POST /v1/organizations
Content-Type: application/json

{ "name": "Acme", "status": "active", "description": "..." }
```

```
HTTP/1.1 201 Created
Location: /v1/organizations/42

{
  "id": 42,
  "name": "Acme",
  "status": "active",
  "description": "...",
  "createdAt": "2026-04-26T10:00:00Z"
}
```

- Return the created resource — saves the client a follow-up `GET`. Server-owned fields (`id`, `createdAt`) come back populated.
- Don't require `id`, `createdAt`, `updatedAt` in the request — server-generated. Return `400` if the client sends them.

### Get one — `GET /resources/{id}`

```
GET /v1/organizations/42
```

```
HTTP/1.1 200 OK

{ "id": 42, "name": "Acme", ... }
```

`200` if found. `404` if not.

### List — `GET /resources`

```
GET /v1/organizations?page=2&limit=10&sortBy=createdAt&sortOrder=desc&status=active
```

```
HTTP/1.1 200 OK

{
  "data":       [ {...}, {...}, ... ],
  "total":      137,
  "page":       2,
  "totalPages": 14
}
```

### Update — `PATCH /resources/{id}`

```
PATCH /v1/organizations/42
Content-Type: application/json

{ "status": "archived" }
```

```
HTTP/1.1 200 OK

{ "id": 42, "name": "Acme", "status": "archived", ... }
```

Send only changed fields. Return the full updated resource (or `204 No Content`). Use `PATCH` for partial updates, `PUT` for full replacement.

### Delete — `DELETE /resources/{id}`

```
DELETE /v1/organizations/42
```

```
HTTP/1.1 204 No Content
```

No body. For **soft delete** (setting `deletedAt` instead of removing the row), HTTP semantics are identical — the client doesn't need to know.

---

## List endpoints: pagination, sorting, filtering, defaults

### Pagination

Returning all 100,000 rows is wasteful. Standard pattern:

```
GET /v1/organizations?page=2&limit=10
```

```
HTTP/1.1 200 OK

{
  "data":       [ ... 10 items ... ],
  "total":      137,
  "page":       2,
  "totalPages": 14
}
```

Response metadata lets the client render "showing 11–20 of 137" and decide whether to fetch the next page.

For very large tables, `OFFSET`-style pagination scans skipped rows and gets slow. Use **cursor pagination** — an opaque token (often Base64-encoded JSON like `{"id": 42}`) for `WHERE id > 42` range scans. Fast at any size, stable under inserts/deletes. Can't jump to "page 5." Best for infinite-scroll feeds, time-series, large datasets. See [Part 10](./part-10-databases.md).

### Sorting

```
GET /v1/organizations?sortBy=name&sortOrder=asc
```

> **Validate `sortBy` against an allowlist.** Letting clients sort by any column risks unindexed sorts and leaks private column names.

### Filtering

```
GET /v1/organizations?status=active
GET /v1/organizations?status=active&name=Acme
```

More complex patterns:
- **Multiple values**: `?status=active&status=archived`
- **Ranges**: `?createdAfter=2026-04-01&createdBefore=2026-04-30`
- **Operators in field names**: `?total[gte]=100&total[lte]=500` (PostgREST/JSON:API style)
- **Query DSL**: `?filter=status:active AND total>100` (Elasticsearch-style; powerful but harder to validate)

Keep it simple; elaborate query DSLs invite injection and complexity.

### Sane defaults

> **Every query parameter must be optional.** The server provides sensible defaults.

| Parameter | Default |
|---|---|
| `page` | `1` |
| `limit` | `10` or `20` (cap at 100) |
| `sortBy` | `createdAt` |
| `sortOrder` | `desc` (newest first) |
| any filter | unfiltered |

Without a default `sortBy`/`sortOrder`, the same `GET` returns rows in different orders on different calls (most databases don't guarantee order without `ORDER BY`).

Apply defaults to `POST` too: if `Organization.status` is `active` or `archived`, default to `active` — don't make the client send the obvious.

### Empty lists return 200, not 404

```
HTTP/1.1 200 OK

{ "data": [], "total": 0, "page": 1, "totalPages": 0 }
```

`404` is for "you asked for a *specific* resource and it doesn't exist." A list asks "give me whatever matches" — nothing matching is a valid answer.

---

## Custom actions

Some operations don't fit CRUD: "Archive an organization." "Clone a project." "Refund a payment." "Publish an article."

Modeling these as `PATCH` with `{ "status": "archived" }` is misleading. Archiving might cascade: delete projects, send notifications, email members. It's not "set a field"; it's a coordinated server-side action.

**Convention: `POST` to a path that names the action.**

```
POST /v1/organizations/42/archive
POST /v1/projects/7/clone
POST /v1/payments/99/refund
POST /v1/articles/12/publish
```

Why `POST`? The spec leaves it open for "anything that doesn't fit." Status code depends on the action: cloning creates a resource → `201 Created`; archiving updates one → `200 OK`.

---

## Status codes

| Code | Name | When |
|---|---|---|
| **200** | OK | Generic success with body (`GET`, `PATCH`, `PUT`, custom updates) |
| **201** | Created | New resource created (`POST`, custom creates) |
| **202** | Accepted | Async processing ([Part 13](./part-13-task-queues.md)) |
| **204** | No Content | Success, no body (`DELETE`, sometimes `PATCH`/`PUT`) |
| **400** | Bad Request | Malformed input (parsing failed, validation failed) |
| **401** | Unauthorized | Authentication required or invalid |
| **403** | Forbidden | Authenticated but not allowed |
| **404** | Not Found | Specific resource doesn't exist |
| **409** | Conflict | Business rule violation (duplicate, version mismatch) |
| **422** | Unprocessable Entity | Validation failed on well-formed input |
| **429** | Too Many Requests | Rate limited |
| **500** | Internal Server Error | Unhandled server-side bug |
| **503** | Service Unavailable | Server overloaded or down |

> **Never 200-everything.** Returning `200 OK` with `{ "error": "..." }` breaks monitoring, retry libraries, and HTTP clients.

Match the body to the code: `404` shouldn't return the resource; `204` should return no body.

---

## Consistency

> **Once your API has more than five endpoints, consistency matters more than any individual choice.**

Integrators learn the pattern from the first endpoint and assume everything else follows.

- **Same field names across resources.** `description` everywhere, not `desc` here and `summary` there.
- **`camelCase` for JSON fields.** De facto standard for web APIs. Pick one casing on day one and stick to it.
- **No abbreviations.** `description`, not `desc`. `quantity`, not `qty`. `organization`, not `org`.
- **Same route shape for custom actions.** `/organizations/{id}/archive` → `/projects/{id}/clone`, not `/clone-project/{id}`.
- **Same pagination/sorting/filtering param names** across all list endpoints.
- **Same error envelope everywhere:**

```json
{
  "error":      "validation_failed",
  "message":    "name is required",
  "details":    [ { "field": "name", "issue": "required" } ],
  "requestId":  "req_8a3f..."
}
```

---

## Documentation: OpenAPI

A backend API is a contract. For decades that contract was prose — README files, wikis — with constant drift between docs and reality.

**OpenAPI** (formerly Swagger) is machine-readable: from one document, generate interactive docs, client SDKs in any language, mock servers, validation, and contract tests. Modern frameworks (FastAPI, NestJS, drf-spectacular, springdoc-openapi) generate the spec automatically from typed code.

> Start using interactive API documentation (Swagger UI, Redoc) from day one. Even before implementation, share the spec with frontend and partner teams — they "Try it out" against a mock and you catch design issues before writing a line of code.

---

## What OpenAPI is

A YAML or JSON file describing the API: metadata, endpoints, parameters, request/response schemas, security schemes, reusable components, server URLs.

The document **describes**; tools generate docs, clients, and tests from it.

Current versions: **3.0.x** and **3.1.x**, maintained by the OpenAPI Initiative.

### History

Originally **Swagger**, created by Tony Tam in 2011. Donated to the Linux Foundation in 2015, rebranded as **OpenAPI Specification (OAS)**. The Swagger name lives on in tools (Swagger UI, Editor, Codegen).

- **Swagger 2.0** (2014): widely adopted; still common in old APIs.
- **OpenAPI 3.0** (2017): reusable components, better content negotiation, improved security.
- **OpenAPI 3.1** (2021): full JSON Schema 2020-12 alignment, webhooks.

Use **3.1** if your tooling supports it; **3.0** otherwise. Avoid Swagger 2.0 for new work.

### Why it matters

**Documentation that doesn't rot.** Swagger UI, Redoc, Stoplight, Scalar render it into interactive docs — browse endpoints, see schemas, "Try it out," download for Postman.

**Code generation.** Server stubs, client SDKs (iOS Swift, frontend TypeScript, partner Python), mock servers, validators. Tools: OpenAPI Generator, Swagger Codegen, NSwag (.NET), oapi-codegen (Go), datamodel-code-generator (Python).

**Tooling ecosystem.** Largest of any API format: doc viewers, API clients (Postman, Insomnia, Bruno), mock servers (Prism, Wiremock), linters (Spectral), contract testers (Schemathesis, Dredd), API gateways (Kong, AWS API Gateway, Apigee), IDE plugins.

**Consistent clients.** Bugs in clients are bugs in the spec; one fix re-generates correct clients everywhere.

---

## Anatomy of an OpenAPI document

```yaml
openapi: 3.1.0

info:
  title: Bookstore API
  version: 1.0.0
  contact: { name: API Support, email: api@bookstore.example }

servers:
  - { url: https://api.bookstore.example/v1, description: Production }
  - { url: https://staging.api.bookstore.example/v1, description: Staging }

tags:
  - { name: books, description: Book operations }

paths:
  /books:
    get:
      tags: [books]
      summary: List books
      operationId: listBooks
      parameters:
        - { name: q, in: query, schema: { type: string } }
        - name: limit
          in: query
          schema: { type: integer, default: 20, minimum: 1, maximum: 100 }
      responses:
        '200':
          description: A page of books
          content:
            application/json:
              schema: { $ref: '#/components/schemas/BookPage' }
    post:
      tags: [books]
      summary: Create a book
      operationId: createBook
      security: [{ bearerAuth: [] }]
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/BookCreate' }
      responses:
        '201': { description: Created, content: { application/json: { schema: { $ref: '#/components/schemas/Book' } } } }
        '400': { $ref: '#/components/responses/BadRequest' }
        '401': { $ref: '#/components/responses/Unauthorized' }

  /books/{id}:
    parameters:
      - { name: id, in: path, required: true, schema: { type: string, format: uuid } }
    get:
      operationId: getBook
      responses:
        '200': { description: The book, content: { application/json: { schema: { $ref: '#/components/schemas/Book' } } } }
        '404': { $ref: '#/components/responses/NotFound' }

components:
  schemas:
    Book:
      type: object
      required: [id, title, author, price]
      properties:
        id:        { type: string, format: uuid, readOnly: true }
        title:     { type: string, minLength: 1, maxLength: 200 }
        author:    { type: string, minLength: 1, maxLength: 100 }
        isbn:      { type: string, pattern: '^[0-9]{13}$' }
        price:     { type: number, minimum: 0 }
        published: { type: string, format: date }

    BookCreate:
      type: object
      required: [title, author, price]
      properties:
        title:  { type: string, minLength: 1, maxLength: 200 }
        author: { type: string, minLength: 1, maxLength: 100 }
        price:  { type: number, minimum: 0 }

    BookPage:
      type: object
      properties:
        items:       { type: array, items: { $ref: '#/components/schemas/Book' } }
        next_cursor: { type: string, nullable: true }

    Error:
      type: object
      required: [error]
      properties:
        error:      { type: string }
        error_code: { type: string }
        request_id: { type: string }

  responses:
    BadRequest:   { description: Validation failed, content: { application/json: { schema: { $ref: '#/components/schemas/Error' } } } }
    Unauthorized: { description: Auth required or invalid, content: { application/json: { schema: { $ref: '#/components/schemas/Error' } } } }
    NotFound:     { description: Resource not found, content: { application/json: { schema: { $ref: '#/components/schemas/Error' } } } }

  securitySchemes:
    bearerAuth: { type: http, scheme: bearer, bearerFormat: JWT }
```

Key sections:

- **`info`** — title, version (bump on meaningful change), contact.
- **`servers`** — one entry per environment; base URLs for "Try it out" and codegen.
- **`tags`** — sidebar groupings in doc UIs.
- **`paths`** — each operation has `operationId` (codegen function name), `summary`, `parameters`, `requestBody`, `responses`, `security`.
- **`components`** — reusable definitions via `$ref`. Use heavily; repeating schemas causes drift.
- **`securitySchemes`** — `http` (bearer/basic), `apiKey`, `oauth2`, OpenID Connect.

---

## Schema features (JSON Schema)

- **Types**: `string`, `number`, `integer`, `boolean`, `array`, `object`, `null`
- **String**: `minLength`, `maxLength`, `pattern`, `format` (`date`, `date-time`, `email`, `uuid`, `uri`)
- **Number**: `minimum`, `maximum`, `multipleOf`
- **Array/object**: `minItems`, `uniqueItems`, `required`, `additionalProperties`
- **Enums**: `enum: [foo, bar]` — **Composition**: `allOf`, `oneOf`, `anyOf`, `not`
- **Defaults/examples**: `default`, `example`, `examples`
- **`readOnly`** (response only), **`writeOnly`** (request only — passwords)

OpenAPI 3.1 supports JSON Schema 2020-12 fully; 3.0 supports a subset.

---

## API-first vs code-first

**Code-first**: write the API in code; generate the spec from annotations.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="Bookstore API", version="1.0.0")

class Book(BaseModel):
    id: str; title: str; author: str; price: float

@app.get("/books/{book_id}", response_model=Book)
def get_book(book_id: str): ...
```

FastAPI publishes the spec at `/openapi.json` and Swagger UI at `/docs` automatically. Pros: zero overhead; spec stays in sync. Cons: design constrained by the framework; cross-team review is harder.

**API-first**: write the spec → generate stubs → implement logic → generate SDKs → render docs. Pros: API design is deliberate and reviewable; frontend and backend work in parallel from day one using mocks. Cons: more tooling; generated code can feel awkward; spec/implementation drift must be enforced by tests.

Many high-quality teams (Stripe, GitHub, Twilio) are API-first.

**Hybrid**: code-first with CI guardrails — lint the generated spec, review schema changes, run contract tests.

---

## Linting and contract testing

**Spectral** is the standard linter:

```bash
spectral lint api.yaml
```

Rules like camelCase operation IDs, every operation has a `summary`, 4xx/5xx responses use the standard `Error` schema, lowercase path segments. Many teams maintain an internal Spectral ruleset; all specs must pass before merge.

**Schemathesis** and **Dredd** generate test cases from the spec and run them against the real API:

```bash
schemathesis run --base-url http://localhost:8000 api.yaml
```

The tool fuzzes inputs and verifies responses match. For internal microservices, **consumer-driven contract testing** (Pact) inverts the model: the consumer declares expectations; the provider verifies them.

---

## Versioning the spec

- **Bump `info.version`** for non-breaking additions.
- **Major version bumps** for breaking changes; deploy under a new prefix (`/v2/`); keep the old spec.
- **Mark deprecations** with `deprecated: true` on operations and parameters.

Diff tools (oasdiff, openapi-diff) compare two specs — automated changelog generation.

---

## Common mistakes

- **Inventing your own conventions** instead of following REST.
- **Singular path segments** (`/book/123`). Plural everywhere.
- **`PUT` for partial updates.** Use `PATCH` for partial; `PUT` for full replacement.
- **Custom actions as bespoke verbs in the URL.** Use `POST /resource/{id}/action`.
- **Returning `404` for empty list responses.** `200` with `{ "data": [], "total": 0 }`.
- **Returning `200` for errors** with `{ "error": "..." }`.
- **No sane defaults.** Forcing the client to send `page=1&limit=10` on every list call.
- **Inconsistent field names** (`description` here, `desc` there, `summary` somewhere else).
- **Abbreviations** in field/param names (`qty`, `org`, `dst`).
- **Inconsistent error envelopes.**
- **Generating an OpenAPI spec but never publishing it.** Auto-publish on every deploy.
- **Spec doesn't match the code.** Validate in CI; use contract testing.
- **Schemas without constraints.** Specify `minLength`, `maxLength`, `pattern`, `format`.
- **No reusable components.** Repeating schemas in 12 places guarantees drift. Use `$ref`.
- **No examples.** Include realistic ones for every request and response.
- **200-only responses in the spec.** Document 4xx and 5xx too.
- **Hand-editing generated code, then re-generating.** Edits get lost.

---

## Exercises

1. **Sketch a CRUD API from wireframes** — identify resources and actions for a small app; sketch all routes (method + URL) including custom actions. No code.

2. **Design `GET /v1/books` completely** — query parameters with defaults, response shape, pagination metadata, behavior for zero matches. Document as a markdown table or OpenAPI fragment.

3. **Write an OpenAPI 3.1 spec by hand** for a small API (2–3 endpoints). Render with Swagger UI or Redoc. Compare with the actual code: what's missing, what's wrong?

4. **Set up Spectral linting in CI** — use the built-in OpenAPI ruleset, add three custom rules (e.g., every operation has a summary; lowercase path segments; every 4xx uses the Error schema). Make it required before merge.

When ready, continue to [Part 27: Webhooks](./part-27-webhooks.md).
