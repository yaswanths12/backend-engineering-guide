# Part 2: HTTP — The Language of the Web

The backend territory is huge. We'll cover only what's used in 90% of codebases. HTTP is the medium browsers use to talk to servers — to send data and receive data — and it's by far the most-used protocol clients and servers use to communicate.

## The two ideas at the heart of HTTP

### 1. Statelessness

HTTP has **no memory of past interactions.** Each request carries all the information the server needs to process it (headers, URL, method, body). After the server responds, it forgets about the request. The next request from the same client is treated as a brand-new, unrelated event.

This means **self-contained requests** — every request must include things like authentication tokens or session IDs, because the server won't remember from last time. To access your profile, the client has to provide credentials (cookies or tokens) on *every* request.

Benefits:

- **Simplicity** — the server doesn't need to store session info, which would otherwise add resources and complexity.
- **Scalability** — easy to distribute requests across many servers because no single server has to keep track of a session.
- **Crash recovery** — if a server crashes, no client interaction state needs to be restored.

Because HTTP is stateless, developers add state-management techniques on top — cookies, sessions, tokens — to maintain continuity for things like logins or shopping carts. We'll cover those later in the series.

### 2. Client-server model

There's always a **client** and a **server**:

- The **client** (browser, app, anything that initiates) builds the URL, headers, and body and sends the request.
- The **server** hosts resources (websites, APIs, files) and waits for incoming requests. When one arrives, it processes it and sends back the appropriate response.

The thing to remember: **HTTP communication is always initiated by the client.** The server only ever responds.

For this whole discussion, treat HTTP and HTTPS as interchangeable. HTTPS, oversimplified, is just a more secure HTTP — same underlying principles, with encryption and certificates added on top.

## What HTTP rides on

For client and server to talk, they need a transport mechanism. HTTP doesn't strictly require a connection-based protocol — it just requires a *reliable* one that doesn't lose messages silently. Of the two most common transport protocols (TCP and UDP), TCP is more reliable, so HTTP relies on TCP.

You'll often hear about the **OSI model** when people talk about networks. As backend engineers, we mostly deal with **Layer 7 — the application layer**. The TCP three-way handshake, TLS encryption, packet routing — those are Layer 4 and below, and they're network-engineering rabbit holes. Good to know they exist; not worth diving into here. (If you're curious, look up "TCP three-way handshake" separately.)

## Evolution of HTTP

| Version | Key changes |
|---|---|
| **HTTP/1.0** | Each request opened a new connection. Establishing/closing TCP for every request was slow and wasteful. |
| **HTTP/1.1** | **Persistent connections** — one TCP connection reused for many requests. Added chunked transfer encoding and better caching. |
| **HTTP/2** | **Multiplexing** — multiple requests/responses over a single connection. Binary framing instead of text. Header compression (HPACK). Server push. |
| **HTTP/3** | Built on **QUIC** (a transport protocol over UDP) instead of TCP. Faster connection setup, lower latency, better packet-loss handling, no head-of-line blocking (still a problem in HTTP/2). |

The thing to remember from all this: client and server establish some kind of network connection, then messages get sent and received. That's enough.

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
{"name": "Aanya", "email": "a@b.com"}   ← request body (info client sends to server)
```

**Response:**

```
HTTP/1.1 201 Created                    ← HTTP version, status code (numeric + name)
Date: Sun, 26 Apr 2026 10:15:42 GMT     ┐
Content-Type: application/json          │  response headers
Content-Length: 78                      │
Location: /api/users/42                 ┘
                                        ← blank line
{"id": 42, "name": "Aanya", "created": true}    ← response body
```

To see this for yourself: `curl -v https://example.com`. Reading raw HTTP is a debugging superpower.

## Why do we need HTTP headers?

Headers are **key-value pairs** of metadata sent with the request or response. The obvious question: why do we need a separate section for them? Why not put everything in the URL or the body?

**Real-life parcel analogy.** When you send a parcel, you write the recipient's address, phone number, PIN code, and other details **on top** of the package — not inside it. Why? Because the people transporting the parcel through different modes need quick access to that metadata to route it correctly. If the address were inside, every intermediary would have to open the package — which doesn't make sense, and would be repeated again and again as the parcel changes hands.

HTTP headers are the same: a quick way to attach metadata about the message that intermediaries (proxies, browsers, caches) and the server can read without parsing the body.

## Types of HTTP headers

Headers fall into four categories.

**Request headers** — sent by the client to tell the server about the request, the client, and what it expects back:

```
User-Agent: Mozilla/5.0 ...     ← what kind of client (browser, Postman, mobile, server)
Authorization: Bearer eyJ...    ← credentials (e.g., JWT)
Accept: application/json        ← what content type the client expects
```

**General headers** — appear in both requests and responses; metadata about the message itself:

```
Date: Sun, 26 Apr 2026 10:15:42 GMT
Cache-Control: no-cache, max-age=60
Connection: keep-alive
```

**Representation headers** — describe the body of the message (request body or response body):

```
Content-Type: application/json; charset=utf-8       ← media type of the body
Content-Length: 1024                                ← size in bytes
Content-Encoding: gzip                              ← compression applied (gzip, deflate)
ETag: "abc123"                                      ← unique identifier (often a hash) — used for caching
```

**Security headers** — control browser behavior to prevent attacks:

```
Strict-Transport-Security (HSTS)     → only ever talk over HTTPS (prevents protocol downgrade)
Content-Security-Policy (CSP)        → restricts where scripts/CSS/images can load from (XSS defense)
X-Frame-Options: DENY                → can't be embedded in an iframe (clickjacking defense)
X-Content-Type-Options: nosniff      → don't guess MIME type, trust Content-Type (MIME-sniffing defense)
Set-Cookie: ...; HttpOnly; Secure    → cookies inaccessible to JS, only sent over HTTPS
```

## Two ideas about HTTP headers

### Extensibility

HTTP is highly extensible because **headers can be added or customized without changing the underlying protocol.** Just by adding a piece of metadata, the whole flow can change. Examples:

- **Security enhancements** — `Strict-Transport-Security` forces HTTPS.
- **Custom headers** — developers can create `X-Custom-Header` for application-specific use cases.
- **Content negotiation** — `Accept`, `Accept-Language`, `Accept-Encoding` let the server serve different versions.

### Remote control

HTTP headers act like a **remote control on the server side.** The client sends instructions or preferences that influence how the server responds:

- **Content negotiation** — client says "I want HTML" via `Accept: text/html` and the server returns HTML; or `application/json` and gets JSON.
- **Caching** — server uses `Cache-Control` or `Expires` to tell the client how long to cache a resource.
- **Authentication** — client uses `Authorization` to identify itself, influencing access control decisions.

## HTTP methods

Methods represent **different kinds of actions** the client can request. Instead of every request doing the same thing, methods define **the intent** of the interaction. *Intent* is the keyword.

- **GET** — fetch data from the server. Should not modify anything.
- **POST** — create new data. Has a request body (you need to send the new data somehow).
- **PATCH** — update data. Selective replacement / append. Has a body.
- **PUT** — also update, but the body **completely replaces** the previous instance.
- **DELETE** — remove a resource.

PATCH vs PUT is where developers most often go against the semantics. **Thumb rule: always use PATCH unless you have a specific use case for PUT** (full replacement).

## Idempotent vs non-idempotent

**Idempotent** = calling the method multiple times produces the same result as calling it once.

- **GET** — idempotent. Just fetches data; doesn't change anything.
- **PUT** — idempotent. Completely replaces the resource, so doing it twice ends in the same state.
- **DELETE** — idempotent. The resource can only be deleted once; subsequent deletes don't change the state further.
- **POST** — **not** idempotent. Submitting the same "create note" request twice creates two notes.

Idempotency matters because networks fail. When a request times out, you don't know if the server got it. You can safely retry idempotent requests; you can't safely retry POST without risking duplicate side effects.

## OPTIONS method and the CORS workflow

You won't use OPTIONS directly — you'll see it in the browser's Network tab as **preflight requests** that are part of the CORS flow.

### Same-origin policy

By default, browsers enforce the **same-origin policy**: a web page on `example.com` cannot make requests to a different domain like `api.another.com`. This is a security mechanism — without it, a malicious page could secretly call your bank API using your cookies.

**CORS** (Cross-Origin Resource Sharing) is the mechanism by which the server can opt in and tell the browser "this other origin is allowed to call me."

### Two flows

**Simple request flow:**

1. Client sends a request. Browser auto-adds the `Origin` header.
2. Method must be `GET`, `POST`, or `HEAD`.
3. Server checks the origin against its CORS policy. If allowed, includes `Access-Control-Allow-Origin` in the response (matching the client's origin, or `*` for "allow all").
4. Browser checks: does the response have `Access-Control-Allow-Origin` matching our origin (or `*`)? If yes → JS gets the response. If no → the response is **blocked** by the browser, JS sees a CORS error in the console / Network tab.

**Preflight request flow** — when the request doesn't qualify as simple, the browser fires an `OPTIONS` request *before* the real one to check what's allowed.

The browser triggers a preflight if **any one** of these three conditions is true:

1. **Method is not GET/POST/HEAD** (e.g., PUT, DELETE).
2. **Request includes non-simple headers** — anything outside the small list of standard ones. `Authorization` and any `X-Custom-...` count.
3. **Content type is not** `application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain` — meaning **`application/json` triggers a preflight**.

Most modern apps send JSON, so most cross-origin API calls go through a preflight.

A preflight looks like this:

```
OPTIONS /api/users HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: Content-Type, Authorization
```

No body — it's just an inquiry: "Would you allow a PUT here, with these headers, from this origin?"

If the server handles CORS, it responds:

```
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 86400
```

`Access-Control-Max-Age` tells the browser **don't make any more preflight requests for this resource for the next 24 hours** — saves bandwidth on both sides. If the browser's checks pass, the original request goes through. If the server doesn't include the right headers, the request is blocked before it ever leaves the browser.

## Response status codes

A status code communicates the result of a request in a standardized way. The client can judge the outcome at a glance — without parsing the body — and react accordingly. For example, on a `401`, the client can log the user out and redirect to login. On a `400`, it can ask the user to fix the form and resubmit.

Standardization matters: it doesn't matter whether your server is in Python, Go, Rust, JavaScript, or Ruby — `200` means OK and `201` means created across all of them.

Three-digit codes, grouped by first digit:

- **1xx** — informational
- **2xx** — success
- **3xx** — redirection
- **4xx** — client errors
- **5xx** — server errors

### 1xx

- `100 Continue` — server got the headers; client can send the body. Used in large uploads.
- `101 Switching Protocols` — used when upgrading from HTTP to WebSocket.

### 2xx

- `200 OK` — most common. Successful GET returning a resource.
- `201 Created` — POST that created a new resource (e.g., form submission).
- `204 No Content` — succeeded, nothing to return. Used for CORS preflight responses and after a DELETE.

### 3xx

- `301 Moved Permanently` — resource is now at a new URL forever. **Example**: you renamed a route from `/user` to `/person`. Returning `301` from `/user` → `/person` keeps backwards compatibility for old clients.
- `302 Found` — temporary redirect. **Example**: running a campaign for a few hours where `/home` should redirect to `/campaign`. Clients should keep using the original URL going forward.
- `304 Not Modified` — used in caching with ETags. Resource hasn't changed; client should use its cached copy.

### 4xx (the codes you'll deal with most)

- `400 Bad Request` — invalid or illogical data. **Example**: you expected a number, the client sent an array; or you expected an email and got a phone number.
- `401 Unauthorized` — missing, expired, or invalid credentials (e.g., no JWT, expired JWT).
- `403 Forbidden` — authenticated but not allowed. **Example**: User A trying to delete a resource owned by User B.
- `404 Not Found` — resource doesn't exist (wrong URL, deleted resource).
- `405 Method Not Allowed` — wrong HTTP method on a valid URL. Often a frontend typo (PUT instead of PATCH, etc.).
- `409 Conflict` — request conflicts with current state. **Example**: trying to create a folder with a name that already exists.
- `429 Too Many Requests` — rate-limited. **Example**: server allows 60 requests/second per client; the client exceeded that.

### 5xx

- `500 Internal Server Error` — unexpected exception, unhandled error. Don't leak details for security reasons.
- `501 Not Implemented` — the server doesn't yet support this method/functionality, but plans to.
- `502 Bad Gateway` — used by proxies and load balancers (Nginx) when the upstream server returned an invalid response.
- `503 Service Unavailable` — temporarily down (high traffic, maintenance).
- `504 Gateway Timeout` — proxy/load balancer didn't get a response from the upstream server in time.

That's all the response codes you need for 95% of cases.

## HTTP caching

Caching stores copies of responses for reuse — reducing load time, bandwidth, and server load. If the data hasn't changed, the client can just reuse what it already has.

Three headers do most of the work:

**On the initial response, the server sends:**

- `Cache-Control: max-age=10` — cache this for at most 10 seconds.
- `ETag: "3141"` — a unique identifier for this version of the resource (usually a hash of the response body).
- `Last-Modified: <timestamp>` — when the resource was last changed.

**On a follow-up request, the client sends:**

- `If-None-Match: "3141"` — the ETag it has cached.
- `If-Modified-Since: <timestamp>` — the timestamp it has cached.

The client is saying: *"If the ETag still matches, or the resource hasn't been modified since this time, send me a `304`. Otherwise send me the new resource."*

If unchanged, the server responds `304 Not Modified` with no body. The client uses its cached copy. If the resource changed, the server responds `200` with a new ETag — and the client updates its cache.

**A caveat from the real world.** In production, HTTP caching gets complicated because the server has to manually manage every ETag — and if you ever forget to update one after a change, clients keep using the stale cached version. Modern alternatives like **react-query** push the caching logic to the client, where it has full control over when to use the cached value vs refetch, at what interval. For many apps, that's a better solution than HTTP caching alone. But if your use case is simple, HTTP caching is still a good option.

## Content negotiation

The mechanism by which client and server agree on the best format. The client signals preferences; the server picks the best match it can serve.

Three types:

| Type | Client header | Example values |
|---|---|---|
| **Media type** | `Accept` | `application/json`, `application/xml`, `text/html` |
| **Language** | `Accept-Language` | `en-US`, `es-ES`, `fr-FR` |
| **Encoding** | `Accept-Encoding` | `gzip`, `deflate`, `br` |

Change `Accept-Language: en` to `Accept-Language: es` and the server can return Spanish instead of English. Change `Accept: application/xml` and you get XML instead of JSON.

## HTTP compression

Falls under content negotiation. The client says "I support gzip" via `Accept-Encoding: gzip, deflate, br`; the server picks one and responds with `Content-Encoding: gzip`.

**Concrete impact.** A response with 11,000 entries:

- With gzip: **3.8 MB**
- Without compression: **26 MB**

That's the cost of bandwidth multiplied by every client. For text-heavy responses (JSON, HTML, JS, CSS), compression is a 3–10× reduction. Reverse proxies (Nginx) usually handle it transparently.

## Persistent connections and keep-alive

HTTP/1.0 opened and closed a TCP connection for every request — slow and wasteful. HTTP/1.1 introduced **persistent connections**: one TCP connection stays open and is reused for many request/response cycles.

- In HTTP/1.1, persistent connections are **the default**. You don't have to do anything.
- `Connection: keep-alive` can be sent explicitly, sometimes with a timeout or max number of requests.
- `Connection: close` closes the connection after the response (HTTP/1.0 default, can still be enforced).

You usually won't tweak these — defaults work fine.

## Multipart data and chunked transfer

Two ways to handle large payloads.

### Multipart (large requests / file uploads)

When the client uploads files, JSON isn't a good fit. We use `Content-Type: multipart/form-data`. Binary data is transferred to the server **in parts** — that's why it's called multipart.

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

The **`boundary`** parameter defines the delimiter between parts. The server uses that string to know where one part ends and the next begins. Whenever you transfer a large file from client to server, you use a multipart request.

### Chunked transfer (large responses / streaming)

When the server sends a large response (a long text file, a streaming API, server-sent events), it doesn't send everything in one shot. The browser reads chunks as they arrive and appends them.

The response headers that enable this:

```
Content-Type: text/event-stream
Connection: keep-alive
```

The connection stays alive while the server keeps sending chunks; the client appends each one and reconstructs the full payload.

## SSL, TLS, and HTTPS

You don't explicitly work with these as a backend engineer, but it's good to know what they are.

- **SSL** — the original protocol for securing client↔server communication. Encrypts sensitive data (passwords, credit cards) so attackers can't intercept it. **Outdated and replaced by TLS** due to security vulnerabilities.
- **TLS** — modern, secure version of SSL. Encrypts data in transit. Uses **certificates** to authenticate the server, preventing eavesdropping and tampering. Current recommended version is **TLS 1.3**.
- **HTTPS** — HTTP plus the security features TLS provides. When you visit a site over HTTPS, TLS encrypts the communication between your browser and the server.

That's enough to work at the application level.

## Wrap-up

That's a lot. You'll want to rewatch sections to internalize them. There's plenty more to read on HTTP, TLS, or TCP if you want — but if you've internalized this much and you can visualize the whole flow of components we covered, you're good to go. You'll be able to debug most things now that you understand what's happening behind the scenes.

## Exercises

1. Run `curl -v -H 'Accept: application/json' https://api.github.com/users/torvalds`. Identify in the output: the request method + URL + version, three different request headers, the status line, three different response headers, and the body. Then run again with `--compressed` and explain what changed (look at `Content-Encoding`).

2. You have a frontend at `https://app.example.com` calling an API at `https://api.example.com` using `fetch` with a JSON body and an `Authorization: Bearer ...` header. Walk through which of the three preflight conditions are triggered, what `OPTIONS` request the browser sends, and exactly which response headers the API must return for the call to succeed.

3. Pick three status codes from each of `2xx`, `4xx`, and `5xx`. For each one, write a one-sentence concrete scenario where you'd return it from your server (different from the examples in this chapter). Then explain what the *client* should do in response to each.

When you can do all three of these without referring back, head to [Part 3: Routing](./part-03-routing.md).
