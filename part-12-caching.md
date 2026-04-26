# Part 12: Caching

A well-placed cache turns an 800 ms request into 8 ms. A bad cache serves stale data, leaks private info across users, or hides bugs that only surface when the cache is cold.

## What caching is

In one sentence: **caching is a mechanism that reduces the time and effort it takes to do some piece of work.**

More technically: a cache holds a *subset* of some primary data — chosen by usage frequency, recency, and predicted future access — in a location that's faster and cheaper to read from than the source.

It exploits two properties:

- **Temporal locality** — data accessed once is likely accessed again soon.
- **Spatial locality** — data near accessed data is likely accessed too.

A cache is **a hint, not a source of truth**. If it disappears, the system must still work — slower, but correct. **Caches are derivable from the source of truth, never the other way around.**

### When to cache — the two patterns

After enough examples, every caching decision boils down to one of two situations:

1. **The computation is expensive** — heavy SQL aggregations, ML inference, compiled queries, ranking algorithms. You don't want to redo it for every request.
2. **The data transfer is large** — multi-MB images, video files, full HTML pages. You don't want to send the same bytes from your origin to every user.

If a workload doesn't fit one of those two, caching probably isn't the right tool.

## Three real-world examples

A short tour to ground the intuition. Notice the same two patterns surfacing in different layers.

### Google Search — caching expensive computation

A search query like *"weather in Mumbai today"* triggers a complex pipeline: crawl, index, rank billions of pages. Compute-intensive, GPU-heavy, slow on the order of seconds.

The same query is typed millions of times a day. Without caching, Google's servers would re-run that pipeline for every one of them — unsustainable.

So Google uses a **distributed in-memory cache** spread across the world. On a cache hit, the result is returned instantly. On a miss, the full pipeline runs once and the result is cached for future queries. Most popular queries become hits within seconds of the first request.

The pattern: **expensive computation, repeated frequently** → cache the result.

### Netflix — caching large data near the user

Netflix delivers terabytes of video to millions of users globally. Streaming all of it from a single origin in the US would buffer for users in Asia, melt the origin servers, and waste bandwidth on every play.

The solution is a **CDN (Content Delivery Network)** with **edge servers** placed at strategic locations worldwide. The actual movies live on origin servers in a few US data centers, but the ones a region is most likely to watch are pushed out to edge nodes closer to that region. Watch from Mumbai → served from a Mumbai edge node, not the US.

Netflix doesn't cache *every* movie at *every* edge — that would defeat the cost savings. Instead, ML models analyze regional viewing patterns and decide which subset belongs at each edge.

The pattern: **large data, geographically dispersed audience** → cache near the user.

### Twitter / X Trending — caching periodic heavy computation

The "Trending" panel is computed by analyzing billions of tweets in real time, identifying emerging topics with ML — heavy GPU work on TBs of data.

If Twitter recomputed trends on every request, the system would collapse. But trends don't change second-to-second; an election or a sports final stays trending for hours or days.

So Twitter computes trends every few minutes and stores the result in an in-memory cache (Redis or similar). When you open the app, the panel comes from cache — instant. The expensive computation happens once per period, not once per user.

The pattern: **expensive computation that produces slowly-changing results** → cache with a sensible refresh interval.

## Cache vs database

| Property | Database | Cache |
|---|---|---|
| Source of truth | Yes | No |
| Durable | Yes | No |
| Optimized for | Correctness, durability | Speed of common reads |
| Invalidation | Not your problem | Entirely your problem |
| Cost per read | Higher | Lower |

Database = library. Cache = the desk where you keep today's three books. If the desk burns, go back to the library. If the library burns, you have a much bigger problem.

## Three layers of caching

For a backend engineer, caches show up at three layers:

1. **Network level** — CDN edges, DNS resolvers. Closer-to-user storage that reduces round trips and origin load.
2. **Hardware level** — CPU caches (L1/L2/L3), RAM. The physical foundation that makes "in-memory" databases fast.
3. **Software level** — Redis, Memcached, in-process caches. What you'll actually configure and code against. (These run on hardware-level memory, but you interact with them through a library.)

The rest of this chapter walks through each.

## Network-level caching — CDNs

A CDN keeps copies of your content on servers physically close to your users.

```
                      ┌──────────────────────────────┐
                      │  Origin servers (e.g., US)   │
                      │  authoritative content       │
                      └──────────────┬───────────────┘
                                     │ on cache miss
              ┌──────────────────────┼──────────────────────┐
              ▼                      ▼                      ▼
      ┌────────────────┐    ┌────────────────┐    ┌────────────────┐
      │ PoP — Mumbai   │    │ PoP — Frankfurt│    │ PoP — São Paulo│
      │ edge nodes     │    │ edge nodes     │    │ edge nodes     │
      └────────┬───────┘    └────────┬───────┘    └────────┬───────┘
               ▼                     ▼                     ▼
           users in              users in               users in
           South Asia           Europe                 South America
```

Some terminology:

- **Edge node / edge server** — a single CDN server in a region.
- **PoP (Point of Presence)** — a collection of edge nodes in a particular metropolitan area, peered with local ISPs.
- **Origin** — your authoritative server where the source-of-truth content lives.

### How a request flows

1. The user types a URL — say `cdn.example.com/movie.mp4`.
2. The browser sends a **DNS query** to resolve `cdn.example.com`.
3. The CDN's DNS responds with the IP of the nearest PoP (based on the user's geographic location, network conditions, and current load).
4. The user's request goes to that PoP's edge node.
5. The edge checks its local cache:
   - **Hit** → serve from cache. Done in milliseconds.
   - **Miss** → fetch from origin, store in cache (with a TTL), serve to user.
6. The next request from any user in the region for the same content gets the cached copy — no origin round-trip.

CDNs decide *what* to cache via TTL headers (`Cache-Control: max-age=3600`) and explicit purge APIs. They decide *what to push proactively* using analytics — Netflix, for example, ships the next likely episodes of a popular show to regional edges before viewers ask.

CDNs handle more than video: web pages, static assets (JS, CSS, images, fonts), API responses, even dynamic content with edge compute (Cloudflare Workers, AWS Lambda@Edge). When you deploy a frontend to Vercel or Netlify, every static file goes through their CDN automatically — that's why it loads quickly from anywhere.

## Network-level caching — DNS

DNS — the system that maps `example.com` to an IP address — is built on caching at every layer. Without it, every URL you typed would trigger a recursive lookup across multiple servers worldwide.

### The recursive resolution flow

When you type `example.com` and hit Enter:

```
1. Browser asks the OS:           "what's the IP for example.com?"
2. OS asks its configured         "what's the IP for example.com?"
   recursive resolver
   (often your ISP, or
   8.8.8.8 / 1.1.1.1).
3. Resolver, on a miss, walks the chain:
       a. Ask a root server:      "where do I find .com info?"
                                   → TLD server for .com
       b. Ask the .com TLD:       "where do I find example.com?"
                                   → authoritative server for example.com
       c. Ask the authoritative:  "what's the IP for example.com?"
                                   → 93.184.216.34
4. Resolver returns the IP to the OS.
5. OS returns it to the browser. Browser opens a TCP connection.
```

That's a lot of network round-trips for every URL. Caching shortcuts most of them.

### Where DNS caching happens

Every layer caches what it learns:

- **OS DNS cache.** Windows, macOS, and Linux all keep a per-machine DNS cache. Lookups for already-resolved domains return instantly without leaving the machine.
- **Browser DNS cache.** Chrome, Firefox, Safari each keep their own. On a hit, even the OS isn't consulted.
- **Recursive resolver cache.** Your ISP (or Google's `8.8.8.8`, Cloudflare's `1.1.1.1`) caches resolutions for many users at once. The first user who looks up `example.com` from your ISP triggers the recursive walk; everyone else for the next TTL window gets the cached answer.
- **Authoritative server caches.** Some authoritative servers themselves cache delegations from their parents.

The net effect: a domain you've visited recently resolves in microseconds without leaving your machine. A domain nobody nearby has visited may take 100+ ms while the resolver walks the chain. **TTL** on each DNS record decides how long each layer can hold the result.

You'll rarely program against DNS caching directly, but understanding it explains many "why is my new domain not visible yet?" and "why did the old IP linger after I changed it?" debugging sessions. Lower a record's TTL before changing it; raise it back after.

## Hardware-level caching — CPU caches and RAM

Why are in-memory databases like Redis fast? Because of how the underlying hardware is built.

### The memory hierarchy

```
        ┌──────────────────────────────────┐  fastest, smallest
        │    CPU registers       ~1 ns     │  per-core
        │    L1 cache            ~1 ns     │  per-core, tiny (KB)
        │    L2 cache            ~3 ns     │  per-core, small (MB)
        │    L3 cache            ~10 ns    │  shared between cores (MB)
        │    RAM (main memory)   ~100 ns   │  GB
        │    NVMe SSD            ~100 µs   │  TB
        │    HDD                 ~10 ms    │  TB
        │    Network             ~50 ms+   │  unbounded
        └──────────────────────────────────┘  slowest, largest
```

Each level is roughly 10–100× slower than the one above. The CPU has its own multi-level cache (L1, L2, L3) sitting in front of RAM — same idea as a Redis cache in front of Postgres, just at a smaller scale and managed by the hardware.

This is why **sequential array access is fast**: when the CPU touches array element `i`, predictive algorithms in the hardware load `i+1, i+2, …` into L1 cache before you ask. Random pointer-chasing through a linked list, by contrast, defeats the prefetcher and pays full RAM latency on every step.

### Why RAM is fast: random access

The "RAM" in random access memory means **any address can be read in roughly the same time as any other**. Internally, RAM is a grid of capacitors addressed electrically — the controller asserts an address, reads the response, and the answer comes back in nanoseconds, regardless of where in the chip that address is.

Disk is the opposite. A spinning HDD has a physical read head that has to *move* to the right track, then wait for the platter to rotate to the right sector — milliseconds for what RAM does in nanoseconds. SSDs are far faster than HDDs (no moving parts) but still bounded by the physics of NAND flash and the SATA/NVMe bus.

The trade-off RAM accepts in exchange for speed:

- **Limited capacity** — gigabytes, not terabytes. RAM is expensive per byte.
- **Volatility** — when power is lost, RAM contents disappear.

That's why we don't replace disks with RAM: a hard drive holds data permanently and cheaply, but it's slow. RAM is fast but small and forgetful. Both have their job.

## Software-level caching — in-memory databases

This is the layer you'll spend most of your time on as a backend engineer.

The category — Redis, Memcached, AWS ElastiCache, Valkey, Dragonfly — is best described as **in-memory key-value NoSQL databases**:

- **In-memory** — data lives in RAM, so reads are sub-millisecond.
- **Key-value** — data model is `key → value`. No tables, no schemas, no joins. The value can be a string, number, list, hash, set, sorted set, or JSON, depending on the engine.
- **NoSQL** — none of the relational machinery (no SQL, no ACID by default for multi-key ops).

### How they handle persistence

If RAM is volatile, what happens to your cache contents when the server restarts?

Modern in-memory stores have an answer: **periodically snapshot to disk** (RDB in Redis), **append every write to a log file** (AOF in Redis), or both. On startup, the process reads the snapshot/log back into RAM and resumes. Reads still come from RAM; the disk is purely for durability.

This means Redis can be configured anywhere on the spectrum from "pure cache, OK to lose on crash" to "near-database durability, every write fsync'd before ack." Memcached deliberately stays at the cache end; Redis lets you pick.

But the philosophical point still holds: **a cache is not a source of truth**. Even with persistence, treat it as something that can disappear. If your application can't recompute the cached value from your real database, you've turned your cache into a database — and you've lost the simplicity that made it valuable.

### Where caches live in your architecture

```
[Browser cache]  →  [CDN edge]  →  [Reverse proxy / API gateway]
                                                │
                                                ▼
                            [In-process app cache]  →  [Distributed cache (Redis)]
                                                                │
                                                                ▼
                                                          [DB query cache]
                                                                │
                                                                ▼
                                                          [OS page cache, disk]
```

A few flavors:

- **In-process** — a Python `dict`, an LRU decorator, a Caffeine cache. Nanoseconds; lost on restart; not shared across instances.
- **Distributed** — Redis, Memcached. Sub-millisecond; shared across all your app instances.
- **Reverse proxy cache** — Nginx, Varnish. Sits between clients and your app; caches HTTP responses.
- **DB query cache** — Postgres `shared_buffers` (the OS-level page cache). MySQL had a query cache (removed in 8.0 because it was net-negative under concurrency).

The rest of this chapter focuses on the in-process and distributed layers — what you'll design and operate.

### Client-side vs server-side

- **Client-side** — anything before your server. You control it via HTTP headers (`Cache-Control`, `ETag`). Free wins.
- **Server-side** — in your application. You provision, size, tune, debug.

Use both. Static assets get aggressive client-side caching. Per-user API responses rely on server-side caches.

## Caching strategies

A strategy answers two questions:

1. On **read**, what order do you check the cache vs source?
2. On **write**, what order do you update them?

### Cache-aside (lazy loading)

The application manages both. The cache doesn't know about the database.

```python
def get_user(user_id):
    cached = cache.get(f"user:{user_id}")
    if cached is not None:
        return cached
    user = db.query("SELECT * FROM users WHERE id = %s", user_id)
    if user is not None:
        cache.set(f"user:{user_id}", user, ttl=300)
    return user
```

Read: try cache, fall back to DB, populate.
Write: update DB, then **invalidate** (delete) the cache. (Invalidation is safer than updating — the next reader re-fetches the canonical value.)

**Pros**: simple; only requested data is cached; cache being down doesn't crash you.
**Cons**: every miss is a DB hit; race on writes (see below).

Default for most apps. Start here.

### Read-through

The cache itself fetches from source on miss. The app only talks to the cache.

```python
def get_user(user_id):
    return cache.get_or_load(f"user:{user_id}", loader=lambda: db.query(...))
```

In practice, cache-aside hidden behind a wrapper. Some products (DAX in front of DynamoDB) do this transparently.

### Write-through

App writes to cache; cache synchronously writes to source. Reads always hit cache.

**Pros**: cache is always fresh.
**Cons**: writes are slower; cache and DB can desync if DB write fails after cache succeeds.

### Write-behind (write-back)

App writes to cache; cache buffers and flushes async.

**Pros**: very fast writes.
**Cons**: durability risk — if cache crashes before flush, writes are lost. Use only for high-throughput counters/metrics.

### How to choose

For most apps: **cache-aside on reads, invalidate on writes.** Boring, simple, right.

Move to write-through when read latency is critical and write traffic is low. Move to write-behind only when losing recent writes is acceptable.

## Eviction policies

A cache has finite space. When it fills up, something has to go.

### No eviction

The simplest "policy" — refuse new writes when full. Whatever you tried to insert errors out.

```
SET new_key value  →  ERROR: OOM command not allowed when used memory > 'maxmemory'
```

Almost never what you want for a cache, but it's the right setting when you're using Redis as a *primary* store and would rather refuse writes than lose data.

### LRU — Least Recently Used

Evict whichever entry was accessed longest ago. Doubly-linked list + hash map. Almost always a good default.

```
Cache (size 3):  A → B → C    (most recent on right)
GET A:           B → C → A
PUT D:           C → A → D    (B evicted)
```

Weakness: a single scan can flush the cache by promoting cold entries.

### LFU — Least Frequently Used

Evict the entry with fewest total accesses. Better when truly hot items are accessed steadily.

```
Cache:   A (used 5×)  B (used 10×)  C (used 6×)  D (used 23×)
PUT E:   evicts A — fewest hits over time
```

Weakness: cold-start bias (new entries have count 0). Variants like **W-TinyLFU** (used by Caffeine) combine LRU + LFU and are state of the art.

### TTL — Time To Live

Each entry has an explicit expiration. Strictly an *expiration*, not an eviction policy — but commonly combined with one.

```python
cache.set("user:42", user, ttl=300)  # expires in 5 minutes
```

When the cache fills, a TTL-aware policy can evict the entries closest to expiry first. Always set a TTL on every entry you cache. It bounds staleness regardless of which eviction policy is in play.

### FIFO

Evict whatever was added first, regardless of access. Mostly avoid — usually inferior to LRU.

### Mixing in Redis

Redis supports per-key TTL plus a global eviction policy:

- `allkeys-lru` — general purpose default.
- `allkeys-lfu` — long-lived, highly skewed access patterns.
- `volatile-lru` — only evict keys that have a TTL set.
- `noeviction` — refuse writes when full (use when Redis is your source of truth).

## Cache invalidation

> "There are only two hard things in computer science: cache invalidation and naming things." — Phil Karlton

**Invalidation is the source of nearly every cache bug you'll ship.**

### Manual invalidation

The app explicitly tells the cache when source data changes.

```python
def update_user(user_id, changes):
    db.update("users", user_id, changes)
    cache.delete(f"user:{user_id}")
```

Danger: any code path that writes to `users` and forgets to invalidate silently introduces stale data. Centralize writes in a repository or service.

### TTL-based

Entries expire after N seconds.

**Pros**: no coordination needed; works for things you can't hook into (third-party APIs).
**Cons**: stale up to TTL seconds; can't use alone for things that *must* be fresh after a write (password change, permission revocation).

Common pattern: **short TTL + manual invalidation**. TTL is the safety net; manual is primary.

### Event-based

Writes publish events; consumers (including caches) react.

```
[Service] --writes--> [DB]
              \
               --emits "user.updated"--> [event bus]
                                         /         \
                            [cache invalidator]   [other consumers]
```

Useful when writers don't know about every cache. CDC (change data capture) tools like Debezium feed events from the DB write-ahead log automatically.

### Stale-while-revalidate

Serve stale data immediately *and* refresh in the background. HTTP supports this with `Cache-Control: stale-while-revalidate=N`.

## Two big race conditions

### Thundering herd / cache stampede

A cache entry expires. The next 1,000 concurrent requests all miss, all hit the DB, all populate the cache. The DB falls over.

Mitigations:

- **Single-flight**: only one in-flight regeneration per key; others wait.
- **Probabilistic early expiration**: refresh slightly before TTL with random jitter.
- **Keep stale on miss**: serve stale value while one worker repopulates.

### Lost updates / write race

```
T1: read DB → got V1
T2: write DB → V2; invalidate cache
T1: write cache(V1)        # cache holds V1, but DB has V2
```

T1 wins the cache write *after* T2's invalidation. Cache is wrong indefinitely.

Mitigations:

- **Invalidate, don't update**: deleting is safer than writing.
- Short TTL as backstop.
- For concurrent writes on the same key: compare-and-set or versioning.

## Multi-level caching

Bigger systems use **layers** with different speeds and sizes:

- **L1 — in-process**: nanoseconds; small (MB); per-instance.
- **L2 — distributed**: Redis/Memcached; sub-millisecond; large (GB); shared.
- **L3 — CDN edge**: HTTP responses, even further from origin.

```python
def get(key):
    v = l1.get(key)
    if v is not None:
        return v
    v = l2.get(key)
    if v is not None:
        l1.set(key, v)
        return v
    v = db.fetch(key)
    if v is not None:
        l2.set(key, v)
        l1.set(key, v)
    return v
```

L1 dramatically reduces tail latency for hot keys (no network). L2 protects the DB.

Trade-off: L1 invalidation across instances is hard. If one server updates a user, others' L1 entries are stale. Solutions: short L1 TTLs (1–10 sec), pub/sub invalidation, or accept brief inconsistency.

## Practical use cases for Redis in a backend

The four patterns you'll reach for again and again.

### 1. Caching expensive database queries

A SQL query with several joins, aggregations over millions of rows, called frequently from a popular endpoint:

```python
def get_top_products():
    cached = redis.get("top_products")
    if cached:
        return json.loads(cached)
    rows = db.query("""
        SELECT p.id, p.name, COUNT(o.id) AS orders
        FROM products p
        JOIN order_items o ON o.product_id = p.id
        WHERE o.created_at > NOW() - INTERVAL '24 hours'
        GROUP BY p.id, p.name
        ORDER BY orders DESC
        LIMIT 10
    """)
    redis.setex("top_products", 60, json.dumps(rows))
    return rows
```

A 300 ms query becomes a 1 ms cache hit. The cost: up to 60 seconds of staleness — fine for "top products," fatal for "current account balance."

Real-world examples that fit this pattern perfectly:

- **E-commerce product details on Amazon during a sale.** Millions of users hit the same product page. The product info — name, description, images, base price — barely changes. Caching prevents a single popular product from melting the database.
- **Social media profile pages**, especially celebrity accounts. Profile data changes a few times a year; the page is hit millions of times a day. Cache it; invalidate on profile edit.

The pattern: **read-heavy, write-infrequent, expensive to compute** → cache it.

For per-user results, key by user: `f"user:{user_id}:dashboard"`.

### 2. Storing session tokens

After a successful login, the auth flow generates a session token (or a refresh token, or a session ID) that the client sends with every subsequent request. The server has to look up that token on every request to find the associated user.

If session lookups go to your relational database, every authenticated request adds 5–30 ms of database time and contributes to database load. Multiply by thousands of concurrent users and the database is doing more work for sessions than for actual business queries.

Storing sessions in Redis instead:

```python
# On login
session_id = secrets.token_urlsafe(32)
redis.setex(f"session:{session_id}", 3600, json.dumps({"user_id": user.id, ...}))

# On every authenticated request
session_data = redis.get(f"session:{session_id}")
if not session_data:
    raise Unauthorized()
user = json.loads(session_data)
```

Sub-millisecond lookups, no database load, easy expiration via TTL. The auth chapter ([Part 5](./part-05-auth.md)) covers session design in detail; Redis is the conventional storage layer.

### 3. Caching responses from external APIs

You call a weather API in your backend. The API charges per call and has a strict rate limit. Without caching, every frontend request to your service triggers an outgoing API call; your bill explodes and the rate limit kicks in.

Weather data doesn't change second-to-second. Cache it:

```python
def get_weather(city):
    cached = redis.get(f"weather:{city}")
    if cached:
        return json.loads(cached)
    data = weather_api.get(city)
    redis.setex(f"weather:{city}", 3600, json.dumps(data))  # 1 hour TTL
    return data
```

For the next hour, every user asking about the same city gets the cached response. One outgoing API call per city per hour, regardless of how popular your service gets.

This pattern applies to almost any external API that returns slowly-changing data: currency rates, stock quotes (with shorter TTLs), geocoding, third-party catalogs, public datasets.

### 4. Rate limiting

Rate limiting is implemented as middleware that sits in front of your route handlers:

```
client ──▶ rate-limit middleware ──▶ route handler ──▶ response
              │
              ▼
           Redis: increment counter, check threshold
```

The middleware reads the client's IP from the `X-Forwarded-For` header (set by your reverse proxy / load balancer), maintains a per-IP counter in Redis with a TTL equal to the rate-limit window, and rejects requests once the counter exceeds the threshold.

```python
async def rate_limit_middleware(request, call_next):
    client_ip = request.headers.get("X-Forwarded-For", "").split(",")[0].strip()
    key = f"ratelimit:{client_ip}"

    count = redis.incr(key)             # atomic; returns new value
    if count == 1:
        redis.expire(key, 60)           # set TTL on first request in window
    if count > 50:
        return JSONResponse({"error": "rate_limited"}, status_code=429)

    return await call_next(request)
```

Why Redis specifically (not your relational database)?

- **Latency.** Rate limiting runs on *every* request. A 20–30 ms database round-trip turns every request into a slow request. Redis adds microseconds.
- **Database load.** With 10,000 concurrent users averaging 100 requests/min, your DB would absorb ~17,000 rate-limit lookups per second on top of real traffic. Redis absorbs that easily; Postgres would struggle.
- **Atomic counters.** `INCR` in Redis is atomic — no race conditions between concurrent middleware invocations. SQL solutions need explicit transactions.

429 ("Too Many Requests") is the conventional status code; include a `Retry-After` header so clients know when to retry.

## HTTP caching for web apps

### Static assets

Images, CSS, JS, fonts. Most build pipelines hash content into the URL (`app.4f2a1c.js`), so a given URL never changes content.

```
Cache-Control: public, max-age=31536000, immutable
```

`immutable` skips revalidation round-trips. Without hashed filenames, fall back to `must-revalidate` + `ETag`.

### API responses

Most authenticated responses are personal and can't be cached publicly. Some can:

- **Public, infrequently-changing** (countries, public profiles) — CDN with moderate TTL.
- **Per-user, frequently-changing** — server-side, keyed by user.
- **Mixed** — cache the expensive computation server-side, wrap per-user.

Common headers:

- `Cache-Control: private, max-age=60` — browser only, 60s.
- `Cache-Control: public, max-age=300, s-maxage=3600` — browser 5 min, CDN 1 hr.
- `ETag: "..."` + `If-None-Match` — `304 Not Modified` saves the body.

## Hit/miss ratio

- **Hit ratio** = hits / (hits + misses).
- A 95% hit ratio means 1 in 20 requests goes to the source — usually fine.
- A 50% hit ratio means your cache is doing little work.

Reasons for low hit ratios:

- Cache too small — entries evicted before reuse. Increase memory.
- Wrong eviction — try LFU or W-TinyLFU.
- Keys too granular — each only read once. Coarsen.
- TTL too short — lengthen or use stale-while-revalidate.
- Workload has no locality — caching may not be the right tool.

Also measure cache-layer latency and source-of-truth load. Hit ratio up *and* DB latency up means something's wrong.

## Practical Redis patterns

- **Plain k/v**: `SET key value EX 60`.
- **Hash for object fields**: `HSET user:42 name "Ada" email "..."`.
- **Counters**: `INCR pageviews:home`. Atomic, great for rate limiting (above).
- **Sorted sets for leaderboards**: `ZADD leaderboard 100 user:42`; `ZREVRANGE` for top-N.
- **Pub/sub for invalidation**: nodes subscribe to `user.invalidated` and drop L1 entries.
- **Distributed locks**: a single key as lock. Read about Redlock and its critics first.

Redis is in-memory and (mostly) single-threaded per node. 100k+ ops/sec from one node is normal. Often, one Redis instance is enough.

## Common mistakes

- **Caching things that aren't slow.** Adds complexity without benefit. Measure first.
- **Caching personal data without scoping.** `cache.get("dashboard")` cross-contaminates users. Always include user/org/tenant ID in the key. Set `Cache-Control: private` for per-user responses.
- **Caching error responses.** Bad request fails, error gets cached, retries serve the cached error. Never cache 5xx.
- **Forgetting to invalidate on every write path.** Centralize writes or use event-based invalidation.
- **Cache stampede on cold start.** A deploy clears the cache; the first 5 s melt your DB. Use warm-up, single-flight, or stale-while-revalidate.
- **Treating the cache as durable.** Caches are evicted, restarted, lost. Never the source of truth.
- **Massive cache values.** A 5 MB JSON blob costs CPU, network, and memory. Cache summaries or split.
- **Inconsistent serialization.** Pickled Python in Redis can't be read by a Go service. Use JSON, MessagePack, or Protobuf.
- **Unbounded keys.** A key per `(user_id, search_query)` for infinite queries fills the cache with one-shot entries. Bound cardinality.
- **Confusing DB buffer pool with app cache.** Postgres `shared_buffers` sits *behind* your queries, not in front.

## Exercises

1. A `/api/products/top` endpoint runs a 200 ms aggregation query, called 1,000/s by a public homepage. Design a caching strategy: pick a layer, choose a TTL, decide invalidation. What changes if data must be at most 5 seconds stale? At most 1 hour?

2. You implement cache-aside on `get_user(user_id)`. A coworker reports that after updating a user's email via the admin tool, the user briefly sees the old email. Diagnose and propose two fixes. Which would you ship?

3. You add an L1 in-process cache (5s TTL) in front of Redis L2 (5 min TTL) in front of Postgres. Sketch read and write flows. Describe one user-visible bug if you don't think about L1 invalidation across instances. How do you mitigate it?

4. Design rate limiting for a public API: 100 requests per IP per minute, with a separate 10 requests per second burst limit. Sketch the Redis keys and the middleware logic. What status code and headers do you return when a client exceeds the limit?

5. Your service calls a third-party currency-conversion API that costs $0.001 per call and returns rates that update every few minutes. Today you make 50,000 calls a day. Design a cache that brings the API bill down by 95% while keeping rate freshness within 5 minutes.

When you're ready, continue to [Part 13: Task Queuing and Scheduling](./part-13-task-queues.md).
