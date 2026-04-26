# Part 21: Concurrency and Parallelism

Every backend must **handle many things at once**. The machinery that makes "many at once" possible — at the language and OS level — is the subject of this chapter.

---

## Why concurrency matters: the cost of idle CPU

A typical mid-complexity API call: 3–5 network round trips at ~50 ms each = **250 ms waiting on I/O** for roughly **10 ms of actual CPU work**. The CPU is idle ~95% of the time the request is in flight.

A modern CPU core runs ~3 billion instructions per second. If you handle one request at a time and block during the DB wait, those 300M instructions/100 ms are **pure waste**.

> **Concurrency's purpose is to reclaim that idle time.** While one request waits on I/O, the CPU processes another. It doesn't speed up individual requests — it stops throwing CPU cycles away while requests queue behind a blocked handler.

---

## Concurrency vs parallelism

Rob Pike's definition:

> **Concurrency** is *dealing with* many things at once. **Parallelism** is *doing* many things at once.

A juggler is concurrent: three balls in the air, one touched at a time. Three jugglers, one ball each, are parallel.

- **Concurrency** is a structuring property. Tasks can be in progress together; interleaving on one CPU is fine.
- **Parallelism** is a hardware property. Tasks literally run on different cores at the same time.

A single core can be concurrent but not parallel. A multi-core machine can be both.

### Two concurrent requests on one core

```
time (ms) →    0    5    15   40   50   55   60
request A      CPU  ─── waiting on DB ─── CPU  done
                        (idle for A)
request B      ─── CPU ──── waiting on DB ─── CPU  done
                            (idle for B)
CPU usage      A    B         idle         A  B
```

A uses the CPU for 5 ms, hits a DB query, blocks. The scheduler gives B the CPU. B runs 10 ms, also blocks. When A's response arrives, A resumes. Both requests progress; the CPU is never idle when work is available.

**Parallelism** requires two cores running CPU work simultaneously — only useful if you're CPU-bound.

---

## I/O-bound vs CPU-bound

**I/O-bound** code waits for external resources — network, disk, database, downstream APIs. Examples: serving HTTP, calling APIs, querying a DB. **Concurrency wins; parallelism is mostly irrelevant.** One thread that yields during waits can serve thousands of connections.

**CPU-bound** code spends time computing. Examples: image processing, video encoding, password hashing, compression, ML inference. **Parallelism helps.** Interleaving doesn't speed up arithmetic; more cores does.

Most web apps are dominantly I/O-bound. This is why **single-threaded async event loops** (Node, asyncio, async Rust) handle thousands of concurrent connections: no parallelism needed because CPU was barely busy to begin with.

Rule of thumb:

- **I/O-bound** → concurrency (async event loops, goroutines, virtual threads).
- **CPU-bound** → parallelism (multiple threads or processes on multiple cores).
- **Real backends need both** — mostly concurrency, with parallel worker pools for CPU-heavy tasks.

---

## How languages handle it

### Python

CPython's **Global Interpreter Lock (GIL)** lets only one thread execute Python bytecode at a time.

- Threading: concurrency, not CPU parallelism. Useful for I/O (GIL releases during I/O syscalls).
- `multiprocessing`: CPU parallelism — separate processes, each with its own GIL.
- `asyncio`: I/O concurrency at scale — single-threaded event loop, tens of thousands of connections.

```python
# I/O-bound: asyncio
import asyncio, aiohttp

async def fetch(session, url):
    async with session.get(url) as r:
        return await r.text()

async def main():
    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, url) for url in urls]
        return await asyncio.gather(*tasks)

asyncio.run(main())
```

```python
# CPU-bound: multiprocessing
from concurrent.futures import ProcessPoolExecutor

def heavy(x): ...  # pure-CPU computation

with ProcessPoolExecutor(max_workers=8) as pool:
    results = list(pool.map(heavy, inputs))
```

Python 3.13's experimental no-GIL builds (PEP 703) are still maturing.

### Go

Built around concurrency. **Goroutines** (~2 KB stack) and **channels**. The runtime multiplexes goroutines onto OS threads. No GIL — CPU-bound goroutines run in parallel.

```go
go func() {
    result := heavyWork()
    ch <- result
}()
```

Millions of goroutines on one machine. Slogan: *"Don't communicate by sharing memory; share memory by communicating."*

### Node.js

Single-threaded event loop. Excellent for I/O. CPU work blocks everything — use **worker threads** or child processes.

```js
const { Worker } = require("worker_threads");
const worker = new Worker("./heavy.js");
worker.on("message", result => console.log(result));
```

### Java

Real OS threads, no GIL, true parallelism. Mature primitives (`Executor`, `CompletableFuture`, `ForkJoinPool`). Java 21+ added **virtual threads** (Project Loom) — millions of lightweight threads, goroutine-style.

### Rust

Real OS threads, no GIL. Borrow checker prevents most data races at compile time. Async via `tokio` / `async-std`, single- or multi-threaded with work-stealing.

---

## Mechanisms: how "many at once" actually works

Every concurrency primitive — `async/await`, goroutines, virtual threads, `Thread.start()` — boils down to one of three strategies.

### Threads

A **thread** is an OS primitive: an independent execution inside a process. The OS allocates a **stack** (default 8 MB on Linux), an **instruction pointer**, and kernel bookkeeping.

The kernel's **scheduler** time-slices threads across CPU cores (typically 1–10 ms per slice). When a thread hits a **blocking syscall** (`read()` on a socket, a DB query), the kernel marks it blocked and runs another thread. When I/O completes, the thread becomes runnable again.

Threads in the same process **share memory** (heap, globals) — powerful and dangerous (race conditions).

Two threads on two cores can run truly in parallel.

#### The overhead problem

Why not thread-per-request? Three costs.

**Memory.** 8 MB stack × 10,000 concurrent requests = 80 GB. Practical floor is hundreds of KB per thread.

**Creation cost.** A syscall into the kernel per thread — microseconds to low-milliseconds.

**Context switch cost.** 1–10 μs each: save registers, pick next thread, restore registers. With 1,000 threads on 4 cores, most CPU time goes to *maintaining the illusion* of concurrency rather than doing work.

Thread-per-request servers (classic Apache, old Java servlet containers) hit a wall around a few thousand concurrent connections.

### Event loops (async / await)

**One thread, many in-progress tasks, cooperative scheduling.**

A task runs until it hits something that would block — a DB query, HTTP call, file read. Instead of blocking, it **yields** control back to the event loop and registers a callback. The loop picks another ready task.

The loop iteration:

```
while true:
    run any tasks whose I/O just completed
    ask the kernel: "which of my 10,000 sockets has new data?"   ← epoll/kqueue
    if any, wake up the tasks waiting on those sockets
    if nothing is ready, sleep until something becomes ready
```

**`epoll` on Linux** (`kqueue` on macOS/BSD, `io_uring` for newer patterns) — lets one thread efficiently wait on thousands of file descriptors at once. Without it, event loops wouldn't scale; with it, a single process handles 10k+ concurrent connections.

No preemption, no context switches, no 8 MB stacks — tasks are a few KB of heap each. **Hundreds of thousands of tasks per process is routine.**

> **Never block the event loop.** Any CPU work that runs more than a few milliseconds without yielding freezes every in-flight task.

```python
async def handler(request):
    user = await db.fetch_user(request.user_id)   # ← yields here
    posts = await db.fetch_posts(user.id)         # ← yields here
    return render(posts)
```

The `await` keywords are the yield points. CPU-heavy work without `await` between yields is the most common way to kill an async server.

#### Async/await is syntactic sugar for state machines

The compiler rewrites an async function into a **state machine** that the event loop drives step by step.

```js
async function fetchUserData(userId) {
  const user = await db.getUser(userId);
  const orders = await db.getOrders(user.id);
  return { user, orders };
}
```

Gets turned (roughly) into:

```js
function fetchUserData(userId) {
  let state = 0, user, orders;
  const step = (result) => {
    switch (state) {
      case 0:
        state = 1;
        return db.getUser(userId).then(r => { user = r; step(); });
      case 1:
        state = 2;
        return db.getOrders(user.id).then(r => { orders = r; step(); });
      case 2:
        return { user, orders };
    }
  };
  return step();
}
```

Each `await` is a **state transition**. Between transitions, the loop runs other tasks. Local variables live on the heap, not the thread stack.

Two consequences:

- **`await` only works inside `async` functions** — only they are rewritten into state machines.
- **Blocking the event loop freezes every state machine** — the loop is what advances states.

Historically the same idea was explicit callbacks ("callback hell"). `async/await` is syntactic sugar over the same machinery; same performance, dramatically better readability.

### Virtual threads / goroutines (M:N scheduling)

Go goroutines and Java virtual threads (Project Loom, Java 21+): **written like threads, cheap like coroutines**.

The runtime creates a small pool of real OS threads (`GOMAXPROCS`, defaulting to CPU cores) and multiplexes **millions of goroutines** across them. This is **M:N scheduling** — M goroutines on N OS threads.

```
 OS threads (managed by kernel)
  ┌──────────┬──────────┬──────────┬──────────┐
  │    M1    │    M2    │    M3    │    M4    │        ← N=4 (GOMAXPROCS)
  └──────────┴──────────┴──────────┴──────────┘
       ▲          ▲          ▲          ▲
       │          │          │          │              goroutines queued per
       ╵          ╵          ╵          ╵              OS thread, scheduled
    G1,G5,…   G2,G7,…    G3,G9,…    G4,G11,…          by the Go runtime
```

Go's HTTP server spawns **a fresh goroutine per request**. Works because goroutines start at 2 KB (grown on demand) and switching is a pointer swap in user space — no kernel call.

When a goroutine makes a blocking call, the Go runtime parks it and runs another goroutine on that OS thread. The OS thread never blocks unnecessarily.

Net result: write synchronous-looking code, spawn as many goroutines as needed, the runtime makes it efficient. Java's virtual threads give the same story in the JVM ecosystem.

### Request handling in each model

The same handler — fetch a user from DB — across all three:

**Threading model** — thread blocks on DB call; OS scheduler switches to another thread.

```python
def handle_request(user_id):
    user = db.query("SELECT * FROM users WHERE id = %s", user_id)
    #      ↑ thread blocks here; OS schedules another thread
    return user
```

**Event loop model** — coroutine yields at `await`; event loop runs another coroutine.

```python
async def handle_request(user_id):
    user = await db.query("SELECT * FROM users WHERE id = $1", user_id)
    #      ↑ coroutine yields here; event loop runs other coroutines
    return user
```

**Goroutine model** — goroutine "blocks" but runtime silently swaps another goroutine onto the OS thread.

```go
func handleRequest(userID int) (*User, error) {
    var user User
    err := db.QueryRow("SELECT * FROM users WHERE id = $1", userID).Scan(&user)
    //   ↑ goroutine parks; runtime runs another goroutine on this OS thread
    return &user, err
}
```

Event loop and goroutine models share the same advantage: the expensive switch happens in user space at cooperative yield points, not at arbitrary instructions chosen by the kernel.

### Processes

A **process** has its own memory space. Heavier than threads (MB of setup, slow startup); communication via pipes, sockets, shared memory, or queues.

Reach for processes when:

- **CPU parallelism in a GIL'd language** — Python's `multiprocessing` bypasses the GIL.
- **Security / failure isolation** — a crash in one process doesn't take down the rest.
- **Mixing languages or runtimes** — web process and worker process, or JS and Python over a queue.

---

## Race conditions

Two concurrent operations touch shared state; the result depends on timing.

```python
counter = 0

def increment():
    global counter
    counter += 1   # 🚨 not atomic
```

`counter += 1` is read, add, write. Two threads interleave:

```
Thread A: read counter → 0
Thread B: read counter → 0
Thread A: write counter → 1
Thread B: write counter → 1
```

Expected 2, got 1.

### Defenses

**Locks (mutexes)** — only one thread holds at a time.

```python
import threading
lock = threading.Lock()
counter = 0

def increment():
    global counter
    with lock:
        counter += 1
```

Costs: contention, deadlock risk, slower than lock-free.

**Atomic operations** — single-instruction increment, compare-and-swap.

```python
import itertools
counter = itertools.count()
def increment():
    next(counter)   # atomic
```

**Immutability** — no mutation, no race.

**Single-threaded code** — async loops have no races *between* coroutines, but races *across* `await` points are real:

```python
async def transfer(from_id, to_id, amount):
    from_acc = await db.get(from_id)         # ← yields
    to_acc = await db.get(to_id)             # ← yields
    if from_acc.balance < amount:
        raise InsufficientFunds()
    from_acc.balance -= amount
    to_acc.balance += amount
    await db.save(from_acc)                  # ← yields
    await db.save(to_acc)
```

Two concurrent calls interleave. Fix with a DB transaction or row locking.

**Database transactions** — isolation levels and `SELECT ... FOR UPDATE` for shared persistent state. Don't reinvent concurrency control in application code.

**Distributed locks** (Redis, ZooKeeper, etcd) — for cross-process coordination. Notoriously easy to get wrong; the Redlock debate is canonical reading.

**Message passing (channels)** — exactly one task owns the variable; others send updates through a queue. Go channels, actors (Erlang/Akka/Elixir), `asyncio.Queue`. Many races disappear when ownership is singular.

```go
// single goroutine owns `counter`; all increments go through the channel
increments := make(chan int)
go func() {
    counter := 0
    for n := range increments {
        counter += n
    }
}()

// any number of goroutines can safely "increment" via the channel:
increments <- 1
```

### TOCTOU

**Time-of-check / time-of-use:**

```python
if not user.has_verified_email:
    send_verification(user)   # 🚨 another request could verify between check and call
```

Make the check atomic with the action (DB transaction, conditional update checking row count) or make the action idempotent.

---

## Deadlocks

Two threads each hold a lock the other needs.

```
Thread A: holds Lock 1, wants Lock 2
Thread B: holds Lock 2, wants Lock 1
```

Both wait forever. Defenses:

- **Lock ordering** — always acquire in a consistent global order.
- **Lock timeouts** — acquire with a deadline; on timeout, release everything and retry.
- **Avoid holding multiple locks** — if you need more than one, redesign.
- **Lock-free data structures** where possible.

In databases, deadlocks are detected and one transaction is aborted. Don't silently swallow these — they signal a workload problem.

---

## Other hazards

- **Starvation** — a task never runs; the scheduler keeps picking others.
- **Livelock** — threads run but make no progress (two cars stepping aside in the same direction).
- **Priority inversion** — high-priority task blocks on a lock held by a low-priority task starved by medium-priority work. (Hit Mars Pathfinder famously.) Modern OSes use **priority inheritance**.
- **False sharing** — two threads modify different variables on the same CPU cache line; the line bounces between cores.
- **Memory ordering** — CPUs reorder operations. Without barriers, one thread's writes appear out of order to another. Languages provide memory models (Java, C++11, Go's happens-before). Most app code uses higher-level primitives that hide this.

---

## Choosing a model

- **Mostly I/O-bound web service?** The language's async story (asyncio, Node, Go, Java virtual threads).
- **Mixed I/O and occasional CPU?** Same, plus a worker pool for CPU work.
- **CPU-heavy?** Language without a GIL (Go, Rust, Java) or multiprocessing.
- **Massive concurrency (100k+ connections)?** Async / event loops or goroutines.
- **ACID guarantees on shared data?** Push concurrency control to the database.

For most starting services, FastAPI, Express/Fastify, or Go's `net/http` is enough. Scale by running multiple processes behind a load balancer.

---

## Concurrency vs distributed systems

In-process and across-machine concurrency look similar but differ: network failures, partial failures, no shared memory, no shared clock.

- Locks → distributed locks (sharp edges).
- Shared memory → message passing, replication, consensus (Raft, Paxos).
- Race conditions → conflict resolution, CRDTs.

Takeaway: in-process primitives don't transparently extend across machines.

---

## Common mistakes

- **Threads in CPU-bound Python.** GIL prevents speedup. Use multiprocessing or rewrite hot loops in C/Rust.
- **Blocking code in async handlers.** A sync `requests.get(...)` inside `async def` freezes the event loop. Use `aiohttp` or a thread executor.
- **Sharing mutable state without synchronization.** Use channels, locks, or atomics.
- **Inconsistent lock ordering.** Deadlocks. Order consistently.
- **Holding locks across I/O.** One slow downstream blocks every request needing the lock. Keep critical sections short; never across I/O.
- **App-level locks for things the DB should coordinate.** Counters, balances, inventory — let the DB do it.
- **Believing async makes things faster.** Async makes things *scale*, not individual requests fast.
- **Wrong pool size.** Too small queues; too large thrashes. Tune empirically.
- **Silently catching exceptions in background tasks.** Errors disappear. Log, surface, alert.
- **Unbounded background work.** `asyncio.create_task(...)` per request → eventual OOM. Bound with semaphores or worker pools.

---

## Key takeaways

- **Concurrency is what stops your CPU from sitting idle during I/O.** Backends are ~95% I/O-bound; concurrency — not parallelism — is the primary scaling lever.
- **Parallelism is what actually uses more cores.** Needed for CPU-bound work (image processing, crypto, inference).
- **Threads, event loops, and virtual threads are three answers to the same question.** Threads are powerful but heavy. Event loops are light but fragile (don't block the loop). Virtual threads/goroutines give thread-like ergonomics at event-loop-like cost.
- **`async/await` is a state machine rewritten by the compiler.** The event loop drives state transitions. CPU work between `await`s freezes every concurrent task.
- **Shared mutable state is where concurrency gets dangerous.** Locks, atomics, transactions, and message passing are the defenses.
- **The database is the best concurrency primitive you have** for anything involving money, counters, inventory, or uniqueness.

---

## Exercises

1. **Sync vs async ceiling** — a Python service calls an external API (~200 ms) per request, 50 concurrent requests, one process. Explain the bottleneck. Switch to `aiohttp` on `asyncio` — what's the new order-of-magnitude ceiling? What's the new bottleneck?

2. **Safe fund transfer** — write `transfer_funds(from_id, to_id, amount)` safe under concurrent calls for: (a) both accounts in the same DB, (b) accounts in different services accessed only via APIs. What coordination mechanism for each?

3. **CPU-bound in the handler** — an 800 ms image function, 100 RPS. What happens if called directly in the handler? Walk through three architectures: thread pool, process pool, separate worker queue. Which fits which scenario?

4. **Node.js throughput collapse** — service normally handles 5,000 RPS but drops to 200 RPS when a request triggers a 300 ms synchronous PDF-generation function. Explain precisely what's happening. Give two different architectural fixes with trade-offs.

5. **Race in async code** — a colleague claims "we use `async/await` everywhere, so we don't have race conditions." Sketch a realistic 20-line async function with a race, explain where it is, and fix it.

When you're ready, continue to [Part 22: Object Storage and Large File Handling](./part-22-object-storage.md).
