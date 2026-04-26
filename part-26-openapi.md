# Part 26: REST API Design and OpenAPI

This is the chapter you'll come back to most often as a backend engineer. Designing APIs is not about writing code — it's about **designing the interface** that other clients (your own frontend, partner servers, mobile apps) will use to talk to your service. The implementation comes after.

This part covers REST as a design discipline, the URL/method/status-code conventions you'll use every day, the workflow for designing a new API from scratch, and how to document the result with OpenAPI so that integration becomes near-zero-friction.

## Why we need standards

Even after years of REST being "the way to do APIs," beginners and experienced engineers still get stuck on the same questions:

- Should the path segment be plural (`/books`) or singular (`/book`)?
- For an update, do I use `PATCH` or `PUT`?
- For a non-CRUD action like "archive an organization," which method should I use?
- Which status code do I return for "not found in a list"? "Created"? "Soft-deleted"?

The reason these questions persist is that the original REST work was done in an era of multi-page applications. Today's single-page apps and microservices push the conventions in directions the early designers didn't fully anticipate. So instead of inventing your own answers, **the goal of this chapter is to extract a single, consistent set of guidelines from the existing standards** and stick to them. That way you spend your design energy on business logic, not on bikeshedding.

The benefit isn't aesthetic. It's that everyone integrating your API has only one prior to learn. They don't have to read your code or experiment to find out the behavior — the standards already tell them.

## A short history of REST

This is worth knowing because it explains why REST looks the way it does.

**1990** — Tim Berners-Lee starts the World Wide Web project to share information globally. Within about a year he invents:

1. **URI** — Uniform Resource Identifier
2. **HTTP** — the protocol clients and servers speak ([Part 2](./part-02-http.md))
3. **HTML** — the markup language for pages
4. The first **web server**
5. The first **web browser**
6. The first **WYSIWYG HTML editor** (built into the browser)

We still use evolved versions of all six.

**~1993** — The web is growing exponentially. None of the original design accounted for this scale. The whole project is heading toward breakdown.

**Roy Fielding** (co-founder of the Apache HTTP server project) sees the scalability problem and proposes six **architectural constraints** that, if followed, would let the web scale:

1. **Client–server.** Separation of concerns: the client handles UI; the server handles data and business logic. They evolve independently.
2. **Uniform interface.** A standardized way for components to talk to each other. Has four sub-constraints: identification of resources, manipulation through representations, self-descriptive messages, and HATEOAS (hypermedia as the engine of application state).
3. **Layered system.** Architecture is composed of hierarchical layers; each layer only sees the one below it. This is what allows load balancers, proxies, gateways, and CDNs to be inserted without breaking anything.
4. **Cache.** Responses must declare whether they are cacheable. Clients can then cache and avoid the network for repeats.
5. **Stateless.** Each request from client to server must contain everything the server needs. The server stores no per-client context between requests. This is what lets you put 10 servers behind a load balancer and route requests round-robin without breaking anything.
6. **Code on demand** *(optional)*. Servers can extend client functionality by sending executable code (e.g., JavaScript). The only optional constraint.

Fielding worked with Berners-Lee on the spec for what became **HTTP/1.1**.

**2000** — Fielding writes his PhD dissertation describing this architectural style. He names it **REST: Representational State Transfer**. That's the paper that defines what we mean today by "REST API." It's worth reading if you ever want to ground your intuitions — Google "Roy Fielding REST dissertation."

## What "REST" actually means

The name has three parts and each one is meaningful.

**Representational.** Resources on the web (data, objects) can have **different representations** depending on the client. A `User` resource might be sent as JSON to an API client and as HTML to a browser. The resource is one thing; its representation is another.

**State.** Each resource has a **state** — the current values of its attributes. A shopping cart has items, quantities, a total. That state is what gets transferred.

**Transfer.** The client and server transfer representations of resource state to each other using **HTTP methods** — GET, POST, PUT, PATCH, DELETE (and OPTIONS, HEAD).

Putting it together: REST describes a system where (a) resources have multiple representations, (b) clients and servers exchange those representations to communicate state, and (c) the whole system follows the six constraints above so that it scales.

## URL structure for REST APIs

A REST URL has predictable parts:

```
https :// api.example.com / v1 / books / 123 ? sort=name # section
─────   ────────────────   ──   ─────   ───   ─────────   ───────
scheme   authority         ver  resource id    query       fragment
                                                params
```

A few conventions are widely held:

**Subdomain.** Production APIs typically live on `api.example.com` rather than `example.com/api/...`. Cleaner separation, easier independent scaling.

**Versioning in the path.** `/v1/`, `/v2/`. There are other strategies (header-based) but URI versioning is the most common — see [Part 3](./part-03-routing.md).

**Resource names are plural nouns**, lowercase, even for single-resource endpoints:

```
GET  /v1/books         ← list
GET  /v1/books/123     ← still plural even though we want one
POST /v1/books         ← create
```

Why plural for single-resource endpoints too? Because the *resource collection* in your database is plural. The URL identifies which collection you're operating against; the path parameter narrows to one row. Mixing singular (`/book/123`) and plural (`/books`) is exactly the kind of inconsistency that forces consumers to read your docs to find out which endpoint uses which form.

**`/` means hierarchy.** Each `/` is a step deeper into a hierarchical relationship:

```
/v1/organizations/42/projects/7/tasks/100
   └─ all orgs       └─ that org's projects   └─ that project's tasks
```

Read it as nested ownership.

**Slugs and human-readable identifiers.** If you want a URL like `/v1/books/{slug}`, slugs follow strict rules because URLs travel across many environments (browsers, terminals, proxies, OS clipboards):

- **Lowercase only.** Different OSes treat case differently; avoid the trap.
- **Hyphens, not underscores or spaces.** "Harry Potter" → `harry-potter`, never `harry_potter` or `harry potter` (the latter would be percent-encoded as `harry%20potter` — ugly and error-prone).

**Query parameters** carry the modifiers — pagination, filters, sorting (covered in detail below). Reserved for `GET` because `GET` has no body.

## HTTP methods and idempotency

A method is **idempotent** if calling it once and calling it many times produces the same *server-side effect*. Idempotency is about side effects, not about the response body. Two `GET`s in a row may return different bodies (someone added a row in between), but neither one *caused* a change — so `GET` is idempotent.

This is the most useful framing for deciding which method to use:

| Method | Side effect | Idempotent? | Used for |
|---|---|---|---|
| `GET` | none — read only | ✅ | Fetching data |
| `PATCH` | partial update | ✅ — same payload, same final state | Updating *some* fields of a resource |
| `PUT` | full replacement | ✅ — same payload, same final state | Replacing the *entire* resource |
| `DELETE` | removes the resource | ✅ — already deleted = still deleted | Deleting a resource |
| `POST` | creates a new resource | ❌ — each call creates another | Creating; everything that doesn't fit elsewhere |

A few points the instructor draws out:

**`DELETE` is idempotent even though the second call returns 404.** The server-side effect happened on the first call; the second call observed "doesn't exist" and changed nothing. The 404 is a notification, not a state change.

**`PATCH` vs `PUT`.** `PATCH` updates only the fields you send; `PUT` replaces the entire resource. In single-page-app land where data is JSON-heavy, you almost always want `PATCH` — sending only the fields the user actually changed. `PUT` is more common in older multi-page-app designs where the whole form was submitted.

It's tempting to use them interchangeably and "everything works." It's fine for an internal API; it's *not* fine for a public one, because consumers assume you follow the standard. If you say "use PUT" but really mean partial update, every integrator gets confused for the first hour.

**`POST` is the open-ended one.** It's the only non-idempotent standard method, and the spec explicitly leaves it open for "actions that don't fit anywhere else." Custom actions (more below) use `POST`.

## The API design workflow

Here's the sequence you should follow when building a new feature, *before* you write any code:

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
4. API interface design          ◄── this chapter focuses here
        │  routes, methods, payloads, responses
        ▼
5. Implementation
        │  handlers, services, repositories — Part 9
```

The order matters. If you go straight from wireframes to implementation, you'll discover halfway through that your routes are inconsistent or that two endpoints accidentally do the same thing. Designing the *interface* first — using a tool like Postman, Insomnia, or just a markdown document — surfaces all of that early, when changes are cheap.

**Identifying resources.** Read the wireframes (or talk to the product team). Every noun is a candidate resource. For a project-management SaaS like Linear or Jira, the obvious nouns are: `organizations`, `users`, `projects`, `tasks`, `tags`, `comments`. Each of those is going to be a top-level resource with its own endpoints.

**Identifying actions.** For each resource, list the actions a typical client needs to perform. Most will be plain CRUD: create, list, read-one, update, delete. A few will be custom actions like "archive an organization" or "clone a project."

Once you have resources and actions, the API basically writes itself.

## CRUD endpoint patterns

For a resource called `books`, here's the canonical set:

| Action | Method | URL | Success status |
|---|---|---|---|
| List | `GET` | `/v1/books` | 200 |
| Create | `POST` | `/v1/books` | 201 Created |
| Get one | `GET` | `/v1/books/{id}` | 200 |
| Update (partial) | `PATCH` | `/v1/books/{id}` | 200 |
| Update (full replace) | `PUT` | `/v1/books/{id}` | 200 / 204 |
| Delete | `DELETE` | `/v1/books/{id}` | 204 No Content |
| Custom action | `POST` | `/v1/books/{id}/{action}` | 200 / 201 / 202 |

Notice the routes for **list** and **create** are identical (`/v1/books`); the server distinguishes by HTTP method. Same for **get**, **update**, **delete** of a single resource (`/v1/books/{id}`). That's the REST contract: method + URL together identify the operation.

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

Two things the instructor emphasizes:

- **Return the created resource in the response body.** Saves the client a follow-up `GET`. Notice that fields the server owns (`id`, `createdAt`) come back populated.
- **Don't require fields the client shouldn't have to send.** `id`, `createdAt`, `updatedAt` are server-generated — exclude them from the request payload entirely, and return a `400` if the client sends them.

### Get one — `GET /resources/{id}`

```
GET /v1/organizations/42
```

```
HTTP/1.1 200 OK

{ "id": 42, "name": "Acme", ... }
```

`200 OK` if found. `404 Not Found` if the resource doesn't exist.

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

This is the most detail-laden CRUD endpoint. It needs **pagination**, **sorting**, **filtering**, and **sane defaults** — the next section covers it in depth.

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

Send only the fields you want to change. Return the full updated resource (or `204 No Content` if you don't need to).

In modern SPA-style apps, `PATCH` is what you almost always want. `PUT` (full replacement) is rarer — used when the spec genuinely calls for "replace the whole thing" semantics. When in doubt, use `PATCH`.

### Delete — `DELETE /resources/{id}`

```
DELETE /v1/organizations/42
```

```
HTTP/1.1 204 No Content
```

`204 No Content` is conventional. Don't return a body. The empty body + the 200-series status tells the client "the operation succeeded; there's nothing to send back because the resource is gone."

For **soft delete** (setting `deletedAt` instead of removing the row), the HTTP semantics are the same — the client doesn't need to know the difference.

## List endpoints in depth — pagination, sorting, filtering, sane defaults

### Pagination

Lists need pagination. Returning all 100,000 organizations in one response is wasteful (slow JSON serialization, big network payload, slow client render — the user sees only the first 10–20 anyway).

The standard pattern is page + limit:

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

The response metadata lets the client render "showing 11–20 of 137" and decide whether to fetch the next page.

For very large tables (millions of rows), `OFFSET`-style pagination becomes slow because the database still scans skipped rows. Use **cursor pagination** instead — an opaque token (often Base64-encoded JSON like `{"id": 42}`) that the server uses as `WHERE id > 42` for an indexed range scan. Pros: fast at any size, stable under inserts/deletes. Cons: can't jump to "page 5." Best for infinite-scroll feeds, time-series, large datasets. The database-side detail is in [Part 10](./part-10-databases.md).

### Sorting

```
GET /v1/organizations?sortBy=name&sortOrder=asc
```

Two parameters:

- `sortBy` — which field (`name`, `createdAt`, `status`).
- `sortOrder` — `asc` or `desc`.

**Validate `sortBy` against an allowlist.** Letting clients sort by any column lets them blow up your DB on unindexed sorts (and possibly leak private columns).

### Filtering

Conditions as query parameters:

```
GET /v1/organizations?status=active
GET /v1/organizations?status=active&name=Acme
```

For more complex filtering needs:

- **Multiple values**: `?status=active&status=archived`.
- **Ranges**: `?createdAfter=2026-04-01&createdBefore=2026-04-30`.
- **Operators in field names**: `?total[gte]=100&total[lte]=500` (PostgREST/JSON:API style).
- **Query DSL**: `?filter=status:active AND total>100` (Elasticsearch-style; powerful but harder to validate).

Keep it simple for as long as you can; elaborate query DSLs invite injection and complexity.

### Sane defaults — the non-negotiable principle

**Every query parameter should be optional.** The server provides sensible defaults so the client can call `GET /v1/organizations` with zero parameters and get useful data.

| Parameter | Default if not sent |
|---|---|
| `page` | `1` |
| `limit` | `10` or `20` (cap at 100) |
| `sortBy` | `createdAt` |
| `sortOrder` | `desc` (newest first — almost always what users want) |
| any filter | unfiltered |

Sane defaults extend to `POST` too. If your `Organization` resource has a `status` field that's either `active` or `archived`, the server should default `status` to `active` when the client doesn't send it. You don't make the client tell you the obvious.

Two reasons defaults matter:

- **Without a default `sortBy`/`sortOrder`, the same `GET` returns rows in different orders on different calls** (most databases don't promise a stable order without `ORDER BY`). Confusing for clients.
- **Required-everywhere is hostile to integrators.** Every parameter they have to send is a parameter they can get wrong.

### List endpoints don't return 404

If a list query matches zero rows, return `200 OK` with an empty array, not `404`:

```
HTTP/1.1 200 OK

{ "data": [], "total": 0, "page": 1, "totalPages": 0 }
```

`404` is only for "you asked for a *specific* resource and it doesn't exist." A list endpoint is asking "give me whatever matches" — and "nothing matches" is a perfectly valid answer.

## Custom actions

Some operations don't fit CRUD. "Archive an organization." "Clone a project." "Refund a payment." "Publish an article." These are *actions*, not state mutations.

You could try to model them as `PATCH` (e.g., `PATCH /organizations/42` with `{ "status": "archived" }`) — but that's misleading. Archiving an org might cascade: delete projects, send notifications, send emails to members. It's not "set a field"; it's a coordinated server-side action that happens to result in a status change.

The REST convention: **`POST` to a path that names the action.**

```
POST /v1/organizations/42/archive
POST /v1/projects/7/clone
POST /v1/payments/99/refund
POST /v1/articles/12/publish
```

Why `POST`? Because the spec leaves `POST` open for "anything that doesn't fit." Why this URL shape? Because it preserves the hierarchy: `/v1/organizations/42/archive` reads as "the archive action on organization 42."

The status code depends on what the action does. Cloning creates a new resource → `201 Created`. Archiving updates an existing one → `200 OK`. Don't assume `POST` always means `201`.

## Status codes — when to use what

The 200, 400, 500 series each have specific members for specific situations. The most common ones:

| Code | Name | When |
|---|---|---|
| **200** | OK | Generic success with a response body (`GET`, `PATCH`, `PUT`, custom actions that update something) |
| **201** | Created | A new resource was created (`POST` for create, custom actions that create) |
| **202** | Accepted | Request received, processing async ([Part 13](./part-13-task-queues.md)) |
| **204** | No Content | Success with no response body (`DELETE`, sometimes `PATCH`/`PUT`) |
| **400** | Bad Request | Client sent malformed input (parsing failed, validation failed) |
| **401** | Unauthorized | Authentication required or invalid |
| **403** | Forbidden | Authenticated but not allowed |
| **404** | Not Found | A specific requested resource doesn't exist |
| **409** | Conflict | Business rule violation (duplicate, version mismatch) |
| **422** | Unprocessable Entity | Validation failed on otherwise-well-formed input |
| **429** | Too Many Requests | Rate limited |
| **500** | Internal Server Error | Unhandled server-side bug |
| **503** | Service Unavailable | Server overloaded or down for maintenance |

Two rules to internalize:

- **Don't 200-everything.** Returning `200 OK` with `{ "error": "..." }` breaks every monitoring system, retry library, and HTTP client. Use the right code.
- **Match the body to the code.** `404` should not return the resource. `204` should return no body at all. The status code and the envelope must agree.

## Consistency: the most important habit

Once your API has more than five endpoints, **consistency matters more than any individual choice you make.** Whatever you pick — pluralization, casing, error envelope, sort syntax — apply it everywhere. Integrators learn the pattern from the first endpoint they touch and assume the rest follow it.

Concrete habits the instructor calls out:

**Use the same field names across resources.** If `Organization` has a `description` field, `Project` should also call it `description`, not `desc` or `summary`. Anyone who integrated the org endpoints can predict the project payload without reading docs.

**`camelCase` for JSON fields.** It's the de facto standard for web APIs (mirrors JavaScript). Pick it on day one and stick to it. (Some orgs use `snake_case` and that's fine too — just pick one.)

**No abbreviations.** `description`, not `desc`. `quantity`, not `qty`. `organization`, not `org`. The information you have when designing the API is *not* the information your integrators have. They have to guess what `dst` means; they don't have to guess what `destinationCity` means.

**Same patterns for routes.** If `/organizations/{id}/archive` is the custom-action shape, use `/projects/{id}/clone`, not `/clone-project/{id}`.

**Same pagination/sorting/filtering query-param names.** If list-organizations uses `?page=&limit=&sortBy=&sortOrder=`, list-projects uses the same.

**Same error envelope.** Pick one shape and stick to it:

```json
{
  "error":      "validation_failed",
  "message":    "name is required",
  "details":    [ { "field": "name", "issue": "required" } ],
  "requestId":  "req_8a3f..."
}
```

## Documentation: don't let it rot

A backend API is a contract between you and its consumers. For decades that contract was prose — README files, wikis, "ask the backend team" — with constant drift between docs and reality.

**OpenAPI** (formerly Swagger) is the answer: a machine-readable specification of your API. From one document, you generate interactive docs, client SDKs in any language, mock servers, validation, and contract tests. Modern frameworks (FastAPI, NestJS, drf-spectacular, springdoc-openapi) generate the spec automatically from your typed code.

The instructor's strong recommendation: **start using interactive API documentation tools (Swagger UI, Redoc) from day one.** Even before you have the implementation, the spec gives you something to share with frontend engineers, partner teams, and reviewers. They can "Try it out" against a mock; you catch design issues before you've coded a line.

The rest of this chapter covers OpenAPI in depth.

## What OpenAPI is

A YAML or JSON file that describes the API: metadata, endpoints, parameters, request/response schemas, security schemes, reusable components, and server URLs.

The document **describes** the API; it doesn't implement it. Tools generate docs, clients, and tests from it.

Current versions: **3.0.x** and **3.1.x**, maintained by the OpenAPI Initiative.

### A short history

Originally **Swagger**, created by Tony Tam in 2011. Donated to the Linux Foundation in 2015 and rebranded as the **OpenAPI Specification (OAS)**. The Swagger name lives on in tools (Swagger UI, Editor, Codegen).

- **Swagger 2.0** (2014): widely adopted; you'll still see it in old APIs.
- **OpenAPI 3.0** (2017): components for reuse, better content negotiation, improved security.
- **OpenAPI 3.1** (2021): full JSON Schema 2020-12 alignment, webhooks.

Use **3.1** if your tooling supports it; **3.0** otherwise. Avoid Swagger 2.0 for new work.

### Why OpenAPI matters

**Documentation that doesn't rot.** The spec is the source of truth. Tools (Swagger UI, Redoc, Stoplight, Scalar) render it into interactive docs. Users browse endpoints, see schemas, "Try it out" with real requests, and download for Postman.

**Code generation.** From the spec, generate server stubs, client SDKs in any language (iOS Swift, frontend TypeScript, partner Python — all consistent), mock servers, and validators. Tools: OpenAPI Generator, Swagger Codegen, NSwag (.NET), oapi-codegen (Go), datamodel-code-generator (Python).

**Tooling ecosystem.** The largest of any API description format: doc viewers, API clients (Postman, Insomnia, Bruno), mock servers (Prism, Wiremock), linters (Spectral), contract testers (Schemathesis, Dredd), API gateways (Kong, AWS API Gateway, Apigee), IDE plugins.

**Consistent client experience.** Bugs in clients are bugs in the spec; one fix re-generates correct clients everywhere.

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

- **`info`** — title, version (the API's own; bump on meaningful change), contact.
- **`servers`** — one entry per environment; tools use these as base URLs for "Try it out" and codegen.
- **`tags`** — sidebar groupings in doc UIs.
- **`paths`** — the heart. Each operation has an `operationId` (codegen function name), `summary`, `parameters` (path/query/header/cookie), `requestBody`, `responses` (keyed by status code), `security`.
- **`components`** — reusable definitions referenced via `$ref`. Use heavily — repeating schemas leads to drift.
- **`securitySchemes`** — supports `http` (bearer/basic), `apiKey`, `oauth2`, OpenID Connect.

## Schema features (JSON Schema)

OpenAPI's schema language is **JSON Schema**:

- **Types**: `string`, `number`, `integer`, `boolean`, `array`, `object`, `null`.
- **String**: `minLength`, `maxLength`, `pattern`, `format` (`date`, `date-time`, `email`, `uuid`, `uri`).
- **Number**: `minimum`, `maximum`, `multipleOf`.
- **Array/object**: `minItems`, `uniqueItems`, `required`, `additionalProperties`.
- **Enums**: `enum: [foo, bar]`. **Composition**: `allOf`, `oneOf`, `anyOf`, `not`.
- **Defaults/examples**: `default`, `example`, `examples`.
- **`readOnly`** (response only), **`writeOnly`** (request only — passwords).

OpenAPI 3.1 supports JSON Schema 2020-12 fully; 3.0 supports a subset.

## API-first vs code-first

**Code-first**: write the API in code; generate the spec from annotations. **API-first**: write the spec first; generate stubs and SDKs.

**Code-first.** Frameworks like FastAPI generate the spec from route definitions and type hints:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="Bookstore API", version="1.0.0")

class Book(BaseModel):
    id: str; title: str; author: str; price: float

@app.get("/books/{book_id}", response_model=Book)
def get_book(book_id: str): ...
```

FastAPI publishes the spec at `/openapi.json` and Swagger UI at `/docs` automatically.

Pros: zero overhead; spec stays in sync. Cons: design constrained by what the framework can express; cross-team review of API design is harder.

**API-first.** Write the spec, generate server stubs, implement the logic, generate client SDKs, render docs.

Pros: API design is a separate, deliberate activity; non-engineers can review; backend and frontend work in parallel from day one (frontend uses mocks). Cons: more tooling; generated code can feel awkward; spec/implementation drift must be enforced via tests.

Many high-quality teams (Stripe, GitHub, Twilio) are API-first.

**Hybrid.** Code-first with strong CI guardrails: lint the generated spec; review schema changes; run contract tests in CI.

## Linting and contract testing

A team's API benefits from consistency. **Spectral** is the standard linter: rules like camelCase operation IDs, every operation has a `summary`, 4xx/5xx responses use the standard `Error` schema, lowercase path segments.

```bash
spectral lint api.yaml
```

Many teams maintain an internal style guide as a Spectral ruleset; every spec must pass before merge.

For contract testing — does the implementation match the spec? — **Schemathesis** and **Dredd** generate test cases from the spec and run them against the real API:

```bash
schemathesis run --base-url http://localhost:8000 api.yaml
```

The tool fuzzes inputs and verifies responses match. For internal microservices, **consumer-driven contract testing** (Pact) inverts the model: the consumer declares expectations; the provider verifies them.

## Versioning the spec

- **Bump `info.version`** for non-breaking additions.
- **Major version bumps** for breaking changes; deploy under a new prefix (`/v2/`); keep the old spec.
- **Mark deprecations** with `deprecated: true` on operations and parameters.

Diff tools (oasdiff, openapi-diff) compare two specs — automated changelog generation.

## Common mistakes

- **Inventing your own conventions** instead of following REST. Save your design energy for business logic.
- **Singular path segments** (`/book/123`). Plural everywhere.
- **`PUT` for partial updates.** Use `PATCH` for partial; `PUT` for full replacement.
- **Custom actions as bespoke verbs in the URL.** Use `POST /resource/{id}/action`.
- **Returning `404` for empty list responses.** `200` with `{ "data": [], "total": 0 }`.
- **Returning `200` for errors** with `{ "error": "..." }`. Match the status code to the envelope.
- **No sane defaults.** Forcing the client to send `page=1&limit=10` on every list call is hostile.
- **Inconsistent field names** (`description` here, `desc` there, `summary` somewhere else). Pick one, use it everywhere.
- **Abbreviations in field/param names.** `qty`, `org`, `dst`, `desc` — write them out.
- **Inconsistent error envelopes.** Pick one shape; stick to it.
- **Generating an OpenAPI spec but never publishing it.** Auto-publish on every deploy.
- **Spec doesn't match the code.** Validate in CI; use contract testing.
- **Schemas without constraints.** "Just a string" — but is it 1 character or 1 MB? Specify `minLength`, `maxLength`, `pattern`, `format`.
- **No reusable components.** Repeating schemas in 12 places guarantees drift. `$ref`, don't copy.
- **No examples.** Forces users to guess. Include realistic ones for every request and response.
- **200-only responses in the spec.** Real APIs return 4xx and 5xx; document them.
- **Hand-editing generated code, then re-generating.** Edits get lost.

## Exercises

1. Take a wireframe (yours, or from a public Figma) for a small CRUD app. Identify the resources. For each, list the actions a typical client needs. Sketch the routes (method + URL) for all of them, including any custom actions. Don't write any code.

2. Design the `GET /v1/books` endpoint completely: query parameters with defaults, response shape, pagination metadata, behavior when no books match the filters. Document it as a small markdown table or an OpenAPI fragment.

3. Take a small API (2–3 endpoints) you've written. Write the OpenAPI 3.1 spec by hand. Render with Swagger UI or Redoc. Compare with the actual code: what's missing, what's wrong?

4. Set up Spectral linting in CI for an existing OpenAPI spec. Use the built-in OpenAPI ruleset and add three custom rules (e.g., every operation has a summary; lowercase path segments; every 4xx response uses the Error schema). Make linting required before merge.

When ready, continue to [Part 27: Webhooks](./part-27-webhooks.md).
