# Part 30: Redis

A request that asks Postgres "is this user logged in?", "has this IP made too many calls this minute?", and "what's on the leaderboard right now?" is already too slow. **Redis** answers all three in microseconds because it keeps the data in RAM and exposes the right primitives — strings, hashes, sets, sorted sets, streams — as first-class server commands.

[Part 12](./part-12-caching.md) covered Redis as a cache; this part takes a wider view. Redis as an in-memory data structure server, with the persistence, replication, and operational concerns that come with running it in production.

---

## What Redis is

**Redis** (REmote DIctionary Server) is an in-memory key-value store with native data structures, atomic commands, optional persistence, and replication. Created by Salvatore Sanfilippo in 2009; the BSD-licensed lineage continues as **Valkey** under the Linux Foundation after Redis Inc.'s 2024 license change. **KeyDB** and **Dragonfly** are alternative protocol-compatible implementations.

Distinct properties:

- **In-memory** — reads and writes hit RAM; sub-millisecond p50, single-digit-millisecond p99 over the network.
- **Single-threaded command execution** (per shard) — no internal locking, atomic semantics for free, deterministic ordering. I/O and persistence run on helper threads.
- **Rich data types**, not opaque blobs.
- **Optional durability** — snapshot, append-only log, or both.
- **Cluster-able** — replication and sharding built in.

Not a relational database. No joins, no SQL, no foreign keys. The model is "pick the right command for the right data structure."

---

## Data types

Each value type ships with its own command verbs and complexity guarantees.

### Strings

Bytes, up to 512 MB. The simplest type.

```
SET user:42:name "Ada"
GET user:42:name
INCR counter            # atomic; returns new value
INCRBY counter 5
SET session:abc "{...}" EX 3600   # value + 1h TTL
```

Cached values, counters, JSON blobs, feature flags.

### Hashes

A map of fields to values, scoped under one key.

```
HSET user:42 name "Ada" email "ada@example.com" age 36
HGET user:42 email
HINCRBY user:42 age 1
```

Smaller than N separate string keys; supports per-field updates.

### Lists

Ordered, doubly-linked. O(1) push/pop on either end.

```
LPUSH queue:emails "{...}"
RPUSH queue:emails "{...}"
BLPOP queue:emails 5         # blocking pop, up to 5s
LRANGE queue:emails 0 -1
```

Cheap message queues, recent-events buffers.

### Sets

Unordered, unique members.

```
SADD followers:42 7 9 12
SISMEMBER followers:42 7
SINTER followers:42 followers:99   # mutual followers
SCARD followers:42
```

"Has user X liked post Y?" "Mutual friends." Sub-millisecond membership.

### Sorted sets

Sets where each member has a score; kept ordered by score.

```
ZADD leaderboard 1500 user:42
ZADD leaderboard 1700 user:9
ZREVRANGE leaderboard 0 9 WITHSCORES   # top 10
ZRANK leaderboard user:42
ZINCRBY leaderboard 50 user:42
```

Leaderboards, time-ordered feeds (`ZADD events <unix_ms> id`), priority queues, range queries by score.

### Streams

Append-only log with consumer groups; the closest Redis comes to Kafka.

```
XADD events * type signup user 42
XREADGROUP GROUP workers w1 COUNT 10 BLOCK 5000 STREAMS events >
XACK events workers 1700-0
```

Durable event streams and at-least-once work distribution. See [Part 13](./part-13-task-queues.md).

### Pub/Sub

Fire-and-forget messaging — subscribers must be connected at publish time.

```
PUBLISH chat:42 "hello"
SUBSCRIBE chat:42
```

Cache-invalidation fan-out, lightweight real-time updates ([Part 23](./part-23-real-time.md)). For durable delivery, use Streams.

### Specialized types

- **Bitmaps** — `SETBIT user:42:visited 365 1`. Packed boolean flags; daily-active-user matrices.
- **HyperLogLog** — `PFADD visitors:today user:42`. Probabilistic unique-count in a fixed 12 KB.
- **Geospatial** — `GEOADD shops 77.59 12.97 "MG Road"`. Lat/long with radius and distance queries.
- **JSON / Search / TimeSeries** — Redis Stack modules; not part of the base server.

---

## Atomicity, pipelining, transactions

### Single-command atomicity

Every Redis command is atomic on its own. `INCR`, `LPUSH`, `HSET`, `ZADD` — no race against other clients.

### Pipelining

Send N commands without waiting for each reply; the server still executes them in arrival order. Cuts network round-trips.

```python
pipe = r.pipeline(transaction=False)
for uid in ids:
    pipe.hgetall(f"user:{uid}")
results = pipe.execute()
```

Pipelining is **not** a transaction — commands from other clients can interleave between yours.

### Transactions — `MULTI` / `EXEC`

Queues commands; `EXEC` runs them as a single atomic block.

```
MULTI
INCR balance:42
INCRBY balance:99 -100
EXEC
```

No rollback on error; a runtime failure in one queued command does not abort the others.

### Optimistic concurrency — `WATCH`

```
WATCH balance:42
val = GET balance:42
if val >= amount:
    MULTI
    DECRBY balance:42 amount
    INCRBY balance:99 amount
    EXEC          # nil if balance:42 changed since WATCH; retry
```

### Lua scripting

For multi-step atomic logic, a Lua script is usually cleanest — runs server-side, atomically, with full access to the command set.

```lua
-- token bucket: KEYS[1] = bucket key; ARGV = capacity, refill_per_s, now_s
local tokens = tonumber(redis.call('HGET', KEYS[1], 'tokens')) or tonumber(ARGV[1])
local last   = tonumber(redis.call('HGET', KEYS[1], 'ts'))     or 0
tokens = math.min(tonumber(ARGV[1]), tokens + (tonumber(ARGV[3]) - last) * tonumber(ARGV[2]))
if tokens < 1 then return 0 end
redis.call('HSET', KEYS[1], 'tokens', tokens - 1, 'ts', ARGV[3])
return 1
```

Loaded once with `SCRIPT LOAD`, called by SHA via `EVALSHA`. Keep scripts short — they block the server while running.

---

## Persistence

Redis is in-memory, but two mechanisms persist data so a restart isn't an extinction event.

### RDB — snapshot

Periodic point-in-time dump of the dataset to disk.

- **Pros**: compact, fast restart, low overhead on the hot path.
- **Cons**: data between snapshots is lost on crash.

```
save 900 1     # snapshot if >= 1 key changed in 900s
save 300 10
save 60 10000
```

### AOF — append-only file

Every write is appended to a log; replayed on startup.

- **Pros**: minimal data loss; durability is configurable.
- **Cons**: larger files, slightly slower writes.

```
appendonly yes
appendfsync everysec       # always | everysec | no
```

`appendfsync always` is database-grade durability with the throughput cost. `everysec` (the common default) bounds loss to ~1 s. `no` lets the OS decide — fast and unsafe.

### Hybrid

Redis 7+ ships **RDB-AOF hybrid persistence** by default — the AOF starts with an RDB preamble, then logs incremental changes. Fast restart *and* a small data-loss window.

> If you can tolerate full data loss on restart (pure cache), turn persistence off. If you can't, run AOF + replicas + backups; don't bet a critical dataset on a single Redis box.

---

## Replication and high availability

### Master / replica

A replica connects to a master, ingests a snapshot, then streams every write. Asynchronous by default — replicas lag.

```
replicaof master.internal 6379
```

Reads can hit replicas (eventual consistency); writes always go to the master. Failover is your problem unless you run Sentinel or Cluster.

### Sentinel

A separate fleet of `redis-sentinel` processes monitors masters, agrees on failure (quorum), promotes a replica, and updates clients. Good for one-master, multi-replica deployments.

### Cluster

Sharded Redis. Keys are hashed into 16,384 slots distributed across master nodes; each master has replicas. Provides horizontal scale and built-in failover.

```
CLUSTER NODES
CLUSTER INFO
```

Caveats:

- Multi-key commands (`MSET`, `SUNION`, transactions) require all keys in the same slot. Use **hash tags**: `user:{42}:profile`, `user:{42}:sessions` hash to the same slot.
- No cross-slot transactions; design for it.
- A handful of commands aren't supported (`SELECT`, multi-DB, some scripting patterns).

---

## Memory and eviction

Redis dies hard when it runs out of RAM. Always set `maxmemory` and a policy.

```
maxmemory 4gb
maxmemory-policy allkeys-lru
```

Policies (recap from [Part 12](./part-12-caching.md)):

- `noeviction` — refuse writes when full. Only when Redis is your source of truth.
- `allkeys-lru` / `allkeys-lfu` — sensible defaults for caches.
- `volatile-*` — only evict keys that have a TTL set.

### Key encoding

Small collections use compact encodings (`listpack`, `intset`); they switch to hash-table or skiplist representations once thresholds are crossed (`hash-max-listpack-entries`, etc.). A few thousand small hashes can fit in a fraction of the memory of "one key per field" — schema design matters.

### Big keys and hot keys

A 200 MB hash freezes the server while it's serialized for replication or `DEL`. A single `celebrity:posts` set hammered by every request becomes the bottleneck. Surface them with `redis-cli --bigkeys` and `--hotkeys`; shard by ID range or hash tag, and prefer `UNLINK` over `DEL` for large keys (frees in the background).

---

## Expiration semantics

`EXPIRE`, `EXPIREAT`, `SET key val EX 60`, `SET key val PX 60000`, `PERSIST` to remove a TTL. Behaviors worth knowing:

- Expired keys are removed lazily (on access) and via a background sampler. RAM may not free instantly.
- `RENAME` keeps TTL; `SET` without `KEEPTTL` clears it.
- Replicas honor TTL based on the master's clock; ensure NTP'd servers.

---

## Operational essentials

### Use `SCAN`, never `KEYS`

`KEYS *` blocks the server while it walks the entire keyspace. On a million-key DB, it can stall every other client for seconds. `SCAN` (and `HSCAN`/`SSCAN`/`ZSCAN`) is cursor-based and incremental.

### Avoid blocking commands in production

`BLPOP`, `WAIT`, big `LRANGE 0 -1`, `SORT` on millions of items, sweeping `DEL` of huge collections — anything O(N) over a large structure pauses every other client. Lua scripts also block; keep them short.

### Connection management

Use a pooling client (most do by default). Sockets are cheap; connection churn isn't. With Cluster, the client maintains a per-node pool and a slot map, refreshing on `MOVED`/`ASK` redirects.

### Observability

```
INFO                  # memory, clients, replication, persistence
INFO stats
SLOWLOG GET 10        # commands above the slow threshold (default 10ms)
LATENCY HISTORY event-loop
CLIENT LIST
MONITOR               # firehose of every command — diagnostic only, very expensive
```

Surface `used_memory`, `maxmemory`, `evicted_keys`, `keyspace_hits/misses`, `connected_clients`, `instantaneous_ops_per_sec`, replication lag, and AOF rewrite status to your dashboards ([Part 17](./part-17-observability.md)).

### Security

- **Bind to internal interfaces only.** Never expose 6379 to the internet.
- **AUTH and ACLs.** Redis 6+ supports per-user ACLs: `ACL SETUSER worker on >secret ~jobs:* +@stream`.
- **TLS** — built-in since Redis 6 (`tls-port 6379`).
- **Disable or rename dangerous commands** in production: `FLUSHALL`, `CONFIG`, `DEBUG`, `KEYS`.
- See [Part 19](./part-19-security.md).

---

## Common patterns

- **Cache-aside, sessions, rate limiting** — see [Part 12](./part-12-caching.md).
- **Lightweight queue** — `LPUSH` / `BRPOP`, or Streams + consumer groups for at-least-once with acks ([Part 13](./part-13-task-queues.md)).
- **Leaderboards / time-ordered feeds** — sorted sets with `ZADD` + `ZREVRANGEBYSCORE`.
- **Distributed locks** — `SET lock NX PX 30000` for simple cases. **Redlock** across multiple masters is more nuanced; read both Antirez's design and Kleppmann's critique before you ship it.
- **Idempotency keys** — `SET idem:<key> done NX EX 86400`; reject duplicates atomically ([Part 27](./part-27-webhooks.md)).
- **Real-time fan-out** — Pub/Sub for live invalidation; Streams when consumers can be offline.

---

## When Redis isn't the answer

- **Source-of-truth data with regulatory durability.** Use Postgres or another disk-first DB; Redis as a layer in front.
- **Datasets larger than RAM.** Redis won't transparently page to disk. Either shard, shrink the footprint, or pick a different store.
- **Complex queries.** No joins, no aggregations beyond what the data structures provide. Don't reinvent SQL on top of hashes.
- **Strict cross-key transactions at scale.** Cluster's slot model breaks `MULTI` across keys; redesign or use a relational DB.

---

## Common mistakes

- **`KEYS *` in production.** Use `SCAN`.
- **No `maxmemory`.** Redis happily eats all RAM, then the OOM killer ends the process.
- **No persistence on data you can't recompute.** A reboot is silent data loss.
- **Treating Pub/Sub as durable.** Offline subscribers miss messages. Use Streams.
- **One giant hash for "everything."** Hot key, slow `DEL`, replication stalls.
- **Cluster with cross-slot operations.** Hash-tag related keys or redesign.
- **Long-running Lua / `EVAL`.** Blocks every other client; keep scripts O(small).
- **5 MB JSON values.** Network and CPU costs dwarf the lookup. Split or compress.
- **Naive Redlock without understanding clock-skew assumptions.** A non-uniform stop-the-world GC can break the lock guarantee. Read the critique.
- **Exposing 6379 with no AUTH.** Public Redis instances get compromised within minutes.
- **Forgetting TTLs.** Caches grow forever; eviction kicks in late; tail latency rises. Always TTL.

---

## Exercises

1. **Pick the data type.** For each, choose the Redis structure and key schema: counting unique daily visitors at low memory; a real-time leaderboard; a per-IP rate-limit window; a pending-job queue with retries; "users who liked post X."

2. **Atomic decrement under contention.** Implement "deduct N tokens from a wallet only if balance ≥ N" three ways: with `WATCH`/`MULTI`/`EXEC`, with a Lua script, and with naïve `GET`/`DECRBY`. Compare correctness under concurrent clients and throughput.

3. **Persistence trade-off.** A session store may lose at most 5 minutes of new sessions on a crash. Choose RDB / AOF / hybrid, set the relevant config values, and justify in two sentences.

4. **Cluster redesign.** A monolithic Redis stores `user:42:profile`, `user:42:sessions:*`, and `feed:42` and uses transactions across them. Migrate to Cluster: pick the hash-tag layout and identify any operations that must change.

5. **Hot-key incident.** P99 latency on Redis suddenly jumped from 2 ms to 200 ms. List five things you'd check (commands, metrics, logs) and the first tooling command you'd run.

---

Redis isn't "a faster database" — it's a different shape of database. The win comes from picking the data structure and command that match the problem: a sorted set instead of a query, an `INCR` instead of a transaction, a Stream instead of a polling loop. Get that mapping right and the latency problems you used to have stop being problems at all.
