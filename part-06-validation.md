# Part 6: Validation and Transformation

This part is just a set of rules and guidelines to keep in mind while designing APIs. The whole topic boils down to two goals: **data integrity** and **security**. Validations and transformations are how you achieve both at the front door.

## Where this lives in the architecture

A typical backend has three layers:

```
┌────────────────────────────────────────────────────────┐
│  Controller layer  ── HTTP concerns                    │
│      • parse request, set status codes, format response│
│      • run validations + transformations               │
│      • call the service layer                          │
└────────────────────────────────────────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────────────────┐
│  Service layer  ── business logic                      │
│      • orchestrates the actual work                    │
│      • calls one or more repository methods            │
│      • sends emails, notifications, webhooks, ...      │
└────────────────────────────────────────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────────────────┐
│  Repository layer  ── database access                  │
│      • SQL queries, Redis ops, persistent storage      │
└────────────────────────────────────────────────────────┘
```

We split controller from service so that **HTTP concerns** (status codes, response shape, validation) live in one place and **business logic** lives in another. Same business logic can then be called from a controller, a CLI, or a worker.

**Validation and transformation run at the entry point**: after route matching, before any significant controller logic, *before* the service layer is ever called.

```
request → route match → ┌── validation + transformation pipeline ──┐ → controller logic → service → repo
                        │  (this is where this part lives)         │
                        └──────────────────────────────────────────┘
```

## Why at the entry point — the 500 vs 400 story

Imagine an endpoint that creates a book and expects `{"name": "<string>"}`. A client sends:

```json
{ "name": 0 }
```

**Without validation**, the data flows straight through:

```
controller ─► service ─► repository ─► INSERT INTO books (name) VALUES (0)
                                                             │
                                                             ▼
                                                Postgres column: name TEXT NOT NULL
                                                          ❌ type mismatch
                                                          5xx propagates back
```

The client gets `500 Internal Server Error` for what should have been a clear "your input was wrong" message. That's a terrible user experience for a basic form.

**With validation at the entry point**, the request is rejected immediately with `400 Bad Request` and a helpful message — no service call, no DB query, no risk of half-written state. **Validate everything from the outside, every time, server-side, no exceptions** — request bodies, path parameters, query parameters, headers, cookies, file uploads, webhooks, third-party API responses.

## Three types of validation

Not strict categories — just three angles to keep in mind when deciding *how strict* to be.

### Syntactic validation

Does the value match a recognised **structure**?

- Email looks like `local@domain.tld`.
- Phone looks like a country code followed by digits.
- Date looks like `yyyy-mm-dd`.
- UUID is 32 hex characters in 5 groups.

Done with regex, format-specific parsers, or library validators (Pydantic's `EmailStr`).

### Semantic validation

Does the value **make sense** in your business?

- Date of birth must be in the past — `2026-04-26` for a person born today is nonsense.
- Age must be between 1 and 120 — `430` is not a person.
- Quantity must be positive; discount 0–100; card expiry in the future; email not already taken.

Often needs business context, sometimes a DB lookup. Simple constraints (`gt=0`, `min_length=3`) belong in the schema; complex rules go in custom validators or the service layer.

### Type validation

Is the value the **right type**?

- String / number / boolean / array / nested object.
- For arrays, also the type of *each element* — "element 0 expected string, received number" is a real validation message.

Schema libraries (Pydantic, Zod, JSON Schema, Protobuf) handle this for free.

```
Raw bytes ─► Parse ─► Type ─► Syntactic ─► Semantic ─► Trusted typed object
```

Each step rejects a different failure mode with a clear message.

## Transformation

Validation says "no, this is wrong." Transformation says "let me put this in the form I want." Both run in the same pipeline.

### Why we need it: query parameters are always strings

```
GET /bookmarks?page=2&limit=20
```

You'd like to validate `page` as a number greater than zero and less than 500. But on the wire, both `page` and `limit` arrive as **strings** — that's how URLs work. If you validate type-first, *every request fails* with "expected number, received string" — and it's not the client's fault.

The fix is to **cast first, then validate**:

```
"2"  ──► transformation: int  ──► 2  ──► validate: > 0, < 500  ──► OK
```

Transformation can also run *after* validation — for example, lowercasing a validated email before storing it. That's why we **pair validation and transformation in a single pipeline**: all the input-data logic lives in one place, easy to find and change.

### Common transformations

- **Type casting** — string → int/bool/date for query and path params (FastAPI does this when you declare typed parameters; most frameworks do).
- **Lowercase emails** before storing or comparing (`Aanya@Example.com` and `aanya@example.com` should not be two users).
- **Trim whitespace** on most user input.
- **Normalise phones** — add a `+` prefix, validate the country code (`phonenumbers` library).
- **Canonical date format** — pick one (ISO 8601 with timezone) and reject the rest.
- **Unicode NFC** — `"café"` has two encodings; normalise before comparing usernames.

```python
from pydantic import BaseModel, field_validator

class Signup(BaseModel):
    email: str
    name: str

    @field_validator("email")
    @classmethod
    def normalize_email(cls, v: str) -> str:
        return v.strip().lower()

    @field_validator("name")
    @classmethod
    def normalize_name(cls, v: str) -> str:
        return " ".join(v.split())
```

## Complex validation — when fields depend on each other

Schemas handle one-field rules well. Real apps need cross-field and conditional rules.

### Cross-field

Two fields must agree:

```python
class Signup(BaseModel):
    password: str
    confirm_password: str

    @model_validator(mode="after")
    def passwords_match(self):
        if self.password != self.confirm_password:
            raise ValueError("passwords do not match")
        return self
```

Other examples: `start_date < end_date`; line item totals match the subtotal.

### Conditional — required-if

A field is required only when another field has a certain value:

```python
class Profile(BaseModel):
    married: bool
    partner: str | None = None

    @model_validator(mode="after")
    def partner_required_if_married(self):
        if self.married and not self.partner:
            raise ValueError("partner is required when married is true")
        return self
```

When you have three or more interrelated rules, lift to discriminated unions or push to the service layer ([Part 11](./part-11-business-logic.md)) where they read as business code.

## Frontend vs backend validation

A common mistake: replacing backend validation with frontend validation.

| | Purpose | Mandatory? |
|---|---|---|
| **Frontend** | UX — give the user immediate feedback ("invalid email") so they can fix it before submitting | Optional (but expected) |
| **Backend** | **Security + data integrity** — the only validation that actually protects your system | **Always** |

Why both:

- The same API can be called from a browser (with frontend validation), a mobile app (different validation), or **Postman / Insomnia / `curl`** (no frontend at all). If backend trusts frontend, the system breaks the moment a different client appears.
- Malicious clients deliberately skip your frontend.

> **Be as strict and specific as possible server-side, regardless of what the client does.**

### Bonus: errors as documentation

When API documentation is missing or out of date, **validation errors are a backup spec**. Hit an endpoint with an empty body, and the response tells the client which fields are required and what types they should be. Helpful messages save real debugging time.

## Error handling

### Meaningful messages

Bad: `"validation failed"`. Better: `"Field 'email' is not a valid email address."` Best includes the field, the constraint, what was received (no secrets), and a machine-readable code.

```json
{
  "error": "validation_failed",
  "details": [
    {"field": "email", "code": "invalid_email_format",
     "message": "must be a valid email address"},
    {"field": "age", "code": "value_too_low",
     "message": "must be at least 18", "constraint": {"min": 18}}
  ]
}
```

### Aggregate errors

Telling a user one error at a time is exhausting. Run all validators, return every problem at once:

```python
try:
    user = SignupRequest.model_validate(payload)
except ValidationError as e:
    return JSONResponse(status_code=422, content={
        "error": "validation_failed",
        "details": [
            {"field": ".".join(map(str, err["loc"])),
             "code": err["type"], "message": err["msg"]}
            for err in e.errors()
        ],
    })
```

Pydantic gives you every failure in one `ValidationError` — pass it through.

### When to be deliberately vague

Auth-adjacent endpoints should *not* be specific (covered in [Part 5](./part-05-auth.md)) — "Invalid email or password" stays generic to avoid enumeration. For everything else, helpful is the right default.

## Production extras (worth knowing)

A few real concerns the video doesn't cover but you'll meet in production. Deeper coverage in [Part 19: Security](./part-19-security.md).

- **Always cap input sizes** — request body at the reverse proxy, string length, array length, nesting depth. A single 100 MB string field DoSes your server; `max_length=2048` makes it impossible.
- **Don't trust client-supplied IDs** — if a request says `user_id: 99`, verify the requesting user can act on user 99 (the **IDOR** vulnerability).
- **Avoid catastrophic regexes** — a poorly designed pattern can take exponential time on crafted input (**ReDoS**). Avoid nested quantifiers like `(a+)+`; cap input size before applying regex.
- **Sanitise dangerous content separately** — never trust transformation alone for safety. Use parameterised SQL queries, escape HTML output, validate uploaded files by magic bytes.

## Common mistakes (compressed)

- Frontend-only validation. Always re-validate server-side.
- Validating *after* using the data. Validate first.
- Mixing validation with business logic. Schemas shouldn't query the DB; push uniqueness/availability checks to the service layer.
- Catching all exceptions and returning 400 — swallows real bugs.
- One error at a time when many are aggregable.
- Inconsistent normalisation — if signup lowercases email but login doesn't, two users collide.
- No size caps anywhere.

## Exercises

1. Rewrite this badly-validated handler with a Pydantic model that does type, syntactic, and semantic validation plus normalisation. Return `422` with structured errors.

```python
@app.post("/signup")
def signup(payload: dict):
    email = payload["email"]
    password = payload["password"]
    age = payload["age"]
    db.users.insert_one({"email": email, "password": password, "age": age})
    return {"ok": True}
```

2. An endpoint accepts `?page=&limit=&sort=` query parameters. All three arrive as strings on the wire. Sketch the validation + transformation pipeline: which step casts, which step constrains, what the error response looks like for each kind of failure.

3. Design rules for `update_address` with `line1`, `line2 (optional)`, `city`, `state`, `country` (ISO 3166-1), `postal_code`. Postal format depends on country (6 digits IN, 5 digits US, letter+digit groups UK). For each rule, decide whether it belongs in the schema, a custom validator, or the service layer — and justify why.

When ready, head to [Part 7: Middleware](./part-07-middleware.md).
