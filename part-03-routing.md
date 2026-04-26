# Part 3: Routing

In the previous part we covered HTTP methods. Methods express **the *what*** of a request — your intent: fetch, create, update, delete. Routing expresses **the *where*** — which resource you want to perform that intent on.

Combine them and the server can map the request to a specific handler:

```
GET    /users         → returns an array of users
```

The **method** says "I want to fetch." The **route** says "from this resource." The server takes both, maps them to a handler, runs the business logic and database operations, and returns the data.

> **Routing, in one line: mapping a URL path (plus method) to server-side logic.**

## Method + route = unique key

When two requests hit the server with the same path but different methods, they go to different handlers. Look at these two:

```
GET   /api/books     → returns the list of books
POST  /api/books     → creates a new book and returns the updated list
```

Same route, different methods. The server reads the method first, then the route, **concatenates them as a unique key**, and dispatches to the matching handler. Two routes built this way will never clash — the method differentiates them.

That's the foundation. Everything else in this part is a variation.

## Static routes

The simplest kind. The path is a constant string with no variable parameters:

```
GET   /api/books
POST  /api/books
GET   /health
```

The path `/api/books` is fixed — it never changes from request to request, and the server always returns the same kind of response. That's why we call it static.

## Dynamic routes — path parameters

Dynamic routes have one or more **variable** segments. Example:

```
GET /api/users/123
GET /api/users/456
GET /api/users/789
```

All three want a single user, identified by ID. The server registers one route pattern that captures the variable part:

```
R.get("/api/users/:id", handler)
```

The `:id` part is a **path parameter** (sometimes called a route parameter). The convention — using a colon prefix to mark a dynamic segment — is the same across **Java, Python, Node.js, Go, Rust** and pretty much every other framework. Different frameworks use slightly different syntax (`{id}`, `:id`, `<id>`), but the idea is identical.

When `GET /api/users/123` comes in:

1. Method matches `GET`.
2. Path walks segment by segment: `/api` matches, `/users` matches, the next segment matches `:id` and **gets captured as `id = "123"`**.
3. The handler runs with `id` available, fetches the user, returns the data.

**Path parameters are always strings on the wire.** Even if it looks like a number or contains special characters, the server receives a string and converts it to the right type itself.

The reason we use dynamic routes is **semantic readability**. `GET /api/users/123` literally reads as "get me the data of the user with ID 123." That's the whole point of REST — human-readable URLs that express intent.

## Query parameters

GET requests don't have a body. So when you need to send extra information *with* a GET request — filters, sorting, pagination — where does it go?

You could try putting it in the path:

```
GET /api/search/some+value     ← technically possible, but breaks semantics
```

But path parameters serve a specific purpose: identifying a resource. `/api/users/123` means "the user with ID 123." A search term like `some+value` isn't identifying a resource — it's *refining a request*. Mixing the two breaks REST's semantic intent.

That's what **query parameters** are for — key-value pairs after a `?`:

```
GET /api/search?query=some+value
```

Multiple values use `&` as the separator: `?status=paid&limit=20&sort=desc`.

### Pagination — the canonical example

Most "list" endpoints are paginated:

```
GET /api/books

Response:
{
  "data": [/* up to 20 books */],
  "total": 100,
  "currentPage": 1,
  "totalPages": 5,
  "limit": 20
}
```

The server sends a chunk of data plus metadata (total count, current page, total pages, limit). The client uses that metadata to fetch the next page:

```
GET /api/books?page=2
```

Other typical query-parameter use cases:

- **Filtering** — `?status=paid&category=fiction`
- **Sorting** — `?sort=price&order=asc`
- **Searching** — `?query=harry+potter`

The rule: **path identifies the resource; query refines the request.**

## Nested routes

This isn't really a separate "type" of routing — it's a practice that falls out of REST semantics. Resources nest, and URLs reflect that nesting:

```
GET /api/users                            → list all users
GET /api/users/123                        → that one user
GET /api/users/123/posts                  → all posts by that user
GET /api/users/123/posts/456              → one specific post by that user
```

Each stop point is a different route in the server, mapped to a different handler returning a different shape of data:

- Stop after `/users` → list of users.
- Stop after `/users/123` → one user's details.
- Stop after `/users/123/posts` → that user's posts (could be a long list).
- Stop after `/users/123/posts/456` → a specific post belonging to that user.

You'll see nested routes everywhere once an API has even medium complexity.

## Route versioning and deprecation

A common practice on REST APIs:

```
GET /api/v1/products
GET /api/v2/products
```

The path includes a **version**. Why?

**Concrete example.** V1 returns:

```json
{ "data": [{ "id": 1, "name": "Book", "price": 10 }] }
```

A new requirement comes in — you started serving a web app, now you also need to serve a React Native / Android / Flutter app, and the response format needs to change (`name` becomes `title`):

```json
{ "data": [{ "id": 1, "title": "Book", "price": 10 }] }
```

You have two options:

1. **Change the whole route** — `/api/new-products`. Ugly, doesn't express intent.
2. **Add a version** — `/api/v2/products`. The intention is clear: "this is the second version of the same endpoint with a different response format."

### The deprecation workflow

Versioning gives you a stable workflow for breaking changes:

1. V1 keeps working.
2. You ship V2.
3. You announce V1 is deprecated and tell the frontend engineers (or external clients) when it'll be removed — giving them a **migration window**.
4. They migrate to V2 over that window.
5. Eventually you drop V1 entirely. **V2 effectively becomes the new V1.**

Your engineers and clients always have a window to migrate. Breaking changes never happen overnight.

## Catch-all route

When the client requests a path you don't have a handler for, the default behavior of most servers is a null/404 response with no body. That's not very friendly.

The fix is a **catch-all** — registered last, after every real route:

```
R.get("/*", notFoundHandler)
```

`/*` matches anything. By registration order, real routes are checked first; only requests that fail every other match fall through to the catch-all. The catch-all returns a friendly message:

```
HTTP/1.1 404 Not Found
Content-Type: application/json

{ "error": "Route not found", "path": "/api/v3/products" }
```

The client now knows what went wrong — much better than a silent null.

## Wrap-up

That's everything you need to recognize and reason about routing in any backend codebase:

- Method + path = unique key → handler.
- **Static** routes (constant path), **dynamic** routes (`:id`-style path parameters).
- **Query parameters** for refinement (filters, pagination, sorting).
- **Nested routes** for semantic resource hierarchies.
- **Versioning** for managing breaking changes with a deprecation workflow.
- **Catch-all** for friendly fallback.

You can drop into a backend codebase and find the routing layer immediately, regardless of language.

## Exercises

1. For an Instagram-like app, sketch the routes for: (a) viewing a user's profile, (b) listing a user's posts paginated 20 at a time, (c) viewing one specific post, (d) liking a post. For each, write the method, the full path with the right mix of path and query parameters, and one sentence on what the handler returns.

2. You're designing an endpoint to search products. The user can pass a keyword, filter by category and price range, sort by price (ascending or descending), and paginate. Write the URL for: keyword `phone`, category `electronics`, price 100–500, sorted by price ascending, page 2 with 20 results per page. Identify which parts are path parameters and which are query parameters, and justify why.

3. Your `/api/v1/orders` endpoint currently returns `{ "id": 1, "total": 100 }`. The mobile team needs the response to be `{ "id": 1, "amount": 100, "currency": "USD" }`. Walk through how you'd ship V2 without breaking existing V1 clients, and describe the deprecation workflow you'd announce — including what happens to V1 over time.

When you're comfortable, continue to [Part 4: Serialization and Deserialization](./part-04-serialization.md).
