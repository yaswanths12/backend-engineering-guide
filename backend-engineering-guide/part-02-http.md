# Part 2: HTTP — The Language of the Web

HTTP is the protocol browsers and servers use to communicate. It's used in 90% of codebases.

---

## Two core ideas

### Statelessness

**HTTP has no memory of past interactions.** Each request carries everything the server needs — headers, URL, method, body. After responding, the server forgets the request entirely.

This means **self-contained requests**: clients must include auth tokens or session IDs on *every* request, because the server won't remember from last time.

Benefits:

- **Simplicity** — no session state to store server-side.
- **Scalability** — any server can handle any request; no sticky sessions required.
- **Crash recovery** — no interaction state to restore after a crash.

> HTTP is stateless by design. Cookies, sessions, and tokens are layered on top to provide continuity for things like logins and shopping carts.

### Client-server model

There's always a **client** and a **server**:

- The **client** (browser, app, anything that initiates) builds the URL, headers, and body and sends the request.
- The **server** hosts resources and waits. When a request arrives, it processes it and responds.

> **HTTP communication is always initiated by the client.** The server only ever responds.

HTTPS is HTTP with TLS encryption on top — same principles, more secure.

---

## What HTTP rides on

HTTP requires a *reliable* transport. Of TCP and UDP, TCP is more reliable, so HTTP runs on TCP.

As backend engineers, we mostly deal with **Layer 7 — the application layer** of the OSI model. TCP handshakes, TLS encryption, packet routing — those are Layer 4 and below. Worth knowing they exist; not worth diving into here.

---

## Evolution of HTTP

| Version | Key changes |
|---|---|
| **HTTP/1.0** | Each request opened a new TCP connection — slow and wasteful. |
| **HTTP/1.1** | **Persistent connections** — one TCP connection reused for many requests. Chunked transfer, better caching. |
| **HTTP/2** | **Multiplexing** — multiple requests/responses on one connection. Binary framing, HPACK header compression, server push. |
| **HTTP/3** | Built on **QUIC** (over UDP). Faster setup, lower latency, no head-of-line blocking. |

---

## HTTP messages

A **request message** is what the client sends. A **response message** is what comes back.

**Request:**

```
POST /api/users HTTP/1.1                ← request method, resource URL, HTTP version
Host: api.example.com                   ← host (the server's domain)
User-Agent: curl/8.0.1                  ┐
Content-Type: application/json          │  headers
Content-Length: 51                      │
Authorization: Bearer eyJ...            ┘
                                        ← blank line: signals headers are over
{"name": "Aanya", "email": "a@b.com"}   ← request body
```

**Response:**

```
HTTP/1.1 201 Created                    ← HTTP version, status code
Date: Sun, 26 Apr 2026 10:15:42 GMT     ┐
Content-Type: application/json          │  response headers
Content-Length: 78                      │
Location: /api/users/42                 ┘
                                        ← blank line
{"id": 42, "name": "Aanya", "created": true}    ← response body
```

> `curl -v https://example.com` shows raw HTTP. Reading it is a debugging superpower.

---

## HTTP headers

Headers are **key-value metadata** sent with every request or response.

**Why a separate section?** Same reason a parcel has an address label on the outside rather than inside the box: intermediaries (proxies, caches, load balancers) need quick access to routing metadata without unpacking the payload. If the address were inside, every intermediary would have to open the package — which doesn't scale.

**Request headers** — client tells the server about itself and what it expects:

```
User-Agent: Mozilla/5.0 ...     ← client type (browser, Postman, mobile, server)
Authorization: Bearer eyJ...    ← credentials (e.g., JWT)
Accept: application/json        ← expected response content type
```

**General headers** — appear in both requests and responses; describe the message itself:

```
Date: Sun, 26 Apr 2026 10:15:42 GMT
Cache-Control: no-cache, max-age=60
Connection: keep-alive
```

**Representation headers** — describe the body:

```
Content-Type: application/json; charset=utf-8       ← media type
Content-Length: 1024                                ← size in bytes
Content-Encoding: gzip                              ← compression applied
ETag: "abc123"                                      ← unique identifier for caching
```

**Security headers** — instruct the browser to defend against attacks:

```
Strict-Transport-Security (HSTS)     → force HTTPS (prevents protocol downgrade)
Content-Security-Policy (CSP)        → restrict script/CSS/image sources (XSS defense)
X-Frame-Options: DENY                → block iframe embedding (clickjacking defense)
X-Content-Type-Options: nosniff      → trust Content-Type, don't sniff (MIME-sniffing defense)
Set-Cookie: ...; HttpOnly; Secure    → cookies inaccessible to JS, HTTPS-only
```

### Extensibility

HTTP is highly extensible because **headers can be added or customized without changing the underlying protocol:**

- `Strict-Transport-Security` forces HTTPS.
- Custom `X-Custom-Header` fields for application-specific needs.
- `Accept`, `Accept-Language`, `Accept-Encoding` for content negotiation.

### Remote control

Headers act like a **remote control on the server side** — the client sends instructions that influence how the server responds:

- `Accept: text/html` → server returns HTML; `Accept: application/json` → returns JSON.
- `Cache-Control` / `Expires` → server tells the client how long to cache.
- `Authorization` → influences access control decisions.

---

## HTTP methods

Methods define **the intent** of a request — not just which resource, but what to do with it.

- **GET** — fetch data. Must not modify anything.
- **POST** — create new data. Has a request body.
- **PATCH** — partial update. Selectively replaces or appends fields. Has a body.
- **PUT** — full replacement. The body completely replaces the existing resource.
- **DELETE** — remove a resource.

> **Thumb rule: always use PATCH unless you specifically need full replacement (PUT).**

### Idempotency

**Idempotent** = calling the method multiple times produces the same result as calling it once.

- **GET** — idempotent. Fetches data, changes nothing.
- **PUT** — idempotent. Full replacement; doing it twice ends in the same state.
- **DELETE** — idempotent. Resource can only be deleted once.
- **POST** — **not** idempotent. Submitting the same "create note" request twice creates two notes.

> Idempotency matters when networks fail. On a timeout, you can safely retry idempotent requests; retrying POST risks duplicate side effects.

---

## OPTIONS and CORS

### Same-origin policy

By default, browsers block a page at `example.com` from making requests to `api.another.com`. Without this, a malicious page could call your bank's API using your cookies.

**CORS** (Cross-Origin Resource Sharing) lets the server opt in: "this origin is allowed to call me."

### Simple request flow

1. Client sends the request; browser auto-adds the `Origin` header.
2. Method must be `GET`, `POST`, or `HEAD`.
3. Server checks its CORS policy; if allowed, includes `Access-Control-Allow-Origin` in the response.
4. Browser checks: does `Access-Control-Allow-Origin` match the origin (or `*`)? If yes → JS gets the response. If no → **browser blocks it**; JS sees a CORS error.

### Preflight flow

For requests that aren't "simple," the browser fires an `OPTIONS` request first to check what's allowed.

A preflight is triggered if **any one** of these is true:

1. Method is not `GET`/`POST`/`HEAD` (e.g., PUT, DELETE).
2. Request includes non-simple headers (`Authorization`, any `X-Custom-...`).
3. Content type is not `application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain` — **`application/json` triggers a preflight**.

Most modern API calls send JSON → most cross-origin calls go through a preflight.

**Preflight request:**

```
OPTIONS /api/users HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: Content-Type, Authorization
```

No body — just an inquiry: "Would you allow a PUT here, with these headers, from this origin?"

**Preflight response:**

```
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 86400
```

`Access-Control-Max-Age: 86400` tells the browser: skip preflight for this resource for the next 24 hours. If checks pass, the original request proceeds. If the server doesn't include the right headers, the request is blocked before it ever leaves the browser.

---

## Response status codes

Status codes let the client judge the outcome without parsing the body — and react accordingly (`401` → log out, `400` → ask user to fix the form). Standardized across all languages and frameworks — `200` means OK whether your server is Python, Go, Rust, or Ruby.

| Range | Meaning |
|---|---|
| **1xx** | Informational |
| **2xx** | Success |
| **3xx** | Redirection |
| **4xx** | Client errors |
| **5xx** | Server errors |

### 1xx

- `100 Continue` — server got headers; client can send the body. Used for large uploads.
- `101 Switching Protocols` — used when upgrading HTTP → WebSocket.

### 2xx

- `200 OK` — successful GET returning a resource.
- `201 Created` — POST that created a new resource.
- `204 No Content` — success, nothing to return. Used after DELETE and for CORS preflight responses.

### 3xx

- `301 Moved Permanently` — resource is at a new URL forever. **Example**: renaming `/user` → `/person`; returning `301` keeps backward compatibility for old clients.
- `302 Found` — temporary redirect. Clients should keep using the original URL.
- `304 Not Modified` — resource unchanged; client uses its cached copy (ETag flow).

### 4xx

- `400 Bad Request` — invalid or illogical data (e.g., expected number, got array; expected email, got phone number).
- `401 Unauthorized` — missing, expired, or invalid credentials (no JWT, expired JWT).
- `403 Forbidden` — authenticated but not allowed. **Example**: User A trying to delete a resource owned by User B.
- `404 Not Found` — resource doesn't exist (wrong URL, deleted resource).
- `405 Method Not Allowed` — wrong HTTP method on a valid URL. Often a frontend typo (PUT instead of PATCH).
- `409 Conflict` — request conflicts with current state. **Example**: creating a folder with a name that already exists.
- `429 Too Many Requests` — rate limited. **Example**: server allows 60 req/s per client; client exceeded that.

### 5xx

- `500 Internal Server Error` — unexpected exception, unhandled error. Don't leak details for security reasons.
- `501 Not Implemented` — functionality not yet supported, but planned.
- `502 Bad Gateway` — proxy/load balancer got an invalid response from the upstream server.
- `503 Service Unavailable` — temporarily down (high traffic, maintenance).
- `504 Gateway Timeout` — proxy/load balancer timed out waiting for upstream.

---

## HTTP caching

Caching stores response copies for reuse — reducing load time, bandwidth, and server load.

**Server sends on the initial response:**

- `Cache-Control: max-age=10` — cache for up to 10 seconds.
- `ETag: "3141"` — unique identifier for this version (usually a body hash).
- `Last-Modified: <timestamp>` — when the resource last changed.

**Client sends on follow-up requests:**

- `If-None-Match: "3141"` — the cached ETag.
- `If-Modified-Since: <timestamp>` — the cached timestamp.

If unchanged → `304 Not Modified` with no body; client uses its cache. If changed → `200` with new content and a new ETag; client updates its cache.

> **Real-world caveat:** Managing ETags manually is error-prone — forget to update one and clients serve stale data. Libraries like **react-query** push caching logic to the client, giving it full control over when to refetch. Often the better choice for modern apps. For simple use cases, HTTP caching is still a good option.

---

## Content negotiation

The mechanism by which client and server agree on the best format. The client signals preferences; the server picks the best match it can serve.

| Type | Client header | Example values |
|---|---|---|
| **Media type** | `Accept` | `application/json`, `application/xml`, `text/html` |
| **Language** | `Accept-Language` | `en-US`, `es-ES`, `fr-FR` |
| **Encoding** | `Accept-Encoding` | `gzip`, `deflate`, `br` |

Change `Accept-Language: en` to `Accept-Language: es` and the server returns Spanish. Change `Accept: application/xml` and you get XML instead of JSON.

---

## HTTP compression

Falls under content negotiation. The client signals support via `Accept-Encoding: gzip, deflate, br`; the server picks one and responds with `Content-Encoding: gzip`.

**Concrete impact** — a response with 11,000 entries:

- Without compression: **26 MB**
- With gzip: **3.8 MB**

For text-heavy responses (JSON, HTML, JS, CSS), compression is a 3–10× reduction. Reverse proxies (Nginx) usually handle it transparently.

---

## Persistent connections and keep-alive

HTTP/1.0 opened and closed a TCP connection for every request — slow and wasteful. HTTP/1.1 introduced **persistent connections**: one TCP connection reused for many request/response cycles.

- Persistent connections are **the default in HTTP/1.1**. No configuration needed.
- `Connection: keep-alive` — explicit, sometimes with a timeout or max-request count.
- `Connection: close` — closes after the response (HTTP/1.0 default; can still be enforced).

---

## Multipart data and chunked transfer

### Multipart (file uploads)

JSON isn't suitable for binary data. File uploads use `Content-Type: multipart/form-data`, sending binary data **in parts**:

```
POST /upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryABC123
Content-Length: 102400

------WebKitFormBoundaryABC123
Content-Disposition: form-data; name="file"; filename="photo.jpg"
Content-Type: image/jpeg

<binary data of photo.jpg>
------WebKitFormBoundaryABC123--
```

The **`boundary`** string delimits parts. The server uses it to know where one part ends and the next begins.

### Chunked transfer (streaming responses)

For large responses (long files, streaming APIs, server-sent events), the server doesn't send everything at once. The browser reads and appends chunks as they arrive.

```
Content-Type: text/event-stream
Connection: keep-alive
```

The connection stays alive while the server keeps sending chunks; the client appends each one and reconstructs the full payload.

---

## SSL, TLS, and HTTPS

- **SSL** — the original protocol for encrypting client↔server communication. **Outdated, replaced by TLS** due to security vulnerabilities.
- **TLS** — modern secure transport. Encrypts data in transit; uses certificates to authenticate the server, preventing eavesdropping and tampering. Current recommended version: **TLS 1.3**.
- **HTTPS** — HTTP + TLS. All traffic between browser and server is encrypted.

You won't configure these directly as a backend engineer — reverse proxies handle TLS termination.

---

## Exercises

**1. Raw HTTP with curl** — Run `curl -v -H 'Accept: application/json' https://api.github.com/users/torvalds`. Identify: the request method + URL + version, three request headers, the status line, three response headers, and the body. Then rerun with `--compressed` and explain what changed (look at `Content-Encoding`).

**2. CORS preflight walkthrough** — A frontend at `https://app.example.com` calls `https://api.example.com` via `fetch` with a JSON body and `Authorization: Bearer ...`. Walk through which preflight conditions are triggered, what `OPTIONS` request the browser sends, and exactly which response headers the API must return for the call to succeed.

**3. Status code scenarios** — Pick three codes each from `2xx`, `4xx`, and `5xx`. For each: write a concrete scenario where you'd return it (different from the examples above), then explain what the client should do in response.

When you can do all three without referring back, head to [Part 3: Routing](./part-03-routing.md).
