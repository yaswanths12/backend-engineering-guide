# Part 28: DevOps Concepts Every Backend Engineer Should Know

For most of computing's history, "developers" wrote code and "operations" ran it — separate teams, frequent friction at the handoff.

DevOps (named in 2009) consolidates the roles: developers own how their code runs in production; operations adopts engineering practices for infrastructure. Faster delivery, more reliable systems.

You don't need to be a DevOps specialist, but you need the concepts: CI/CD, infrastructure as code, containers, orchestration, scaling, deployment patterns.

## CI/CD

The terms get conflated. The differences matter.

**Continuous Integration (CI)** — every commit (or PR) is automatically built and tested. Changes flow into main multiple times a day instead of accumulating on long-lived branches.

A typical pipeline: check out → install deps → lint → type check → tests → security scans (SAST, dep vulns) → build artifact → report status. If CI fails, the PR can't merge.

Tools: GitHub Actions, GitLab CI, CircleCI, Jenkins, Buildkite, Drone, Azure DevOps.

**Continuous Delivery (CD)** — every change passing CI is **deployable**; a human pushes the button. The system is **always in a releasable state**.

**Continuous Deployment** — every change passing CI is **automatically deployed**, no human after merge. Enables shipping dozens or hundreds of times a day, but requires high test confidence, gradual rollout, and tight observability. Most teams stop at delivery for a long time.

### A typical pipeline

```
[push commit]
   │
   ▼
[CI: lint, type check, tests, security scan]
   │
   ▼
[Build image; tag with commit SHA; push to registry]
   │
   ▼
[Deploy to staging] → [End-to-end tests]
   │
   ▼
[Manual approval (or auto for trunk-based)]
   │
   ▼
[Deploy to production: canary or rolling]
   │
   ▼
[Monitor; auto-rollback on regression]
```

## Version control workflows

**Trunk-based development** — single long-lived `main`; small, short-lived branches merged within hours; sometimes work goes directly to `main` (with feature flags as the safety net, [Part 16](./part-16-configuration.md)). Simpler; less merge pain; works well with CD; requires strong tests. Dominant at high-velocity tech companies (Google, Facebook, Netflix).

**GitFlow** — multiple long-lived branches: `main`, `develop`, `feature/*`, `release/*`, `hotfix/*`. Structured; complex; encourages long-lived branches and merge pain. Common in slower-release environments.

**GitHub Flow** — `main` is always deployable; short-lived feature branches; merges trigger deploys. Effectively trunk-based with explicit PRs. Popular and pragmatic.

**Pull request review** is near-universal. Good PRs are small (a few hundred lines), focused, and well-described. Reviewers check correctness, design, security, performance, clarity.

## Infrastructure as Code (IaC)

Servers, databases, load balancers, DNS, IAM — defined in code. Committed, reviewed, deployed through pipelines like application code.

The opposite is **clickops**: manual configuration through the cloud UI. Quick at first; impossible to reproduce, audit, or roll back. Drift grows. "Did anyone change anything?" outages become routine.

Tools: **Terraform** (HashiCorp; OpenTofu in OSS) is the de facto standard. **Pulumi** uses real languages (Python, TypeScript, Go). **CloudFormation / Azure ARM / GCP Deployment Manager** are cloud-specific. **Ansible** for configuration management. **Crossplane** for Kubernetes-native infra.

A simple Terraform example:

```hcl
resource "aws_db_instance" "main" {
  identifier        = "myapp-prod"
  engine            = "postgres"
  engine_version    = "16"
  instance_class    = "db.t3.medium"
  allocated_storage = 20
  storage_encrypted = true
  username          = "admin"
  password          = var.db_password
  multi_az          = true
}
```

`terraform plan` shows what would change; `terraform apply` makes it. State lives in a backend (S3, Terraform Cloud) so engineers don't conflict.

Benefits: reviewed like code, reproducible environments, visible drift, straightforward DR (re-apply), full audit trail.

## Configuration management

Within a server (especially pre-container), tools managed installations, files, services. Ansible, Chef, Puppet, Salt all play here. With containers, much of this moves into Dockerfiles / K8s manifests, but for VMs and bare metal it's still essential.

Application config ([Part 16](./part-16-configuration.md)) plugs in here: secrets and per-environment settings injected at runtime.

## Containers

A container packages your application plus all its dependencies into a single artifact that runs identically anywhere with the runtime. Build once, run everywhere.

**Docker** is the dominant tool. A `Dockerfile` defines the image:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src ./src
EXPOSE 8000
CMD ["gunicorn", "-k", "uvicorn.workers.UvicornWorker", "-b", "0.0.0.0:8000", "src.app:app"]
```

`docker build -t myapp:1.4.2 .`; `docker run -p 8000:8000 myapp:1.4.2`. Images are immutable, layered, addressed by tag (or content hash). Pushed to a **registry** (Docker Hub, GHCR, ECR, GCR, Artifactory, Harbor).

Why containers matter: portability (same image on dev, CI, staging, prod), isolation, reproducibility ("it's the artifact"), density (many containers per host), speed (start in seconds vs minutes), huge ecosystem.

### Container best practices

- **Small images**: `python:slim`, distroless, alpine (with care).
- **Multi-stage builds**: build in one stage; copy only the artifact to the final image.
- **Don't run as root.** Use a non-root user.
- **One process per container.**
- **No secrets in images.** Inject at runtime.
- **Pin base versions**: `python:3.12.5-slim`, not `python:latest`.
- **Use `.dockerignore`** for `.git`, `node_modules`, etc.

## Orchestration: Kubernetes

When you have many containers across many machines — handling scheduling, scaling, networking, secrets, rolling deploys, healing dead pods — you need an orchestrator.

**Kubernetes** (K8s) is the dominant choice. Originated at Google (based on Borg and Omega), now a CNCF project supported by all major clouds.

### Core concepts

- **Pod**: one or more containers running together on a node. Almost always 1:1 with containers.
- **Deployment**: a desired-state declaration ("run 5 replicas of this image").
- **Service**: a stable network address for a set of pods.
- **Ingress**: HTTP routing from outside the cluster.
- **ConfigMap / Secret**: configuration and credentials, injected into pods.
- **Namespace / Node / Cluster**: logical separation; a machine running pods; nodes + control plane.

A simple Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: myapp-web }
spec:
  replicas: 3
  selector: { matchLabels: { app: myapp-web } }
  template:
    metadata: { labels: { app: myapp-web } }
    spec:
      containers:
        - name: web
          image: myorg/myapp:1.4.2
          ports: [{ containerPort: 8000 }]
          env:
            - name: DATABASE_URL
              valueFrom: { secretKeyRef: { name: myapp-secrets, key: database-url } }
          readinessProbe: { httpGet: { path: /healthz/ready, port: 8000 }, periodSeconds: 5 }
          livenessProbe:  { httpGet: { path: /healthz/live,  port: 8000 }, periodSeconds: 10 }
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits:   { cpu: 500m, memory: 512Mi }
```

What you get: 3 replicas restarted on crash, no-downtime rolling updates, secrets via env vars, traffic only to ready pods, restarts of unresponsive ones, scheduler-aware resource requests/limits.

### Why Kubernetes (and why not)

Pros: industry standard, portable, massive ecosystem, automatic scaling/rollouts/failover, declarative.
Cons: significant complexity; operating a cluster is non-trivial (managed EKS/GKE/AKS help but cost); often overkill for small apps.

For early-stage projects, simpler platforms (Heroku-like PaaS, AWS App Runner, Fly.io, Railway, Render) are often a better fit. Kubernetes makes sense at scale or with specific needs (custom networking, stateful workloads, multi-cloud).

## Scaling

Recap from [Part 20](./part-20-scaling.md): **vertical** = bigger machine; **horizontal** = more machines.

In Kubernetes:

- **HPA** (Horizontal Pod Autoscaler) scales replica counts on CPU, memory, or custom metrics.
- **VPA** adjusts resource requests of existing pods.
- **Cluster Autoscaler** adds/removes nodes based on whether pending pods can fit.

Combined: traffic rises → HPA adds pods → if nodes can't fit, cluster autoscaler adds nodes.

Considerations: stateless services scale beautifully; stateful ones get manually rightsized. Cold start matters — aim for fast startup (Factor 9, [Part 25](./part-25-12-factor.md)). Scale up faster than you scale down. Don't autoscale on lagging metrics; queue depth or latency may beat CPU.

## Deployment strategies

**Rolling** (Kubernetes default) — replace pods one at a time. No extra capacity; gradual; both versions live simultaneously (API must be backward-compatible during rollout).

**Blue/green** — two identical environments. Deploy to green; test; flip the load balancer.

```
Before: LB → blue (v1.4.1)    green (v1.4.2 idle)
[switch]
After:  LB → green (v1.4.2)   blue (v1.4.1 standby)
```

Trivial rollback (flip back); test before exposing. Costs 2× capacity during the swap; DB migrations are tricky.

**Canary** — small slice of traffic to the new version; rest stays on the old. Watch metrics; expand or roll back.

```
5% v1.4.2 → 20% → 50% → 100%
```

Limits blast radius; needs sophisticated traffic routing and tight observability. Tools: Argo Rollouts, Flagger, Istio; cloud LBs offer weighted routing.

**Feature flags** — ship code (deployed everywhere) but hide it behind a flag. The deploy is risk-free; flip the flag for 1% of users; expand. Decouples deployment from release. Many high-velocity teams ship constantly and "release" via flag changes ([Part 16](./part-16-configuration.md)).

### Database migrations and deployments

The hard part is often the database. Old and new versions of your app may run simultaneously during a rolling deploy. The schema can't be in two states.

- **Backward-compatible migrations**: deploy schema first; then deploy code that uses it.
- **Expand-contract**: add column → write to both → backfill → read from new → remove old.
- **Online schema changes**: pt-online-schema-change, gh-ost, pgroll for zero-downtime.

Drops and type changes are particularly dangerous; treat them as multi-deploy operations.

## Monitoring deploys

Every deploy should be:

- **Annotated on dashboards** so latency spikes correlate with releases.
- **Linked to alerts**: a deploy followed by a 5xx spike auto-alerts.
- **Easy to roll back**: one button, no commit-SHA typing.
- **Auto-rollback on regression** via tools like Argo Rollouts or Flagger.

A deploy without monitoring is hope-driven engineering.

## Secret management

Production credentials must not live in Git, plain Kubernetes Secrets (base64, not encrypted), or Terraform state.

Approach: dedicated secrets manager (AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault); External Secrets Operator (ESO) bridges to K8s Secrets; workload identity (IAM roles, OIDC federation) so workloads fetch secrets without long-lived credentials; audit logs and rotation. Covered in [Part 16](./part-16-configuration.md) and [Part 19](./part-19-security.md).

## Observability and DevOps

Good DevOps falls apart without observability. You can't roll back a bad deploy you don't know is bad. You can't autoscale to a metric you don't measure. You can't fix an outage you can't diagnose. Logs, metrics, traces — covered in [Part 17](./part-17-observability.md) — enable everything in this part.

## Kubernetes-era patterns

- **Service mesh** (Istio, Linkerd, Consul Connect): sidecar proxies handling TLS, retries, observability, traffic routing.
- **Sidecar pattern**: a helper container in the same pod (logging agent, proxy, secret rotator).
- **Operators**: K8s extensions managing stateful workloads declaratively.
- **GitOps** (Argo CD, Flux): continuous deployment driven by Git changes to K8s manifests. The Git repo *is* the source of truth.

## Common mistakes

- **Manual production changes.** "SSH in and fix it" bypasses safety nets, introduces drift, can't be audited.
- **No automated rollback.** Bad deploys take long to recognize and longer to revert by hand.
- **CI that takes 30+ minutes.** Trust erodes; devs stop running it. Aim under 10.
- **Over-adopting Kubernetes.** Tiny apps don't need K8s. Start simple; graduate when needed.
- **No observability before going to production.** Instrument first.
- **Big-bang deploys.** Smaller, more frequent.
- **Migrations without backward compatibility.** Old and new code run simultaneously; schema must support both.
- **Secrets in `docker-compose.yml` checked into Git.** Use secret managers.
- **No disaster recovery plan.** What if your region goes down? Plan and practice.
- **Treating DevOps as someone else's job.** If you don't understand it, you can't debug it. Engage.

## Bringing it all together

You've now walked through 28 parts covering backend engineering from first principles. The threads connect:

- **Reliability** (Part 1) is enforced by **error handling** (15), **graceful shutdown** (18), **task queues** (13), **observability** (17), and **deployment strategies** (28).
- **Scalability** (1, 20) requires **stateless processes** (25), **caching** (12), **horizontal scaling** (28), **task queues** (13), and **good database design** (10).
- **Maintainability** depends on **clean architecture** (9, 11), **tests** (24), **OpenAPI specs** (26), **clear configuration** (16), and **DevOps practices** (28).
- **Security** (5, 19) is woven through every layer: validation (6), authentication (5), middleware (7), secrets (16), webhook signatures (27).

No single part is the secret. The skill is in seeing how they fit together — and being able to debate, when designing a new system, where each concern lives.

Keep building. Keep reading. Keep questioning. Backend engineering rewards depth over time.

## Exercises

1. Audit a service you work on. Score it (1-5) on each axis: CI quality, deploy automation, observability, infrastructure-as-code, secret management, autoscaling. Pick the lowest and propose three concrete improvements.

2. You inherit a service deployed by SSHing into a prod VM and running `git pull && systemctl restart myapp`. Walk through the modernization plan: containerize what, deploy where, what CI, what monitoring. Sequence the work for value early.

3. Choose between rolling, blue/green, and canary for a service that processes payments. List five factors that influence the choice, your decision, and the new infrastructure you'd need.

That's the end of the series. You've covered the territory; now go build.
