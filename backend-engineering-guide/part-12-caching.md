# Part 12: Caching

A well-placed cache turns an 800 ms request into 8 ms. A bad cache serves stale data, leaks private info across users, or hides bugs that only surface when the cache is cold.

---

## What caching is

**Caching** reduces the time and effort to do some piece of work. A cache holds a *subset* of primary data — chosen by usage frequency, recency, and predicted future access — in a location faster to read than the source.

It exploits two properties:

- **Temporal locality** — data accessed once is likely accessed again soon.
- **Spatial locality** — data near accessed data is likely accessed too.

> A cache is **a hint, not a source of truth**. If it disappears, the system must still work — slower, but correct. Caches are derivable from the source of truth, never the other way around.

### When to cache

Every caching decision reduces to one of two situations:

1. **The computation is expensive** — heavy SQL aggregations, ML inference, ranking algorithms.
2. **The data transfer is large** — multi-MB images, video files, full HTML pages.

If a workload doesn't fit either, caching probably isn't the right tool.

---

## Three real-world examples

### Google Search — expensive computation

A search query triggers crawl, index, and rank across billions of pages — seconds of compute. The same query is typed millions of times a day, so Google caches results in a **distributed in-memory cache**. On a hit, results are instant. On a miss, the pipeline runs once and the result is cached.

**Pattern: expensive computation, repeated frequently → cache the result.**

### Netflix — large data near the user

Netflix delivers terabytes of video globally. Streaming everything from a US origin would buffer for users in Asia. A **CDN** pushes frequently watched content to **edge servers** near viewers. ML models analyze regional patterns to decide which subset belongs at each edge — Netflix doesn't cache *every* movie at *every* edge.

**Pattern: large data, geographically dispersed audience → cache near the user.**

### Twitter / X Trending — periodic heavy computation

The "Trending" panel is computed by analyzing billions of tweets — heavy GPU work. Trends don't change second-to-second, so Twitter computes them every few minutes and stores results in Redis. Every app open hits cache, not the pipeline.

**Pattern: expensive computation producing slowly-changing results → cache with a sensible refresh interval.**

---

## Cache vs database

| Property | Database | Cache |
|---|---|---|
| Source of truth | Yes | No |
| Durable | Yes | No |
| Optimized for | Correctness, durability | Speed of common reads |
| Invalidation | Not your problem | Entirely your problem |
| Cost per read | Higher | Lower |

Database = library. Cache = the desk where you keep today's three books. If the desk burns, go back to the library.

---

## Three layers of caching

1. **Network level** — CDN edges, DNS resolvers. Reduce round trips and origin load.
2. **Hardware level** — CPU caches (L1/L2/L3), RAM. The physical foundation that makes in-memory databases fast.
3. **Software level** — Redis, Memcached, in-process caches. What you configure and code against.

---

## Network-level caching — CDNs

A CDN keeps copies of content on servers physically close to users.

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

- **Edge node / edge server** — a single CDN server in a region.
- **PoP (Point of Presence)** — a collection of edge nodes in a metro area, peered with local ISPs.
- **Origin** — your authoritative server.

### Request flow

1. Browser sends a DNS query for `cdn.example.com`.
2. CDN DNS responds with the IP of the nearest PoP.
3. Request hits the PoP's edge node.
4. **Hit** → serve from cache in milliseconds. **Miss** → fetch from origin, cache with TTL, serve.
5. Every subsequent request from the region hits cache — no origin round-trip.

CDNs decide what to cache via `Cache-Control: max-age=3600` and explicit purge APIs. They handle web pages, static assets (JS, CSS, images, fonts), API responses, and edge compute (Cloudflare Workers, Lambda@Edge). Deploying to Vercel or Netlify automatically routes static files through their CDN.

---

## Network-level caching — DNS

DNS maps `example.com` to an IP address and is built on caching at every layer. Without it, every URL you typed would trigger a recursive lookup across multiple servers worldwide.

### Recursive resolution flow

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

### Where DNS caching happens

- **OS DNS cache** — per-machine; hits return without leaving the machine.
- **Browser DNS cache** — Chrome, Firefox, Safari each keep their own; OS isn't consulted on a hit.
- **Recursive resolver cache** — ISP or public resolver (8.8.8.8, 1.1.1.1) caches for all users; first lookup walks the chain, rest get the cached answer.
- **Authoritative server caches** — some cache delegations from their parents.

A recently-visited domain resolves in microseconds. An unvisited one may take 100+ ms. **TTL** on each DNS record controls how long each layer holds the result.

> Lower a record's TTL *before* changing it; raise it back after. This prevents the old IP from lingering in resolvers while you roll out the change.

---

## Hardware-level caching — CPU caches and RAM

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

Each level is roughly 10–100× slower than the one above. The CPU has its own multi-level cache (L1/L2/L3) in front of RAM — same idea as Redis in front of Postgres, just smaller and managed by hardware.

Sequential array access is fast because the CPU's prefetcher loads `i+1, i+2, …` into L1 before you ask. Random pointer-chasing through a linked list defeats the prefetcher and pays full RAM latency on every step.

### Why RAM is fast

**RAM (random access memory)** means any address reads in roughly the same time as any other. Internally it's a grid of capacitors addressed electrically — assert an address, get the response in nanoseconds regardless of location.

HDD has a physical read head that must move to the right track and wait for the platter to spin — milliseconds vs nanoseconds. SSDs are faster (no moving parts) but still bounded by NAND flash and the SATA/NVMe bus.

RAM's trade-offs: **limited capacity** (GB, not TB) and **volatility** (loses contents when power is cut). Both are why disk still exists.

---

## Software-level caching — in-memory databases

Redis, Memcached, AWS ElastiCache, Valkey, Dragonfly — all best described as **in-memory key-value NoSQL databases**:

- **In-memory** — data lives in RAM; reads are sub-millisecond.
- **Key-value** — `key → value`. No tables, no schemas, no joins. Values can be strings, numbers, lists, hashes, sets, sorted sets, or JSON.
- **NoSQL** — no relational machinery.

### Persistence

Modern in-memory stores write to disk periodically (**RDB snapshots** in Redis) or append every write to a log (**AOF** in Redis). On startup, the process reads back into RAM. Reads still come from RAM; disk is purely for durability.

Redis is configurable from "pure cache, OK to lose on crash" to "near-database durability, every write fsync'd." Memcached deliberately stays at the cache end.

> Treat your cache as something that can disappear. If your application can't recompute the cached value from its real database, you've turned your cache into a database — and lost the simplicity that made it valuable.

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

- **In-process** — a Python `dict`, LRU decorator, Caffeine cache. Nanoseconds; lost on restart; not shared across instances.
- **Distributed** — Redis, Memcached. Sub-millisecond; shared across all app instances.
- **Reverse proxy cache** — Nginx, Varnish. Sits between clients and your app; caches HTTP responses.
- **DB query cache** — Postgres `shared_buffers` (OS-level page cache). MySQL had a query cache (removed in 8.0 for being net-negative under concurrency).

### Client-side vs server-side

- **Client-side** — before your server, controlled via `Cache-Control`/`ETag`. Free wins.
- **Server-side** — in your application. You provision, size, tune, debug.

Use both. Static assets get aggressive client-side caching. Per-user API responses rely on server-side caches.

---

## Caching strategies

A strategy answers two questions: on **read**, check cache or source first? On **write**, update them in what order?

### Cache-aside (lazy loading)

The application manages both; the cache doesn't know about the database.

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

Read: try cache, fall back to DB, populate. Write: update DB, then **invalidate** (delete) the cache — invalidation is safer than updating; the next reader re-fetches the canonical value.

**Pros**: simple; only requested data is cached; cache being down doesn't crash you.  
**Cons**: every miss is a DB hit; race on writes (see below).

Default for most apps. Start here.

### Read-through

The cache fetches from source on miss; the app only talks to the cache.

```python
def get_user(user_id):
    return cache.get_or_load(f"user:{user_id}", loader=lambda: db.query(...))
```

In practice, cache-aside hidden behind a wrapper. Some products (DAX in front of DynamoDB) do this transparently.

### Write-through

App writes to cache; cache synchronously writes to source.

**Pros**: cache is always fresh.  
**Cons**: writes are slower; cache and DB can desync if DB write fails after cache succeeds.

### Write-behind (write-back)

App writes to cache; cache buffers and flushes async.

**Pros**: very fast writes.  
**Cons**: durability risk — if cache crashes before flush, writes are lost. Use only for high-throughput counters/metrics.

### How to choose

For most apps: **cache-aside on reads, invalidate on writes.** Move to write-through when read latency is critical and write traffic is low. Write-behind only when losing recent writes is acceptable.

---

## Eviction policies

### No eviction

Refuse new writes when full. Right when Redis is your primary store; almost never right for a cache.

```
SET new_key value  →  ERROR: OOM command not allowed when used memory > 'maxmemory'
```

### LRU — Least Recently Used

Evict whichever entry was accessed longest ago. Doubly-linked list + hash map. Good default.

```
Cache (size 3):  A → B → C    (most recent on right)
GET A:           B → C → A
PUT D:           C → A → D    (B evicted)
```

Weakness: a single full scan promotes cold entries and flushes hot ones.

### LFU — Least Frequently Used

Evict the entry with fewest total accesses. Better when truly hot items are accessed steadily.

```
Cache:   A (used 5×)  B (used 10×)  C (used 6×)  D (used 23×)
PUT E:   evicts A — fewest hits over time
```

Weakness: cold-start bias (new entries have count 0). **W-TinyLFU** (used by Caffeine) combines LRU + LFU and is state of the art.

### TTL — Time To Live

Each entry has an explicit expiration. Strictly an *expiration*, not an eviction policy — but combined with one.

```python
cache.set("user:42", user, ttl=300)  # expires in 5 minutes
```

Always set a TTL on every cached entry. It bounds staleness regardless of which eviction policy is in play.

### FIFO

Evict whatever was added first, regardless of access. Usually inferior to LRU — mostly avoid.

### Mixing in Redis

Redis supports per-key TTL plus a global eviction policy:

- `allkeys-lru` — general purpose default.
- `allkeys-lfu` — long-lived, highly skewed access patterns.
- `volatile-lru` — only evict keys that have a TTL set.
- `noeviction` — refuse writes when full (use when Redis is your source of truth).

---

## Cache invalidation

> "There are only two hard things in computer science: cache invalidation and naming things." — Phil Karlton

**Invalidation is the source of nearly every cache bug you'll ship.**

### Manual invalidation

```python
def update_user(user_id, changes):
    db.update("users", user_id, changes)
    cache.delete(f"user:{user_id}")
```

Any write path that forgets to invalidate silently introduces stale data. Centralize writes in a repository or service.

### TTL-based

Entries expire after N seconds.

**Pros**: no coordination needed; works for third-party APIs you can't hook into.  
**Cons**: stale up to TTL seconds; can't use alone for things that *must* be fresh after a write (password change, permission revocation).

**Common pattern: short TTL + manual invalidation.** TTL is the safety net; manual is primary.

### Event-based

```
[Service] --writes--> [DB]
              \
               --emits "user.updated"--> [event bus]
                                         /         \
                            [cache invalidator]   [other consumers]
```

Useful when writers don't know about every cache. CDC tools like Debezium feed events from the DB write-ahead log automatically.

### Stale-while-revalidate

Serve stale data immediately *and* refresh in the background. HTTP supports this with `Cache-Control: stale-while-revalidate=N`.

---

## Two big race conditions

### Thundering herd / cache stampede

A cache entry expires. 1,000 concurrent requests all miss, all hit the DB, all try to populate. The DB falls over.

Mitigations:
- **Single-flight**: only one in-flight regeneration per key; others wait.
- **Probabilistic early expiration**: refresh slightly before TTL with random jitter.
- **Keep stale on miss**: serve stale while one worker repopulates.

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

---

## Multi-level caching

- **L1 — in-process**: nanoseconds; small (MB); per-instance.
- **L2 — distributed**: Redis/Memcached; sub-millisecond; large (GB); shared.
- **L3 — CDN edge**: HTTP responses, further from origin.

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

> L1 invalidation across instances is hard. If one server updates a user, others' L1 entries are stale. Solutions: short L1 TTLs (1–10 s), pub/sub invalidation, or accept brief inconsistency.

---

## Practical Redis use cases

### 1. Caching expensive database queries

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

A 300 ms query becomes a 1 ms cache hit. Cost: up to 60 s of staleness — fine for "top products," fatal for "current account balance."

Real-world fits: e-commerce product pages during a sale (product info barely changes; the page is hit millions of times), celebrity social media profiles (invalidate on profile edit). For per-user results, key by user: `f"user:{user_id}:dashboard"`.

**Pattern: read-heavy, write-infrequent, expensive to compute → cache it.**

### 2. Storing session tokens

Session lookups on every authenticated request add 5–30 ms of DB time each. Multiply by thousands of concurrent users and the database does more work for sessions than for business queries.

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

Sub-millisecond lookups, no DB load, easy expiration via TTL. See [Part 5](./part-05-auth.md) for session design.

### 3. Caching responses from external APIs

```python
def get_weather(city):
    cached = redis.get(f"weather:{city}")
    if cached:
        return json.loads(cached)
    data = weather_api.get(city)
    redis.setex(f"weather:{city}", 3600, json.dumps(data))  # 1 hour TTL
    return data
```

One outgoing API call per city per hour regardless of traffic. Applies to currency rates, stock quotes (with shorter TTLs), geocoding, third-party catalogs — any external API returning slowly-changing data.

### 4. Rate limiting

```
client ──▶ rate-limit middleware ──▶ route handler ──▶ response
              │
              ▼
           Redis: increment counter, check threshold
```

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

Why Redis over a relational DB:
- **Latency** — rate limiting runs on every request; a 20–30 ms DB round-trip makes every request slow.
- **Load** — 10,000 concurrent users × 100 req/min = ~17,000 rate-limit lookups/s; Redis absorbs this, Postgres struggles.
- **Atomic counters** — `INCR` is atomic; SQL needs explicit transactions.

Return 429 with a `Retry-After` header so clients know when to retry.

---

## HTTP caching for web apps

### Static assets

Most build pipelines hash content into URLs (`app.4f2a1c.js`), so the URL never changes content.

```
Cache-Control: public, max-age=31536000, immutable
```

`immutable` skips revalidation round-trips. Without hashed filenames, fall back to `must-revalidate` + `ETag`.

### API responses

- **Public, infrequently-changing** (countries, public profiles) — CDN with moderate TTL.
- **Per-user, frequently-changing** — server-side, keyed by user.
- **Mixed** — cache the expensive computation server-side, wrap per-user.

Common headers:
- `Cache-Control: private, max-age=60` — browser only, 60 s.
- `Cache-Control: public, max-age=300, s-maxage=3600` — browser 5 min, CDN 1 hr.
- `ETag: "..."` + `If-None-Match` — `304 Not Modified` saves the body.

---

## Hit/miss ratio

- **Hit ratio** = hits / (hits + misses).
- 95% hit ratio → 1 in 20 requests goes to source. Usually fine.
- 50% hit ratio → the cache is doing little work.

Reasons for low hit ratios:
- Cache too small — entries evicted before reuse. Increase memory.
- Wrong eviction — try LFU or W-TinyLFU.
- Keys too granular — each only read once. Coarsen.
- TTL too short — lengthen or use stale-while-revalidate.
- Workload has no locality — caching may not be the right tool.

Also measure cache-layer latency and source-of-truth load. Hit ratio up *and* DB latency up means something's wrong.

---

## Practical Redis patterns

- **Plain k/v**: `SET key value EX 60`.
- **Hash for object fields**: `HSET user:42 name "Ada" email "..."`.
- **Counters**: `INCR pageviews:home`. Atomic; great for rate limiting.
- **Sorted sets for leaderboards**: `ZADD leaderboard 100 user:42`; `ZREVRANGE` for top-N.
- **Pub/sub for invalidation**: nodes subscribe to `user.invalidated` and drop L1 entries.
- **Distributed locks**: a single key as lock. Read about Redlock and its critics first.

Redis is in-memory and (mostly) single-threaded per node. 100k+ ops/s from one node is normal. Often, one Redis instance is enough.

---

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

---

## Exercises

1. **Cache strategy for popular endpoint** — `/api/products/top` runs a 200 ms aggregation query at 1,000 req/s on a public homepage. Pick a layer, TTL, and invalidation. What changes if staleness must be ≤5 s? ≤1 h?

2. **Stale-after-write bug** — cache-aside on `get_user(user_id)`. After updating a user's email via the admin tool, the user briefly sees the old email. Diagnose and propose two fixes. Which do you ship?

3. **Multi-level L1+L2 design** — L1 in-process (5 s TTL), L2 Redis (5 min TTL), L3 Postgres. Sketch read and write flows. Describe one user-visible bug if you ignore L1 invalidation across instances and how to mitigate it.

4. **Two-tier rate limiting** — 100 req/IP/min, plus a 10 req/s burst limit. Sketch the Redis keys and middleware logic. What status code and headers on limit exceeded?

5. **Third-party API cost reduction** — currency-conversion API at $0.001/call, rates update every few minutes, currently 50,000 calls/day. Design a cache that cuts the bill by 95% while keeping rate freshness within 5 minutes.

When you're ready, continue to [Part 13: Task Queuing and Scheduling](./part-13-task-queues.md).
