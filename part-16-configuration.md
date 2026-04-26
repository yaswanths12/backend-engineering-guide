# Part 16: Configuration Management

Configuration management is the systematic approach to organizing, storing, accessing, and maintaining all the **settings** of your backend app. Think of config as the **DNA of your application** — it decides how your code behaves in different environments without the code itself changing.

When people hear "configuration management" they usually picture database URLs and API keys. That's only a slice. Config also covers how your application **starts up**, how it **connects to external services**, how it **behaves in each environment**, what it **logs** and where, where it **sends metrics**, which **features are enabled** for which users, what **timeouts** and **pool sizes** it uses, and what **business rules** it enforces. A car is not just its engine — and config is not just its secrets.

Done well, the same binary runs identically in dev, staging, and prod — only config changes. Done badly, you get `if env == "production"` scattered through the code, secrets in Git, and surprise deploys when someone edits a YAML file.

## Why it matters

**The fundamental principle: the same code should run in every environment** (more in [Part 25 (12-Factor App)](./part-25-12-factor.md)).

The consequences of getting this right:

- **Predictable deploys** — the binary you tested in staging is what ships to prod.
- **Realistic local dev** — production code runs locally, only the config differs.
- **Secrets out of the codebase** — rotate without a deploy; a leaked repo doesn't leak credentials.
- **Toggling without code changes** — feature flags become operational tools.
- **Safe rollback** — rolling back a deploy doesn't roll back config that no longer makes sense.

Skip systematic config management and you end up with what the industry calls **configuration chaos**:

- Hard-coded values scattered through the codebase.
- Inconsistent behavior across environments.
- Security vulnerabilities from exposed secrets.
- Bugs that can't be reproduced because nobody can tell which config caused them.

A misconfigured **frontend** might show a wrong dialog. A misconfigured **backend** can expose customer data, process payments incorrectly, or take the entire platform down. Backend engineers handle the core business logic and data, so the blast radius of a bad config value is much larger than on the client.

## Types of configuration

Not all configuration is created equal. Understanding the different *kinds* matters for deciding where each one lives, how sensitive it is, and how often it changes. Most real apps mix eight kinds:

1. **Application settings** — log level, HTTP port, connection pool size, request timeouts. For example, a 60-second server timeout on an endpoint that generates an AI image in ~80 seconds will silently return `504 Gateway Timeout` for every real request; getting the numbers right is config work, not code work.
2. **Database config** — host, port, username, password, DB name (often combined into a connection URL), plus query timeouts and pool sizes.
3. **External services** — API keys for email providers (Resend, SendGrid, Mailchimp), payment processors (Stripe), auth providers (Clerk, Auth0), object storage, analytics.
4. **Feature flags** — toggles that gate a feature for all users, a user segment, or a percentage rollout.
5. **Infrastructure config** — DevOps-owned settings: region, cluster name, autoscaling bounds, log shipping endpoint.
6. **Security config** — JWT signing secret, session secret, CSRF keys, CORS origins, encryption keys.
7. **Performance tuning** — runtime knobs: `GOMAXPROCS` for Go, Node cluster count, GC tuning, thread-pool sizes.
8. **Business rules** — domain limits that need to change without a deploy: maximum order amount, refund window, rate-limit threshold.

A second, orthogonal axis is how the value behaves at runtime:

- **Static** — set at deploy time, unchanged for the life of the process. Read once at startup, cached.
  ```
  DATABASE_URL=postgres://...
  LOG_LEVEL=INFO
  S3_BUCKET=my-app-prod
  ```
- **Dynamic** — changes while running, no restart. Feature flags and tunable business rules. Read from a config service (LaunchDarkly, Unleash, ConfigCat, or Consul/DB) on a refresh interval or pushed via long-poll/WebSocket.
  ```
  SHOW_NEW_DASHBOARD=true
  RATE_LIMIT_PER_MINUTE=100
  ```
- **Sensitive (secrets)** — never logged, never committed, often in a dedicated secrets manager.

You'll pick storage and handling based on both axes: a JWT secret is *security* + *static* + *sensitive*; a rollout flag is *feature flag* + *dynamic* + *non-sensitive*. Different requirements, different storage.

## Multiple environments

Typically three or four:

- **Local / dev** — laptop. Fake credentials, SQLite or local Postgres. **Priority: developer productivity and debuggability.**
- **Test / CI** — spun up per PR for automated checks. **Priority: reproducibility and automation.**
- **Staging / preproduction** — like production but lower stakes. **Priority: mirror production behavior as closely as practical.**
- **Production** — real users, real money, real downtime. **Priority: reliability, security, performance.**
- (Sometimes also: **demo**, **canary**, **internal**.)

Each environment has different DB URLs, API keys, log levels, flags, monitoring endpoints, CORS origins, rate limits. The code doesn't care — **centralizing config means changing behavior without touching application code**.

Concrete example — database connection pool size:

| Environment | Pool size | Reason                                                                       |
|-------------|-----------|------------------------------------------------------------------------------|
| Local dev   | 10        | Laptop can handle it; small enough that exhaustion bugs surface early        |
| Production  | 50        | Must absorb user traffic spikes without queueing                             |
| Staging     | 2         | Most devs never hit it concurrently; deliberately small to save cloud costs  |

Staging here makes a deliberate trade: we *want* it to mirror prod, but running a production-sized database would double our cloud bill. So we mirror the *topology* (same Postgres version, same kind of Redis, same managed service) but scale down the *capacity*. All via config.

## Secrets

Anything that, if leaked, lets an attacker impersonate your app or your users:

- Database credentials.
- Third-party API keys (Stripe, SendGrid, OpenAI, etc.).
- JWT signing secrets.
- TLS private keys.
- OAuth client secrets.
- Encryption keys.
- Cloud credentials (AWS, GCP, Azure).

These need **encryption at rest**, **encryption in transit**, **least-privilege access**, **rotation**, and **audit logging** — which is why you reach for a dedicated secrets manager rather than a file.

## Feature flags

Toggles that turn features on or off without deploying:

- **Gradual rollout** — 1% → 10% → 100%, watching metrics along the way.
- **Kill switches** — instantly disable a misbehaving feature without an emergency rollback.
- **A/B testing** — half the users see variant A, half variant B.
- **Per-user / per-org enablement** — early access, paid tiers, staff-only.

The most dynamic kind of config — they often change without restart. Treat feature-flag rollouts as production events: monitor them like deploys, clean up dead flags, and always design the client to fail safe when the flag service is unreachable.

## Config sources

### Environment variables

The 12-factor recommendation and the default for most modern apps. Set by whatever orchestrator runs your service.

```bash
export DATABASE_URL="postgres://..."
export LOG_LEVEL="INFO"
python app.py
```

```python
import os
DATABASE_URL = os.environ["DATABASE_URL"]
LOG_LEVEL = os.environ.get("LOG_LEVEL", "INFO")
```

**Pros**: language-agnostic, supported by every orchestrator (Docker, Kubernetes, systemd, Heroku, Lambda), keeps secrets out of code, trivial to override per environment.

**Cons**: stringly typed (you have to cast `"20"` to `20` yourself), no native nesting, easy to leak via `printenv` or accidental logs.

### `.env` files (for local dev)

A flat `KEY=value` file loaded into `os.environ` at startup.

```
# .env
DATABASE_URL=postgres://localhost/myapp_dev
LOG_LEVEL=DEBUG
STRIPE_KEY=sk_test_xxx
```

```python
from dotenv import load_dotenv
load_dotenv()
```

Convenient for local dev. **Must** be in `.gitignore` (commit a `.env.example` template with fake values instead). Not appropriate for production — orchestrators set env vars directly.

### JSON / YAML / TOML files

Structured config in the repo or mounted by the orchestrator.

```yaml
# config/production.yaml
database:
  url: postgres://...
  pool_size: 20
logging:
  level: INFO
features:
  new_dashboard: true
```

Handles nested config naturally and is diffable and code-reviewable.

- **JSON** — ubiquitous but no comments, which matters for a config file your whole team reads.
- **YAML** — the common choice in the backend world (Kubernetes, Helm, GitHub Actions all use it) for exactly the comment reason. Watch the indentation bugs.
- **TOML** — newer, used by Rust's Cargo and Python's `pyproject.toml`. Readable for flat-ish configs.

Real-world open-source projects show this in practice: authentication platforms like Zitadel, Q&A engines like Apache Answer, and most Kubernetes controllers ship with a top-level `config.yaml` covering server, storage, logging, identity, sessions, and more — all in one place.

Tempting to commit secrets into YAML — don't. A reasonable hybrid: YAML for non-sensitive structured config, env vars or a secret manager for secrets.

### Command-line flags

Mostly for CLIs and daemons.

```bash
myserver --port 8080 --config /etc/myserver.yaml
```

Explicit, self-documenting. Cumbersome for many values; not how container orchestrators typically configure services.

### Key-value stores and config services

- **Consul**, **etcd** — cloud-native, distributed key-value stores; frequently used as the source of truth behind env vars or mounted files.
- **LaunchDarkly**, **Unleash**, **ConfigCat**, **Statsig** — feature-flag SaaS / OSS with rich targeting rules. Apps subscribe to changes; updates propagate in seconds.

### Dedicated secret managers

For production secrets:

- **AWS Secrets Manager / Parameter Store**, **GCP Secret Manager**, **Azure Key Vault** — cloud-native, IAM-integrated.
- **HashiCorp Vault** — open source, cloud-agnostic, feature-rich (dynamic secrets, rotation, PKI).
- **Doppler**, **Infisical** — modern SaaS focused on developer experience.

The app fetches secrets at startup (or on rotation). These services handle the essential security properties for you: **encrypted at rest**, **encrypted in transit** (TLS between the service and your pod), **auditable** (who read what, when), and **rotatable** without a redeploy.

```python
import boto3, json
client = boto3.client("secretsmanager")
secret = json.loads(client.get_secret_value(SecretId="prod/db")["SecretString"])
DATABASE_URL = secret["url"]
```

### Hybrid strategies with layered priority

Real production setups rarely pick one source. A common pattern is a defined priority order, with later sources overriding earlier ones:

```
  defaults in code       (lowest priority)
   ⇣
  config.yaml committed  (environment-specific, non-sensitive structure)
   ⇣
  secret manager         (Vault / Parameter Store — secrets)
   ⇣
  process env vars       (highest priority — orchestrator/K8s overrides)
```

Pydantic Settings, dynaconf, viper (Go), and Node's config libraries all support this kind of cascade. The rule of thumb: the **more environment-specific** the source, the **higher priority** it gets.

## A typical config setup

For small-to-medium apps:

1. A `config.py` that loads, parses, and validates everything at startup.
2. Local dev uses a `.env` file.
3. Staging and prod set env vars via the orchestrator.
4. Production secrets come from a secrets manager (mounted as env vars or fetched at startup).
5. Dynamic config (flags) goes through a small interface, with a stub for tests.

```python
# config.py
import os
from dataclasses import dataclass

def env(name: str, default: str | None = None, *, required: bool = False) -> str:
    value = os.environ.get(name, default)
    if required and value is None:
        raise RuntimeError(f"missing required env var: {name}")
    return value

def env_int(name: str, default: int) -> int:
    return int(os.environ.get(name, str(default)))

def env_bool(name: str, default: bool) -> bool:
    return os.environ.get(name, str(default)).lower() in ("1", "true", "yes")

@dataclass(frozen=True)
class Config:
    env: str
    debug: bool
    database_url: str
    redis_url: str
    log_level: str
    secret_key: str
    stripe_key: str
    sentry_dsn: str | None
    rate_limit_per_min: int

def load_config() -> Config:
    return Config(
        env=env("APP_ENV", "development"),
        debug=env_bool("DEBUG", False),
        database_url=env("DATABASE_URL", required=True),
        redis_url=env("REDIS_URL", "redis://localhost:6379/0"),
        log_level=env("LOG_LEVEL", "INFO"),
        secret_key=env("SECRET_KEY", required=True),
        stripe_key=env("STRIPE_KEY", required=True),
        sentry_dsn=env("SENTRY_DSN"),
        rate_limit_per_min=env_int("RATE_LIMIT_PER_MIN", 100),
    )

config = load_config()
```

Properties: **fail-fast** (missing required values crash on startup), **typed** (no `100 + 5` becoming `1005`), **single source of truth**, **frozen** (no runtime mutation).

## Containerized environments

In Docker / Kubernetes:

```yaml
# Kubernetes Deployment excerpt
spec:
  containers:
    - name: api
      image: myapp:1.4.2
      env:
        - name: APP_ENV
          value: production
        - name: LOG_LEVEL
          value: INFO
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: myapp-secrets
              key: database-url
        - name: STRIPE_KEY
          valueFrom:
            secretKeyRef:
              name: myapp-secrets
              key: stripe-key
```

Public values from the manifest (or a ConfigMap); secrets from a Secret object (which can be backed by a real secret manager via the External Secrets Operator). Application code just reads `os.environ`.

## Validate config at startup — the single most important habit

If you take one thing away from this chapter, take this: **always validate every config value at startup, before your server accepts traffic.** Do not defer validation to the first request that happens to need it.

The failure mode is familiar: you added a required `OPENAI_API_KEY`, forgot to set it in production, the deploy went through, pods came up healthy — and then at 3 AM the first user who triggers that endpoint gets a 500, and you spend hours figuring out why only *some* requests are failing. An early `RuntimeError("missing required env var: OPENAI_API_KEY")` crash on boot would have caught it before any user noticed.

With a schema-based approach (Pydantic Settings, dynaconf in Python; viper in Go; zod in TypeScript), validation becomes declarative:

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    app_env: str = "development"
    debug: bool = False
    database_url: str
    redis_url: str = "redis://localhost:6379/0"
    log_level: str = "INFO"
    secret_key: str
    stripe_key: str
    rate_limit_per_min: int = 100

    class Config:
        env_file = ".env"

settings = Settings()  # raises if required values missing or wrong type
```

What "validate" really means:

- **Presence** — required values are set.
- **Type** — integers parse to integers, booleans to booleans, URLs are URLs.
- **Range and format** — pool size between 1 and 200, log level is one of `DEBUG|INFO|WARN|ERROR`, Stripe keys start with `sk_`.
- **Internal consistency** — if `SENTRY_DSN` is set, `SENTRY_ENV` must be too.

Pair validation with a blue-green or rolling deploy and missing config becomes a non-event: the new pods fail readiness, the old ones keep serving, and your alert fires before any user sees anything.

This is boring, unglamorous, and the highest-ROI habit in configuration management.

## Security

### Never commit secrets

`.env`, `*.pem`, credentials — all in `.gitignore`. Use **gitleaks** or **trufflehog** in CI to scan for them. If a secret is ever committed, **rotate it immediately**, even if you force-pushed — anyone who pulled it can read it forever.

### Use a secret manager, not a flat file

Even for a small team, a cloud secrets manager gets you encryption at rest, encryption in transit, access logs, and rotation for no real engineering cost. It's one of the few places where "over-engineering" early pays back quickly.

### Access control by role (least privilege)

Not everyone needs every secret. A reasonable default for a larger team:

- **Frontend developers** — only the public frontend config (backend API URL, public client keys).
- **Backend developers** — databases, cache, search, queue, application secrets for the environments they're responsible for.
- **DevOps / SRE** — infrastructure config: cluster credentials, cloud IAM, deploy tokens, secret-manager admin.
- **Nobody** — production secrets in personal accounts. Use named service accounts with audit logs.

### Rotate secrets periodically

API keys, JWT signing keys, database passwords, service-account credentials. Rotate on a schedule (e.g., every 90 days) and immediately when an employee with access leaves. Tools like Vault support **dynamic secrets** — short-lived credentials minted per session — which eliminate most of the rotation problem.

### Never log secrets

Every major logging library supports redaction filters; use them. Combine with the "no PII in logs" practice from [Part 15](./part-15-error-handling.md#security-in-error-handling).

## Best practices

- **Separate static config from secrets.** Static can live in YAML in the repo; secrets live in a secret manager.
- **Load and validate at startup, not at use.** Surfaces problems immediately; nothing references "raw `os.environ`" across your codebase.
- **Make config explicit and typed.** One `Config` object, constructed once. Not `os.environ["X"]` scattered through the call graph.
- **Sensible defaults — only for non-sensitive values.** `LOG_LEVEL=INFO` is fine. `SECRET_KEY=changeme` is a security disaster waiting to ship.
- **Use feature flags for risky changes.** Cost of a flag: minutes. Cost of an emergency rollback: much higher.
- **Version your config.** Treat infrastructure config (Helm, Terraform, K8s manifests) as code. Drift between repo and reality is a major source of incidents.
- **Treat config rollouts like deploys.** Wrong DB pointer or bad flag value can break prod as fast as bad code.
- **Audit secret access.** Production secret managers should log who fetched what and when.
- **Keep `.env.example` in sync.** New devs shouldn't have to hunt for what to set.

## Common mistakes

- **Hard-coded URLs and keys.** "Just for now." Then it ships and lives forever.
- **Per-environment branches in code.** `if env == "production": use_real_email() else: use_fake_email()` means dev runs different code than prod. Inject the service via config.
- **`production.py` and `development.py` files in source control.** Values diverge; secrets eventually land there. One schema, environment-specific values supplied externally.
- **Reading env vars deep inside a function.** Slow, hard to test, scattered. Read once at startup.
- **Late failure on missing config.** App boots, accepts traffic for an hour, fails on the first request needing `STRIPE_KEY`. Validate at startup.
- **No `.env.example`.** New devs spend a day asking what to set.
- **Secrets in CI env vars in plain text.** Use the CI's secrets feature; rotate when employees leave.
- **Feature flags that never get cleaned up.** A "temporary" flag from 18 months ago still has both branches in code. Cleanup is part of the rollout's definition of done.
- **Using config to disable code paths instead of fixing them.** Short-term fine; long-term, fix or remove.
- **Staging that doesn't match production.** "It worked in staging" becomes meaningless when staging uses different services, scale, or data.
- **No validation.** The fastest way to ship silent bugs into production.

## Exercises

1. List every value in your application that should be config rather than a constant. For each, state whether it's static, dynamic, or sensitive, which of the eight type categories it falls into, and where it should live (env var, YAML, secret manager, flag service). Any currently hard-coded that shouldn't be?

2. Write a `config.py` (or its equivalent in your language) for an app that needs: a database URL, a Redis URL, a Stripe API key, a JWT secret, an environment name, a log level, and a flag for sending real emails. Make required values fail loudly at startup, give optional values sensible defaults, and ensure secrets cannot accidentally be logged.

3. You ship a feature behind a flag. The flag service has a 30-second timeout and goes down for 2 minutes during your busiest hour. Trace what happens to your application: do requests succeed, fail, or hang? How would you redesign the flag client to fail safely?

4. A teammate proposes setting the production database pool size to match staging "so staging catches more bugs." Argue for or against, considering cloud cost, bug surface area, and the trade-off between staging fidelity and development velocity.

When you're ready, continue to [Part 17: Logging, Monitoring, and Observability](./part-17-observability.md).
