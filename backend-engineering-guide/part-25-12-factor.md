# Part 25: The 12-Factor App

In 2011, Heroku engineers published [The Twelve-Factor App](https://12factor.net/) — twelve principles for backends suited to modern deployment: containers, cloud platforms, autoscaling, repeatable builds.

> Internalize them and the platform mostly does what you want. Violate them and you fight your tools at every turn.

---

## The factors at a glance

1. **Codebase**: One codebase tracked in revision control, many deploys.
2. **Dependencies**: Explicitly declare and isolate.
3. **Config**: Store in the environment.
4. **Backing services**: Treat as attached resources.
5. **Build, release, run**: Strictly separate stages.
6. **Processes**: Stateless processes.
7. **Port binding**: Export via port binding.
8. **Concurrency**: Scale out via the process model.
9. **Disposability**: Fast startup, graceful shutdown.
10. **Dev/prod parity**: Keep environments similar.
11. **Logs**: Treat as event streams.
12. **Admin processes**: Run as one-off processes.

---

## Factor 1: Codebase

> One codebase tracked in revision control, many deploys.

One repo per app; the same codebase deploys everywhere. Shared code → separate library.

- ✓ One Docker image deployed (with different config) to staging, prod, your laptop.
- ✗ Per-environment branches with subtle drift; per-customer forks.

---

## Factor 2: Dependencies

> Explicitly declare and isolate dependencies.

All dependencies declared in a manifest with pinned versions; built in an isolated environment. Use **lock files** (`pip freeze`, `package-lock.json`, `go.sum`, `Cargo.lock`) so today's build matches tomorrow's.

- ✗ "Make sure ImageMagick is installed on the server"; "we use whatever Python is on the host."

---

## Factor 3: Config

> Store config in the environment.

Anything that varies between deploys lives in env vars, not source-controlled files.

- ✓ `DATABASE_URL`, `STRIPE_KEY`, `LOG_LEVEL` read from `os.environ` at startup.
- ✗ Committed `config/production.yaml` with prod credentials.

Full treatment in [Part 16](./part-16-configuration.md). Pragmatic hybrid most teams adopt: YAML for non-sensitive structured config + env vars for secrets.

---

## Factor 4: Backing services

> Treat backing services as attached resources.

Anything consumed over the network — databases, caches, queues, third-party APIs, SMTP, object storage — is attached via config and swappable without code changes.

The test: can you swap local Postgres for managed RDS by changing one env var?

---

## Factor 5: Build, release, run

> Strictly separate build and run stages.

- **Build**: code → artifact (binary, image). Once per commit.
- **Release**: build + env config → immutable, uniquely-IDed release.
- **Run**: execute the release.

- ✗ SSHing in and running `git pull && pip install`. No artifact, no clean rollback.

Foundation of CI/CD ([Part 28](./part-28-devops.md)).

---

## Factor 6: Processes

> Execute the app as one or more stateless processes.

The app is **stateless**; anything that must persist goes to a backing service. Stateless = interchangeable = horizontally scalable. Stateful systems (databases, caches) exist *because* state must persist; your app shouldn't be one.

- ✗ In-memory sessions ("sticky sessions" required); uploads to local disk; "progress so far" in a global variable.

---

## Factor 7: Port binding

> Export services via port binding.

The app is self-contained and binds to a port. No separately-installed runtime web server (Apache, IIS).

- ✓ Built-in server (Gunicorn, Uvicorn, Express, Go's `net/http`); Nginx or an ALB may sit in front.
- ✗ PHP files dropped into Apache's docroot; `.war` deployed into Tomcat's `webapps/`.

The port is the boundary between "app" and "infrastructure" — what makes containerization work.

---

## Factor 8: Concurrency

> Scale out via the process model.

More capacity = more processes. Don't pile threads and memory on one process. Each process type (web, worker, scheduler) scales independently. Pairs with Factor 6: scaling is a config change, not a code change.

---

## Factor 9: Disposability

> Maximize robustness with fast startup and graceful shutdown.

Processes can be started or stopped at any moment. The app should:

- **Start fast** (seconds, not minutes).
- **Shut down gracefully**: handle SIGTERM, finish in-flight work, exit ([Part 18](./part-18-graceful-shutdown.md)).
- **Survive sudden death**: idempotent retries make it safe ([Part 13](./part-13-task-queues.md)).

Fragile shutdown = user-visible failures on every restart.

---

## Factor 10: Dev/prod parity

> Keep development, staging, and production as similar as possible.

The gap has three dimensions: **time** (hours, not weeks, between commit and prod), **personnel** (devs deploy what they wrote), **tools** (same DB engine, same cache, same OS).

- ✗ "SQLite in dev, Postgres in prod" — then "this query works in dev but fails in prod."

Bugs that only appear in prod are the most expensive. Shrink the gap, catch them earlier.

---

## Factor 11: Logs

> Treat logs as event streams.

The app writes to stdout/stderr. The runtime ships logs to your aggregator (ELK, Loki, Datadog). Same app runs unchanged in dev (terminal), staging (ELK), prod (Splunk).

- ✗ App opens a file and manages rotation; or POSTs synchronously to a log service.

Aligns with [Part 17](./part-17-observability.md).

---

## Factor 12: Admin processes

> Run admin/management tasks as one-off processes.

Migrations, data fixes, manual jobs run in the same environment as the app, with the same code, deps, and config — but as separate, one-off processes.

- ✓ `python manage.py migrate` or `kubectl run --rm migrator --image myapp:1.4.2 -- ./migrate.sh`.
- ✗ SSHing into prod to run ad-hoc Python; "data fix" SQL with no audit trail.

---

## When to bend the rules

- **In-process caching for hot data** (mild Factor 6): keep small; source of truth in a backing service.
- **WebSockets need sticky sessions** (mild Factor 6/8): use pub/sub for cross-server fanout ([Part 23](./part-23-real-time.md)).
- **Slow startup for warm caches**: legitimate sometimes; use readiness probes.
- **Complex admin workflows**: dedicated tools (Airflow, Temporal) beat one-off scripts.

> The discipline: know which factor you're violating and why. "It's easier" isn't a reason; "this constraint doesn't fit, here's the mitigation" is.

---

## Cloud-native and the 12 factors

| Factor | Kubernetes mechanism |
|---|---|
| 1 Codebase | One container image per app |
| 2 Dependencies | Image is the dependency boundary |
| 3 Config | ConfigMap, Secret, env vars |
| 4 Backing services | Service discovery; URLs in env vars |
| 5 Build/release/run | CI builds; Helm / kubectl apply |
| 6 Processes | Stateless Deployments |
| 7 Port binding | `containerPort`, Service |
| 8 Concurrency | `replicas`, HPA |
| 9 Disposability | Liveness/readiness probes, terminationGracePeriod |
| 10 Dev/prod parity | Same image; ConfigMaps differ |
| 11 Logs | Container stdout, captured by Fluentd/Vector |
| 12 Admin processes | `kubectl run` or Jobs |

---

## Common mistakes

- **Per-environment branches.** Drift, painful merges. One branch, environment via config.
- **Files on local disk of a web server.** Lost on death. Use object storage ([Part 22](./part-22-object-storage.md)).
- **In-memory sessions on horizontally-scaled servers.** Users lose login on re-route. Redis or signed cookies.
- **Build steps on the server.** Fragile. Build in CI; deploy artifacts.
- **Slow startup with no readiness probes.** User-visible errors on deploy.
- **SQLite in dev, Postgres in prod.** Subtle bugs only in prod.
- **Logging to files.** Log to stdout.
- **SSH-and-fix admin operations.** No audit. Versioned scripts; kubectl Jobs.
- **"12-factor" as a buzzword.** Claiming compliance without practice is worse than ignoring it.
- **Forcing it on stateful systems.** Databases and queues exist *because* state must persist.

---

## Exercises

1. **Audit a project against each factor** — score each ✓, ⚠, or ✗; for every ⚠ or ✗, write one sentence on what would fix it.

2. **Write a `Dockerfile` and `docker-compose.yml`** — bring up app + database + backing services from a `.env` file; verify `docker compose up` gives a fully working local environment.

3. **Essay: one hard factor** — pick a factor that's hard to comply with in your context; write a 1-page essay on why it's hard, what mitigation you'd apply, and what residual risk remains.

When ready, continue to [Part 26: REST API Design and OpenAPI](./part-26-openapi.md).
