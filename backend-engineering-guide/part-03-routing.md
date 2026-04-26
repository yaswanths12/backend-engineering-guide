# Part 3: Routing

**Routing** maps a URL path (plus HTTP method) to server-side logic.

HTTP methods express **the *what*** — intent: fetch, create, update, delete. Routes express **the *where*** — which resource. Together they form a unique dispatch key:

```
GET    /users         → returns an array of users
```

The server reads method + path, dispatches to the matching handler, runs business logic, returns data.

---

## Method + route = unique key

Same path, different methods → different handlers:

```
GET   /api/books     → returns the list of books
POST  /api/books     → creates a new book and returns the updated list
```

The server **concatenates method + route as a unique key** and dispatches to the matching handler. Two routes built this way never clash — the method differentiates them.

---

## Static routes

The path is a constant string — no variable segments:

```
GET   /api/books
POST  /api/books
GET   /health
```

`/api/books` never changes from request to request; always returns the same kind of response.

---

## Dynamic routes — path parameters

Dynamic routes have one or more **variable** segments:

```
GET /api/users/123
GET /api/users/456
GET /api/users/789
```

One route pattern captures all three:

```
R.get("/api/users/:id", handler)
```

`:id` is a **path parameter**. The colon-prefix convention is used across Java, Python, Node.js, Go, Rust — different frameworks may write `{id}` or `<id>`, but the idea is identical.

When `GET /api/users/123` arrives:

1. Method matches `GET`.
2. Path walks segment by segment: `/api` ✓, `/users` ✓, next segment captures `id = "123"`.
3. Handler runs with `id` available, fetches user, returns data.

> **Path parameters are always strings on the wire.** Even if it looks like a number, the server receives a string and converts to the right type itself.

Semantic readability is the point: `GET /api/users/123` literally reads as "get the user with ID 123." That's REST.

---

## Query parameters

GET requests have no body. Extra information — filters, sorting, pagination — goes in **query parameters**: key-value pairs after `?`:

```
GET /api/search?query=some+value
```

Multiple values use `&` as the separator: `?status=paid&limit=20&sort=desc`.

> **The rule: path identifies the resource; query parameters refine the request.** A search term isn't identifying a resource — it's filtering. Putting it in the path breaks REST semantics.

### Pagination — the canonical example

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

Other common query parameter uses:

- **Filtering** — `?status=paid&category=fiction`
- **Sorting** — `?sort=price&order=asc`
- **Searching** — `?query=harry+potter`

---

## Nested routes

Resources nest; URLs reflect that nesting:

```
GET /api/users                            → list all users
GET /api/users/123                        → that one user
GET /api/users/123/posts                  → all posts by that user
GET /api/users/123/posts/456              → one specific post by that user
```

Each stop point is a separate route, a separate handler, a different shape of data:

- Stop after `/users` → list of users.
- Stop after `/users/123` → one user's details.
- Stop after `/users/123/posts` → that user's posts.
- Stop after `/users/123/posts/456` → a specific post belonging to that user.

---

## Route versioning and deprecation

A common practice on REST APIs:

```
GET /api/v1/products
GET /api/v2/products
```

**Why version?** V1 returns:

```json
{ "data": [{ "id": 1, "name": "Book", "price": 10 }] }
```

A new client (React Native / Android / Flutter) needs a different shape (`name` → `title`):

```json
{ "data": [{ "id": 1, "title": "Book", "price": 10 }] }
```

Options: rename the route (`/api/new-products`) — ugly and non-semantic — or add a version. `/api/v2/products` clearly signals "second version of this endpoint, different response format."

### Deprecation workflow

1. V1 keeps working.
2. Ship V2.
3. Announce V1 is deprecated; give clients a **migration window**.
4. Clients migrate to V2 over that window.
5. Drop V1 — V2 effectively becomes the new default.

> Breaking changes never happen overnight. Clients always have a window to migrate.

---

## Catch-all route

When no route matches, default server behavior is a silent null/404 with no body.

The fix: a **catch-all** registered last, after every real route:

```
R.get("/*", notFoundHandler)
```

`/*` matches anything. By registration order, real routes are checked first; only unmatched requests fall through. The catch-all returns a friendly response:

```
HTTP/1.1 404 Not Found
Content-Type: application/json

{ "error": "Route not found", "path": "/api/v3/products" }
```

The client now knows what went wrong — much better than a silent null.

---

## Exercises

**1. Instagram-like route design** — For: (a) viewing a user's profile, (b) listing a user's posts paginated 20 at a time, (c) viewing one specific post, (d) liking a post — write the method, full path (with correct path vs query params), and one sentence on what the handler returns.

**2. Product search URL** — Design the URL for: keyword `phone`, category `electronics`, price 100–500, sorted by price ascending, page 2, 20 results per page. Identify which parts are path parameters vs query parameters and justify why.

**3. V1 → V2 migration** — `/api/v1/orders` returns `{ "id": 1, "total": 100 }`. The mobile team needs `{ "id": 1, "amount": 100, "currency": "USD" }`. Walk through shipping V2 without breaking existing V1 clients and describe the full deprecation workflow — including what eventually happens to V1.

When you're comfortable, continue to [Part 4: Serialization and Deserialization](./part-04-serialization.md).
