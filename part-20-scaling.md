# Part 20: Scaling and Performance

**Performance** is how fast a single request is. **Scale** is how many requests per second the system handles. They're related but break differently — a backend that performs well at 10 RPS can fall over at 1,000 not because requests slow down, but because connections, memory, or coordination capacity run out.

This chapter is less about specific techniques and more about **building intuition for how systems behave under load** — where bottlenecks actually hide, why averages lie, and why you cannot run anything at 100% utilization and expect it to work. Once the mental models are in place, the techniques (caching, scaling out, connection pooling) fit into a coherent whole instead of feeling like a checklist of tricks.

## Performance metrics

Measure before optimizing.

### Latency

How long a request takes, end-to-end: user click → browser → network → server → handler → DB/external → response → render. That whole round-trip is **latency**, and it's what users feel when they say "your app is fast" or "your app is slow" (whether or not they know the word).

#### Why averages lie

One request takes 50 ms because it hits cache. Another takes 200 ms because the server was processing 50 concurrent requests. A third takes 5 seconds because one downstream service stalled. Average latency treats all three equally and produces a single number that describes none of them.

Consider a service with 1,000,000 requests per day. The average latency is 100 ms — that sounds great. But dig into the distribution:

- 99% of requests complete in under 50 ms.
- 1% take 5 seconds.

That 1% is **10,000 users per day staring at a loader for 5 seconds**. The average told you nothing about them; they are invisible in the mean. For performance, averages are close to useless. You want **percentiles**.

#### Percentiles (P50 / P95 / P99)

- **P50** — 50% of users experience ≤ this latency. The median, the typical experience.
- **P95** — 5% of users experience worse. "Most users."
- **P99** — 1% of users experience worse. The slow tail.
- **P99.9** — the rare edge cases.

Read as: "if P99 = 2 s, then 1% of users wait 2 s or longer."

Backend engineers focus most heavily on **P99** and **P95** not just because those users complain loudest — there's a deeper reason. The requests that end up in the slow tail are almost never random. They're the requests running the **most complex business logic**: the user checking out a cart with 30 items, the payment with fraud checks, the report aggregating a year of data, the export hitting pagination. In other words, the P99 tail often contains **your most valuable customers doing the most valuable work**. Dropping the ball there is more expensive than it looks in aggregate numbers.

### Throughput

Requests per second (RPS), queries per second (QPS). Throughput often *trades off* with latency: as load rises, latency rises.

The relationship is **not linear**. At low utilization, adding more requests barely moves latency. Past a certain point, latency starts climbing fast. Near saturation, small additional load produces huge latency spikes. Understanding *where that knee is* for your system is the practical meaning of "capacity planning" — it's what tells you whether you can survive Black Friday, whether being featured on a popular site will crash you, and how many concurrent users you can actually serve.

### Utilization and the exponential latency curve

This is the single most important mental model in this chapter.

**Utilization** = what fraction of your system's capacity is currently in use. 0% = idle. 100% = fully saturated.

The naive expectation: latency grows linearly with utilization — 50% loaded → 2× the idle latency, 90% loaded → 10× the idle latency, etc. **The actual curve is nowhere close to linear.** Latency stays close to flat through most of the range and then turns upward sharply near saturation:

```
latency
  │
  │                                          ╱ ← 100% is a wall
  │                                       ╱
  │                                    ╱
  │                                 ╱
  │                              ╱
  │                        ____╱   ← the "knee"
  │     __________________╱
  │____/
  └───────────────────────────────────── utilization
      20%         60%      80%   95%
```

**Practical consequence: you cannot run a production system at 100% utilization** and expect it to perform. Not 95%, not even 90%. Production systems run at **60-80% target utilization**, reserving 20-40% as headroom.

Why leave all that capacity unused? Two reasons:

1. **Traffic doesn't arrive like a metronome — it arrives in bursts.** Even if your *average* load is 40%, a one-minute burst can easily spike to 120% of that average. Without headroom, the burst pushes you past the knee and everything slows dramatically.
2. **Variance stacks.** One slow request creates queueing behind it; that queue becomes extra latency for every subsequent request; more slow requests arrive while the queue drains. Small perturbations near the knee produce large excursions.

Headroom isn't waste — it's the price of predictable latency.

### Resource utilization in practice

- **CPU** — saturation point typically around 70–80%; above that, queueing makes latency spike.
- **Memory** — OOM kills your process.
- **Disk I/O** — IOPS and bandwidth. Disk-bound queries serialize here.
- **Network** — bytes per second. Cheap until cloud egress fees hit.
- **Connections** — TCP, DB pool, file descriptors.

### Error rate

A "fast" service that errors 30% of the time is not fast.

### Saturation indicators

Indirect signals:

- Queue depth growing.
- Connection pool exhaustion.
- GC pauses, load average climbing.
- p99 spiking while p50 stays flat — classic contention sign (fast-path still fine, slow requests queuing behind each other).

## Identifying bottlenecks: measure, don't guess

A performance problem has a **bottleneck** — one specific resource holding back everything else. Optimizing anything else is wasted effort. The discipline is to find that bottleneck before touching code.

In practice, this is where most engineers skip a step. A slow endpoint shows up, and instead of measuring, we jump to the reflex answer: *add caching, the database must be the problem*. Sometimes we get lucky. More often we spend a week shipping a fix for a problem we didn't have.

### A story

An API endpoint — `PATCH /products/:id` — is reported slow. Our first instinct: the database. We add Redis. A week goes by. Deploy. The API is still slow.

So we go back and actually instrument the handler: timestamp on entry, before the DB query, after the query, before the cache call, before the log write, on exit. The numbers come back:

- DB query: 10 ms.
- Redis cache: 5 ms.
- Business logic: 3 ms.
- **Synchronous write to the remote logging service: 500 ms.**

The database was never the problem. The logger was writing to a remote Elasticsearch cluster **inline on the request path**. We'd have caught it in five minutes if we'd measured first.

The lesson generalizes: in real backends, the culprit is frequently something nobody looks at — JSON serialization of a giant payload, a synchronous third-party call, a poorly-configured logger, a middleware doing work on every request. Don't guess. Measure.

The discipline:

1. Establish a baseline under realistic load.
2. Profile / trace.
3. Hypothesize and change **one** thing.
4. Measure again.
5. Repeat on the new bottleneck.

"Premature optimization is the root of all evil" (Knuth) is shorthand for: don't optimize without measuring; you will get it wrong.

### Profiling vs distributed tracing — different tools, different jobs

Two complementary techniques, each best at a different kind of problem.

**Profilers** attach to your running process, sample the call stack at intervals, and report which functions are consuming CPU time. Output is often visualized as a **flame graph** — wider bars = more time spent, stacked bars = call depth — so hot spots jump out visually.

Profilers are excellent at **CPU-bound work**: tight loops, expensive computation, inefficient serialization, bad regex, bad algorithms. They are **weak at I/O-bound work** — the function sampled looks idle while it's waiting on the network, so the profiler under-reports its real cost.

Most backend performance problems are I/O-bound: waiting on the database, external APIs, queues, storage. That's where **distributed tracing** ([Part 17](./part-17-observability.md)) takes over. Tracing instruments each boundary and records timestamps as a request moves through the system — handler start, DB query start/end, external API call start/end, response serialization, handler end. The resulting span tree tells you exactly where the milliseconds went:

```
request (860 ms)
├─ middleware              (2 ms)
├─ handler                 (855 ms)
│  ├─ db.query orders      (5 ms)
│  ├─ external.getPricing  (800 ms) ← culprit
│  ├─ db.insert            (45 ms)
│  └─ serialize response   (5 ms)
└─ response                (3 ms)
```

Rule of thumb: **reach for a profiler when CPU is high; reach for traces when CPU is low but latency is high**. Many teams use both.

### Profiling tools

- **Python**: `cProfile`, `py-spy` (sampling against a live process), `scalene` (CPU + memory).
- **Go**: built-in pprof — CPU, heap, goroutine, mutex.
- **Java**: async-profiler, YourKit, JProfiler.
- **Node**: built-in `--prof`, Clinic.js, 0x.
- **Cross-language tracing**: OpenTelemetry + a backend (Jaeger, Tempo, Datadog APM). See [Part 17](./part-17-observability.md).

Database:

- **`EXPLAIN ANALYZE`** — query plan + actual timings.
- **Slow query logs** — every query above a threshold.
- **`pg_stat_statements`** — aggregated per-query stats.

OS-level: `htop`, `vmstat`, `iostat`, `netstat`, and the deeper `perf`/`bpftrace`.

## Where time actually goes

```
Total: 250 ms
├─ DNS lookup, TCP handshake, TLS:    20 ms (often hidden by keep-alive)
├─ Application processing:            30 ms
│  ├─ Routing & middleware:            2 ms
│  ├─ Auth check:                      3 ms
│  ├─ Validation & deserialization:    5 ms
│  ├─ Business logic:                  8 ms
│  └─ Serialization:                  12 ms
├─ Database queries (3 queries):     180 ms ← BOTTLENECK
├─ External API call:                 15 ms
└─ Network response:                   5 ms
```

In most real services, **the database is the bottleneck**. Check the queries before reaching for fancier optimizations.

## Database query optimization

Highest-leverage area. Common issues:

### N+1 queries

```python
# 1 + N queries
posts = db.query("SELECT * FROM posts LIMIT 50")
for post in posts:
    post.author = db.query("SELECT * FROM users WHERE id = %s", post.author_id)
```

51 queries for 50 posts. Fix with a join:

```python
posts = db.query("""
    SELECT p.*, u.name AS author_name, u.avatar AS author_avatar
    FROM posts p
    JOIN users u ON u.id = p.author_id
    LIMIT 50
""")
```

Or a batched second query:

```python
posts = db.query("SELECT * FROM posts LIMIT 50")
author_ids = {p.author_id for p in posts}
authors = db.query("SELECT * FROM users WHERE id = ANY(%s)", (list(author_ids),))
authors_by_id = {a.id: a for a in authors}
for p in posts:
    p.author = authors_by_id[p.author_id]
```

ORMs are notorious for hidden N+1s. SQLAlchemy's `selectinload`/`joinedload`, Django's `select_related`/`prefetch_related` exist for this.

### Missing indexes

Think of an index like the catalog of a library. Without a catalog, finding every book by "John Green" means walking the entire library, pulling every book, checking every spine — a **sequential scan** (also called a full table scan), O(N) in row count. With a catalog organized by author, you jump directly to the shelf — an **index scan**, O(log N).

`WHERE email = %s` with no index does a sequential scan. On a million rows, that's ~500 ms vs ~0.5 ms with an index.

Index columns you filter on, join on, or sort by. Always index foreign keys ([Part 10](./part-10-databases.md)).

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'ada@example.com';
-- "Index Scan using users_email_idx" → good
-- "Seq Scan on users" → bad, add an index
```

#### Indexes aren't free — they cost writes

An index is a separate sorted data structure that the database must keep in sync with the table. Every `INSERT`, `UPDATE` (of an indexed column), and `DELETE` has to update **every** index on the table. If you defensively add an index to every column "just in case," your `SELECT`s are fast but your writes grind to a halt under load.

The right default:

- Index the primary key (databases do this automatically).
- Index foreign keys (Postgres does **not** do this automatically — do it yourself).
- Index obviously-needed columns at schema time (`email` for login, `slug` for public URLs).
- For everything else, **wait until traces show an actual slow query**, then add the index the query plan needs.

#### Composite indexes — order matters

A composite index covers multiple columns. For queries like `WHERE user_id = ? AND created_at > ?`, a single composite index `(user_id, created_at)` is far better than two separate indexes.

**The column order is not symmetric.** `(user_id, created_at)` supports:

- `WHERE user_id = ?` ✓
- `WHERE user_id = ? AND created_at > ?` ✓
- `WHERE created_at > ?` ✗ (the index is useless — the DB can't "skip to" rows without a `user_id` prefix)

Put the column most likely to be filtered alone as the leading column.

#### Covering indexes

Normally an index scan gives you *row pointers* and the database still has to read the actual rows from the table to get other columns. A **covering index** includes additional columns so the query can be answered entirely from the index — no table read at all.

```sql
-- For: SELECT id, name FROM departments WHERE name = 'Eng'
CREATE INDEX idx_departments_name ON departments (name) INCLUDE (id);
```

Good for hot read paths on wide tables where you only need a couple of columns. Pays with more index storage and slightly slower writes. Measure before reaching for this — it's a targeted optimization, not a default.

### Over-fetching

```sql
SELECT * FROM users WHERE id = 42;
```

If the row has a 10 KB `bio` and 50 KB `preferences` blob and you only need `name`, you've moved 60 KB for a 50-byte answer. Select what you need.

### Wrong joins

`LEFT` when `INNER` would do; joins in the wrong order; unnecessary joins. The planner usually picks well, but stale statistics or a misshapen query can blow up.

### Query in a hot loop

Anything inside a tight loop that hits the DB is suspect. Move out, batch, cache, or pre-compute.

### Connection pooling

Every time your app opens a connection to Postgres, a surprising amount of work happens:

1. TCP three-way handshake.
2. TLS negotiation (if enabled).
3. Authentication (password / SCRAM / cert check).
4. Session state setup (search path, timezone, role).
5. Server-side memory allocation for the connection (several MB per connection in Postgres).

All of that takes 5-50 ms — and if your handler opens and closes a connection per request, you pay that cost on **every single request**.

There's a second, worse problem: Postgres has a hard ceiling on concurrent connections (typically 100-500 depending on the instance size). Each open connection reserves memory whether it's busy or idle. Exhaust the cap and the database **rejects new connections** — everything downstream fails.

The fix: a **connection pool**. Instead of opening per-request, you keep a small fixed pool of open connections, borrow one for the duration of the query, and return it to the pool. Connections are reused across thousands of requests, so setup cost is paid once, and total concurrent connections to the DB stays bounded.

#### Internal vs external pooling

There are two places the pool can live, and the distinction matters once you scale horizontally.

**Internal pooling** is built into your application driver (SQLAlchemy, `pg`/`node-postgres`, `pgx` in Go). Each app instance maintains its own pool of, say, 20 connections.

This works fine for a single instance. But with horizontal scaling, the math gets dangerous:

```
10 app instances × 20 conns/instance = 200 connections to the DB
+ autoscaler adds 10 more in a burst
= 400 connections — past the 300 cap → DB rejects everyone
```

Your autoscaler solves the app-tier capacity problem and simultaneously **creates a database-tier capacity problem**. Multiply instances high enough and you DoS your own database.

**External pooling** — a dedicated pooler like **PgBouncer** sitting between your apps and the DB — solves this. Every app instance connects to the pooler (cheaply, in local-network terms), and the pooler itself maintains a bounded number of real connections to the DB.

```
100 app instances ──┐
                    ├── PgBouncer (holds 150 real DB conns) ──── Postgres
100 app instances ──┘
```

The DB connection count is capped by the pooler regardless of how many app instances exist. Autoscaling no longer threatens the database.

The rough rule: **use the driver's internal pool for small deployments; add PgBouncer (or equivalent) before horizontal scaling or the moment DB connection saturation becomes a concern.**

### Lazy loading

ORMs lazy-load on attribute access, hiding queries. Be explicit; eager-load when you know you'll need related data.

## Caching

Full detail in [Part 12](./part-12-caching.md). Summary here, because once the DB is well-indexed, pooled, and query-tuned and it's *still* your bottleneck, caching is the next lever.

The idea is simple: store the result of an expensive operation somewhere fast, and next time the same operation is asked for, serve from the cache instead of recomputing. A 60-second cache in front of a 200 ms query hit 1,000 times per minute saves ~1,000 queries and drops user-perceived latency from 200 ms to 1 ms for ~99% of requests.

### The hard part: invalidation

Phil Karlton: *"There are only two hard things in computer science: cache invalidation and naming things."* He wasn't joking. The moment you cache, you're serving data that may no longer match the source of truth. Two mainstream strategies, each with its own pain:

- **Time-based (TTL).** Give every cache entry an expiry; when it expires, the next request goes to the source and refills. Simple, no coordination needed. Downside: you're always balancing **freshness** (short TTL = more cache misses = less benefit) against **staleness** (long TTL = more serving of wrong data). Wrong TTL negates the whole point of caching.
- **Event-based.** On every write to the underlying data, explicitly invalidate or update the cache entry. Perfectly fresh. Downside: you must remember to invalidate in *every* code path that changes the data. Miss one path and users silently see stale data until the next TTL (or forever, if there's no TTL).

Most real systems combine both: event-based invalidation as the primary strategy, with a TTL as the safety net.

### Where the cache lives

- **Local (in-process)** — a `dict`, `Map`, or `lru_cache` in application memory. Microsecond access, zero network cost. With multiple app instances, each has its own copy → **inconsistency**: instance A has the new value, instance B still has the old one.
- **Distributed** — Redis / Memcached / Valkey. One shared cache, all instances see the same data. Pays a network round-trip (~0.5-2 ms intra-region).
- **Tiered** — small local cache for the hottest data, distributed cache behind it for broader coverage. Best of both, at the cost of double-invalidation complexity.

### Caching patterns

Three patterns describe *when* the cache is read and written relative to the source of truth:

- **Cache-aside (lazy loading)** — read: check cache, miss → read DB → write to cache → return. Write: update DB, then invalidate/delete the cache entry. Default pattern, intuitive, most common.
- **Write-through** — every write goes to both cache and DB (cache first, then DB, both completing before the response). Never a cache miss after a write, but writes are slower because they pay for both.
- **Write-behind (write-back)** — write to cache, respond immediately, flush to DB asynchronously. Fast writes, but the cache is now authoritative until the flush — crash in between and data is lost.

Cache-aside is the safe default; reach for the others only when you have a specific reason.

### Cache hit ratio

The metric that tells you whether your cache is actually doing anything. **Cache hit ratio** = requests served from cache / total requests.

- 90%+ is good.
- 50% is mediocre — check TTLs and cache size.
- 20% means something is wrong — TTL too short, cache too small, or your access patterns don't match what you're caching.

Factors that affect it:

- **TTL** — too short, everything expires before reuse; too long, you serve stale data.
- **Cache size** — small caches evict hot data prematurely.
- **Understanding access patterns** — caching is only useful if you're caching what users actually ask for repeatedly. If every request is unique, there's nothing to cache.

A low hit ratio is almost always a **product insight** problem disguised as an infrastructure problem: you don't understand your users' access pattern well enough.

## Batch processing

Many small operations are slower than one big one:

- 1,000 single-row inserts: ~1 second.
- 1 insert with 1,000 rows: ~10 ms.

Apply everywhere: insert in batches, update in batches, send notifications in batches, query with `IN (...)`. Pick a sensible batch size (often 100–10,000) to balance latency vs efficiency.

## Memory management

A leaking process eventually crashes or triggers OOM kills.

Common leak sources:

- Unclosed file handles or DB connections.
- Unbounded caches (`cache = {}` that grows forever).
- Background tasks holding references to large objects.
- Event listeners not unregistered (common in Node).
- Accumulating logs in memory.
- Holding generator results instead of consuming them.

Patterns that prevent leaks:

```python
# Bounded cache
from functools import lru_cache
@lru_cache(maxsize=10_000)
def expensive(x): ...

# Context manager — always closes
with db.connection() as conn:
    conn.execute(...)

# Streaming, not accumulating
def stream_rows(query):
    cursor = db.execute(query)
    while True:
        batch = cursor.fetchmany(1000)
        if not batch: break
        yield from batch
```

The **resident set size (RSS)** of your process should be stable over time. A graph that climbs forever is a leak.

## Network overhead

For systems that talk to many services, the network can dominate.

### Payload size

A 5 MB response sent to thousands of clients is a bandwidth problem and slow UX.

- Strip unused fields; let the client request what it needs (sparse fieldsets / GraphQL).
- Compress (gzip / Brotli) — JSON typically compresses 5–10×.
- Use binary formats (Protobuf, MessagePack) for service-to-service.

### Round-trip count

A page making 30 sequential API calls is slow regardless of per-call speed.

- **Batch endpoints**: `GET /api/users?ids=1,2,3,4,5`.
- **GraphQL** for client-driven aggregation.
- **HTTP/2 multiplexing** so parallel requests share a connection.
- **Server-side composition** (a "for-frontend" service that aggregates downstream calls).

### Keep-alive and connection reuse

A new TCP connection costs an RTT (or two with TLS). Keep-alive (HTTP/1.1) and multiplexing (HTTP/2) reuse it.

```python
# BAD — new connection each time
def fetch():
    return requests.get(URL).json()

# GOOD — session reuses the connection
session = requests.Session()
def fetch():
    return session.get(URL).json()
```

## Compression

CPU on the server for less data on the wire.

- **Brotli** for static assets (better ratio than gzip; supported by all modern browsers).
- **gzip** for dynamic responses (universal, fast).
- Don't compress already-compressed content (images, video).
- Don't compress tiny payloads — overhead exceeds the savings.

Reverse proxies (Nginx, Cloudflare) handle this automatically.

## Quiet sources of slowness

- **Synchronous calls to external services in the hot path.** Move to background tasks ([Part 13](./part-13-task-queues.md)).
- **Logging too much** — every line costs CPU and disk.
- **Heavy regex** — some have catastrophic backtracking. Test with adversarial input.
- **TLS in unnecessary places** — terminate at the LB for internal traffic.
- **Re-serializing the same JSON** — cache the serialized output.
- **String concatenation in loops** — use `"".join(...)` or a `StringBuilder`.

## Performance testing

Don't wait for production traffic to find problems.

### Tools

- **k6** — modern, scriptable, JS-based.
- **Apache Bench (`ab`)** — simple, ancient, still useful.
- **wrk / wrk2** — fast, good for high-concurrency.
- **Locust** — Python-based, distributed.
- **JMeter** — feature-rich, GUI, common in enterprises.
- **Gatling** — Scala-based, complex scenarios.

### Test types

- **Smoke** — small load, verifies the system runs.
- **Load** — expected production traffic.
- **Stress** — beyond expected, until something breaks. Reveals limits and failure modes.
- **Soak** — moderate load for hours. Reveals leaks.
- **Spike** — sudden surge. Reveals flash-traffic behavior.

Run in a staging environment that resembles production. Numbers from your laptop are nearly useless for capacity planning.

### What to measure

- Throughput at sustainable load.
- p50/p95/p99 latency at various loads.
- Error rate at various loads.
- The "knee" — where latency climbs.
- Saturation point — what runs out first?

This answers "How much can we handle?" and "What scales us next?"

## Vertical vs horizontal scaling

At some point, optimization isn't enough — you need more raw capacity. There are two ways to get it.

### Vertical scaling (scaling up)

Replace the current machine with a bigger one: more CPU cores, more RAM, larger/faster disks (NVMe SSDs), faster NIC. Same architecture, just more powerful.

**Pros:**

- Simplest possible path — no architectural change, no code change, no new failure modes. Twice the CPU cores ≈ twice the request capacity.
- No distributed-systems tax — no consistency problems, no coordination overhead.
- Often cheaper than you'd expect at small-to-medium scale: one big box is usually cheaper than two half-sized boxes once you factor in load-balancer cost and operational overhead.

**Cons:**

- **Hard ceiling.** Every cloud provider has a largest instance. When you hit it, there's nowhere to go.
- **Single point of failure.** One machine crashes → full outage. Mitigable with standby + failover, but fundamentally you still have one primary.
- **No geographic distribution.** A single beefy server in us-east-1 doesn't help users in Mumbai; they pay the ping.
- **Superlinear cost near the top.** The biggest instances are disproportionately expensive per unit of capacity.

Stateful systems — databases especially — tend to start vertical and stay vertical for a long time. Running on a big single Postgres is a perfectly reasonable decision well into the millions-of-users range.

### Horizontal scaling (scaling out)

Instead of one big machine, run many smaller machines behind a load balancer. Traffic is spread across all of them.

**Pros:**

- **No ceiling.** Need more capacity? Add another instance. 5 instances each handling 1,000 RPS = 5,000 RPS, at least in theory.
- **Redundancy.** One instance crashes; traffic shifts to the rest. No outage.
- **Geographic distribution.** Place instances in multiple regions; the load balancer routes each user to the nearest one.

**Cons: it doesn't eliminate problems, it transforms them.**

The moment you add a second instance, a cascade of questions appears, and every one of them has a real answer that costs real complexity:

- How do we distribute requests across instances? → a **load balancer**, and a choice of algorithm (round-robin, least-connections, consistent-hash).
- How do the instances stay in sync with each other? If instance A updates a user's profile, how does instance B find out? → shared state (Redis, DB), or explicit fan-out.
- What happens when the network between instances fails? Can they make conflicting decisions?
- How does the LB know an instance has died and stop routing to it? → **health checks**, and a policy for re-admitting an instance once it recovers.
- What happens to the requests that were in-flight on the instance that died? → idempotency + retries ([Part 13](./part-13-task-queues.md)).
- How do you do something that must happen exactly once, like a cron job, when there are 10 instances? → **leader election** / distributed coordination.

These all have answers, but the answers are distributed-systems engineering, with its own failure modes and trade-offs. The honest framing: **distributed systems don't make your problems go away — they swap one set of problems (hardware ceilings, SPOFs) for a different set (consistency, partitions, coordination).** Sometimes that swap is obviously worth it. Sometimes it isn't.

### Prerequisites for going horizontal

Your stateless tier needs to actually be stateless:

- **Shared session storage** (Redis, DB) — not in-memory per process.
- **Shared cache** ([Part 12](./part-12-caching.md)).
- **Idempotent operations** ([Part 13](./part-13-task-queues.md)).
- **Load balancer** (Nginx, HAProxy, AWS ALB).
- **Distributed coordination** for things like leader election, scheduled jobs, and distributed locks.
- **Shared/external connection pool** (see PgBouncer above) so the DB doesn't get flooded when you add instances.

Stateful services (databases, queues) need more thought: read replicas, sharding, consensus protocols. Much more in [Part 28](./part-28-devops.md).

The pragmatic ordering most teams follow:

1. Scale the app vertically first — it's cheap and painless.
2. **Then** make the app stateless (sessions out of process memory, no local file writes, etc.).
3. **Then** go horizontal on the app tier.
4. Keep the database vertical as long as possible; it's the hardest thing to scale horizontally.

## Statelessness: the key enabler

Everything about horizontal scaling hinges on one property: **no single instance holds data that other instances can't access**. If it does, horizontal scaling silently breaks.

### What goes wrong without it

Imagine three app instances A, B, C behind a load balancer.

**Sessions in process memory.** User logs in — request lands on A, A creates a session and stores it in an in-memory dict. Next request lands on B. B doesn't have the session. User sees a 401 "please log in." They log in again, request lands on C, same story. The app looks broken, intermittently, in ways that are almost impossible to reproduce locally (where there's only one instance).

**Files on local disk.** User uploads an avatar — request lands on A, A writes the file to `./uploads/`. User reloads, request lands on C, C looks in its `./uploads/` and finds nothing. Avatar appears and disappears at random.

**Local SQLite, local cache, local log files** — all the same failure mode.

### The rule

**Anything that needs to survive between requests lives outside the instances, in a place all instances can reach.**

| Kind of state | Wrong | Right |
|---|---|---|
| Sessions / auth | In-process dict | Redis, DB |
| Uploaded files | Local disk | S3, Cloudflare R2, MinIO |
| Cached data | Per-instance map | Redis / Memcached ([Part 12](./part-12-caching.md)) |
| Database | SQLite on instance | Postgres / managed DB |
| Logs | Local file | Stdout → shipper → central store ([Part 17](./part-17-observability.md)) |

Once every instance is interchangeable — any request can go to any instance and produce the same result — horizontal scaling works. Not until.

## Load balancers

The moment you add a second instance, you need a component that sits in front of them and decides which instance gets each request. That's the **load balancer** (LB).

```
  clients ──► load balancer ──┬──► instance A
                              ├──► instance B
                              └──► instance C
```

Every request hits the LB; the LB picks an instance, forwards the request, relays the response back. The interesting part is *how* it picks.

### Load balancing algorithms

**Round-robin.** Rotate through instances in order: A, B, C, A, B, C, … Simplest possible algorithm. Works well when all instances are roughly the same size *and* all requests are roughly the same cost.

Breaks down when requests vary wildly in cost. Imagine 1 in 5 requests is a heavy one (external API + DB write + index updates, ~2 s). If the heavy requests happen to cluster on instance A, A drowns while B and C sit idle. Round-robin has no way to know.

**Weighted round-robin.** Same rotation, but with per-instance weights. An instance with 8 GB RAM / 4 cores gets weight 2; a 4 GB / 2-core instance gets weight 1. Traffic splits proportionally. Useful when the pool is heterogeneous.

**Least connections.** Forward each request to the instance currently holding the fewest active connections. Smarter than round-robin because a heavy in-flight request keeps a connection open longer, so the instance that's already busy with a slow query naturally gets fewer new requests. Works well when request cost varies.

**Weighted least connections.** Least-connections with capacity weights.

**Least response time.** Route to the instance with the lowest recent average response time. Penalises instances that are struggling — they get less traffic until they recover.

**Resource-based.** Route based on current CPU / memory usage reported by each instance. Overloaded boxes get less traffic; underused boxes get more.

Most real systems start with **least connections** or **round-robin** and tune from there. Beyond a certain complexity, adaptive algorithms (least response time, resource-based) help, but they require reliable telemetry back to the LB.

### Health checks

What happens when instance A crashes and round-robin is still happily sending it every third request? One in three users gets a 502. That's unacceptable.

The fix is a **health check**: the LB periodically (every 1-5 s) hits a lightweight endpoint on each instance — e.g. `GET /healthz` — and expects a 2xx. If an instance starts returning non-2xx or stops answering, the LB **marks it unhealthy** and stops routing real traffic to it. It keeps probing in the background; when the instance recovers and starts answering 200 again, the LB returns it to rotation.

```
          ┌── healthz every 2s ──► A ✓
  LB ─────┼── healthz every 2s ──► B ✗ (removed)
          └── healthz every 2s ──► C ✓
```

Health checks are the difference between "one instance dying causes a partial outage" and "one instance dying is invisible to users." Every production horizontal setup needs them.

See also readiness probes and graceful shutdown in [Part 18](./part-18-graceful-shutdown.md) — the same endpoint typically does double duty.

## Scaling the database tier

Once the app tier is stateless and horizontal, the next bottleneck is almost always the database. But databases are **stateful**, which is exactly the property that made horizontal scaling easy for the app tier. You can't just spawn more Postgres instances and have them magically share data.

There are two mainstream techniques.

### Read replicas

A read replica is a copy of the primary database that stays in sync via streaming replication. The rule is strict: **writes go to the primary, reads go to replicas.**

```
 writes  ─────────► primary  ───(replication)──► replica A (reads)
                                             └──► replica B (reads)
                                             └──► replica C (reads)
```

Two big wins:

- **Load split.** In typical SaaS workloads, 70-90% of DB traffic is reads (selects, joins, lookups). Offloading that to replicas means the primary only handles the 10-30% that's writes — a huge capacity increase with almost no code change.
- **Geographic proximity.** Put the primary in us-east and replicas in Mumbai, Frankfurt, Tokyo. Users in those regions get sub-20 ms DB reads instead of 200 ms round trips.

Postgres, MySQL, SQL Server, and every managed DB (RDS, Cloud SQL, Neon, etc.) support this with a few config toggles.

#### The catch: replication lag

Replication isn't instant. Data travels over the network from primary to replicas; the physical distance sets a floor on latency. US ↔ India over fibre is ~200 ms round-trip *at the speed of light*. You cannot beat physics.

This creates a **read-your-writes** problem:

1. User in Mumbai updates their display name: request → Mumbai app instance → primary in us-east. Primary commits. Returns 200.
2. Front-end immediately fires a `GET /me` to refresh the page — a read.
3. The read goes to the Mumbai replica. But the replication hasn't arrived yet (it will in another 150 ms). The replica still has the old name.
4. User sees the old name. "Did my update work?"

Common mitigations:

- **Route-after-write.** For a short window (say, 5 s) after a write to a row, route that user's reads for that resource to the primary.
- **Wait for replication.** Block the read until the replica catches up (only practical for lightly-used data).
- **Front-end delay.** Don't refetch immediately; wait a few hundred ms, or use the write response to update the UI locally.
- **Accept eventual consistency.** For non-critical data (news feed timestamps, view counters), staleness is fine.

Consistency vs. latency is the perennial distributed-systems trade-off — see the CAP theorem discussion in [Part 10](./part-10-databases.md).

### Sharding (partitioning)

Read replicas help with read load but don't help with **write load or with table size**. A 500 GB `orders` table is slow to query no matter how many replicas you have, because each replica still has the full 500 GB.

Sharding splits one logical table across multiple physical DBs by some **shard key**:

```
 orders (by created_at)
   ├── shard 1: Jan–Jun 2024  (DB instance 1)
   ├── shard 2: Jul–Dec 2024  (DB instance 2)
   └── shard 3: Jan–Jun 2025  (DB instance 3)
```

Or by `user_id` hash, geographic region, or tenant ID. The routing layer (your app, a middleware like Vitess, or a distributed DB) looks at the shard key and sends the query to the right shard.

Benefits: each shard holds a fraction of the data → queries are faster; write load is split across N instances.

Costs:

- **Choosing a shard key is hard.** Get it wrong and one shard gets all the hot traffic ("hot shard"), another sits idle. Hard to change once data is in.
- **Cross-shard queries are painful.** A query spanning multiple shards has to fan out and merge. Analytics becomes a separate problem.
- **Transactions that span shards are a research problem.** 2PC, Saga patterns, lots of pain.

Rule of thumb: **avoid sharding as long as you can**. A vertically-scaled Postgres with read replicas carries most SaaS applications further than people expect.

### Modern distributed databases

Since 2020-ish, a category of databases has emerged that handles replication, sharding, and distributed consistency for you — you interact with them like a single Postgres or MySQL.

- **PlanetScale** — MySQL-compatible, built on Vitess (the same sharding layer that runs YouTube).
- **Neon** — Postgres, serverless, storage/compute separated; written in Rust.
- **CockroachDB** — Postgres-compatible, globally distributed, strong consistency.
- **YugabyteDB** — similar to CockroachDB, Postgres-compatible, distributed SQL.
- **TiDB** — MySQL-compatible, distributed SQL.

These aren't magic — they still have to solve the CAP-theorem trade-offs — but they handle the operational complexity behind a familiar SQL interface. If you're starting something now and you're worried about scaling the DB later, reaching for one of these is often cheaper than growing into a custom sharding scheme.

### What you actually do day-to-day

Unless you're on a database team, you almost never run replication or sharding yourself. A managed provider (RDS, Cloud SQL, Neon, PlanetScale) handles it. Your job is:

- Know what replication and sharding *are*, so you can choose a provider and configure it sensibly.
- Know where replicas live (regions, read-after-write issues).
- Know what your shard key is, if sharded, and write queries that use it.

## Content delivery networks (CDNs)

Everything above scales **compute** closer to your capacity needs. CDNs solve a different problem: **scaling geography**.

### The physics problem

Data travels through fibre-optic cables at roughly **200,000 km/s** (about 2/3 the speed of light in vacuum). This is a hard physical ceiling — no amount of engineering beats it.

Tokyo ↔ us-east-1 (North Virginia) is roughly 10,000 km each way. Round trip = 20,000 km ÷ 200,000 km/s ≈ **100 ms just for the network**. Add 50-200 ms of server processing, DB query, external API call, and a Tokyo user's "fast" response is 300-800 ms before the browser even starts parsing.

You can't fix this by adding servers in Virginia. You need to move the content closer to the user.

### How CDNs work

A CDN is a network of **edge nodes** (also called **PoPs** — points of presence) scattered around the world — typically dozens to hundreds, often co-located with major ISPs. When a user requests cached content, DNS routing sends them to the nearest edge node instead of your origin server.

```
Tokyo user ──► Tokyo PoP (cache hit)          → 2-5 ms
Tokyo user ──► Tokyo PoP (miss) ──► us-east    → 100 ms (but only on miss)
```

The same 100 ms round trip collapses to 2-5 ms for cached content. Orders-of-magnitude improvement, for free, per user.

### What to put on a CDN

1. **Static assets.** JS bundles, CSS, HTML, images, fonts, videos. These rarely change; perfect cache candidates. SPAs, static sites, Next.js builds all live here.
2. **Cacheable API responses.** Things that don't vary per user or change rarely: product catalogs, article contents, public feeds. Cache at the edge with a sensible TTL; invalidate via **purging** (Cloudflare's tags, for example — attach a tag to a cached response, then purge all responses with that tag when the underlying data changes).
3. **Security.** Any decent CDN (Cloudflare, Fastly, CloudFront) absorbs DDoS attacks before they reach your origin. A botnet firing 1 Tbps at your server gets distributed across the CDN's global network, and the CDN applies rate limits, challenges suspicious traffic with CAPTCHA, and drops obvious attack patterns. This is one of the biggest operational wins of putting Cloudflare in front of a small server.

### How to think about it

The CDN is the front door. Your origin is the kitchen. Anything that doesn't *have* to be cooked fresh — serve it from the front door.

## Edge computing

Traditional CDNs cache static content. **Edge computing** runs *code* at the same edge nodes — so you can do work close to the user, not just serve files close to the user.

```
 user ──► edge node (runs your function) ──(if needed)──► origin server
```

The canonical example: **authentication at the edge**. A user in Tokyo sends an authenticated request to a US-based API. In the traditional model, the request makes the 100 ms round trip, the server checks the session cookie, discovers it's invalid, and returns a 401. Total: 100+ ms to tell the user "you're not logged in."

At the edge, the same check happens in a node 5 ms away. Invalid requests get rejected in 5-10 ms; only valid ones make it to the origin. Origin load drops, user latency for rejected requests drops.

Other common edge-compute use cases: per-user A/B test bucketing, geolocation-based routing, serving localized content (Japanese UI for `Accept-Language: ja`), request rewriting, and API response caching with logic.

### Constraints

Edge nodes are constrained compared to origin servers:

- **Limited resources.** Edge machines co-locate with ISP infrastructure; they're not full data centres. Expect small RAM budgets per function, short execution time limits, constrained CPU.
- **Limited runtime.** Cloudflare Workers, for instance, run **V8 isolates** (the JS engine from Chrome). No filesystem, no arbitrary TCP connections, no long-lived state. Your code has to fit the sandbox.
- **Not a replacement for origin.** Heavy computation, complex transactions, large DB interactions — still go to origin. Edge handles what's fast and what benefits from proximity.

Cloudflare Workers, AWS Lambda@Edge, Vercel Edge Functions, and Deno Deploy are the common platforms.

## Asynchronous processing as a scaling lever

Full coverage in [Part 13](./part-13-task-queues.md). The scaling framing:

**The fastest response is the one where the user doesn't wait for work they don't need synchronously.**

Example — invite flow:

```
 synchronous: enter email → save invite row (80 ms) → send email (300 ms) → respond  = 400 ms
 async:       enter email → save invite row (80 ms) → enqueue email job → respond   = ~100 ms
                                                      worker sends email in bg
```

The user's perceived latency drops 4×, and the email still goes out. The email API outage doesn't take your signup flow down with it.

Example — delete account:

```
 synchronous: 8 DELETE queries across 8 tables, each 500 ms = 4 s user-facing
 async:       mark account as "pending deletion" (50 ms), enqueue cascade job, respond
              worker deletes in background, takes whatever time it needs
```

Anything the user doesn't need in the response belongs in a queue: emails, notifications, webhook delivery, report generation, thumbnail generation, search indexing, cleanup cascades, analytics events. The handler gets shorter, the origin server gets smaller, and failure of a downstream becomes a retry instead of a 500.

This is usually the *easiest* scaling win available. Identify synchronous work in hot paths that doesn't have to be synchronous, push it to a queue.

## Microservices vs monolith

The buzzword question. Worth understanding because it's pitched as a scaling solution and it's really an **organisational** one.

### Monolith

A single deployable unit: one codebase, one build, one process (or many copies of the same process behind an LB). All features — auth, orders, payments, notifications — live as modules in the same app.

Pros: simple to develop, test, refactor, deploy. Transactions are trivial. No network between modules. One debugger attached to one process sees the whole request.

For most products, most of the time, a monolith is the right answer. You can take a well-written monolith a very long way — Shopify, GitHub, Stack Overflow, Basecamp have all famously run huge traffic on monoliths.

### Microservices

Split the system into independently deployable services, each with its own codebase, DB, team, and deploy cycle. Services communicate over the network (HTTP, gRPC, message queues).

**Microservices are primarily about scaling *teams*, not machines.** A 30-engineer company can ship fine on a monolith. A 500-engineer company steps on each other constantly in one codebase — merge conflicts, deploy collisions, unclear ownership, test-suite bloat. Splitting into services is a way to give each team its own codebase, its own deploy cadence, its own failure domain.

Real benefits when you have them:

- **Independent deployment.** Payments team ships on Tuesday without waiting for notifications team.
- **Independent scaling.** Image processing needs 10× the CPU of notifications? Scale just that service.
- **Technology heterogeneity.** Markdown parsing in Node (for the npm ecosystem), image resizing in Go (for CPU speed), ML inference in Python.

Real costs:

- **Network everywhere.** Every in-process call becomes a network call with latency, retries, timeouts, and failure modes.
- **Distributed debugging.** A single user request crosses 4 services; understanding it means correlating logs across all 4. Distributed tracing ([Part 17](./part-17-observability.md)) goes from nice-to-have to essential.
- **Data consistency.** Each service typically has its own DB. Transactions that used to be one `BEGIN ... COMMIT` become Sagas or eventual consistency schemes.
- **Operational surface.** N services = N deploy pipelines, N monitoring dashboards, N on-call rotations, N security reviews.

### When to split

Honest checklist:

- Team is big enough that coordination in one codebase is painful (ballpark: 100+ engineers).
- One part of the system has *very* different scaling needs than the rest.
- One part needs a fundamentally different tech stack.
- You have the operational maturity — distributed tracing, service mesh, centralised logging — to run it.

If none of these, **stay a monolith**. The complexity of microservices is real and the benefits are over-sold.

## Serverless

The other modern scaling pattern. Like microservices, widely hyped, selectively useful.

### What problem it solves

With traditional servers, you decide *ahead of time* how much capacity to provision: how many instances, each with what RAM / CPU / disk.

Get it wrong in either direction:

- **Under-provision.** Traffic spike → crashes or 5-second response times → lost users.
- **Over-provision.** Paying for 32 GB / 4 cores you only use 20% of.

Autoscaling helps but has three well-known limits:

- **Boot time.** Spinning a new instance involves booting an OS and starting your app — seconds to minutes. A 30-second traffic spike is over before autoscaling reacts.
- **Reactive, not predictive.** The scaler only reacts after utilisation crosses a threshold, by which point users are already seeing degraded performance.
- **Floor and ceiling.** `min_instances` is your always-on cost. `max_instances` is your ceiling; hit it and you crash anyway (or your bill explodes).

### Serverless computing

Serverless flips the model. You don't provision machines; you provide **functions** (your code) and **event triggers** (HTTP routes, queue messages, file uploads). The provider handles machines.

```
 request → API gateway → (maybe) spin up a fresh container → run your function → return → idle/destroy
```

No requests → zero cost. Huge spike → provider scales to N executions in parallel. You pay per **execution time** (often per ms of CPU / GB-ms of memory).

The math fundamentally changes: no more always-on minimum. Great for unpredictable or bursty traffic, and for workloads that idle most of the time.

### Trade-offs

- **Cold starts.** The *first* request after idling spins up a new container, which takes time. For ordinary server frameworks (Java, Django, Rails), cold starts can be 500 ms–5 s — unacceptable for user-facing APIs. Two mitigations in practice:
  - **Keep instances warm** by pinging them periodically. Somewhat defeats the "pay nothing when idle" pitch.
  - **Use thinner runtimes.** AWS Lambda uses **Firecracker** microVMs (fast boot). Cloudflare Workers use **V8 isolates** (no OS boot, ~5 ms cold starts, at the cost of a very constrained runtime).
- **Execution limits.** Most serverless platforms cap function runtime (AWS Lambda: 15 min). Long-running jobs need something else.
- **Statelessness.** No persistent TCP, no WebSockets in the classic sense, no local filesystem — each invocation can run on a different container. DB connection pools become a problem (hence serverless-friendly DBs like Neon that tolerate ephemeral clients).
- **Debugging.** No long-lived process to attach to. Tracing and structured logs are the only visibility you get.

### When to use

Good fits:

- Event-driven work: image resizing on upload, thumbnail generation, webhook fan-out, queue workers, scheduled jobs.
- Spiky, unpredictable traffic with long idle periods — internal tools, side projects, low-traffic APIs.
- Glue code at the edge (auth checks, routing logic).

Poor fits:

- Latency-sensitive user-facing APIs where cold starts show up.
- Long-running workloads.
- High DB-connection-fanout services — each function invocation wants a connection, and without a pooler you melt the DB.

Serverless is a powerful tool for specific cases. It's not a universal replacement for servers, no matter what the marketing says.

## Graceful degradation

Beyond capacity, the goal is to keep serving as much as possible — not to fail completely.

- **Load shedding** — reject excess rather than queue. Better to fast-fail 1% than slow every request.
- **Throttling** — slow low-priority work so high-priority gets resources.
- **Fallbacks** — return a degraded response (cached, default, partial). [Part 15](./part-15-error-handling.md).
- **Circuit breakers** — stop calling failing services to free resources.
- **Bounded queueing with timeouts.**

The opposite is **cascading failure**: a slow downstream backs up upstreams which slow their callers, and the whole system tips. Aggressive timeouts and circuit breakers prevent this.

## Premature vs delayed optimization

Two failure modes:

- **Premature**: complicating code to optimize something that doesn't matter. Wastes time, harms maintainability.
- **Delayed**: putting it off until the only fix is a rewrite.

The discipline:

1. Write clear, simple, correct code first.
2. Measure under realistic load.
3. Optimize the actual bottleneck.
4. Re-measure to confirm.

Exception: anything fundamentally O(N²) at scale should be designed correctly from the start.

## Offload non-critical work

From [Part 13](./part-13-task-queues.md): work the user doesn't need to wait for shouldn't be in the request path.

- Sending emails — queue.
- Webhooks — queue.
- Image processing — queue.
- Analytics events — fire-and-forget or queue.
- Cache warming — background.
- Search index updates — async.
- Audit logs — non-blocking.

The handler does the minimum needed for a response and offloads the rest.

## Mental models to take away

Techniques age; mental models don't. After all the specific tools (load balancers, CDNs, Redis, Lambda, PgBouncer), the principles that survive from this chapter:

### 1. Start with the problem, not the solution

Every technique in this chapter is a solution. Before reaching for one, identify the problem. **Measure first.** What's actually slow? By how much? Which component? Under what conditions? If you can't answer those, you're guessing — and optimising the wrong thing is worse than doing nothing, because it gives you the false sense that you've fixed something.

Wire up observability ([Part 17](./part-17-observability.md)) so the question "where is the time going?" has an answer you can look up instead of guess at.

### 2. Prefer simple solutions

Complexity has costs that compound: every component is another thing to deploy, monitor, debug, secure, and explain to the next engineer. Accept complexity *only when simplicity is genuinely insufficient*.

- A bigger Postgres is simpler than sharding.
- A monolith is simpler than microservices.
- An in-process cache + a better query is simpler than Redis.
- A good index is simpler than a cache.
- A single well-sized VM is simpler than Kubernetes.

This doesn't mean always pick the simplest option — sometimes complexity is warranted. It means the burden of proof is on the complicated solution.

### 3. Scale for the problem you have

You don't need to handle a million users on day one. Most products never reach a million users. Build for your current scale with reasonable headroom for near-term growth.

Generic advice from Netflix / Google / Facebook engineering blogs describes *their* problems, at *their* scale, with *their* team. Your application is not theirs. Measure your system, learn where *your* bottlenecks are, and solve *those*.

### 4. Observability is the one thing you should add early

Principle 2 says "prefer simple." Observability is the exception: **put it in from day one**, even in simple apps. The reason is circular but true: you can't follow principle 1 (measure first) without it, and the moment you need it is usually the moment it's hardest to add (mid-incident, with prod on fire).

Logs, metrics, and traces from the beginning. Not after the first outage.

### 5. Scaling is a mindset, not a checklist

You will never learn everything about performance and scaling from reading. You learn by building systems, watching them struggle under real load, trying optimisations, measuring whether they helped, and internalising the patterns over time.

Your job isn't to predict every possible problem — it's to build systems that degrade gracefully when problems appear, and to develop the reflex to measure, diagnose, and fix quickly when they do.

## Common mistakes

- **Optimizing without measuring.** A week speeding up a once-per-minute function while a missing index burns the DB. Profile first.
- **Assuming the database is the bottleneck.** Often it isn't — synchronous loggers, third-party calls, JSON serialization, and payload size are quiet killers.
- **Believing laptop benchmarks.** Localhost differs from production by orders of magnitude.
- **Looking only at averages.** Hides tail behavior. Use percentiles.
- **Running the system at 95-100% utilization to "get value from the hardware."** You get unpredictable latency instead. 60-80% is the right target; the rest is headroom for bursts.
- **Indexing every column "just in case."** Writes slow dramatically and you end up with a database that's bad at both reads and writes.
- **Adding caches without understanding invalidation.** Solves performance, creates correctness bugs ([Part 12](./part-12-caching.md)).
- **Autoscaling app instances without an external DB pooler.** Each instance brings its own connection pool and eventually exhausts the database.
- **Scaling out before exhausting vertical.** A bigger Postgres is often easier than sharding.
- **Stateful in-memory data on horizontally-scaled servers.** Sessions in process memory mean the user's data lives on whichever instance they hit. Move to Redis.
- **No health checks on the load balancer.** A crashed instance keeps getting traffic, one in N users see 502s, and it's intermittent enough to be hard to debug.
- **Reaching for microservices before 100 engineers.** You pay all the complexity costs and get almost none of the organisational benefits.
- **Putting a latency-sensitive user-facing API on serverless without thinking about cold starts.** First user after an idle period gets a 2-second delay.
- **Assuming read replicas are consistent with the primary immediately after a write.** They aren't. Design for replication lag (read-your-writes mitigations) or your UI will lie to users.
- **Ignoring database fundamentals.** Indexes, joins, query plans — most performance problems are here ([Part 10](./part-10-databases.md)).
- **Synchronous calls to slow third parties in the hot path.** Push to a queue.
- **"We restart often, so leaks don't matter."** Fragile. Find and fix.
- **No load testing.** Production becomes the load test, in front of users.

## Exercises

1. Pick the slowest endpoint in your service. Profile one request: where does the time go? Identify the top three sources. Propose a fix for each and estimate the improvement. Implement one and re-measure.

2. A product manager asks: "our average response time is 120 ms, why are users complaining it's slow?" Write the two-paragraph response explaining why the average isn't the right number and what you'd ask them to look at instead. Include a concrete worked example with P50 / P95 / P99.

3. Your service handles 100 RPS comfortably with p99 of 200 ms. Marketing announces a 10× campaign for next week. List five specific things in priority order: what to check, change, and add to monitoring.

4. You discover a classic N+1 endpoint. Rewrite it three ways: with a JOIN, with a batched second query, and with a cache. Discuss the trade-offs and which you'd ship.

5. Your team runs 10 app instances, each with a driver-internal pool of 25 Postgres connections. The DB is a Postgres with a 300-connection cap. Traffic doubles, the autoscaler spins up 5 more instances, and the application starts returning "too many clients already" errors. Diagnose the root cause, explain why it happened, and describe two different fixes (one short-term, one architectural).

6. A user in Mumbai reports: "I updated my profile name, refreshed, and it still shows the old name. I refreshed again and now it's correct." Your architecture is a primary Postgres in us-east-1 with a read replica in ap-south-1. Explain what's happening, and list three different ways to fix it, with the trade-offs of each.

7. You're deciding whether to split your monolith into microservices. Your team is 25 engineers. Traffic is 1,000 RPS. One module — image processing — uses 60% of CPU while the rest use 10%. Write the decision: split, don't split, or split only that module. Justify it in terms of the organisational vs. technical motivations for microservices.

8. A product manager says: "Let's move everything to serverless — it scales automatically and we save money." Identify three specific parts of a typical SaaS backend where this is a great idea, and three where it would be a disaster. Explain each in one sentence.

When ready, continue to [Part 21: Concurrency and Parallelism](./part-21-concurrency.md).
