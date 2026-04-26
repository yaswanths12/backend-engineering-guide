# Part 11: Business Logic Layer

If routing is the front door and the database is the warehouse, the **business logic layer (BLL)** is the office in between where the actual decisions get made: what makes an order valid, how a discount is calculated, when a user can promote a teammate.

Done well, handlers are short and database code is mechanical. Done badly, the rules sprinkle across handlers, models, queries, and middleware, and changing anything becomes a treasure hunt.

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

Dependency direction is downward only. The BLL knows nothing about HTTP; the DAL knows nothing about HTTP or business rules; the presentation layer doesn't reach into the database. You can switch from REST to gRPC by changing only the presentation layer, migrate Postgres by changing only the DAL, and test business rules without an HTTP server or database. Tangle the layers and every change gets harder.

## What the BLL is responsible for

- **Apply business rules.** "Free shipping over ₹500." "Cancel only if not yet shipped."
- **Coordinate operations across data sources.** Save the order, decrement stock, send confirmation, schedule a webhook — in the right order, with the right rollback semantics.
- **Enforce invariants.** "Order total equals sum of line items." "A user cannot have two active subscriptions."
- **Execute workflows.** "Onboard new user: create account, send welcome email, generate API keys, create default workspace."
- **Make policy decisions** beyond authorization: tier limits, eligibility, fraud signals.

What it's *not* responsible for: parsing HTTP requests, choosing status codes, writing SQL, knowing the JSON shape, generic technical validation like "valid email format" (that's schema validation in [Part 6](./part-06-validation.md)). **Business validation** ("this email is reserved for VIPs") lives in the BLL; **technical validation** ("this is not a valid email") lives in the schema.

## Design principles

### Separation of concerns

Each module does one job. `BillingService` processes payments — it doesn't render HTML or send email. You should be able to point at any module and answer "what does this do?" in one sentence. If the answer has "and" three times, it's doing too much.

### Single Responsibility

A class should have one reason to change. If you edit the same file every time marketing changes a discount, the data team changes a report, *and* security tightens password rules — that file knows too much.

### Open/Closed

Modules should be **open for extension, closed for modification**. Adding a payment method shouldn't require editing existing payment methods.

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

High-level modules shouldn't depend on low-level ones; both depend on abstractions. Services depend on **interfaces**, not concrete implementations.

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

The service knows nothing about Postgres, Stripe, or SendGrid. Production wires in real implementations; tests wire in fakes. This is what makes the BLL trivially testable. In Python: FastAPI's `Depends`, Django's `django-injector`, or manual wiring at startup. Java/Spring and C#/.NET have entire DI frameworks.

## Components of the BLL

### Services

A **service** is a stateless module of behavior coordinating one piece of functionality: `OrderService`, `BillingService`, `OnboardingService`.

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

The service decides the *order of operations* and the *compensation* (release stock if payment fails). That choreography is business logic.

### Domain models

A **domain model** represents a business concept — `Order`, `User`, `Invoice`. Distinct from a database row: it can carry behavior (`can_be_cancelled`, `apply_discount`) and invariants.

```python
from dataclasses import dataclass
from decimal import Decimal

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

This is a "rich domain model" — behavior on the object that owns the state. The opposite — anemic models with logic in services — also works, especially in simpler apps. Pick one style for the project.

The domain model should be **independent of the database schema**. The DB might store `status` as an integer enum; the domain might use a string. Translation is the DAL's job.

### Business rules

The actual rules. They live as methods on domain models, functions in policy modules, or data (configurable discount tables).

Examples: eligibility (`can_user_create_team(user)`), calculations (`compute_shipping(order, address)`), state transitions (which `Order.status` can move where), limits (free-tier users have at most 3 projects).

Heuristic for where they live:

- About one entity → on the entity (`order.cancel()`).
- Spans multiple entities or external systems → in a service (`billing_service.refund(order, payment)`).
- Complex policy that varies by config or tenant → a dedicated module (`policies/discounts.py`).

### Business validation

Distinct from technical. Technical: "the email is well-formed." Business: "this email is on our deny-list" or "this user has reached their org's seat limit." Business validation often requires DB lookups, external calls, or context the schema doesn't have.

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

Sometimes a business operation involves multiple services — "place order" needs inventory, billing, notifications, analytics. A **workflow** coordinates them. For complex long-running ones (Stripe charge → wait for confirmation → reconcile → notify), specialized tools exist (Temporal, AWS Step Functions, Camunda) — see [Part 13](./part-13-task-queues.md).

## Service layer best practices

**Keep services small and focused.** A `UserService` with 80 methods is the hairball you were trying to avoid. Split: `UserRegistrationService`, `UserAuthenticationService`, `UserProfileService`.

**Stateless.** No per-request state in instance fields. Per-request data lives in arguments or in request context ([Part 8](./part-08-request-context.md)).

**Intention-revealing names.** `ProcessRequest`, `Manager` — bad. `ChargeCustomer`, `OnboardEmployee` — good. The name should tell you the business outcome.

**Plain functions when there's no shared state.** If a service has one method with no dependencies, just write a function.

**Push side effects to the edges.** Pure functions are easier to test. Structure: gather data → compute decision → execute side effects.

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

The interesting logic is pure and easy to unit-test.

**Idempotency.** Many business operations should be safe to retry. Store the result of each unique operation and return the cached result on retries.

```python
def charge_for_order(order_id: int, idempotency_key: str):
    existing = repo.get_charge_by_idempotency_key(idempotency_key)
    if existing:
        return existing
    result = stripe.charge(...)
    repo.save_charge(order_id, idempotency_key, result)
    return result
```

Also exposed via HTTP `Idempotency-Key` headers (see [Part 26](./part-26-openapi.md) for the API-design side).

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

Don't open a transaction in the handler and pass it down. Don't open one in every repository method. Open it where the atomic boundary belongs.

**Don't leak persistence.** Services call repositories, not write SQL. Repositories return domain objects, not raw rows. If your service has `LIMIT 20 OFFSET 40`, you've leaked.

## Propagating errors back up

Pattern:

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
    """The action is not allowed by a business rule."""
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

The service has no clue this is going over HTTP. It might be called from a CLI, a queue worker, a unit test.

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

The handler is now:

```python
@router.post("/orders/{order_id}/cancel")
def cancel_order(order_id: int, user: User = Depends(current_user)):
    order = order_service.cancel(user_id=user.id, order_id=order_id)
    return OrderResponse.from_domain(order)
```

No try/except. Services express what happened in business language; the presentation layer translates to HTTP. More in [Part 15](./part-15-error-handling.md).

### Exceptions vs return values

Exceptions for **exceptional** situations: "the database is down," "this order doesn't exist." Return values for **expected outcomes** that are part of normal flow:

```python
def find_user(email: str) -> User | None: ...   # not finding a user is normal
```

Reaching for an exception every time a function might "fail" leads to control flow by exception, which is hard to follow.

## External side effects and transactions

A common bug: wrapping a payment charge inside a database transaction. If the DB rolls back *after* the charge succeeds, the customer is charged with no record on your side. **Transactions don't span external services** — pretend otherwise and you'll have orphaned charges, double sends, or worse.

Patterns to handle this:

- **Charge after the DB write**, accepting the inverse risk that the DB is consistent but the charge failed. Often the right trade-off — detect orphans and clean up later.
- **Save a "pending" record, charge, then mark confirmed.** Use idempotency on the charge so retries don't double-charge.
- **The Outbox Pattern** for event publishing: write the event in the same DB transaction; a separate worker reads the outbox and publishes. More in [Part 13](./part-13-task-queues.md).

## Common mistakes

- **Logic in the controller.** Hundreds of lines of business code in the handler. Pull into a service.
- **SQL in the service.** Move to a repository.
- **Calling the framework from deep in the BLL.** `raise HTTPException(404)` in a service couples business code to HTTP. Raise domain exceptions; let the boundary translate.
- **Anemic models with fat services and no domain logic anywhere.** Try moving behavior onto entities.
- **God services.** One `UserService` with 50 methods. Split by concern.
- **Missing dependency injection.** Services that `import` their database client can't be tested or swapped.
- **Pretending external calls are transactional.** They aren't. Plan for partial failures.
- **Swallowing errors in the BLL.** `try: do_thing() except Exception: pass` is how silent data corruption happens. Let exceptions bubble; handle at the boundary.

## Exercises

1. Pick an orders-like resource. Write the corresponding `OrderService` interface (function signatures only) for create, get, list, update, cancel, delete. For each, list inputs, return value, and domain exceptions it might raise.

2. Design a `PromotionService` that applies discounts. Discounts come from coupon codes, automatic promos, or loyalty perks. They can stack or override. Sketch this as one service with strategies vs multiple services. Which makes adding a new discount type easier?

3. A junior engineer adds a `delete_user` to `UserService` that deletes the row. List at least four things that should also happen in production (compliance, related data, notifications). Redesign so those concerns are coordinated cleanly. Where do they live: in `delete_user`, in a workflow, in event consumers?

When ready, continue to [Part 12: Caching](./part-12-caching.md).
