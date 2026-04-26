# Part 20: Scaling and Performance

**Performance** is how fast a single request is. **Scale** is how many requests per second the system handles. A backend that performs well at 10 RPS can fail at 1,000 — not because requests slow down, but because connections, memory, or coordination capacity run out.

---

## Performance metrics

Measure before optimizing.

### Latency

End-to-end time from user click to rendered response. What users feel when they say "your app is slow."

#### Why averages lie

A service with 1,000,000 requests/day and 100 ms average latency sounds fine. Dig into the distribution:

- 99% complete under 50 ms
- 1% take 5 seconds

That 1% is **10,000 users/day staring at a loader for 5 seconds** — invisible in the mean. Use **percentiles**.

#### Percentiles (P50 / P95 / P99)

- **P50** — median; the typical experience.
- **P95** — 5% of users experience worse.
- **P99** — 1% of users experience worse. The slow tail.
- **P99.9** — rare edge cases.

> The P99 tail contains your most complex requests — the cart checkout with 30 items, the fraud-checked payment, the year-of-data report. These are often your most valuable customers doing the most valuable work.

### Throughput

Requests per second (RPS). Throughput trades off with latency: as load rises, latency rises — but **not linearly**. Latency stays flat through most of the range and turns upward sharply near saturation. Finding that "knee" is the practical meaning of capacity planning.

### Utilization and the exponential latency curve

> **The single most important mental model in this chapter.**

**Utilization** = fraction of system capacity in use. 0% = idle. 100% = fully saturated.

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

**Production systems run at 60–80% target utilization.** The 20–40% headroom is not waste — it's the price of predictable latency.

Two reasons: (1) traffic arrives in bursts, not at a steady rate — average 40% load easily spikes to 120% of that; (2) variance stacks — one slow request queues those behind it, compounding latency near the knee.

### Resource utilization in practice

- **CPU** — saturation around 70–80%; above that, queueing spikes latency.
- **Memory** — OOM kills your process.
- **Disk I/O** — IOPS and bandwidth. Disk-bound queries serialize here.
- **Network** — bytes per second. Cheap until cloud egress fees hit.
- **Connections** — TCP, DB pool, file descriptors.

### Error rate

A "fast" service that errors 30% of the time is not fast.

### Saturation indicators

- Queue depth growing.
- Connection pool exhaustion.
- GC pauses, load average climbing.
- p99 spiking while p50 stays flat — classic contention sign.

---

## Identifying bottlenecks: measure, don't guess

A performance problem has one **bottleneck** — one resource holding everything else back. Optimizing anything else is wasted effort.

### A story

`PATCH /products/:id` is reported slow. First instinct: the database. Add Redis. Deploy. Still slow.

Actually instrument the handler:

- DB query: 10 ms
- Redis: 5 ms
- Business logic: 3 ms
- **Synchronous write to remote logging service: 500 ms**

The logger was writing to Elasticsearch **inline on the request path**. Five minutes of measuring would have caught it.

In real backends the culprit is frequently invisible: JSON serialization of a giant payload, a synchronous third-party call, a poorly-configured logger, a middleware running on every request.

**The discipline:**

1. Establish a baseline under realistic load.
2. Profile / trace.
3. Hypothesize and change **one** thing.
4. Measure again.
5. Repeat on the new bottleneck.

> "Premature optimization is the root of all evil" (Knuth) = don't optimize without measuring; you will get it wrong.

### Profiling vs distributed tracing

**Profilers** sample the call stack and report CPU consumption. Visualized as **flame graphs** — wider bar = more time. Excellent for CPU-bound work (tight loops, bad algorithms, expensive serialization). Weak at I/O-bound work — the function looks idle while it's waiting.

**Distributed tracing** instruments each boundary and records timestamps as a request moves through the system:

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

> Rule: **reach for a profiler when CPU is high; reach for traces when CPU is low but latency is high.**

### Profiling tools

- **Python**: `cProfile`, `py-spy`, `scalene`
- **Go**: built-in pprof (CPU, heap, goroutine, mutex)
- **Java**: async-profiler, YourKit, JProfiler
- **Node**: `--prof`, Clinic.js, 0x
- **Tracing**: OpenTelemetry + Jaeger / Tempo / Datadog APM — see [Part 17](./part-17-observability.md)

Database: `EXPLAIN ANALYZE`, slow query logs, `pg_stat_statements`.

OS-level: `htop`, `vmstat`, `iostat`, `netstat`, `perf`/`bpftrace`.

---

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

In most services, **the database is the bottleneck**. Check queries before reaching for fancier solutions.

---

## Database query optimization

Highest-leverage area. Common issues:

### N+1 queries

```python
# 1 + N queries — 51 queries for 50 posts
posts = db.query("SELECT * FROM posts LIMIT 50")
for post in posts:
    post.author = db.query("SELECT * FROM users WHERE id = %s", post.author_id)
```

Fix with a join:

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

ORMs hide N+1s. SQLAlchemy's `selectinload`/`joinedload`, Django's `select_related`/`prefetch_related` exist for this.

### Missing indexes

No index on `WHERE email = %s` → **sequential scan** (O(N)). With an index → **index scan** (O(log N)). On a million rows: ~500 ms vs ~0.5 ms.

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'ada@example.com';
-- "Index Scan using users_email_idx" → good
-- "Seq Scan on users" → bad, add an index
```

Index columns you filter on, join on, or sort by. Always index foreign keys ([Part 10](./part-10-databases.md)).

#### Indexes cost writes

Every `INSERT`, `UPDATE` (on indexed column), and `DELETE` must update every index on the table. Over-indexing makes writes grind.

Right default:

- Primary key (auto-indexed).
- Foreign keys (Postgres does **not** auto-index — do it yourself).
- Obviously-needed columns at schema time (`email`, `slug`).
- Everything else: **wait until traces show an actual slow query**.

#### Composite indexes — order matters

A `(user_id, created_at)` index supports:

- `WHERE user_id = ?` ✓
- `WHERE user_id = ? AND created_at > ?` ✓
- `WHERE created_at > ?` ✗ — the index is useless without the leading column.

Put the column most likely to be filtered alone as the leading column.

#### Covering indexes

A **covering index** includes extra columns so the query is answered entirely from the index — no table read.

```sql
-- For: SELECT id, name FROM departments WHERE name = 'Eng'
CREATE INDEX idx_departments_name ON departments (name) INCLUDE (id);
```

Targeted optimization for hot read paths. Measure before using.

### Over-fetching

```sql
SELECT * FROM users WHERE id = 42;
```

If the row has a 60 KB blob and you need 50 bytes, you moved 60 KB for nothing. Select what you need.

### Wrong joins

`LEFT` when `INNER` suffices; joins in the wrong order; unnecessary joins. Check the query plan.

### Query in a hot loop

Anything inside a tight loop that hits the DB. Move out, batch, cache, or pre-compute.

### Connection pooling

Opening a Postgres connection costs: TCP handshake, TLS, auth, session state, and several MB of server memory. Takes 5–50 ms. At one connection per request, that's paid on every request.

Postgres also has a hard ceiling on concurrent connections (100–500 typically). Exhaust it and the database **rejects new connections** — everything fails.

A **connection pool** keeps a small fixed set of open connections and reuses them across thousands of requests.

#### Internal vs external pooling

**Internal pooling** lives in your app driver (SQLAlchemy, `pgx`, `node-postgres`). Fine for a single instance. With horizontal scaling, the math gets dangerous:

```
10 app instances × 20 conns/instance = 200 connections to the DB
+ autoscaler adds 10 more in a burst
= 400 connections — past the 300 cap → DB rejects everyone
```

Your autoscaler solves the app-tier problem and simultaneously **creates a database-tier problem**.

**External pooling** — a dedicated pooler like **PgBouncer** between apps and DB:

```
100 app instances ──┐
                    ├── PgBouncer (holds 150 real DB conns) ──── Postgres
100 app instances ──┘
```

DB connection count is capped by the pooler regardless of how many app instances exist.

> Use the driver's internal pool for small deployments; add PgBouncer before horizontal scaling or the moment DB connection saturation is a concern.

### Lazy loading

ORMs lazy-load on attribute access, hiding queries. Eager-load when you know you'll need related data.

---

## Caching

Full detail in [Part 12](./part-12-caching.md). Once the DB is well-indexed, pooled, and tuned and it's *still* your bottleneck, caching is the next lever.

A 60-second cache in front of a 200 ms query hit 1,000 times per minute saves ~1,000 queries and drops latency from 200 ms to 1 ms for ~99% of requests.

### The hard part: invalidation

> *"There are only two hard things in computer science: cache invalidation and naming things."* — Phil Karlton

- **Time-based (TTL)**: cache entry expires; next request refills. Simple, no coordination. Trade-off: short TTL = more misses; long TTL = stale data.
- **Event-based**: invalidate or update on every write. Perfectly fresh. Must invalidate in every code path that changes the data — miss one and users silently see stale data.

Most real systems combine both: event-based as primary, TTL as safety net.

### Where the cache lives

- **Local (in-process)** — `dict`, `lru_cache`. Microsecond access, zero network. Multiple instances each have their own copy → **inconsistency**.
- **Distributed** — Redis / Memcached / Valkey. One shared cache, all instances see the same data. ~0.5–2 ms network round-trip.
- **Tiered** — small local cache for hot data, distributed behind it. Best of both, double-invalidation complexity.

### Caching patterns

- **Cache-aside (lazy loading)**: read → check cache → miss → read DB → write to cache → return. Write → update DB → invalidate cache. Default.
- **Write-through**: every write goes to both cache and DB. Never a miss after write; writes are slower.
- **Write-behind (write-back)**: write to cache, respond, flush to DB async. Fast writes; risk data loss on crash.

Cache-aside is the safe default.

### Cache hit ratio

**Cache hit ratio** = requests served from cache / total requests.

- 90%+ → good.
- 50% → mediocre — check TTLs and cache size.
- 20% → something is wrong — TTL too short, cache too small, or access patterns don't match.

> A low hit ratio is almost always a **product insight** problem: you don't understand your users' access patterns well enough.

---

## Batch processing

Many small operations are slower than one big one:

- 1,000 single-row inserts: ~1 second.
- 1 insert with 1,000 rows: ~10 ms.

Apply everywhere: insert, update, notify, query with `IN (...)`. Sensible batch size: 100–10,000.

---

## Memory management

A leaking process eventually crashes or triggers OOM kills.

Common leak sources: unclosed file handles or DB connections, unbounded caches, background tasks holding references to large objects, unregistered event listeners (Node), accumulating logs in memory, holding generator results.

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

---

## Network overhead

### Payload size

A 5 MB response sent to thousands of clients is a bandwidth problem and slow UX.

- Strip unused fields; sparse fieldsets / GraphQL.
- Compress (gzip / Brotli) — JSON compresses 5–10×.
- Use binary formats (Protobuf, MessagePack) for service-to-service.

### Round-trip count

A page making 30 sequential API calls is slow regardless of per-call speed.

- **Batch endpoints**: `GET /api/users?ids=1,2,3,4,5`.
- **GraphQL** for client-driven aggregation.
- **HTTP/2 multiplexing** — parallel requests on one connection.
- **Server-side composition** (BFF service aggregating downstream calls).

### Keep-alive and connection reuse

A new TCP connection costs an RTT or two with TLS. Reuse it.

```python
# BAD — new connection each time
def fetch():
    return requests.get(URL).json()

# GOOD — session reuses the connection
session = requests.Session()
def fetch():
    return session.get(URL).json()
```

---

## Compression

CPU on the server for less data on the wire.

- **Brotli** for static assets (better ratio than gzip).
- **gzip** for dynamic responses (universal, fast).
- Don't compress already-compressed content (images, video).
- Don't compress tiny payloads — overhead exceeds savings.

Reverse proxies (Nginx, Cloudflare) handle this automatically.

---

## Quiet sources of slowness

- **Synchronous calls to external services in the hot path** — move to background tasks ([Part 13](./part-13-task-queues.md)).
- **Logging too much** — every line costs CPU and disk.
- **Heavy regex** — catastrophic backtracking. Test with adversarial input.
- **TLS in unnecessary places** — terminate at the LB for internal traffic.
- **Re-serializing the same JSON** — cache the serialized output.
- **String concatenation in loops** — use `"".join(...)` or `StringBuilder`.

---

## Performance testing

Don't wait for production traffic to find problems.

### Tools

- **k6** — modern, scriptable, JS-based.
- **Apache Bench (`ab`)** — simple, still useful.
- **wrk / wrk2** — fast, high-concurrency.
- **Locust** — Python-based, distributed.
- **JMeter** — feature-rich, GUI.
- **Gatling** — Scala-based, complex scenarios.

### Test types

- **Smoke** — small load, verifies the system runs.
- **Load** — expected production traffic.
- **Stress** — beyond expected, until something breaks. Reveals limits.
- **Soak** — moderate load for hours. Reveals leaks.
- **Spike** — sudden surge. Reveals flash-traffic behavior.

Run in a staging environment that resembles production. Laptop benchmarks are useless for capacity planning.

### What to measure

- Throughput at sustainable load.
- p50/p95/p99 latency at various loads.
- Error rate at various loads.
- The "knee" — where latency climbs.
- Saturation point — what runs out first?

---

## Vertical vs horizontal scaling

### Vertical scaling (scaling up)

Replace the machine with a bigger one: more CPU, RAM, faster disk, faster NIC. Same architecture, no code change.

**Pros:** simplest path, no distributed-systems tax, no consistency problems, often cheaper at small-to-medium scale.

**Cons:** hard ceiling (no larger instance exists), single point of failure, no geographic distribution, superlinear cost near the top.

Stateful systems — databases especially — tend to start vertical and stay vertical well into the millions-of-users range.

### Horizontal scaling (scaling out)

Run many smaller machines behind a load balancer.

**Pros:** no ceiling, redundancy (one instance dies, traffic shifts), geographic distribution.

**Cons: it doesn't eliminate problems, it transforms them.**

A second instance immediately raises:

- How to distribute requests → **load balancer**, choice of algorithm.
- How instances stay in sync → shared state (Redis, DB) or fan-out.
- What happens when the network fails between instances.
- How the LB detects and removes a dead instance → **health checks**.
- What happens to in-flight requests on a dead instance → idempotency + retries ([Part 13](./part-13-task-queues.md)).
- How to run a job exactly once across 10 instances → **leader election**.

> **Distributed systems don't make problems go away — they swap hardware ceilings and SPOFs for consistency, partitions, and coordination complexity.**

### Prerequisites for going horizontal

Your stateless tier must actually be stateless:

- **Shared session storage** (Redis, DB) — not in-memory.
- **Shared cache** ([Part 12](./part-12-caching.md)).
- **Idempotent operations** ([Part 13](./part-13-task-queues.md)).
- **Load balancer** (Nginx, HAProxy, AWS ALB).
- **Distributed coordination** for leader election, scheduled jobs, distributed locks.
- **Shared/external connection pool** (PgBouncer) so instances don't flood the DB.

Stateful services need more thought: read replicas, sharding, consensus protocols — see [Part 28](./part-28-devops.md).

**Pragmatic ordering:**

1. Scale the app vertically first — cheap and painless.
2. Make the app stateless (sessions out of memory, no local file writes).
3. Go horizontal on the app tier.
4. Keep the database vertical as long as possible.

---

## Statelessness: the key enabler

**No single instance holds data that other instances can't access.**

### What goes wrong without it

Three app instances A, B, C behind a load balancer.

**Sessions in process memory.** User logs into A; session stored in A's in-memory dict. Next request lands on B — no session. User sees 401 intermittently.

**Files on local disk.** User uploads avatar to A; A writes to `./uploads/`. Next request hits C — file not found. Avatar appears and disappears.

Same failure mode for local SQLite, local cache, local log files.

### The rule

**Anything that needs to survive between requests lives outside the instances.**

| Kind of state | Wrong | Right |
|---|---|---|
| Sessions / auth | In-process dict | Redis, DB |
| Uploaded files | Local disk | S3, Cloudflare R2, MinIO |
| Cached data | Per-instance map | Redis / Memcached ([Part 12](./part-12-caching.md)) |
| Database | SQLite on instance | Postgres / managed DB |
| Logs | Local file | Stdout → shipper → central store ([Part 17](./part-17-observability.md)) |

---

## Load balancers

```
  clients ──► load balancer ──┬──► instance A
                              ├──► instance B
                              └──► instance C
```

### Load balancing algorithms

**Round-robin** — A, B, C, A, B, C. Simplest. Works when all instances are the same size and all requests cost the same. Breaks when request cost varies wildly.

**Weighted round-robin** — same rotation with per-instance weights for heterogeneous pools.

**Least connections** — forward to the instance with the fewest active connections. Smarter for variable-cost requests — a slow in-flight request keeps its connection open, naturally reducing that instance's share.

**Weighted least connections** — least-connections with capacity weights.

**Least response time** — route to the instance with lowest recent average response time. Penalizes struggling instances.

**Resource-based** — route based on current CPU/memory usage reported by each instance.

Most systems start with **least connections** or **round-robin** and tune from there.

### Health checks

The LB periodically hits `GET /healthz` on each instance. Non-2xx or no response → instance marked unhealthy, removed from rotation. Probing continues; 200 → returned to rotation.

```
          ┌── healthz every 2s ──► A ✓
  LB ─────┼── healthz every 2s ──► B ✗ (removed)
          └── healthz every 2s ──► C ✓
```

> Health checks are the difference between "one instance dying causes a partial outage" and "one instance dying is invisible to users."

See readiness probes and graceful shutdown in [Part 18](./part-18-graceful-shutdown.md).

---

## Scaling the database tier

Databases are **stateful** — you can't spawn more Postgres instances and have them share data.

### Read replicas

A replica stays in sync via streaming replication. Writes → primary. Reads → replicas.

```
 writes  ─────────► primary  ───(replication)──► replica A (reads)
                                             └──► replica B (reads)
                                             └──► replica C (reads)
```

In typical SaaS, 70–90% of DB traffic is reads. Offloading that to replicas gives a massive capacity increase with almost no code change. Geographic replicas also cut read latency for distant users.

Postgres, MySQL, SQL Server, and every managed DB (RDS, Cloud SQL, Neon) support this.

#### The catch: replication lag

Replication isn't instant. US ↔ India over fibre is ~200 ms round-trip at the speed of light. This creates a **read-your-writes** problem:

1. User in Mumbai updates display name → request → primary in us-east. Primary commits.
2. Front-end immediately fires `GET /me` → Mumbai replica. Replication hasn't arrived.
3. User sees old name.

Mitigations:

- **Route-after-write** — for a short window after a write, route that user's reads for that resource to the primary.
- **Wait for replication** — block the read until the replica catches up (only practical for lightly-used data).
- **Front-end delay** — wait a few hundred ms before refetching, or update UI from the write response.
- **Accept eventual consistency** — for non-critical data (view counters, feed timestamps).

### Sharding (partitioning)

Read replicas don't help with write load or table size. A 500 GB `orders` table is slow on every replica because each holds the full 500 GB.

Sharding splits one logical table across multiple physical DBs by a **shard key**:

```
 orders (by created_at)
   ├── shard 1: Jan–Jun 2024  (DB instance 1)
   ├── shard 2: Jul–Dec 2024  (DB instance 2)
   └── shard 3: Jan–Jun 2025  (DB instance 3)
```

Routing layer (app, Vitess, or distributed DB) maps shard key → correct shard. Each shard holds a fraction of the data → faster queries, write load split across N instances.

Costs:

- **Choosing a shard key is hard.** Wrong choice → hot shard. Hard to change after the fact.
- **Cross-shard queries are painful** — fan-out and merge. Analytics becomes a separate problem.
- **Cross-shard transactions are a research problem** — 2PC, Saga patterns, lots of pain.

> Avoid sharding as long as you can. A vertically-scaled Postgres with read replicas carries most SaaS applications further than expected.

### Modern distributed databases

These handle replication, sharding, and distributed consistency behind a familiar SQL interface:

- **PlanetScale** — MySQL-compatible, built on Vitess.
- **Neon** — Postgres, serverless, storage/compute separated.
- **CockroachDB** — Postgres-compatible, globally distributed, strong consistency.
- **YugabyteDB** — similar to CockroachDB.
- **TiDB** — MySQL-compatible, distributed SQL.

They still face CAP-theorem trade-offs, but the operational complexity is abstracted.

### Day-to-day reality

Managed providers (RDS, Cloud SQL, Neon, PlanetScale) handle operations. Your job: know what replication and sharding *are*, know where replicas live, know your shard key.

---

## Content delivery networks (CDNs)

Everything above scales compute. CDNs solve a different problem: **scaling geography**.

### The physics problem

Data travels at ~200,000 km/s. Tokyo ↔ us-east-1 (~10,000 km each way) = **100 ms network floor**. You can't fix this by adding servers in Virginia.

### How CDNs work

A CDN is a network of **edge nodes** (PoPs — points of presence) scattered globally, co-located with ISPs. DNS routes users to the nearest PoP.

```
Tokyo user ──► Tokyo PoP (cache hit)          → 2-5 ms
Tokyo user ──► Tokyo PoP (miss) ──► us-east    → 100 ms (but only on miss)
```

### What to put on a CDN

1. **Static assets** — JS bundles, CSS, images, fonts, videos. Perfect cache candidates.
2. **Cacheable API responses** — product catalogs, article contents, public feeds. Use TTL + purging (Cloudflare tags) for invalidation.
3. **Security** — Cloudflare, Fastly, CloudFront absorb DDoS before it reaches your origin. Rate limiting, CAPTCHA challenges, attack pattern detection.

> The CDN is the front door. Your origin is the kitchen. Anything that doesn't have to be cooked fresh — serve from the front door.

---

## Edge computing

CDNs cache static content. **Edge computing** runs *code* at edge nodes — work close to the user, not just files.

```
 user ──► edge node (runs your function) ──(if needed)──► origin server
```

Canonical use case: **authentication at the edge**. Without edge: request travels 100 ms to origin, fails auth, 401 returned. At edge: check happens 5 ms away, invalid requests rejected without reaching origin.

Other uses: A/B test bucketing, geolocation routing, localized content, request rewriting, API response caching with logic.

### Constraints

- **Limited resources** — small RAM budgets, short execution limits, constrained CPU.
- **Limited runtime** — Cloudflare Workers use V8 isolates: no filesystem, no arbitrary TCP, no long-lived state.
- **Not a replacement for origin** — heavy computation, complex transactions, large DB interactions still go to origin.

Platforms: Cloudflare Workers, AWS Lambda@Edge, Vercel Edge Functions, Deno Deploy.

---

## Asynchronous processing as a scaling lever

Full coverage in [Part 13](./part-13-task-queues.md).

**The fastest response is the one where the user doesn't wait for work they don't need synchronously.**

```
 synchronous: enter email → save invite row (80 ms) → send email (300 ms) → respond  = 400 ms
 async:       enter email → save invite row (80 ms) → enqueue email job → respond   = ~100 ms
                                                      worker sends email in bg
```

```
 synchronous: 8 DELETE queries across 8 tables, each 500 ms = 4 s user-facing
 async:       mark account "pending deletion" (50 ms) → enqueue cascade job → respond
              worker deletes in background
```

Push to a queue: emails, notifications, webhook delivery, report generation, thumbnail generation, search indexing, cleanup cascades, analytics events. The handler gets shorter, origin load drops, downstream failures become retries instead of 500s.

> This is usually the easiest scaling win. Identify synchronous hot-path work that doesn't have to be synchronous and push it to a queue.

---

## Microservices vs monolith

### Monolith

Single deployable unit: one codebase, one build, one process (or many copies behind an LB).

**Pros:** simple to develop, test, refactor, deploy. Trivial transactions. No network between modules. One debugger sees the whole request.

For most products, a monolith is the right answer. Shopify, GitHub, Stack Overflow, Basecamp have run huge traffic on monoliths.

### Microservices

Independently deployable services, each with its own codebase, DB, team, and deploy cycle. Communication over the network (HTTP, gRPC, message queues).

> **Microservices are primarily about scaling *teams*, not machines.**

Real benefits:

- **Independent deployment** — payments ships without waiting for notifications.
- **Independent scaling** — image processing needs 10× CPU? Scale just that service.
- **Technology heterogeneity** — Node for npm ecosystem, Go for CPU speed, Python for ML.

Real costs:

- **Network everywhere** — every in-process call becomes a network call with latency, retries, timeouts, failure modes.
- **Distributed debugging** — a single request crosses 4 services. Distributed tracing ([Part 17](./part-17-observability.md)) goes from nice-to-have to essential.
- **Data consistency** — each service has its own DB. Transactions become Sagas or eventual consistency.
- **Operational surface** — N services = N deploy pipelines, N monitoring dashboards, N on-call rotations.

### When to split

- Team is big enough that coordination in one codebase is painful (ballpark: 100+ engineers).
- One part has *very* different scaling needs than the rest.
- One part needs a fundamentally different tech stack.
- You have the operational maturity — tracing, service mesh, centralised logging — to run it.

**If none of these, stay a monolith.** The complexity is real; the benefits are over-sold.

---

## Serverless

### What problem it solves

Traditional provisioning: decide ahead of time how much capacity. Under-provision → crashes; over-provision → wasted spend.

Autoscaling helps but has limits:

- **Boot time** — spinning up an instance takes seconds to minutes. A 30-second spike is over before autoscaling reacts.
- **Reactive, not predictive** — scaler only reacts after utilization crosses a threshold; users see degradation while it reacts.
- **Floor and ceiling** — `min_instances` is your always-on cost; `max_instances` is your hard ceiling.

### Serverless computing

You provide **functions** and **event triggers**; the provider handles machines.

```
 request → API gateway → (maybe) spin up a fresh container → run your function → return → idle/destroy
```

No requests → zero cost. Huge spike → provider scales to N executions in parallel. Pay per execution time.

### Trade-offs

- **Cold starts** — the first request after idling spins up a container. Java/Django/Rails: 500 ms–5 s. Mitigations: keep instances warm (pinging periodically), or use thin runtimes. Cloudflare Workers use V8 isolates (~5 ms cold starts).
- **Execution limits** — AWS Lambda caps at 15 min. Long-running jobs need something else.
- **Statelessness** — no persistent TCP, no WebSockets, no local filesystem. DB connection pools become a problem (hence serverless-friendly DBs like Neon).
- **Debugging** — no long-lived process to attach to; structured logs and tracing only.

### When to use

**Good fits:** event-driven work (image resizing, thumbnail generation, webhook fan-out, queue workers, scheduled jobs), spiky/unpredictable traffic, long idle periods, glue code at the edge.

**Poor fits:** latency-sensitive user-facing APIs (cold starts show up), long-running workloads, high DB-connection-fanout services.

---

## Graceful degradation

- **Load shedding** — reject excess rather than queue. Fast-fail 1% rather than slow everyone.
- **Throttling** — slow low-priority work so high-priority gets resources.
- **Fallbacks** — return a degraded response (cached, default, partial) — [Part 15](./part-15-error-handling.md).
- **Circuit breakers** — stop calling failing services to free resources.
- **Bounded queueing with timeouts.**

The opposite is **cascading failure**: a slow downstream backs up upstreams which slow their callers. Aggressive timeouts and circuit breakers prevent this.

---

## Premature vs delayed optimization

Two failure modes:

- **Premature**: complicating code for something that doesn't matter. Wastes time, harms maintainability.
- **Delayed**: putting it off until the only fix is a rewrite.

The discipline: write clear, correct code → measure under realistic load → optimize the actual bottleneck → re-measure.

Exception: anything fundamentally O(N²) at scale should be designed correctly from the start.

---

## Offload non-critical work

Work the user doesn't need to wait for doesn't belong in the request path — see [Part 13](./part-13-task-queues.md).

- Sending emails, webhooks, image processing, analytics events, cache warming, search index updates, audit logs → queue or fire-and-forget.

---

## Mental models to take away

### 1. Start with the problem, not the solution

Measure first. Wire up observability ([Part 17](./part-17-observability.md)) so "where is the time going?" has an answer you look up, not guess at.

### 2. Prefer simple solutions

Complexity compounds: every component is another thing to deploy, monitor, debug, secure, and explain.

- A bigger Postgres is simpler than sharding.
- A monolith is simpler than microservices.
- A good index is simpler than a cache.
- A single well-sized VM is simpler than Kubernetes.

The burden of proof is on the complicated solution.

### 3. Scale for the problem you have

Most products never reach a million users. Netflix/Google/Facebook blog posts describe *their* problems at *their* scale. Measure *your* system and solve *your* bottlenecks.

### 4. Observability is the one exception to "start simple"

Add it from day one. You can't follow principle 1 without it, and the moment you need it most (mid-incident) is the moment it's hardest to add.

### 5. Scaling is a mindset, not a checklist

You learn by building systems, watching them struggle, measuring, and iterating. Your job is to build systems that degrade gracefully and to develop the reflex to measure, diagnose, and fix quickly.

---

## Common mistakes

- **Optimizing without measuring.** A week speeding up a once-per-minute function while a missing index burns the DB. Profile first.
- **Assuming the database is the bottleneck.** Synchronous loggers, third-party calls, JSON serialization, payload size are quiet killers.
- **Believing laptop benchmarks.** Localhost differs from production by orders of magnitude.
- **Looking only at averages.** Hides tail behavior. Use percentiles.
- **Running at 95–100% utilization.** You get unpredictable latency. 60–80% is the right target.
- **Indexing every column "just in case."** Writes slow dramatically.
- **Adding caches without understanding invalidation.** Solves performance, creates correctness bugs ([Part 12](./part-12-caching.md)).
- **Autoscaling app instances without an external DB pooler.** Each instance's connection pool eventually exhausts the database.
- **Scaling out before exhausting vertical.** A bigger Postgres is often easier than sharding.
- **Stateful in-memory data on horizontally-scaled servers.** Move sessions to Redis.
- **No health checks on the load balancer.** A crashed instance keeps getting traffic; one in N users sees 502s.
- **Reaching for microservices before 100 engineers.** All the complexity, almost none of the benefit.
- **Latency-sensitive API on serverless without thinking about cold starts.** First user after idle gets a 2-second delay.
- **Assuming read replicas are consistent with the primary after a write.** They aren't. Design for replication lag.
- **Ignoring database fundamentals.** Indexes, joins, query plans — most performance problems are here ([Part 10](./part-10-databases.md)).
- **Synchronous calls to slow third parties in the hot path.** Push to a queue.
- **"We restart often, so leaks don't matter."** Fragile. Find and fix.
- **No load testing.** Production becomes the load test, in front of users.

---

## Exercises

1. **Profile a slow endpoint** — find the top three time consumers, propose a fix for each, implement one, re-measure.

2. **Explain percentiles to a PM** — "our average response time is 120 ms, why are users complaining?" Write the two-paragraph response with a worked P50/P95/P99 example.

3. **10× campaign preparation** — your service handles 100 RPS, p99 200 ms. List five specific actions in priority order to prepare for 10× load next week.

4. **Fix an N+1** — rewrite a classic N+1 endpoint three ways: JOIN, batched second query, cache. Discuss trade-offs.

5. **Connection pool explosion** — 10 app instances × 25 connections = 250; autoscaler adds 5 more instances → "too many clients already." Diagnose and give two fixes (one short-term, one architectural).

6. **Mumbai replication lag** — user updates profile name, refreshes, sees old name. Architecture: primary in us-east-1, replica in ap-south-1. Explain what's happening and give three fixes with trade-offs.

7. **Monolith or microservices?** — 25 engineers, 1,000 RPS, image processing uses 60% CPU. Write the decision with justification.

8. **Serverless fit/unfit** — PM says "let's move everything to serverless." Identify three parts of a typical SaaS where this is a great idea and three where it would be a disaster.

When ready, continue to [Part 21: Concurrency and Parallelism](./part-21-concurrency.md).
