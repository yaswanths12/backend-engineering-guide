# Part 10: Databases

The database is where the truth lives — it outlives your code, your framework, often your team. Choosing well, modeling well, and querying well is one of the highest-leverage skills you can develop.

---

## Persistence

**Persistence** means storing data so it survives after the program that created it has stopped. A to-do app that forgets your tasks on close has no persistence. Without it, every launch is a blank slate and every action is wasted.

Persistence is the first problem any non-trivial backend has to solve. Everything else — APIs, auth, caching, scaling — assumes data still exists when the next request arrives.

---

## What a database is

Anything that stores structured information persistently and lets you create / read / update / delete it. In backend context it almost always means a **disk-based** database — data lives on a hard drive (HDD or SSD), not just in memory.

### Disk vs RAM

|              | Capacity | Speed | Cost |
|--------------|----------|-------|------|
| **RAM** (primary memory) | 8 – 128 GB on most machines | Very fast | Expensive |
| **Disk** (secondary memory, SSD/HDD) | 512 GB – multiple TB | 100×–1000× slower than RAM | Cheap |

- **Caches** (Redis, in-process LRU) live in RAM — small, fast, expensive. See [Part 12](./part-12-caching.md).
- **Databases** (PostgreSQL, MongoDB, MySQL) live on disk — capacity matters more than nanosecond access.

---

## DBMS

A **Database Management System (DBMS)** — software like PostgreSQL, MySQL, MongoDB — handles four responsibilities:

1. **Data organization.** Lay rows out on disk so reads and writes are fast (B-trees, log-structured merge trees, page caches).
2. **Access.** Provide CRUD via a query language (SQL, Mongo's query DSL).
3. **Integrity.** Reject invalid data — if `email` must be unique or a column is `INTEGER`, the DBMS enforces it. Every read sees correct, consistent data.
4. **Security.** Authenticate clients, authorize per-table or per-column access, audit changes.

---

## Why not text files?

Three failures at any non-trivial scale:

**Parsing is slow and error-prone.** Every read needs to open, scan, split, parse, and compare. Parsing bugs corrupt data silently.

**No enforced structure.** A text file accepts anything. There's no way to say "this column must be a number between 1 and 100."

**No concurrency control.** Two processes read `amount = 40`, both compute a new value, both write — whichever wrote last wins and the other update is silently lost. A DBMS uses locks, MVCC, and transactions to prevent this.

---

## Relational vs non-relational

### Relational (SQL)

Data lives in **tables** of **rows** and **columns** with a **predefined schema** — every column has a declared type, every row must fit it, relationships use **foreign keys**. You query with SQL.

Examples: **PostgreSQL**, **MySQL/MariaDB**, **SQL Server**, **Oracle**, **SQLite**.

The strict schema enforces **data integrity**: at any moment you know what columns exist, what types they hold, what relationships exist. The database itself enforces this — application bugs can't corrupt the shape of your data.

### Non-relational (NoSQL)

A family of databases that aren't tables-of-rows-and-columns:

- **Document stores** (MongoDB, CouchDB, DynamoDB) — JSON-like "documents" in "collections"; flexible schema.
- **Key-value** (Redis, Memcached, etcd) — fast lookups by key.
- **Wide-column** (Cassandra, ScyllaDB, BigTable) — distributed, write-heavy, eventually consistent.
- **Graph** (Neo4j, Amazon Neptune) — first-class nodes/edges; great for "shortest path" queries.
- **Time-series** (TimescaleDB, InfluxDB, Prometheus) — append-only timestamped data.
- **Search engines** (Elasticsearch, OpenSearch) — see [Part 14](./part-14-elasticsearch.md).

Shared theme: looser schema, often easier scale-out, weaker integrity guarantees by default.

### Choosing between them

- **CRM** — strong, consistent data with lots of relationships and joins: **relational**. Integrity matters.
- **CMS** — heterogeneous content shapes (text, images, code, video embeds): **document store** is one option.

> Even for "shape varies" use cases, **a Postgres `JSONB` column often gives you the flexibility without leaving SQL** — integrity for structured fields plus a flexible bucket for variable ones. Many teams that reach for Mongo discover later they could have stayed in Postgres. **Default to relational unless you have a clear reason otherwise.**

---

## Why PostgreSQL

- **Open source and free.** No license fees, can host anywhere, source is auditable.
- **SQL-standard compliant.** Queries port cleanly to other SQL databases.
- **Extensible and feature-rich.** ~1,400-page manual. Rich type system, `JSONB`, full-text search, window functions, CTEs, materialized views, PostGIS, `pg_trgm`, and more.
- **Reliable and battle-tested** at very large scale.
- **Great JSON support.** `JSONB` covers most "I need flexible data" use cases that drive teams to Mongo — without leaving SQL.

Until you're serving millions of users with a specific bottleneck, MySQL vs Postgres performance differences don't matter. Postgres is the better default for almost every greenfield project.

The rest of this chapter uses Postgres for examples.

---

## A note on SQL basics

This chapter assumes you've worked through SQL basics — `SELECT`, `WHERE`, `GROUP BY`, `ORDER BY`, `JOIN`, and PostgreSQL fundamentals. If not, any 1-hour SQL crash course will do. This chapter focuses on the parts that matter most for backend engineers.

---

## PostgreSQL data types

### Integers

- **`SMALLINT`** — 2 bytes, up to 32,767. Rare.
- **`INTEGER`** — 4 bytes, up to ~2.1 billion. Common.
- **`BIGINT`** — 8 bytes, up to ~9.2 quintillion. Default for production primary keys.
- **`SERIAL` / `BIGSERIAL`** — auto-incrementing `INTEGER` / `BIGINT`. Use `BIGSERIAL` for primary keys in production — switching `INT → BIGINT` later is painful.

### Decimals and floating-point

- **`DECIMAL(p, s)`** / **`NUMERIC(p, s)`** (identical) — fixed-precision. `NUMERIC(10, 2)` = up to 10 total digits, 2 after the decimal. **Exact** — no floating-point rounding error.
- **`REAL`** (4 bytes) / **`DOUBLE PRECISION`** (8 bytes) — floating-point. **Fast** but **inexact** — `0.1 + 0.2` isn't quite `0.3`.

**Rule of thumb:** use `NUMERIC` for money, prices, and anything where exact accuracy matters; use `REAL`/`DOUBLE PRECISION` for scientific measurements where small error is irrelevant and speed wins.

### Strings

- **`CHAR(n)`** — fixed length, pads with spaces. Almost never what you want.
- **`VARCHAR(n)`** — variable length up to `n`. `VARCHAR(255)` is a MySQL convention that means nothing in Postgres.
- **`TEXT`** — variable length, no maximum (up to ~1 GB). Postgres treats it identically to `VARCHAR` under the hood.

> **Use `TEXT` in Postgres.** There is no performance difference between `VARCHAR` and `TEXT`. `VARCHAR(255)` is a MySQL artifact — in Postgres the number 255 is meaningless, someone reading the schema will waste time hunting for a reason, and if it's too short you need a migration. With `TEXT`, no migration needed. If you want length limits, use a `CHECK` constraint ([Part 6](./part-06-validation.md)).

The only legitimate case for `CHAR(n)` is genuinely fixed-length values: country codes (`CHAR(2)`), currency codes.

### Boolean, date, time

- **`BOOLEAN`** — `TRUE` / `FALSE` / `NULL`.
- **`DATE`** — calendar date, no time.
- **`TIME`** — time of day, no date.
- **`TIMESTAMP`** — date + time, no timezone.
- **`TIMESTAMPTZ`** — date + time **with timezone**. **Use this for everything time-related.** Storing UTC and converting at the display layer is the only way to stay sane across regions and DST.
- **`INTERVAL`** — durations like `'7 days'` or `'2 hours 30 minutes'`.

### UUID

`UUID` is a native Postgres type — 16 bytes, indexed efficiently. Use `gen_random_uuid()` (built into Postgres 13+) as a default. UUIDs make great primary keys when you want non-enumerable IDs.

UUIDv4 (random) and UUIDv7 (time-sortable) are the two flavors. UUIDv7 has better index locality — prefer it if your tooling supports it.

### JSON and JSONB

- **`JSON`** — stored as plain text. Fast to write, slow to query, no indexing on internal fields.
- **`JSONB`** — stored as parsed binary. Slightly slower to write, much faster to query, supports indexing on internal fields (`->`, `->>`, `@>`, GIN indexes).

> **Always use `JSONB`.** The only reason to use `JSON` is if you need to preserve exact whitespace and key ordering of the input — vanishingly rare.

### Arrays

Postgres supports arrays of any type: `INTEGER[]`, `TEXT[]`, `JSONB[]`. For relationships, prefer a separate table with foreign keys — arrays don't give you FK integrity guarantees.

### The rest

`INET` and `CIDR` for IP addresses, `MACADDR` for MAC addresses, `POINT` / `POLYGON` for geometry, `XML`, `BYTEA` for binary blobs.

---

## ENUM types — controlled vocabularies

Many fields take one of a small fixed set of values: `status` is one of `'active' | 'completed' | 'archived'`. You can store these as `TEXT`, but Postgres has a better tool: **enum types**.

```sql
CREATE TYPE project_status AS ENUM ('active', 'completed', 'archived');
CREATE TYPE task_status    AS ENUM ('pending', 'in_progress', 'completed', 'cancelled');
CREATE TYPE member_role    AS ENUM ('owner', 'admin', 'member');
```

Use the type as a column type:

```sql
status project_status NOT NULL DEFAULT 'active'
```

Why enums beat plain `TEXT`:

1. **Data integrity at the database level.** If the application tries to insert `'whatever'` into a `project_status` column, the DB rejects it — no buggy script or ad-hoc query can sneak invalid values past it.

2. **Documentation.** The enum *is* the contract. A new team member opens the migration, sees `status project_status`, jumps to `CREATE TYPE project_status`, and instantly knows the allowed values. With `status TEXT`, they have to grep the application code — and hope nothing was missed.

---

## Naming conventions

- **Table names: plural, lowercase** — `users`, `projects`, `tasks`.
- **Column names: `snake_case`, lowercase** — `created_at`, `full_name`, `password_hash`. Not `createdAt`.
- **Avoid Postgres's case-sensitivity trap.** Postgres folds unquoted identifiers to lowercase. `CREATE TABLE Users (FullName text)` stores as `users(fullname)`. To preserve case you have to double-quote everything — hideous in queries. Just use `snake_case`.

---

## Constraints — the safety net

- **`NOT NULL`** — column cannot be null. **Apply to >70% of columns by default** — nullable-by-accident invites bugs where a field is silently `NULL` and reads break downstream.
- **`UNIQUE`** — no two rows share this value (classic example: `email`).
- **`CHECK`** — arbitrary condition that must hold: `CHECK (priority BETWEEN 1 AND 5)`, `CHECK (total_cents >= 0)`.
- **`PRIMARY KEY`** — implicitly `NOT NULL` + `UNIQUE`; auto-indexed.
- **`REFERENCES`** — foreign key (covered below).
- **`DEFAULT`** — value when none is supplied. Used heavily with `NOW()` for timestamps and enum defaults.

```sql
CREATE TABLE tasks (
    id          UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id  UUID         NOT NULL REFERENCES projects ON DELETE CASCADE,
    title       TEXT         NOT NULL,
    description TEXT,
    priority    INTEGER      NOT NULL DEFAULT 1 CHECK (priority BETWEEN 1 AND 5),
    status      task_status  NOT NULL DEFAULT 'pending',
    due_date    DATE,
    assigned_to UUID         REFERENCES users(id) ON DELETE SET NULL,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
```

The schema itself tells you which columns are mandatory, what values `status` and `priority` allow, what happens on delete, and where defaults kick in.

---

## Foreign keys and referential integrity

A foreign key says "this column points to a row in another table." Postgres won't let you insert a value that doesn't match an existing row, and won't let you delete a referenced row in a way that breaks that promise.

```sql
project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE
-- Since `id` is the PK, you can omit it:
project_id UUID NOT NULL REFERENCES projects ON DELETE CASCADE
```

The `ON DELETE` clause decides what happens when the parent row is deleted while a child still references it:

| Option | Effect |
|---|---|
| `ON DELETE RESTRICT` | Refuse to delete the parent if any child references it. |
| `ON DELETE CASCADE` | Delete all the children too. |
| `ON DELETE SET NULL` | Set the child's FK to `NULL` (requires nullable column). |
| `ON DELETE SET DEFAULT` | Set the child's FK to its declared default. |

Pick deliberately:

- **`CASCADE`** for "child only exists because of the parent": tasks in a project, order items in an order.
- **`RESTRICT`** for "this is a real entity that shouldn't disappear without thought": refuse to delete a user who owns projects.
- **`SET NULL`** for "the relationship is optional, child can outlive the parent": when a user is deleted, tasks they were assigned to become unassigned, but the tasks remain.

FK constraints also **reject inserts of nonsense** — a task with a `project_id` that doesn't match any project is rejected. No orphan rows.

---

## Schema design — the relationship patterns

Using a project-management schema (organizations, users, projects, tasks, project members) — same domain as the [Part 26 API design walkthrough](./part-26-openapi.md).

### One-to-one

A user has *at most one* profile. Why split into two tables?

- **Volatility.** Core `users` row (id, email, password hash) is touched rarely. Profile data gets edited frequently and keeps growing. Splitting keeps the high-traffic core table stable.
- **Optional data.** A user can sign up without a profile; profile rows are sparse.
- **Access patterns.** Most reads need only core user info; smaller table is faster to scan.

Pattern: use the **parent's primary key as the child's primary key** — the FK *is* the PK.

```sql
CREATE TABLE users (
    id            UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    email         TEXT         NOT NULL UNIQUE,
    full_name     TEXT         NOT NULL,
    password_hash TEXT         NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE user_profiles (
    user_id     UUID         PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    avatar_url  TEXT,
    bio         TEXT,
    phone       TEXT,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
```

### One-to-many

A project has many tasks; a task belongs to one project. The "many" side carries a **foreign key** to the "one" side. The most common relationship in any backend.

```sql
CREATE TABLE projects (
    id           UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    name         TEXT            NOT NULL,
    description  TEXT,
    status       project_status  NOT NULL DEFAULT 'active',
    owner_id     UUID            NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    created_at   TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

CREATE TABLE tasks (
    id           UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id   UUID         NOT NULL REFERENCES projects ON DELETE CASCADE,
    title        TEXT         NOT NULL,
    description  TEXT,
    priority     INTEGER      NOT NULL DEFAULT 1 CHECK (priority BETWEEN 1 AND 5),
    status       task_status  NOT NULL DEFAULT 'pending',
    due_date     DATE,
    assigned_to  UUID         REFERENCES users(id) ON DELETE SET NULL,
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
```

Deliberate `ON DELETE` choices: deleting a project cascades to tasks; deleting a user is restricted (they own projects); deleting an assigned user nulls the assignment but keeps the task.

### Many-to-many

A user can be in many projects; a project can have many users. Neither side can hold the foreign key alone — storing an array of user IDs loses FK integrity, indexability, and the ability to attach data to the relationship.

Solution: a **linking table** (join table, junction table). One row per pair.

```sql
CREATE TABLE project_members (
    project_id  UUID         REFERENCES projects ON DELETE CASCADE,
    user_id     UUID         REFERENCES users    ON DELETE CASCADE,
    role        member_role  NOT NULL DEFAULT 'member',
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (project_id, user_id)
);
```

Two important details:

- **Composite primary key** `PRIMARY KEY (project_id, user_id)`. The pair is what's unique — a user can't be in the same project twice. This also gives `NOT NULL` and `UNIQUE` for free.
- **The linking table can carry data about the relationship.** `role` belongs here, not in `users` or `projects` — it only has meaning in the context of a particular user being a member of a particular project. When the relationship grows attributes (joined-at, invited-by, permissions), they go on the linking table.

---

## Migrations — versioning your schema

**Migrations** are versioned SQL files, applied in order, tracked in version control alongside your code. A migration tool (`dbmate`, `golang-migrate`, Alembic, Flyway, Liquibase, Django migrations) walks a folder like:

```
db/migrations/
  20260420101500_create_users_table.sql
  20260421093000_create_projects_table.sql
  20260422145200_add_indexes_and_triggers.sql
```

The timestamp prefix forces sequential ordering. Each file has two halves:

```sql
-- migrate:up
CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email         TEXT NOT NULL UNIQUE,
    full_name     TEXT NOT NULL,
    password_hash TEXT NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- migrate:down
DROP TABLE users;
```

`up` applies; `down` reverts. The tool tracks applied migrations in a `schema_migrations` table. Running `dbmate up` applies any migration whose version isn't yet recorded.

**Why migrations?**

- **History.** Every schema change is a file in git — who added a column, when, and why.
- **Reproducibility.** Spin up any environment (CI, staging, a teammate's laptop) and run all migrations to get an identical schema.
- **Rollback.** Run the `down` for the last migration to revert (in practice, rolling forward with a fix is more common, but the option matters).
- **Coordination.** No more "who ran which ALTER on prod?" Everything goes through the migration pipeline.

### Migration safety

Migrations that have caused major outages:

- **Adding a `NOT NULL` column with no default to a huge table** — Postgres rewrites the whole table, taking a strong lock. On 1 billion rows this can lock writes for hours. Workaround: add as nullable → deploy code that handles null → backfill in batches → add `NOT NULL` and default in a separate migration.
- **Renaming a column** — running app instances still query the old name. Use expand-and-contract: add new column → dual-write → migrate readers → drop old column.
- **Changing a column type** — may rewrite the table; may lose data on cast.
- **Dropping an "unused" index** — verify with `pg_stat_user_indexes` first; a query you didn't know about may rely on it.

**Best practices:**

- Check migrations into version control.
- Make every migration reversible (`down`). Document exceptions.
- Run migrations in CI/CD, not by hand.
- Keep schema backward-compatible during a deploy so old and new app code can briefly coexist.
- Don't ship schema changes on Friday afternoon.

---

## Seeding — test data for development

**Seeding** inserts test rows via a dedicated migration (or separate script), ensuring test data is committed code, not manual setup.

```sql
-- migrate:up
WITH inserted_users AS (
    INSERT INTO users (email, full_name, password_hash)
    VALUES
        ('alice@example.com', 'Alice Brown', '$argon2id$...'),
        ('bob@example.com',   'Bob Carter',  '$argon2id$...'),
        ('jane@example.com',  'Jane Smith',  '$argon2id$...')
    RETURNING id, email
)
INSERT INTO user_profiles (user_id, bio, phone)
SELECT id,
       CASE email
           WHEN 'alice@example.com' THEN 'Frontend engineer.'
           WHEN 'bob@example.com'   THEN 'Backend engineer.'
           ELSE 'Product manager.'
       END,
       '+1-555-0100'
FROM inserted_users;

-- migrate:down
DELETE FROM user_profiles
 WHERE user_id IN (SELECT id FROM users WHERE email LIKE '%@example.com');
DELETE FROM users WHERE email LIKE '%@example.com';
```

The CTE (`WITH inserted_users AS (...)`) grabs IDs of rows just inserted and uses them in the next statement, all in one query. Keep seeds in a separate migration from schema changes so structural and data changes are clearly distinct.

---

## Querying — joins and embedding

A `LEFT JOIN` to embed related data as a JSON object — exactly what most "list users with their profile" endpoints want:

```sql
SELECT u.*,
       to_jsonb(up.*) AS profile
  FROM users u
  LEFT JOIN user_profiles up ON u.id = up.user_id
 ORDER BY u.created_at DESC;
```

- **`LEFT JOIN`, not `INNER JOIN`.** A user without a profile row should still appear (with `profile = null`). `INNER JOIN` silently drops those users.
- **`to_jsonb(up.*)`** converts a row into a JSONB object, shaped exactly the way the API returns it — no row-shaping in the application layer.

For a single user lookup:

```sql
SELECT u.*, to_jsonb(up.*) AS profile
  FROM users u
  LEFT JOIN user_profiles up ON u.id = up.user_id
 WHERE u.id = $1;
```

That `$1` is the next critical topic.

---

## Parameterized queries — and why string concatenation is dangerous

> **Never build SQL by string-concatenating user input. Ever.**

```python
# CATASTROPHIC. Don't do this.
db.execute(f"SELECT * FROM users WHERE id = '{user_id}'")
```

If `user_id` is `"' OR 1=1 --"`, the resulting query is:

```sql
SELECT * FROM users WHERE id = '' OR 1=1 --'
```

— which returns every user. With a clever payload, the attacker can drop tables, exfiltrate data, or escalate privileges. This is **SQL injection** — one of the oldest, simplest, and most damaging vulnerabilities in software.

**Parameterized queries** (prepared statements) pass values separately; the database treats them as **data**, not as SQL.

```python
# Safe.
db.execute("SELECT * FROM users WHERE id = $1", [user_id])
```

Every database driver in every modern language supports this:

- **Python** (`psycopg`): `cur.execute("SELECT ... WHERE id = %s", (user_id,))`
- **Node** (`pg`): `client.query("SELECT ... WHERE id = $1", [user_id])`
- **Go** (`database/sql`): `db.Query("SELECT ... WHERE id = $1", userId)`
- **Rust** (`sqlx`): `sqlx::query("SELECT ... WHERE id = $1").bind(user_id)`
- **ORMs** parameterize automatically when you use their query builder. Drop to raw SQL? Still parameterize.

> Every value from outside your application — request bodies, query strings, headers, file uploads, even other databases — gets passed as a parameter, not interpolated. There is no exception. There is no "but this value is safe."

---

## Pagination, sorting, filtering — at the database level

The API conventions for pagination, sorting, and filtering are in [Part 26](./part-26-openapi.md). On the database side:

```sql
SELECT u.*, to_jsonb(up.*) AS profile
  FROM users u
  LEFT JOIN user_profiles up ON u.id = up.user_id
 WHERE u.full_name ILIKE $1 || '%'              -- filter
 ORDER BY u.created_at DESC                     -- sort (with sane default)
 LIMIT $2 OFFSET $3;                            -- paginate
```

Practical notes:

- **`ILIKE`** is case-insensitive `LIKE`. `'jane%'` matches `'Jane Doe'` and `'JANE SMITH'`.
- **Always have a default `ORDER BY`** in list queries. Without one, row order is undefined.
- **`OFFSET` is zero-indexed.** Backend page=1 → DB `OFFSET 0`; page=2 → `OFFSET limit`.
- **Allowlist sort columns.** Don't pipe an arbitrary `sort_by` from the URL into `ORDER BY` — it's a different injection risk and lets clients trigger expensive sorts on unindexed columns. Map the request's `sort_by` to a fixed set of approved column names in code.

For very large tables, `OFFSET` becomes slow (Postgres scans skipped rows). Use **cursor pagination**: `WHERE id > $last_id ORDER BY id LIMIT N` — constant-time at any size, but doesn't support arbitrary page jumps.

---

## Triggers — automate `updated_at`

`created_at` is easy — set once with `DEFAULT NOW()`. `updated_at` should change on every modification; remembering to set it in every `UPDATE` statement is a recipe for stale timestamps.

A **trigger** runs a function automatically when a specified event happens to a table:

```sql
-- The function: set the row's updated_at to NOW(), then return it.
CREATE OR REPLACE FUNCTION set_updated_at() RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Attach the trigger to every table with an updated_at column.
CREATE TRIGGER users_set_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER user_profiles_set_updated_at
    BEFORE UPDATE ON user_profiles
    FOR EACH ROW EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER projects_set_updated_at
    BEFORE UPDATE ON projects
    FOR EACH ROW EXECUTE FUNCTION set_updated_at();

-- ...and so on for tasks, project_members, etc.
```

Any `UPDATE` on those tables — from the application, from a script, from a manual SQL statement — automatically refreshes `updated_at`.

Triggers can also handle audit logging, denormalized counter maintenance, and complex invariants. The downside: logic in triggers is invisible from the application — debug at 2 AM and you'll wish it was in code. **Use triggers for genuinely cross-cutting database concerns** (timestamps, audit trails) and keep business logic in your service layer.

---

## Indexes — the most important performance topic

A database index is a separate data structure (typically a B-tree) that lets the database find rows by a column value without scanning the entire table.

### The mental model

Like a book's index: instead of flipping every page, you look up "Chapter 4 → page 54" and jump straight there.

```
        Without index                       With index on email
        ──────────────                       ──────────────────

Looking for email='alice@example.com':       1. B-tree lookup on email
1. Read row 1 from disk → check email           → finds: row at disk position 0xABCD
2. Read row 2 from disk → check email        2. Jump to position 0xABCD
3. Read row 3 from disk → check email        3. Done. 1 disk read.
   ...
4. Read row N from disk → check email
   = N disk reads
```

On a table with 10 million rows, the difference is 5 seconds vs 5 microseconds. **Indexes are not optional for non-trivial workloads.**

### When to add an index

A column is a candidate if it appears in:

1. **`WHERE` clauses** — `WHERE email = $1`, `WHERE status = 'pending'`.
2. **`JOIN` conditions** — `ON tasks.project_id = projects.id`.
3. **`ORDER BY` clauses** — `ORDER BY created_at DESC`.

Two automatic indexes:

- **Primary keys are auto-indexed.**
- **`UNIQUE` constraints are auto-indexed** (the index enforces uniqueness).

> **Foreign keys are NOT auto-indexed in Postgres.** The parent table's PK is indexed, but the child's FK isn't. Joins from child to parent are fast; joins from parent to child are slow until you add the index. **Always index your foreign keys.**

### Creating indexes

```sql
-- Simple B-tree index on a single column
CREATE INDEX users_email_idx ON users(email);

-- Sort order matters — for `ORDER BY created_at DESC` queries
CREATE INDEX users_created_at_desc_idx ON users(created_at DESC);

-- Compound index — for queries that filter on user_id AND status
CREATE INDEX orders_user_status_idx ON orders(user_id, status);

-- Partial index — only index "active" rows; smaller, faster
CREATE INDEX users_active_email_idx ON users(email) WHERE deleted_at IS NULL;

-- Expression index — index the result of a function
CREATE INDEX users_lower_email_idx ON users(LOWER(email));

-- For the project-management schema:
CREATE INDEX users_email_idx              ON users(email);
CREATE INDEX users_created_at_desc_idx    ON users(created_at DESC);
CREATE INDEX tasks_project_id_idx         ON tasks(project_id);
CREATE INDEX tasks_assigned_to_idx        ON tasks(assigned_to);
CREATE INDEX tasks_status_idx             ON tasks(status);
CREATE INDEX tasks_created_at_desc_idx    ON tasks(created_at DESC);
CREATE INDEX project_members_project_idx  ON project_members(project_id);
CREATE INDEX project_members_user_idx     ON project_members(user_id);
```

### Compound indexes — column order matters

A compound index `(a, b, c)` works for queries on `a`, on `(a, b)`, on `(a, b, c)`. It does **not** efficiently serve queries on `b` alone, `c` alone, or `(b, c)` — the index is sorted by `a` first.

**Rule:** put the most selective / most commonly filtered column first.

### Index types in Postgres

- **B-tree** — default. Equality and range queries. 99% of cases.
- **Hash** — equality only; rarely justified, B-tree is usually as fast.
- **GIN / GiST** — full-text search, JSONB containment, arrays.
- **BRIN** — huge tables with naturally-ordered data (time-series); tiny, fast, less precise.

For text search beyond exact matches:

- **Prefix matches** (`WHERE email LIKE 'alice%'`) — work with a regular B-tree index.
- **Substring matches** (`WHERE email LIKE '%alice%'`) — B-tree can't help; use a trigram index (`pg_trgm` extension) or full-text search (`tsvector`/`tsquery`).
- **Real search** (faceting, ranking, fuzzy matching) — go to a search engine (Elasticsearch — see [Part 14](./part-14-elasticsearch.md)).

### The cost of indexes

- **Every `INSERT`, `UPDATE`, and `DELETE` updates every relevant index.** Ten indexes on a table means each write touches eleven structures.
- **Indexes consume disk and memory.** A heavy index can be larger than the table it indexes.
- **Bad indexes don't help and still cost.** A rarely-used index is pure overhead.

Don't index every column "just in case." Index what your real queries need. Use `EXPLAIN ANALYZE` to verify the planner is using the indexes you expect. If a write is slow, check `pg_stat_user_indexes` for indexes not pulling their weight.

**A reasonable starting policy:** index every foreign key, every frequently filtered or sorted column, and the columns in your default `ORDER BY`. Add more as queries warrant.

---

## Query optimization — `EXPLAIN ANALYZE`

When a query is slow, start with `EXPLAIN ANALYZE`:

```sql
EXPLAIN ANALYZE
SELECT u.name, COUNT(o.id) AS order_count
  FROM users u
  LEFT JOIN orders o ON o.user_id = u.id
 WHERE u.created_at > '2026-01-01'
 GROUP BY u.id, u.name;
```

The output shows the query plan: which indexes were used, how many rows were scanned, how long each step took. Reading it well is the highest-leverage skill in this whole chapter.

### Common slow-query patterns

- **Missing index on a `WHERE` column** → sequential scan on millions of rows. Fix: add the index.
- **N+1 queries** — 1 query for parent rows, then 1 query each for their children. See below.
- **Unbounded `LIMIT`** — page sizes of 100,000 are rarely intentional. Cap them.
- **`OR` over multiple columns** — the planner often can't combine indexes well; rewrite as `UNION` if needed.
- **`SELECT *`** when you need 3 columns — wastes bandwidth and prevents index-only scans.
- **Function in `WHERE`** — `WHERE LOWER(email) = 'foo'` won't use an index on `email`. Either index `LOWER(email)` or store the normalized value.
- **Large `OFFSET`** — `OFFSET 1000000` scans to skip a million rows. Use cursor pagination.

### The N+1 problem

```python
# BAD: 1 query for users, then N queries for their orders
users = db.query("SELECT * FROM users WHERE created_at > $1", since)
for u in users:
    u.orders = db.query("SELECT * FROM orders WHERE user_id = $1", u.id)
```

```python
# GOOD: 2 queries total
users = db.query("SELECT * FROM users WHERE created_at > $1", since)
user_ids = [u.id for u in users]
orders = db.query("SELECT * FROM orders WHERE user_id = ANY($1)", user_ids)
by_user = group_by(orders, key=lambda o: o.user_id)
for u in users:
    u.orders = by_user.get(u.id, [])
```

Most ORMs have `prefetch_related` / `eager_load` / `Include` for this — but you have to remember to use it.

---

## Connection pooling

A database connection is **expensive** — Postgres allocates ~10 MB per connection. Open and close one per request, and a busy app crushes the database.

A **connection pool** keeps a small, fixed number of connections open and lends them out. Requests check out a connection, use it, return it. If all are busy, the next request waits.

```python
from sqlalchemy import create_engine
engine = create_engine(
    "postgresql://user:pass@host/db",
    pool_size=20, max_overflow=10
)
```

### Sizing

"More connections = more performance" is wrong. Postgres struggles past ~100 active connections — more adds lock contention, context switching, and memory pressure. Starting point: `(cores × 2) + spindles`. Then measure.

### PgBouncer — the external pool

For Postgres at any real scale, run **PgBouncer** between your apps and the database. Each app instance opens cheap connections to PgBouncer; PgBouncer multiplexes them onto a small pool of expensive Postgres connections. Essential when you have many app instances (containers, serverless functions).

---

## Transactions and ACID

A **transaction** groups multiple statements so they succeed or fail together.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

Without atomicity, you might deduct from account 1, crash, and lose the credit to account 2.

**ACID** defines the four guarantees of a trustworthy transaction:

- **Atomicity** — all or nothing.
- **Consistency** — every transaction takes the DB from one valid state to another. Constraints and triggers hold.
- **Isolation** — concurrent transactions don't interfere; the result is as if they ran one at a time. Strictness is tunable via the *isolation level* (below).
- **Durability** — committed data survives crashes.

Classic relational databases (PostgreSQL, MySQL with InnoDB) are ACID. Most NoSQL is weaker by default; MongoDB became ACID for multi-document transactions in 4.0 (2018). Cassandra is famously eventually consistent with tunable per-query consistency.

### Isolation levels

| Level                    | Dirty reads | Non-repeatable reads | Phantom reads |
|--------------------------|-------------|----------------------|---------------|
| Read Uncommitted         | possible    | possible             | possible      |
| Read Committed (default) | prevented   | possible             | possible      |
| Repeatable Read          | prevented   | prevented            | possible      |
| Serializable             | prevented   | prevented            | prevented     |

Higher isolation = more correctness, more contention (locks, retries). Defaults are fine for most workloads. Use `Serializable` only when you have a specific anomaly to prevent.

### Optimistic vs pessimistic locking

For "two users editing the same record at once":

- **Pessimistic**: lock when reading (`SELECT ... FOR UPDATE`). Others wait. Safe but causes contention and deadlocks.
- **Optimistic**: don't lock. Add a `version` column. On update, check `WHERE version = X`. If someone else updated first, your `UPDATE` affects 0 rows — surface a conflict (HTTP 409) and let the user retry.

```sql
UPDATE orders
   SET status = 'shipped', version = version + 1
 WHERE id = 42 AND version = 7;
```

If someone bumped to version 8 first, the `UPDATE` matches 0 rows — surface `409 Conflict`. Optimistic is the default for most modern apps; use pessimistic only on hot, contended rows (counters, balances) where retries spin.

---

## CAP theorem

Eric Brewer (2000), formalized by Gilbert & Lynch (2002): **a distributed data store cannot simultaneously provide all three** of:

- **Consistency** (every read sees the latest write — different from ACID's "C"),
- **Availability** (every request gets a non-error response),
- **Partition tolerance** (continues despite network partitions).

Partitions *will* happen, so distributed systems choose:

- **CP** — when partitioned, refuse some requests rather than serve stale data. (HBase, MongoDB default, Spanner.)
- **AP** — when partitioned, keep serving but possibly stale; reconcile later. (Cassandra, DynamoDB default, Riak.)

**PACELC** extends CAP: "Else, when there's no partition, what do you trade between Latency and Consistency?" Most systems live on a spectrum with knobs tunable per query.

When you pick a distributed datastore, understand its trade-off. A bank's database returning a stale balance during a partition is a feature *only if* the application can handle it.

---

## ORMs

Libraries that let you work with rows as objects: SQLAlchemy and Django ORM (Python); ActiveRecord (Ruby); GORM (Go); Hibernate (Java); Entity Framework (C#); Prisma (Node).

```python
# Without ORM: raw SQL
rows = db.execute("SELECT id, name FROM users WHERE id = $1", (42,))
user_id, name = rows[0]

# With ORM
user = session.query(User).filter_by(id=42).first()
print(user.name)
```

**Pros:** productivity for the 80% of CRUD; schema management with migrations; type safety; cross-database portability.

**Cons:** easy to write N+1 queries by accident; hidden complexity (`.save()` may issue surprising query sequences); awkward for complex analytical queries; performance overhead.

**When to lean on it:** standard CRUD, schema-aware code, cross-cutting concerns (soft delete, auditing, multi-tenancy filters).

**When to drop to SQL:** complex reports / analytics, bulk operations on millions of rows, multi-join / window functions / CTEs, performance-critical hot paths.

Good ORMs let you mix.

### Active Record vs Data Mapper

- **Active Record** (Django ORM, Rails ActiveRecord): models contain data and persistence (`user.save()`).
- **Data Mapper** (SQLAlchemy): models are pure data; a separate session handles persistence (`session.add(user); session.commit()`).

Active Record is faster to learn; Data Mapper scales better as the domain grows complex.

---

## Pre-deploy checklist

Before shipping a feature that touches the DB:

1. Does the schema fit my queries? Right indexes on FKs, WHEREs, JOINs, ORDER BYs?
2. FK constraints in place with the right `ON DELETE`?
3. Time columns `TIMESTAMPTZ`, storing UTC?
4. Migration reversible? Will it lock or rewrite a big table?
5. Any N+1 queries? `EXPLAIN`-ed the slow ones?
6. All user input passed as parameters — no string concatenation anywhere?
7. Connection pool settings sane? PgBouncer in the path for production?
8. Transactions short and well-scoped (no external API calls inside)?
9. Caching the right things? See [Part 12](./part-12-caching.md).
10. Tested concurrency-sensitive paths (or used optimistic locking)?

---

## Common mistakes

- **`VARCHAR(255)`** copied from MySQL into Postgres schemas. Use `TEXT`.
- **No index on foreign keys.** Every join sequential-scans. Always index FKs.
- **`INT` for primary keys** on a table that will exceed 2 billion rows. Switching `INT → BIGINT` later is painful.
- **Storing dates as strings.** Use `DATE` or `TIMESTAMPTZ`.
- **Storing money as `FLOAT`** or `DOUBLE PRECISION`. Use `NUMERIC(p, s)` or store cents as `BIGINT`.
- **A "metadata" `JSONB` column for fields you query constantly.** If you `WHERE metadata->>'status' = 'active'`, `status` should be a column.
- **Long-running transactions** holding locks for 30 seconds block other writers. Keep them short. Do non-DB work outside.
- **String-concatenating user input into SQL.** SQL injection. Always parameterize.
- **Trusting "it works in dev with 100 rows."** Most query problems only appear at 10k+. Test with realistic volumes.
- **Ignoring backups and DR.** Design for the day someone runs `DROP TABLE users`. Point-in-time recovery, tested restores, off-site backups.
- **ORM-blindness.** No SQL written doesn't mean no SQL ran. Periodically log generated queries.
- **Schema changes on Friday afternoon.** Don't.

---

## Exercises

1. **E-commerce schema** — design tables for users, products, orders, order items, and addresses; specify PKs, FKs with correct `ON DELETE`, `NOT NULL` constraints, `CHECK` constraints, and at least three indexes; justify each choice in one sentence.

2. **Slow email lookup** — a `users` table with 100 million rows; `SELECT * FROM users WHERE LOWER(email) = LOWER('aanya@example.com')` takes 8 seconds; diagnose why, and propose two fixes (one expression index, one normalized stored value) with the trade-offs of each.

3. **Safe column addition** — outline a multi-step plan to add a `tier TEXT NOT NULL DEFAULT 'free'` column to a 1-billion-row table without locking it for hours. (Hint: add nullable → deploy code that handles null → backfill in batches → add `NOT NULL` and default in a follow-up migration.)

4. **Full schema migration** — write the migration for the project-management schema (users + user_profiles + projects + tasks + project_members) from scratch, including enum types, all constraints, and indexes; then write the corresponding `down` migration that fully reverses it.

5. **SQL injection rewrite** — explain in concrete terms what could go wrong with `db.execute(f"SELECT * FROM users WHERE name = '{name}'")`; rewrite it correctly using your favorite language's driver.

When ready, continue to [Part 11: Business Logic Layer](./part-11-business-logic.md).
