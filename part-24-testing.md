# Part 24: Testing and Code Quality

A backend without tests works only as well as the last person who manually verified it remembered. Tests are how you safely change a complex system over years.

## Why test

Two angles: every bug that escapes to production costs many times more than catching it in development; and tests are what let you refactor without fear. Untested code calcifies — changes get dangerous, so they don't happen, so the code rots.

For backends, tests are the difference between "I think this works" and "I know this works" before you press deploy.

## Types of testing

The classic pyramid:

```
              ╱ ╲
             ╱E2E╲             few, slow, broad
            ╱─────╲
           ╱  Int. ╲           more, medium speed, integrate components
          ╱─────────╲
         ╱   Unit    ╲         many, fast, narrow
        ╱─────────────╲
```

Many cheap unit tests at the bottom, fewer integration, even fewer end-to-end. The shape is about cost-per-test, not absolute counts.

### Unit tests

Test a single function/class in isolation; dependencies mocked or stubbed.

```python
def test_calculate_total_with_discount():
    cart = Cart(items=[Item(price=100), Item(price=50)])
    coupon = Coupon(code="HALF", discount_pct=50)
    total = calculate_total(cart, coupon)
    assert total == 75
```

Good unit tests are **fast** (milliseconds), **independent** (no shared state), **focused** (one thing), **deterministic** (no time/network/randomness flakes). Edit-save-test should run the relevant tests in under a second.

### Integration tests

Test components together: service + database, API + queue, two services. Catches what mocks lie about.

```python
def test_create_user_persists_to_db_and_publishes_event(test_db, test_redis):
    service = UserService(repo=PostgresUserRepo(test_db),
                           publisher=RedisPublisher(test_redis))
    user = service.create(email="ada@example.com", password="hunter22")
    
    assert test_db.query("SELECT * FROM users WHERE id = %s", user.id) is not None
    msgs = test_redis.lrange("events", 0, -1)
    assert any("user.created" in m for m in msgs)
```

Slower, so fewer — but they catch real-world misalignment. For HTTP APIs, run the full stack:

```python
def test_create_user_endpoint(client):
    resp = client.post("/users", json={"email": "ada@example.com", "password": "hunter22"})
    assert resp.status_code == 201
    body = resp.json()
    assert body["email"] == "ada@example.com"
```

### End-to-end (E2E) tests

The whole system through the user's interface: real browser, real backend, real DB. Most realistic, most expensive.

```python
def test_signup_and_login_flow(browser):
    browser.visit("/signup")
    browser.fill("email", "ada@example.com")
    browser.fill("password", "hunter22")
    browser.click("Sign up")
    assert "Welcome, Ada" in browser.text
```

Catches frontend bugs, deployment misconfiguration, broken integrations. Slow and brittle — keep a small focused suite.

### Functional tests

Often used interchangeably with integration or E2E. Shared meaning: tests that verify a feature from the user's perspective ("a user can sign up and immediately receive a welcome email").

### Regression tests

Tests written *because* a bug was fixed. Every bug should produce one before being closed.

### Performance tests

Verify the system is fast enough under load ([Part 20](./part-20-scaling.md)). Examples: endpoint p99 < 200 ms; system handles 1,000 RPS without errors; batch job under 10 minutes.

### Load and stress tests

- **Load** — expected production load. Verify SLOs.
- **Stress** — beyond expected. Find the breaking point.
- **Soak** — moderate load over hours/days. Find leaks.
- **Spike** — sudden surge. Verify graceful behavior.

Run on a schedule (nightly, weekly) or before major releases.

### User acceptance testing (UAT)

Tests by actual users (or product/QA acting as them) verifying business requirements. The "does it solve the problem?" check, beyond "does it work?". Usually manual.

### Security testing

- **Static analysis (SAST)** — scan source for unsafe patterns.
- **Dependency scanning** — libraries against known CVEs.
- **Dynamic analysis (DAST)** — automated probing of a running app.
- **Penetration testing** — humans trying to break in.
- **Fuzzing** — random/malformed input to find crashes.

Even basic SAST + dependency scanning in CI catches a meaningful fraction of issues ([Part 19](./part-19-security.md)).

## What to test

**Test:** business logic, edge cases (empty, large, boundary), error paths (DB down, invalid input, third-party failures), bug fixes, critical paths (signup, login, checkout), public API contracts.

**Skip:** trivial getters/setters, framework behavior, one-off scripts, generated code.

The skill is feeling the difference between "10 lines of code, 50 of test, 0.1% chance of catching anything" and "this is the heart of our pricing engine."

## Test-driven development (TDD)

**Write the test first, then the code, then refactor.** *Red, Green, Refactor.*

1. **Red** — write a small test for the next behavior. Run it; it fails.
2. **Green** — minimum code to pass.
3. **Refactor** — clean up. Tests still pass.

Properties of TDD-built code: every line exists because a test demanded it; the interface is designed from the user's (test's) perspective; coverage is high without chasing.

TDD takes practice. A pragmatic middle ground: **test-first for new features, test-after for prototypes; always refactor with tests in place.**

## Mocking, stubbing, test doubles

When code depends on something expensive (DB, network, clock, randomness), replace it with a **test double**:

- **Stub** — returns canned answers.
- **Mock** — a stub plus assertions ("verify `send_email` was called with these args").
- **Fake** — a working implementation good enough for tests but not production (an in-memory database).
- **Spy** — a real implementation wrapped to record calls.
- **Dummy** — a placeholder never actually used.

```python
from unittest.mock import Mock

def test_send_welcome_email():
    email_service = Mock()
    user_service = UserService(email=email_service, db=fake_db())
    user_service.create(email="ada@example.com", password="x")
    email_service.send.assert_called_once_with(to="ada@example.com",
                                                template="welcome")
```

Pitfalls:

- **Over-mocking** — every test asserts on internal calls; refactoring breaks tests when behavior is unchanged. Prefer testing observable behavior.
- **Mocks that drift from reality** — the real DB raises a different exception; tests pass, production breaks. Periodically run integration tests against real components.
- **Mocking what you don't own** — your test verifies your understanding of a third-party library, which may be wrong. Wrap the third party in your own thin adapter; mock the adapter.

For dependency injection ([Part 11](./part-11-business-logic.md)), tests are easy — swap dependencies at construction. Code that creates its own dependencies internally is hard to test. Design for testability.

## CI/CD and test automation

Tests are useless if they don't run. **Every commit runs the suite automatically.**

CI systems (GitHub Actions, GitLab CI, CircleCI, Jenkins, Buildkite) on every push/PR check out code, install dependencies, run linters, run tests, run security scans, build the artifact, and optionally deploy to staging.

A `.github/workflows/test.yml`:

```yaml
name: tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: postgres }
        ports: ["5432:5432"]
        options: --health-cmd pg_isready --health-interval 5s
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.12' }
      - run: pip install -r requirements.txt
      - run: ruff check .
      - run: pytest -v --cov=src --cov-report=xml
      - run: pip-audit
```

A healthy CI is **fast** (under 10 min), **reliable** (flakes get fixed or quarantined), **parallelized**, **cached** (deps, build artifacts), and **required to merge** (branch protection blocks red).

CD extends this: every passing build deploys to staging; manual button or further checks before production. Some teams ship straight to production on green ([Part 28](./part-28-devops.md)).

## Coverage

The percentage of lines (or branches, or functions) executed by the suite.

```
$ pytest --cov=src
src/users.py    95%
src/orders.py   78%
src/auth.py     62%
TOTAL           81%
```

Useful — finds untested code, shows trends. Misleading — 100% doesn't mean correct (a line is "covered" if executed; the test could assert nothing).

Don't chase coverage. "No PR may decrease coverage" is reasonable; "we must hit 90%" produces tests-for-tests'-sake.

## Code quality tools

### Linters

Static analysis for likely bugs and style:

- **Python**: `ruff`, `pylint`, `flake8`, `mypy`.
- **JavaScript/TypeScript**: `eslint`, `tsc`.
- **Go**: `go vet`, `staticcheck`, `golangci-lint`.
- **Rust**: `cargo clippy`.

```bash
ruff check src/      # finds issues
ruff format src/     # auto-format
mypy src/            # type errors
```

A good linter catches: undefined variables, unused imports, possibly-None values, type mismatches, dangerous patterns.

### Formatters

Auto-format to a consistent style. No more bikeshedding.

- **Python**: `black`, `ruff format`.
- **JS/TS/CSS/Markdown**: `prettier`.
- **Go**: `gofmt` (built in).
- **Rust**: `cargo fmt`.

Run on save; enforce in CI.

### Type checkers

Gradual typing for dynamic languages catches bugs before runtime.

```python
def get_user(user_id: int) -> User | None:
    return db.query(User).filter_by(id=user_id).first()
```

`mypy`/Pyright (Python), `tsc` (TypeScript), Sorbet (Ruby). For long-lived codebases: safer refactoring, better IDE help, earlier errors.

### Security scanners

- `bandit` (Python), `gosec` (Go), `eslint-plugin-security` (JS).
- Dependency: `pip-audit`, `npm audit`, `cargo audit`, `safety`, Dependabot, Snyk.
- Secrets: `gitleaks`, `trufflehog`.

Run all in CI; treat findings as bugs.

## Quality metrics

### Cyclomatic complexity

Number of linearly independent paths through code. Roughly: how many `if`/`for`/`while`/`try` branches.

A 5-line function with three nested ifs is ~4. A 200-line function with switches and nested loops can hit 50 — virtually untestable. Tools (Radon for Python) flag functions above 10–15. Fix: **extract method** — break the big function into named pieces.

### Maintainability index

Composite (Halstead volume + complexity + LOC), 0–100, higher better. Useful as a dashboard view; drill into the underlying signals to act.

### Code duplication

Some duplication is fine (similar tests). Systematic duplication suggests missing abstractions.

### Comment quality (anti-metric)

Lots of comments isn't good. Cryptic code with explanatory comments is worse than self-explanatory code. Use comments for *why*, not *what*.

## Test data and environments

### Fixtures

Fixed test data set up before tests, torn down after.

```python
@pytest.fixture
def user(db):
    user = User.create(email="test@example.com", password="x")
    yield user
    User.delete(user.id)
```

### Factories

Helpers that generate test objects with sensible defaults and easy overrides.

```python
def make_user(**overrides):
    defaults = {"email": "test@example.com", "name": "Test User", ...}
    return User(**{**defaults, **overrides})
```

`factory_boy` automates this.

### Test databases

Each test gets a clean state:

- **Run in a transaction; roll back.** Fast; doesn't test real commit behavior.
- **Truncate tables between tests.** Slower; closer to reality.
- **Fresh DB per test (containerized).** Slowest; most isolated.

Common pattern: integration tests in a transaction; E2E against a containerized DB.

### Faker / property-based testing

`Faker` generates plausible test data (names, emails, addresses).

**Property-based testing** (Hypothesis, QuickCheck) generates many random inputs and checks invariants:

```python
from hypothesis import given, strategies as st

@given(st.integers(min_value=1), st.integers(min_value=1))
def test_addition_is_commutative(a, b):
    assert add(a, b) == add(b, a)
```

Catches edge cases humans miss. Powerful for parsers, calculators, anything with input invariants.

## Reviewing tests

Tests are code; review them too. Look for:

- Does the test actually test what it claims (read the assertion, not the title)?
- Could it pass even if the production code is wrong?
- Is it deterministic?
- Does it set up and tear down cleanly?
- Will it survive an unrelated refactor?

A test that gets deleted six months from now because "it's too brittle" was a bad test. Catch those tendencies in review.

## Common mistakes

- **No tests** ("we'll add them later"). Later doesn't come. Make tests part of done.
- **All E2E, no unit tests.** Slow, brittle, hard to debug. Invert the pyramid.
- **Tests that depend on each other.** Each must be independent.
- **Flaky tests.** Pass and fail randomly. Fix or quarantine; people stop trusting flaky suites.
- **Mocking everything.** Tests pass; production breaks. Use real implementations where reasonable.
- **Tests that don't fail when the code is wrong.** Read backward: if production returned `None` for everything, would this still pass?
- **Coverage as the goal.** Produces tests that exercise lines without verifying behavior.
- **Slow CI.** A 45-min pipeline kills iteration. Profile, parallelize, cache.
- **Skipping security and dependency scanning.** Easy wins ignored.
- **Testing only the happy path.** The bugs live in the unhappy paths.

## Exercises

1. Pick a function in your codebase with no tests. Write three: a happy path, an edge case, and an error case. If the function is hard to test (uses globals, hits the DB inside), refactor minimally to make it testable.

2. Set up a CI pipeline (GitHub Actions or equivalent) that runs your tests on every push. Add a linter and a security scanner. Make the build status a required check before merging to main.

3. Identify the slowest test in your suite. Profile it: what makes it slow (DB setup, sleeps, large fixtures)? Refactor for speed while maintaining coverage. Document the technique.

When you're ready, continue to [Part 25: The 12-Factor App](./part-25-12-factor.md).
