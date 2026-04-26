# Part 21: Concurrency and Parallelism

Every backend has the same fundamental requirement: **handle many things at once**. If the server can only process one request at a time, the other 999 users wait or get errors. The machinery that makes "many at once" possible — at the language runtime level and the OS level — is the subject of this chapter.

This chapter is less about techniques and more about **mental models**. You won't walk away with a list of tricks. You'll walk away with an understanding of what `async/await`, threads, and goroutines actually *do*, why backends lean on concurrency so hard, and why a blocking call in the wrong place can quietly ruin throughput.

## Why concurrency matters: the cost of idle CPU

Consider a normal backend request. The client sends an HTTP request, the server reads it, parses JSON, runs some validation, makes a database query, receives the response, serializes a JSON response, and returns it.

Where does the time go?

- Parsing, validation, serialization — **CPU work**, maybe 5-10 ms total.
- The database query — 2 ms on localhost, 20-30 ms cross-AZ, **100 ms cross-region**.

A typical mid-complexity API call makes **3-5 network round trips** (DB query, cache lookup, an external API call, maybe an email provider). At ~50 ms each, that's **250 ms waiting on I/O** for roughly **10 ms of actual CPU work**. The CPU is idle **~95%** of the time the request is in flight.

Put another way: a modern CPU core runs roughly **3 billion instructions per second**, so **300 million instructions per 100 ms**. If you handle one request at a time and block during the DB wait, those 300M instructions per request-wait are **pure waste**.

**Concurrency's purpose in a backend is to reclaim that idle time.** While one request waits on I/O, the CPU processes another. The goal isn't to speed up any individual request — it's to stop throwing CPU cycles away while requests queue behind a blocked handler.

## Concurrency vs parallelism

Rob Pike's definition:

> **Concurrency** is *dealing with* many things at once. **Parallelism** is *doing* many things at once.

A juggler is concurrent: three balls in the air, one touched at a time. Three jugglers, one ball each, are parallel.

- **Concurrency** is a structuring property of the program. Tasks can be in progress together; interleaving on one CPU is fine.
- **Parallelism** is a hardware property. Tasks literally run on different cores at the same time.

A single core can be concurrent but not parallel. A multi-core machine can be both.

### Two concurrent requests on one core

Imagine requests A and B arrive at the same time, on a single-core machine. The CPU can only execute one instruction at a time, but concurrency lets both requests *progress* together:

```
time (ms) →    0    5    15   40   50   55   60
request A      CPU  ─── waiting on DB ─── CPU  done
                        (idle for A)
request B      ─── CPU ──── waiting on DB ─── CPU  done
                            (idle for B)
CPU usage      A    B         idle         A  B
```

A uses the CPU for 5 ms, then makes a DB query. The moment A is blocked on I/O, the scheduler gives B the CPU. B runs for 10 ms, then also blocks on I/O. When A's DB response arrives, A resumes on the CPU. Both requests are "in progress" the whole time; neither runs at the same *instant*, but the CPU is never idle when work is available.

**Parallelism** looks different: two cores, both requests run CPU work literally simultaneously. That's only useful if you're CPU-bound — having two cores doesn't help when both requests are waiting on the network.

## I/O-bound vs CPU-bound

The distinction between I/O-bound and CPU-bound workloads determines which strategy you need.

**I/O-bound** code spends most of its time waiting for external resources — network, disk, database, a downstream API. Examples: serving HTTP, calling APIs, querying a DB. **Concurrency wins; parallelism is mostly irrelevant.** One thread that knows how to yield during waits can serve thousands of connections.

**CPU-bound** code spends most of its time computing. Examples: image processing (matrix multiplies), video encoding, encryption (hashing passwords, verifying JWTs — both touch CPU crypto primitives), compression, ML inference. **Parallelism is what helps.** Interleaving doesn't speed up arithmetic; more cores does.

Most web apps are dominantly I/O-bound — the 95% waste number from the intro is the typical case. This is why **single-threaded async event loops** (Node, asyncio, async Rust) handle thousands of concurrent connections so well: no parallelism needed because the CPU was barely busy to begin with. CPU-heavy bits (resize, inference, PDF generation) get offloaded to a worker pool so they don't block the loop.

Rule of thumb:

- **I/O-bound** → concurrency (async event loops, goroutines, virtual threads).
- **CPU-bound** → parallelism (multiple threads or processes on multiple cores).
- **Real backends need both** — mostly concurrency, with parallel worker pools for the occasional CPU-heavy task.

## How languages handle it

### Python

CPython's **Global Interpreter Lock (GIL)** lets only one thread execute Python bytecode at a time.

- Threading gives concurrency, not CPU parallelism. Useful for I/O (the GIL releases during I/O syscalls).
- `multiprocessing` for CPU parallelism — separate processes, each with its own GIL.
- `asyncio` for I/O concurrency at scale — single-threaded event loop, tens of thousands of connections.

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

Python 3.13's experimental no-GIL builds (PEP 703) and 3.12's per-interpreter GILs are still maturing. For now: GIL limits CPU parallelism in CPython.

### Go

Built around concurrency. **Goroutines** (~2 KB stack) and **channels**. The runtime multiplexes goroutines onto OS threads.

```go
go func() {
    result := heavyWork()
    ch <- result
}()
```

Millions of goroutines on one machine. No GIL — CPU-bound goroutines really run in parallel. Slogan: "Don't communicate by sharing memory; share memory by communicating."

### Node.js

Single-threaded event loop. Excellent for I/O. Bad for CPU (CPU work blocks everything). Use **worker threads** or child processes for CPU work.

```js
const { Worker } = require("worker_threads");
const worker = new Worker("./heavy.js");
worker.on("message", result => console.log(result));
```

### Java

Real OS threads, no GIL, true parallelism. Mature primitives (`Executor`, `CompletableFuture`, `ForkJoinPool`). Java 21+ added **virtual threads** (Project Loom) — millions of lightweight threads, goroutine-style.

### Rust

Real OS threads, no GIL. The borrow checker prevents most data races at compile time. Async via `tokio` / `async-std`, single- or multi-threaded with work-stealing.

## Mechanisms: how "many at once" actually works

Every concurrency primitive you use — `async/await`, goroutines, virtual threads, `Thread.start()` — ultimately boils down to one of three strategies. Understanding the three at a mechanical level makes their trade-offs obvious.

### Threads

A **thread** is an OS primitive: an independent execution inside a process. When your program asks the OS for a thread, the OS allocates:

- A **stack** for function calls and local variables (default 8 MB on Linux, though much of it is virtual memory not yet touched).
- An **instruction pointer** so the OS knows where the thread is in the code.
- Bookkeeping data structures for the kernel scheduler.

The kernel's **scheduler** time-slices threads across CPU cores — typically 1-10 ms per slice. When the slice expires, the scheduler **preempts** the thread (saves its registers, picks another) whether the thread likes it or not. This is **preemptive scheduling**, and it's both an advantage (no thread can hog the CPU forever) and a source of race conditions (context can switch between any two machine instructions).

When a thread makes a **blocking syscall** — `read()` on a socket, a database query — the kernel marks it as blocked and gives the CPU to another thread. When the I/O completes, the kernel marks it runnable again and eventually reschedules it.

Threads in the same process **share memory** (heap, globals). This is powerful — two threads can coordinate by reading/writing the same variable — and dangerous (race conditions, covered later).

Two threads on two cores can run truly in parallel. This is the only way to get CPU parallelism inside one process.

#### The overhead problem

Why don't backends just create a thread per request and call it a day? Three costs.

**Memory.** An 8 MB stack × 10,000 concurrent requests = 80 GB. Even with Linux's lazy allocation (only touched pages get physical memory), the practical floor is hundreds of KB per thread. Scale to tens of thousands of requests and you run out of RAM.

**Creation cost.** Creating a thread is a syscall into the kernel, which allocates stack, initializes scheduler state, and more — **microseconds to low-milliseconds per thread**. On a hot code path, this is a real latency component.

**Context switch cost.** Each switch is 1-10 μs: save N registers, update bookkeeping, pick the next thread, restore its registers. With 100 threads on 4 cores, the scheduler context-switches constantly; with 1,000 threads, most CPU time goes to *maintaining the illusion* of concurrency rather than doing work. Context switches are pure overhead — the program isn't making forward progress during them.

The combination is why "thread-per-request" web servers (classic Apache, old Java servlet containers) hit a wall around a few thousand concurrent connections. It scales linearly in the wrong resources.

### Event loops (async / await)

Event loops take the opposite approach: **one thread, many in-progress tasks, cooperative scheduling**.

A task (coroutine) runs on the single thread until it hits something that would block — a DB query, an HTTP call, a file read. Instead of blocking, it **yields** control back to the event loop and registers a callback for when the I/O completes. The loop then picks another ready task and runs it.

The loop iteration, roughly:

```
while true:
    run any tasks whose I/O just completed
    ask the kernel: "which of my 10,000 sockets has new data?"   ← epoll/kqueue
    if any, wake up the tasks waiting on those sockets
    if nothing is ready, sleep until something becomes ready
```

The kernel primitive that makes this practical is **`epoll` on Linux** (`kqueue` on macOS/BSD, `io_uring` for newer I/O patterns). It lets one thread efficiently wait on thousands of file descriptors at once — the kernel hands back the ones that became readable/writable, and the loop wakes only the corresponding tasks. Without epoll-class primitives, event loops wouldn't scale; with them, a single process handles 10k+ concurrent connections without breaking a sweat (the classic "C10k" problem).

No preemption, no context switches, no 8 MB stacks — tasks are a few KB of heap each. **Hundreds of thousands of tasks per process is routine.**

The trade-off is the constitutional rule of event loops:

> **Never block the event loop.**

Any CPU work that runs more than a few milliseconds without yielding freezes *every* in-flight task. A single `time.sleep(30)` inside an async handler — or a slow JSON parse, or calling a sync library — kills throughput for every user.

```python
async def handler(request):
    user = await db.fetch_user(request.user_id)   # ← yields here
    posts = await db.fetch_posts(user.id)         # ← yields here
    return render(posts)
```

The `await` keywords are the yield points. Between them, the code runs normally; at an `await`, the task hands control back to the loop and resumes only when the awaited I/O is done. CPU-heavy work without `await` between yields is the most common way to kill an async server.

#### Async/await is syntactic sugar for state machines

The mechanics underneath `async/await` feel magical, but they're not. The compiler rewrites an async function into a **state machine** that the event loop drives step by step.

Conceptually, this:

```js
async function fetchUserData(userId) {
  const user = await db.getUser(userId);
  const orders = await db.getOrders(user.id);
  return { user, orders };
}
```

Gets turned (roughly) into this state machine:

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

Each `await` is a **state transition**. Between transitions, the event loop is free to run other tasks. The function's local variables (`user`, `orders`) live on the heap, not the thread stack, because the function pauses and resumes repeatedly on the same thread.

Two consequences fall out of this model:

- **`await` only works inside `async` functions.** Only `async` functions are rewritten into state machines; a regular function can't pause and resume mid-body.
- **Blocking the event loop freezes every state machine.** The loop is the thing advancing states. If the loop is stuck executing a long CPU task, no other state machine moves forward. This is why the "never block the event loop" rule is absolute, not advisory.

Historically the same idea was written as explicit callbacks — `db.query(sql, (err, result) => { ... })`. Nested callbacks for chained I/O produced "callback hell." `async/await` is syntactic sugar over the same machinery; same performance, dramatically better readability.

### Virtual threads / goroutines (M:N scheduling)

Go (and, since 2023, Java 21+ via Project Loom) takes a third approach: **virtual threads**. Written like threads, cheap like coroutines.

In Go these are called **goroutines**. The runtime creates a small pool of real OS threads (`GOMAXPROCS`, defaulting to the number of CPU cores) and multiplexes **thousands to millions of goroutines** across them. The scheduler that picks which goroutine runs on which OS thread lives in the Go runtime, not the kernel. This is called **M:N scheduling** — M goroutines running on N OS threads.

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

Go's stdlib HTTP server spawns **a fresh goroutine per request**. That sounds suicidal (remember: thread-per-request melts at 10k). It works because goroutines start with a tiny 2 KB stack (grown on demand), and switching between them is a pointer swap in user space — no kernel call, no OS context switch overhead.

When a goroutine makes a blocking call (DB query, HTTP request), the Go runtime scheduler parks it and runs another goroutine on that OS thread. When I/O completes, the goroutine becomes runnable again. The *OS* thread never blocks unnecessarily; from the kernel's perspective, Go uses a handful of threads very efficiently.

Net result: you write synchronous-looking code (no `async/await` keywords), spawn as many goroutines as you want, and the runtime makes it efficient. Java's virtual threads give the same story in the JVM ecosystem.

### Request handling in each model

Three implementations of the same handler — "fetch a user from the DB, return it" — written to highlight what happens under the hood.

**Threading model.** One OS thread per request; the thread blocks on the DB call; the OS scheduler switches to another thread.

```python
def handle_request(user_id):
    user = db.query("SELECT * FROM users WHERE id = %s", user_id)
    #      ↑ thread blocks here; OS schedules another thread
    return user
```

**Event loop model.** One thread for everything; the coroutine yields at `await`; the event loop runs another coroutine.

```python
async def handle_request(user_id):
    user = await db.query("SELECT * FROM users WHERE id = $1", user_id)
    #      ↑ coroutine yields here; event loop runs other coroutines
    return user
```

**Goroutine model.** One goroutine per request; the goroutine "blocks" but the Go runtime silently swaps another goroutine onto the OS thread.

```go
func handleRequest(userID int) (*User, error) {
    var user User
    err := db.QueryRow("SELECT * FROM users WHERE id = $1", userID).Scan(&user)
    //   ↑ goroutine parks; runtime runs another goroutine on this OS thread
    return &user, err
}
```

Identical shape, three completely different implementations underneath. The event loop and goroutine models share the same fundamental advantage over threads: the expensive thing (context switch, memory) happens in user space at cooperative yield points, not at arbitrary instructions chosen by the kernel.

### Processes

One more primitive. A **process** is a separate program with its own memory space. Heavier to create than threads (megabytes of setup, slow startup), and they don't share memory, so communication goes through pipes, sockets, shared memory segments, or queues.

You reach for processes when:

- **CPU parallelism in a GIL'd language** — Python threading can't run CPU-bound code in parallel, but `multiprocessing` can (each process has its own GIL).
- **Security / failure isolation** — a crash or compromise in one process doesn't take down the rest.
- **Mixing languages or runtimes** — a web process and a worker process, or JS and Python cooperating over a queue.

For most in-process concurrency, threads or async/goroutines are the right tool.

## Race conditions

Two concurrent operations touch shared state; the result depends on order.

```python
counter = 0

def increment():
    global counter
    counter += 1   # 🚨 not atomic
```

`counter += 1` is read, add, write. Two threads can interleave:

```
Thread A: read counter → 0
Thread B: read counter → 0
Thread A: write counter → 1
Thread B: write counter → 1
```

Expected 2, got 1.

### Defenses

**Locks (mutexes)** — only one thread holds at a time. Costs: contention, deadlock risk, slower than lock-free.

```python
import threading
lock = threading.Lock()
counter = 0

def increment():
    global counter
    with lock:
        counter += 1
```

**Atomic operations** — single-instruction increment, compare-and-swap. No lock.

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

**Database transactions** — isolation levels and `SELECT ... FOR UPDATE` for shared persistent state. Don't reinvent concurrency control in your app.

**Distributed locks** (Redis, ZooKeeper, etcd) — for cross-process coordination. Notoriously easy to get wrong; the Redlock debate is canonical reading.

**Message passing (channels)** — instead of multiple threads mutating a shared variable, have exactly one task own the variable and accept updates through a queue. Go's slogan captures this: *"don't communicate by sharing memory; share memory by communicating."* Channels (Go), actors (Erlang, Akka, Elixir), and `asyncio.Queue` (Python) all implement this pattern. Many race conditions disappear when ownership is singular.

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

Time-of-check / time-of-use:

```python
if not user.has_verified_email:
    send_verification(user)   # 🚨 another request could verify between check and call
```

Make the check atomic with the action (DB transaction, conditional update returning row count) or make the action idempotent.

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

## Other hazards

- **Starvation** — a task never runs; the scheduler keeps picking others.
- **Livelock** — threads run but make no progress (two cars stepping aside in the same direction repeatedly).
- **Priority inversion** — high-priority task blocks on a lock held by a low-priority task starved by medium-priority work. (Famously hit Mars Pathfinder.) Modern OSes use **priority inheritance**.
- **False sharing** — two threads modify different variables on the same CPU cache line; the line bounces between cores. Niche but real.
- **Memory ordering** — CPUs reorder operations. Without barriers, one thread's writes appear out of order to another. Languages provide memory models (Java, C++11, Go's happens-before). Most app code uses higher-level primitives that hide this.

## Choosing a model

- **Mostly I/O-bound web service?** The language's async story (asyncio, Node, Go, Java virtual threads).
- **Mixed I/O and occasional CPU?** Same, plus a worker pool for CPU work.
- **CPU-heavy?** Language without a GIL (Go, Rust, Java) or multiprocessing. Native code (C extensions, Rust via PyO3) for hot loops.
- **Massive concurrency (100k+ connections)?** Async / event loops or goroutines.
- **ACID guarantees on shared data?** Push concurrency control to the database.

For most starting services, FastAPI, Express/Fastify, or Go's `net/http` is enough. Scale by running multiple processes behind a load balancer.

## Concurrency vs distributed systems

In-process and across-machine concurrency look similar but differ: network failures, partial failures, no shared memory, no shared clock.

- Locks → distributed locks (sharp edges).
- Shared memory → message passing, replication, consensus (Raft, Paxos).
- Race conditions → conflict resolution, CRDTs.

Mostly beyond a primer. Takeaway: in-process primitives don't transparently extend across machines.

## Common mistakes

- **Threads in CPU-bound Python.** GIL prevents speedup. Use multiprocessing or rewrite hot loops in C/Rust.
- **Blocking code in async handlers.** A sync `requests.get(...)` inside `async def` freezes the event loop. Use `aiohttp` or a thread executor.
- **Sharing mutable state without synchronization.** Don't share, share via channels, or use locks/atomics.
- **Inconsistent lock ordering.** Deadlocks. Order locks consistently.
- **Holding locks across I/O.** One slow downstream blocks every request needing the lock. Keep critical sections short; never across I/O.
- **App-level locks for things the DB should coordinate.** Counters, balances, inventory — let the DB do it.
- **Believing async makes things faster.** Async makes things scale, not individual requests fast.
- **Wrong pool size.** Too small queues; too large thrashes. Tune empirically.
- **Silently catching exceptions in background tasks.** Errors disappear. Log, surface, alert.
- **Unbounded background work.** `asyncio.create_task(...)` per request → eventual OOM. Bound with semaphores or worker pools.

## Key takeaways

The mental model to walk away with:

- **Concurrency is what stops your CPU from sitting idle during I/O.** Backends are ~95% I/O-bound, so concurrency — not parallelism — is the primary scaling lever.
- **Parallelism is what actually uses more cores.** You need it when the work is CPU-bound (image processing, crypto, inference) and you want to finish it faster.
- **Threads, event loops, and virtual threads are three answers to the same question.** Threads are powerful but heavy (memory, creation, context switches). Event loops are light but fragile (don't block the loop). Virtual threads/goroutines give you thread-like ergonomics with event-loop-like cost.
- **`async/await` is a state machine rewritten by the compiler.** The event loop drives state transitions. Any CPU work between `await`s freezes every concurrent task.
- **Shared mutable state is where concurrency gets dangerous.** Locks, atomics, transactions, and message passing are the defenses — in that order of increasing reliability.
- **The database is the best concurrency primitive you have** for anything involving money, counters, inventory, or uniqueness. Use it.

You won't always remember which syscall `asyncio` uses, or whether Java virtual threads use work-stealing. That's fine. What you should remember: *why* backends are I/O-bound, *what* yielding on `await` actually does, and *when* you reach for each model.

## Exercises

1. A Python web service calls an external API (~200 ms) per request and handles 50 concurrent requests on one process. Explain why. Switch from sync `requests` to async `aiohttp` on `asyncio` — what's the new ceiling (order of magnitude)? What's the new bottleneck?

2. Write `transfer_funds(from_id, to_id, amount)` that's safe under concurrent calls. Cover (a) both accounts in the same database, (b) accounts in different services accessed only via APIs. What coordination mechanism for each?

3. A CPU-bound image function takes 800 ms per call. Your server handles 100 RPS. What happens if you call it directly in the handler? Walk through three architectures: thread pool, process pool, separate worker queue. Which fits which scenario?

4. You have a Node.js service that normally handles 5,000 RPS comfortably, but drops to 200 RPS whenever a request triggers a 300 ms synchronous PDF-generation function. Explain precisely what's happening. Give two different architectural fixes and their trade-offs.

5. A colleague claims, "We use `async/await` everywhere, so we don't have race conditions." Sketch a realistic 20-line async function that still has a race, explain where the race is, and fix it.

When you're ready, continue to [Part 22: Object Storage and Large File Handling](./part-22-object-storage.md).
