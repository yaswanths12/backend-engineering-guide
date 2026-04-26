# Part 11: Business Logic Layer

The **business logic layer (BLL)** is where decisions get made: what makes an order valid, how a discount is calculated, when a user can promote a teammate. Done well, handlers are short and database code is mechanical. Done badly, rules sprinkle across handlers, models, queries, and middleware.

## The three-layer architecture

```
┌──────────────────────────────────────────────┐
│ Presentation layer                           │
│   HTTP routes, middleware, controllers,      │
│   request/response (de)serialization         │
└──────────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────┐
│ Business Logic Layer (BLL)                   │
│   Services, domain models, business rules,   │
│   workflows, business validation             │
└──────────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────┐
│ Data Access Layer (DAL)                      │
│   Repositories, queries, ORM, database,      │
│   external APIs (sometimes their own layer)  │
└──────────────────────────────────────────────┘
```

Dependency flows downward only. The BLL knows nothing about HTTP; the DAL knows nothing about HTTP or business rules. You can swap REST for gRPC by changing only the presentation layer, migrate Postgres by changing only the DAL, and test business rules with no HTTP server or database.

---

## What the BLL is responsible for

- **Apply business rules.** "Free shipping over ₹500." "Cancel only if not yet shipped."
- **Coordinate operations across data sources.** Save the order, decrement stock, send confirmation, schedule a webhook — in the right order, with the right rollback semantics.
- **Enforce invariants.** "Order total equals sum of line items." "A user cannot have two active subscriptions."
- **Execute workflows.** "Onboard new user: create account, send welcome email, generate API keys, create default workspace."
- **Make policy decisions** beyond authorization: tier limits, eligibility, fraud signals.

> **Business validation** ("this email is reserved for VIPs") lives in the BLL; **technical validation** ("this is not a valid email") lives in the schema ([Part 6](./part-06-validation.md)).

---

## Design principles

### Separation of concerns

Each module does one job. `BillingService` processes payments — it doesn't render HTML or send email. If you can't describe a module's purpose in one sentence without "and," it's doing too much.

### Single Responsibility

A class should have one reason to change. If the same file changes every time marketing tweaks a discount, the data team updates a report, *and* security tightens password rules — it knows too much.

### Open/Closed

**Open for extension, closed for modification.** Adding a payment method shouldn't require editing existing payment methods.

```python
class PaymentMethod(Protocol):
    def charge(self, amount_cents: int) -> ChargeResult: ...

class CreditCardPayment:
    def charge(self, amount_cents: int) -> ChargeResult: ...

class UPIPayment:
    def charge(self, amount_cents: int) -> ChargeResult: ...

def process_order(order, payment: PaymentMethod):
    result = payment.charge(order.total_cents)
    ...
```

Adding `BankTransferPayment` doesn't change `process_order` or any existing payment.

### Dependency Inversion (and Injection)

Services depend on **interfaces**, not concrete implementations.

```python
class OrderRepository(Protocol):
    def save(self, order: Order) -> int: ...
    def get(self, order_id: int) -> Order | None: ...

class OrderService:
    def __init__(self, repo: OrderRepository, payments: PaymentMethod, mailer: Mailer):
        self.repo = repo
        self.payments = payments
        self.mailer = mailer

    def create_order(self, user_id: int, items: list[LineItem]) -> Order:
        order = Order.from_items(user_id, items)
        self.payments.charge(order.total_cents)
        order_id = self.repo.save(order)
        self.mailer.send_confirmation(user_id, order_id)
        return order
```

The service knows nothing about Postgres, Stripe, or SendGrid. Production wires in real implementations; tests wire in fakes. In Python: FastAPI's `Depends`, `django-injector`, or manual wiring at startup. Java/Spring and C#/.NET have full DI frameworks.

---

## Components of the BLL

### Services

A **service** is a stateless module coordinating one piece of functionality: `OrderService`, `BillingService`, `OnboardingService`.

```python
class OrderService:
    def __init__(self, repo, inventory, payments, mailer):
        self.repo = repo
        self.inventory = inventory
        self.payments = payments
        self.mailer = mailer

    def create(self, user_id: int, items: list[LineItem]) -> Order:
        for it in items:
            if not self.inventory.reserve(it.sku, it.quantity):
                raise OutOfStock(it.sku)

        order = Order.from_items(user_id, items)
        try:
            self.payments.charge(user_id, order.total_cents)
        except PaymentDeclined:
            for it in items:
                self.inventory.release(it.sku, it.quantity)
            raise

        self.repo.save(order)
        self.mailer.send_confirmation(user_id, order.id)
        return order
```

The service decides order of operations and compensation (release stock if payment fails). That choreography is business logic.

### Domain models

A **domain model** represents a business concept — `Order`, `User`, `Invoice`. Distinct from a database row: it carries behavior (`can_be_cancelled`, `apply_discount`) and invariants.

```python
from dataclasses import dataclass

@dataclass
class LineItem:
    sku: str
    quantity: int
    unit_price_cents: int

    @property
    def total_cents(self) -> int:
        return self.unit_price_cents * self.quantity

@dataclass
class Order:
    id: int | None
    user_id: int
    items: list[LineItem]
    status: str = "pending"

    @property
    def total_cents(self) -> int:
        return sum(i.total_cents for i in self.items)

    def can_be_cancelled(self) -> bool:
        return self.status in ("pending", "paid")

    def cancel(self) -> None:
        if not self.can_be_cancelled():
            raise InvalidStateTransition(f"cannot cancel order in status {self.status}")
        self.status = "cancelled"
```

This is a "rich domain model" — behavior on the object that owns the state. Anemic models (logic in services, not entities) also work, especially in simpler apps. Pick one style per project.

> The domain model should be **independent of the database schema**. The DB might store `status` as an integer enum; the domain uses a string. Translation is the DAL's job.

### Business rules

The actual rules live as methods on domain models, functions in policy modules, or data (configurable discount tables).

Examples: eligibility (`can_user_create_team(user)`), calculations (`compute_shipping(order, address)`), state transitions, limits (free-tier: max 3 projects).

Where they live:
- About one entity → on the entity (`order.cancel()`).
- Spans multiple entities or external systems → in a service (`billing_service.refund(order, payment)`).
- Complex policy varying by config or tenant → a dedicated module (`policies/discounts.py`).

### Business validation

**Business validation** requires DB lookups, external calls, or context the schema doesn't have — "this email is on our deny-list" or "this user has reached their org's seat limit."

```python
class UserService:
    def register(self, email: str, password: str, org_id: int):
        if email_is_disposable(email):
            raise BusinessRuleViolation("disposable_email_not_allowed")
        if self.repo.email_exists(email):
            raise BusinessRuleViolation("email_already_registered")
        if self.repo.org_seat_count(org_id) >= self.repo.org_seat_limit(org_id):
            raise BusinessRuleViolation("org_at_seat_limit")
        # ... actual creation
```

### Workflows / orchestrators

When a business operation spans multiple services — "place order" needs inventory, billing, notifications, analytics — a **workflow** coordinates them. For complex long-running ones (Stripe charge → wait for confirmation → reconcile → notify), specialized tools exist: Temporal, AWS Step Functions, Camunda. See [Part 13](./part-13-task-queues.md).

---

## Service layer best practices

**Keep services small and focused.** A `UserService` with 80 methods is the hairball you were trying to avoid. Split: `UserRegistrationService`, `UserAuthenticationService`, `UserProfileService`.

**Stateless.** No per-request state in instance fields. Per-request data lives in arguments or request context ([Part 8](./part-08-request-context.md)).

**Intention-revealing names.** `ProcessRequest`, `Manager` — bad. `ChargeCustomer`, `OnboardEmployee` — good. The name should tell you the business outcome.

**Plain functions when there's no shared state.** If a service has one method and no dependencies, just write a function.

**Push side effects to the edges.** Structure: gather data → compute decision → execute side effects.

```python
def calculate_discount(order, user, current_promotions): ...   # pure
def apply_discount(order_id, discount_amount): ...            # side effect

def apply_promotional_discount(order_id, user_id):
    order = repo.get(order_id)
    user = user_repo.get(user_id)
    promos = promo_repo.active()
    discount = calculate_discount(order, user, promos)
    if discount > 0:
        apply_discount(order_id, discount)
```

**Idempotency.** Store the result of each unique operation; return it on retries.

```python
def charge_for_order(order_id: int, idempotency_key: str):
    existing = repo.get_charge_by_idempotency_key(idempotency_key)
    if existing:
        return existing
    result = stripe.charge(...)
    repo.save_charge(order_id, idempotency_key, result)
    return result
```

Also exposed via HTTP `Idempotency-Key` headers (see [Part 26](./part-26-openapi.md)).

**Encapsulate transactions in the service.** The business operation knows what should be atomic.

```python
def transfer(self, from_id, to_id, amount_cents):
    with self.repo.transaction():
        if self.repo.get_balance(from_id) < amount_cents:
            raise InsufficientFunds()
        self.repo.debit(from_id, amount_cents)
        self.repo.credit(to_id, amount_cents)
        self.repo.record_transfer(from_id, to_id, amount_cents)
```

Don't open a transaction in the handler or in every repository method. Open it where the atomic boundary belongs.

**Don't leak persistence.** Services call repositories, not SQL. Repositories return domain objects, not raw rows. If your service has `LIMIT 20 OFFSET 40`, you've leaked.

---

## Propagating errors back up

1. **Define semantic exception types** in the BLL — they name *what* went wrong, not the HTTP status.
2. **Services raise them.**
3. **The presentation layer (error middleware)** maps each type to an HTTP response.

### Defining exception types

```python
# common/errors.py

class DomainError(Exception):
    """Base class for all expected business errors."""

class NotFound(DomainError): pass
class PermissionDenied(DomainError): pass
class BusinessRuleViolation(DomainError):
    def __init__(self, code: str, message: str = "", **details):
        self.code = code
        self.message = message or code
        self.details = details
        super().__init__(self.message)

class Conflict(DomainError):
    """A precondition failed (concurrent update, duplicate, etc.)"""

class ExternalServiceFailure(Exception):
    """A downstream dependency failed."""
```

### Raising in services

```python
def cancel(self, user_id, order_id):
    order = self.repo.get(order_id)
    if not order:
        raise NotFound(f"order {order_id}")
    if order.user_id != user_id:
        raise PermissionDenied()
    if not order.can_be_cancelled():
        raise BusinessRuleViolation(
            code="order_not_cancellable",
            message=f"order is in status {order.status}",
            current_status=order.status,
        )
    order.cancel()
    self.repo.save(order)
    return order
```

The service has no idea this is going over HTTP. It could be called from a CLI, a queue worker, or a unit test.

### Mapping in the presentation layer

```python
# middleware/errors.py

EXC_MAP = {
    NotFound: (404, "not_found"),
    PermissionDenied: (403, "forbidden"),
    BusinessRuleViolation: (422, "business_rule_violation"),
    Conflict: (409, "conflict"),
    ExternalServiceFailure: (502, "upstream_error"),
}

async def error_middleware(request, call_next):
    try:
        return await call_next(request)
    except DomainError as e:
        status, code = EXC_MAP.get(type(e), (500, "internal_error"))
        body = {"error": code, "message": str(e)}
        if isinstance(e, BusinessRuleViolation):
            body["code"] = e.code
            body["details"] = e.details
        return JSONResponse(body, status_code=status)
    except Exception:
        log.exception("unhandled exception")
        return JSONResponse(
            {"error": "internal_server_error"},
            status_code=500,
        )
```

The handler becomes:

```python
@router.post("/orders/{order_id}/cancel")
def cancel_order(order_id: int, user: User = Depends(current_user)):
    order = order_service.cancel(user_id=user.id, order_id=order_id)
    return OrderResponse.from_domain(order)
```

No try/except. Services express what happened in business language; the presentation layer translates to HTTP. More in [Part 15](./part-15-error-handling.md).

### Exceptions vs return values

Use exceptions for **exceptional** situations: "the database is down," "this order doesn't exist." Use return values for **expected outcomes** that are part of normal flow:

```python
def find_user(email: str) -> User | None: ...   # not finding a user is normal
```

---

## External side effects and transactions

> **Transactions don't span external services.** Wrapping a payment charge inside a DB transaction means the customer can be charged with no record on your side if the DB rolls back after the charge succeeds.

Patterns:
- **Charge after the DB write** — accept the inverse risk; detect orphans and clean up later. Often the right trade-off.
- **Save a "pending" record, charge, then mark confirmed.** Use idempotency on the charge so retries don't double-charge.
- **The Outbox Pattern** for event publishing: write the event in the same DB transaction; a separate worker reads the outbox and publishes. More in [Part 13](./part-13-task-queues.md).

---

## Common mistakes

- **Logic in the controller.** Pull into a service.
- **SQL in the service.** Move to a repository.
- **`raise HTTPException(404)` in a service** — couples business code to HTTP. Raise domain exceptions; let the boundary translate.
- **Anemic models with fat services.** Try moving behavior onto entities.
- **God services.** One `UserService` with 50 methods. Split by concern.
- **Missing dependency injection.** Services that `import` their database client can't be tested or swapped.
- **Pretending external calls are transactional.** Plan for partial failures.
- **Swallowing errors in the BLL.** `try: do_thing() except Exception: pass` causes silent data corruption. Let exceptions bubble; handle at the boundary.

---

## Exercises

1. **Service interface design** — pick an orders-like resource. Write `OrderService` signatures for create, get, list, update, cancel, delete. For each: inputs, return value, domain exceptions it might raise.

2. **Promotion strategies** — design a `PromotionService` for coupon codes, automatic promos, and loyalty perks that can stack or override. Sketch one service with strategies vs multiple services. Which makes adding a new discount type easier?

3. **delete_user cleanup** — a junior adds `delete_user` that deletes the row. List four things that should also happen (compliance, related data, notifications). Redesign: do they live in `delete_user`, a workflow, or event consumers?

When ready, continue to [Part 12: Caching](./part-12-caching.md).
