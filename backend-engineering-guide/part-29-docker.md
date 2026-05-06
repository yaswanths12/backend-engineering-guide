# Part 29: Docker and Containers

A working app that only runs on your laptop is a liability. **Docker** packages your application and everything it needs into a single artifact that runs identically anywhere a container runtime exists — laptop, CI runner, VM, Kubernetes node. Build once, run everywhere.

[Part 28](./part-28-devops.md) covered the role containers play in a modern deployment pipeline; this part zooms in on how Docker actually works.

---

## What Docker is

Docker bundles together:

- **Application code** — your service.
- **Runtime** — Python, Node, the JVM, Go binary, etc.
- **Dependencies** — libraries, system packages, certificates.
- **Configuration scaffolding** — env-var conventions, exposed ports, entrypoint.

Without containers, your app depends on whatever the host happens to have installed: OS version, library versions, locale, timezone, glibc. The same code behaves differently across machines. With containers, the runtime is part of the artifact, so behavior is reproducible.

Docker is **not** a programming language, a framework, or a replacement for your backend. It *runs* your application — it doesn't write it.

---

## Images and containers

**Image** — an immutable, layered, content-addressed blueprint. It defines the base OS, installed software, files, and the default command. Images are the build output.

**Container** — a running (or stopped) instance of an image. Multiple containers can be created from the same image; each has its own writable layer, process tree, and network namespace.

```
image      = class
container  = object
```

Images live in **registries** — Docker Hub, GHCR, ECR, GCR, Harbor — addressed by `repository:tag` (e.g. `python:3.12-slim`) or content hash (`@sha256:...`). Tags are mutable; hashes aren't. Pin by digest for builds you really want reproducible.

```bash
docker pull redis:7.2
docker images
docker run -d --name cache redis:7.2
docker ps
docker logs cache
```

---

## Dockerfile

A **Dockerfile** is the recipe for building an image: a sequence of declarative instructions, each producing a cached layer.

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src ./src
EXPOSE 8000
CMD ["uvicorn", "src.app:app", "--host", "0.0.0.0", "--port", "8000"]
```

Build, then run:

```bash
docker build -t myapp:1.0 .
docker run -p 8000:8000 myapp:1.0
```

Order matters. Each instruction creates a layer; layers are cached on content. Put rarely-changing steps (install deps) **before** frequently-changing ones (copy source) so an edit in `src/` doesn't invalidate the dependency layer. A `.dockerignore` (similar to `.gitignore`) keeps `node_modules`, `.git`, build artefacts, and secrets out of the build context.

### Multi-stage builds

Compile heavy dependencies in one stage; copy only the artefact into a tiny final image.

```dockerfile
FROM golang:1.22 AS build
WORKDIR /src
COPY . .
RUN go build -o /out/app ./cmd/api

FROM gcr.io/distroless/base-debian12
COPY --from=build /out/app /app
USER nonroot
ENTRYPOINT ["/app"]
```

Smaller image, fewer CVEs, no compiler in production.

---

## Containers vs virtual machines

| Aspect      | Container                | VM                          |
|-------------|--------------------------|-----------------------------|
| Isolation   | Process / namespace      | Hardware virtualization     |
| Kernel      | Shared with host         | Own kernel                  |
| Size        | MBs                      | GBs                         |
| Startup     | Sub-second               | Tens of seconds to minutes  |
| Density     | Hundreds per host        | Tens per host               |
| Use case    | Apps and services        | Whole operating systems     |

Containers aren't lightweight VMs — they're isolated processes sharing the host kernel. That's why they start in milliseconds and pack densely, and why a kernel-level exploit has a wider blast radius than a single-VM exploit.

---

## Networking

Each container runs on a Docker-managed network and gets a private IP. Two patterns matter:

**Host-to-container** — publish a port from container to host:

```bash
docker run -p 8000:8000 myapp:1.0
```

The form is `host:container`. Outside the host, you connect to `host:8000`; inside the container the process binds `0.0.0.0:8000`.

**Container-to-container** — on a shared user-defined network, Docker provides DNS keyed on **container/service name**:

```python
import redis
r = redis.Redis(host="redis", port=6379)  # "redis" resolves to the Redis container
```

> Containers on the same network do **not** reach each other on `localhost`. Each container has its own loopback. Use service names.

Compose creates an isolated bridge network per project; containers in different projects can't see each other unless explicitly attached to a shared network.

---

## Docker Compose

Real systems are several services — backend, database, cache, message broker, identity provider. **Compose** describes them declaratively.

```yaml
services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgres://app:secret@postgres:5432/app
      REDIS_URL: redis://redis:6379/0
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started

  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    volumes:
      - db_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7.2

volumes:
  db_data:
```

```bash
docker compose up --build
docker compose logs -f backend
docker compose down        # keeps volumes
docker compose down -v     # nukes volumes
```

What Compose does behind the scenes: builds images, creates a network, starts containers in dependency order, wires up DNS, mounts volumes, injects env vars.

> Compose is a **development and single-host** tool. For production with multiple hosts, scaling, and rolling updates, graduate to an orchestrator — Kubernetes, ECS, Nomad ([Part 28](./part-28-devops.md)).

---

## Data and volumes

Container filesystems are **ephemeral** — when the container is removed, its writable layer dies with it. Anything that must survive a restart goes on a volume.

- **Named volumes** (`db_data` above) — managed by Docker; the default for stateful services.
- **Bind mounts** (`./src:/app/src`) — host directory mounted into the container; perfect for live-reload during development.
- **tmpfs** — in-memory only; useful for sensitive scratch data.

Anti-pattern: running Postgres without a volume, then wondering why your data vanished after `docker compose down`.

---

## Environment variables

Configuration belongs in the environment, not the image ([Part 16](./part-16-configuration.md), [Part 25](./part-25-12-factor.md)). Inject at runtime:

```yaml
environment:
  DATABASE_URL: postgres://...
  LOG_LEVEL: info
```

…or via `--env-file`, secrets managers, or orchestrator-managed Secrets/ConfigMaps. Never bake credentials, API keys, or tokens into an image — anything in a layer is permanently visible to anyone who can pull it, even if a later layer "removes" it.

---

## A typical local stack

```
client ──▶ backend container ─┬─▶ postgres container (volume: db_data)
                              ├─▶ redis container
                              └─▶ keycloak container
```

Each service:

- runs in its own container,
- communicates over the Compose-managed network,
- has its own volume for state (where applicable),
- is rebuilt and restarted independently (`docker compose up -d --build backend`).

This is also the mental shape your eventual Kubernetes deployment takes — Pods instead of containers, Services instead of DNS names, PersistentVolumeClaims instead of named volumes.

---

## Image hygiene

Recap from [Part 28](./part-28-devops.md), worth restating:

- **Pin base versions** — `python:3.12.5-slim`, never `:latest`.
- **Small bases** — `slim`, `alpine` (with care; musl breaks some Python wheels), or distroless.
- **Multi-stage builds** — keep compilers and build tools out of runtime images.
- **Drop root** — `USER nonroot` (or a numeric UID) shrinks the blast radius.
- **One process per container** — let the orchestrator handle restarts and scaling.
- **No secrets in layers** — even if you `RUN rm`, the secret stays in a previous layer.
- **`.dockerignore`** — exclude `.git`, `node_modules`, `__pycache__`, local configs.
- **Scan and sign** — Trivy/Grype for CVEs; cosign for supply-chain integrity.

---

## Mental model

```
Dockerfile        → docker build  →   Image      (immutable, in a registry)
Image             → docker run    →   Container  (running process)
Compose           → multiple containers + network + volumes (single host)
Orchestrator (K8s, ECS) → containers across many hosts
```

Hold these four levels in your head and the rest of the ecosystem — BuildKit, image layering, registries, the OCI spec, Kubernetes Pods — slots into place.

---

## Common mistakes

- **Treating Docker as a replacement for your app.** It runs your app; it doesn't write or fix it.
- **Using `localhost` between containers.** Use service names on a shared network.
- **No volume on stateful services.** Restart, lose data, learn the hard way.
- **Bundling secrets into the image.** Inject at runtime; rotate via a secrets manager.
- **One mega-container running everything.** Split per service; scale and restart independently.
- **`COPY . .` before `pip install`/`npm install`.** Invalidates the cache on every source change. Install deps first.
- **`:latest` everywhere.** Yesterday's `latest` is not today's `latest`. Pin.
- **Ignoring `.dockerignore`.** Slow builds, leaked secrets, bloated images.
- **Running as root because "it works."** Until a CVE turns it into a host compromise.
- **Forgetting Compose isn't production.** Single-host, no rolling updates, limited scheduling. Dev only; deploy real workloads on an orchestrator.

---

## Exercises

1. **Containerize a service.** Write a Dockerfile for a small web app (FastAPI, Express, whatever you prefer). Build it, run it, hit the port from the host. Then convert it to a multi-stage build and compare image sizes.

2. **Networking bug.** Stand up a backend + Redis with Compose and have the backend connect via `localhost:6379`. Observe the failure, fix it by switching to the service name, and confirm with `docker network inspect`.

3. **Persistence.** Add Postgres to the Compose file without a volume, write some rows, run `docker compose down`, bring it back up, watch the data vanish. Add a named volume and repeat to confirm persistence.

4. **Full local stack.** Compose backend + Postgres + Redis + Keycloak. Backend authenticates against Keycloak, caches in Redis, persists to Postgres. Bring the entire stack up with one command.

5. **Hardening.** Take any image you built and: pin the base by digest, drop to a non-root user, add a `.dockerignore`, switch to a multi-stage build, scan the result with Trivy. Record image size and CVE count before and after.

---

Docker doesn't change your application — it standardizes how your application *runs*. Once images, containers, networking, volumes, and Compose feel obvious, the leap to Kubernetes ([Part 28](./part-28-devops.md)) is mostly new vocabulary on familiar ideas.
