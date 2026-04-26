# Part 10: Databases

A backend is a small computer in front of a much bigger database. The code decides what goes in and out, but the database is where the truth lives — it outlives your code, your framework, often your team. Choosing well, modeling well, and querying well is one of the highest-leverage skills you can develop.

## Why we need databases — persistence

At its core, a database is a way to **persist information across sessions**. Persistence means storing data so that it survives even after the program that created it has stopped.

Think of a to-do app. You add tasks, check some off, close the app. When you open it again, your tasks are still there. That's persistence. Without it, every launch is a blank slate and every action is wasted.

Persistence is the *first* problem any non-trivial backend has to solve. Everything else — APIs, auth, caching, scaling — assumes that the data still exists when the next request comes in.

## What is a database

The word "database" is surprisingly broad. In a generic sense, **anything that stores structured information persistently and lets you create / read / update / delete it** is a database. Your phone's contact list. Browser `localStorage`. A `.txt` file you jot notes in. Any of these technically count.

In **backend** context, when we say "database," we almost always mean something more specific: a **disk-based** database — data lives on a hard drive (HDD or SSD), not just in memory.

### Disk vs RAM — the trade-off

Why disk? Because disk storage is **cheap and abundant**, but **slow** compared to RAM.

|              | Capacity | Speed | Cost |
|--------------|----------|-------|------|
| **RAM** (primary memory) | 8 – 128 GB on most machines | Very fast | Expensive |
| **Disk** (secondary memory, SSD/HDD) | 512 GB – multiple TB | 100×–1000× slower than RAM | Cheap |

Most laptops have 8–32 GB of RAM but 512 GB to 2 TB of disk. The same trade-off scales up: in production, RAM is rare and expensive; disk is plentiful.

That's why:

- **Caches** (Redis, in-process LRU) live in RAM — small, fast, expensive. See [Part 12](./part-12-caching.md).
- **Databases** (PostgreSQL, MongoDB, MySQL) live on disk — capacity matters more than nanosecond access.

The rest of this chapter is about disk-based databases. Caches are a different topic.

## DBMS — what does the database software actually do

Storing data on disk isn't enough on its own. You also need efficient **CRUD** operations (create, read, update, delete) on possibly billions of rows, plus correctness guarantees and security. That's the job of a **Database Management System (DBMS)** — software like PostgreSQL, MySQL, MongoDB.

Four main responsibilities:

1. **Data organization.** Lay rows out on disk so reads and writes are fast (B-trees, log-structured merge trees, page caches).
2. **Access.** Provide CRUD via a query language (SQL, Mongo's query DSL).
3. **Integrity.** Reject invalid data. If a column is `INTEGER`, the DBMS won't let you store the string `"abc"` there. If `email` must be unique, it enforces that. Integrity is about *the data being correct and consistent*, every read.
4. **Security.** Authenticate clients, authorize per-table or per-column access, audit changes.

Storing a few key-value pairs in a file might work for a hobby project. For anything else, you want a DBMS.

## Why not just use text files?

Beginners ask this. The answer is three failures of text files at any non-trivial scale:

**Parsing is slow and error-prone.** Every read needs to open the file, scan it, split lines, parse fields, compare. Languages like Python or Ruby pay a heavy interpreter cost; even fast ones still scan linearly. Worse, parsing bugs corrupt data silently.

**No enforced structure.** A text file accepts anything. Type a string where a number should go and it sits there until something breaks downstream. There's no way to say "this column must be a number between 1 and 100."

**No concurrency control.** Two processes try to update the same record. Both read `amount = 40`, both compute their new value, both write. Whichever wrote last wins. The other update is silently lost. A database uses locks, MVCC, and transactions to prevent this; a text file has nothing.

These three problems are why DBMS software exists.

## Relational vs non-relational

There are two big families of databases.

### Relational (SQL)

Data lives in **tables** of **rows** and **columns**, with a **predefined schema** — every column has a declared type, and you can't insert a row that doesn't fit. Relationships between tables are expressed via **foreign keys**. You query with SQL.

Examples: **PostgreSQL**, **MySQL/MariaDB**, **SQL Server**, **Oracle**, **SQLite**.

The strict schema is the point: it gives you **data integrity**. At any moment you know what columns a table has, what types they hold, what relationships exist. The database itself enforces this — bugs in the application can't corrupt the shape of your data.

### Non-relational (NoSQL)

A whole family of databases that *aren't* tables-of-rows-and-columns. The most prominent kind:

- **Document stores** (MongoDB, CouchDB, DynamoDB) — store JSON-like "documents" in "collections"; flexible schema, every document can look different.
- **Key-value** (Redis, Memcached, etcd) — fast lookups by key.
- **Wide-column** (Cassandra, ScyllaDB, BigTable) — distributed, write-heavy, eventually consistent.
- **Graph** (Neo4j, Amazon Neptune) — first-class nodes/edges; great for "shortest path" queries.
- **Time-series** (TimescaleDB, InfluxDB, Prometheus) — append-only timestamped data.
- **Search engines** (Elasticsearch, OpenSearch) — see [Part 14](./part-14-elasticsearch.md).

The shared theme: looser schema, often easier scale-out, weaker integrity guarantees by default.

### Choosing between them

The cleanest framing is by use case.

- **CRM (customer relationship management)** — strong, consistent customer data with lots of relationships and queries: orders, contacts, opportunities. **Relational** is the right call. Integrity matters; you'll write joins constantly.
- **CMS (content management system)** — articles that may include text, images, code blocks, embedded videos, social media — content shape varies. **Document store** (Mongo) is one option, because the structure is genuinely heterogeneous.

But here's the twist: even for "shape varies" use cases, **a Postgres `JSONB` column often gives you the flexibility without leaving SQL.** You get integrity for the structured fields *and* a flexible bucket for the variable ones. Many teams that reach for Mongo discover later they could have stayed in Postgres.

**Default to relational unless you have a clear reason otherwise.** "We need flexibility" is rarely that reason.

## Why PostgreSQL specifically

When you've decided relational, you have to pick one. The instructor's recommendation — and the one most modern teams converge on — is **PostgreSQL**:

- **Open source and free.** No license fees, can host anywhere, source is auditable.
- **SQL-standard compliant.** Queries you write port cleanly to other SQL databases. Migrating off Postgres is much easier than migrating off MySQL or SQL Server.
- **Extensible and feature-rich.** The official manual is roughly 1,400 pages. Rich type system, `JSONB`, full-text search, window functions, CTEs, materialized views, extensions like PostGIS for geo, `pg_trgm` for fuzzy text — the list is long.
- **Reliable and battle-tested** at very large scale.
- **Great JSON support.** This is the killer point: `JSONB` covers most of the "I need flexible data" use cases that drive teams to Mongo. With Postgres you don't have to leave SQL for that flexibility.

You'll find articles arguing MySQL is faster on certain benchmarks. Until you're serving millions of users with a specific bottleneck, the difference doesn't matter. Postgres is the better default for almost every greenfield project.

The rest of this chapter uses Postgres for examples.

## A note on SQL basics

There are excellent free resources covering SQL basics — `SELECT`, `WHERE`, `GROUP BY`, `ORDER BY`, `JOIN` — and PostgreSQL fundamentals. This chapter assumes you've worked through one. If not, search "SQL basics" or "PostgreSQL tutorial" — anything from a 1-hour crash course to a multi-day deep dive will do. The rest of this chapter focuses on the parts that matter most for backend engineers.

## PostgreSQL data types — the ones you'll actually use

A quick tour of the data types you'll reach for daily.

### Integers

- **`SMALLINT`** — 2 bytes, up to 32,767. Rare.
- **`INTEGER`** — 4 bytes, up to ~2.1 billion. Common.
- **`BIGINT`** — 8 bytes, up to ~9.2 quintillion. Default for production primary keys.
- **`SERIAL` / `BIGSERIAL`** — auto-incrementing `INTEGER` / `BIGINT`. The DB increments on each insert. Use `BIGSERIAL` for primary keys in production — switching `INT → BIGINT` later is painful.

### Decimals and floating-point

The most common confusion in this area:

- **`DECIMAL(p, s)`** / **`NUMERIC(p, s)`** (identical) — fixed-precision. `NUMERIC(10, 2)` means up to 10 total digits with 2 after the decimal point. **Exact** — no floating-point rounding error.
- **`REAL`** (4 bytes) / **`DOUBLE PRECISION`** (8 bytes) — floating-point. **Fast** but **inexact** — `0.1 + 0.2` famously isn't quite `0.3`.

**Rule of thumb:**

- **Money, prices, quantities, anything where exact accuracy matters** → `NUMERIC` / `DECIMAL`. Tiny rounding errors in price calculations turn into real bugs (and real lawsuits).
- **Scientific measurements, ratios, sizes where small floating-point error is irrelevant** → `REAL` or `DOUBLE PRECISION`. Floats are faster to compute on; if accuracy doesn't matter, the speed wins.

Why not always use `NUMERIC`? Because it's slower than float for arithmetic, and storage is variable. For 99% of backend work, the answer is: **use `NUMERIC` for money, float for everything numeric where speed matters more than the last decimal place.**

### Strings

This is one of the most-misunderstood areas. There are three text types:

- **`CHAR(n)`** — fixed length. If you store `"AB"` in a `CHAR(10)`, the DB pads it to 10 characters with spaces. Almost never what you want.
- **`VARCHAR(n)`** — variable length up to a max of `n`. `VARCHAR(255)` means up to 255 characters; storing `"AB"` stores `"AB"` (2 chars).
- **`TEXT`** — variable length, **no maximum** (in practice up to ~1 GB). Postgres treats it identically to `VARCHAR` under the hood with no length limit.

**The correct choice in Postgres is almost always `TEXT`.** Three reasons:

1. **The Postgres docs themselves recommend it.** There is no performance difference between `VARCHAR` and `TEXT` in Postgres. The implementation is the same.
2. **`VARCHAR(255)` is a MySQL convention.** It came from MySQL where 255 had storage implications. In Postgres, **the number 255 is meaningless** — people copy it without thinking, and someone reading the schema later assumes it has a reason and goes hunting for it.
3. **Future-proofing.** If `VARCHAR(255)` later turns out to be too short, you need a database migration to change it. With `TEXT`, no migration needed.

The only legitimate case for `CHAR(n)` is when the value really is fixed-length: country codes (`CHAR(2)` for `"US"`, `"IN"`), day-of-week codes, currency codes. Even then, `TEXT` works fine.

**If you want length limits, enforce them in your application layer or with a `CHECK` constraint** — they belong with your validation rules ([Part 6](./part-06-validation.md)), not as part of the column type.

### Boolean, date, time

- **`BOOLEAN`** — `TRUE` / `FALSE` / `NULL`.
- **`DATE`** — calendar date, no time.
- **`TIME`** — time of day, no date.
- **`TIMESTAMP`** — date + time, no timezone.
- **`TIMESTAMPTZ`** — date + time **with timezone**. **Use this for everything time-related.** Storing UTC and converting at the display layer is the only way to stay sane across regions and DST.
- **`INTERVAL`** — durations like `'7 days'` or `'2 hours 30 minutes'`.

### UUID

`UUID` is a native Postgres type — 16 bytes, indexed efficiently. Use `gen_random_uuid()` (built into Postgres 13+) to generate one as a default. UUIDs make great primary keys when you want non-enumerable IDs (`/users/01H8...` doesn't tell anyone how many users you have).

UUIDv4 (random) and UUIDv7 (time-sortable) are the two flavors. UUIDv7 has better index locality — prefer it if your tooling supports it.

### JSON and JSONB

Two JSON types, with a critical difference:

- **`JSON`** — stored as plain text. Fast to write, slow to query, no indexing on internal fields.
- **`JSONB`** — stored as a parsed binary representation. Slightly slower to write, much faster to query, supports indexing on internal fields (`->`, `->>`, `@>`, GIN indexes).

**Always use `JSONB`.** The only reason to use `JSON` is if you need to preserve exact whitespace and key ordering of the input — vanishingly rare.

### Arrays

Postgres supports arrays of any type: `INTEGER[]`, `TEXT[]`, `JSONB[]`. Useful for genuinely list-shaped data. For relationships, prefer a separate table with foreign keys — arrays don't get you the integrity guarantees of foreign keys.

### The rest

`INET` and `CIDR` for IP addresses, `MACADDR` for MAC addresses, `POINT` / `POLYGON` for geometry, `XML`, `BYTEA` for binary blobs. You'll occasionally need them; consult the docs when you do.

## ENUM types — controlled vocabularies

Many fields take one of a small fixed set of values: `status` is one of `'active' | 'completed' | 'archived'`; `role` is one of `'owner' | 'admin' | 'member'`. You can store these as `TEXT`, but Postgres has a better tool: **enum types**.

```sql
CREATE TYPE project_status AS ENUM ('active', 'completed', 'archived');
CREATE TYPE task_status    AS ENUM ('pending', 'in_progress', 'completed', 'cancelled');
CREATE TYPE member_role    AS ENUM ('owner', 'admin', 'member');
```

Then use the type as a column type:

```sql
status project_status NOT NULL DEFAULT 'active'
```

Why enums beat plain `TEXT` for this:

1. **Data integrity at the database level.** If your application tries to insert `'whatever'` into a `project_status` column, the DB rejects it. You can validate in application code too, but the DB is the last line of defense — no buggy script, ad-hoc query, or migration can sneak invalid values past it.

2. **Documentation.** The enum *is* the contract. A new team member opens the migration, sees `status project_status`, jumps to `CREATE TYPE project_status`, and instantly knows the allowed values. With `status TEXT`, they have to grep the application code (and hope no one missed a place) to find out what values are valid.

The second point is often more important than the first. Migrations are documentation that doesn't lie — if you encode the allowed values in the schema, future you and future teammates are grateful.

## Naming conventions

A few conventions you should adopt from day one and never deviate from:

- **Table names: plural, lowercase** — `users`, `projects`, `tasks`, not `User` or `Project`. Some teams prefer singular; either is fine, but pick one and stick with it.
- **Column names: `snake_case`, lowercase** — `created_at`, `full_name`, `password_hash`. Not `createdAt` or `fullName`.
- **Avoid Postgres's case-sensitivity trap.** Postgres folds unquoted identifiers to lowercase. If you write `CREATE TABLE Users (FullName text)`, Postgres stores it as `users(fullname)`. To preserve case you have to double-quote everything (`"Users"."FullName"`) — which is hideous in queries. Just use `snake_case` and move on.

These conventions are also why you'll see `BIGINT` instead of `BIGINT`, `TEXT` instead of `TEXT` — SQL keywords are conventionally uppercase, identifiers lowercase, makes scanning queries much easier.

## Constraints — the safety net

Constraints are rules the database enforces on every write. Get the right ones in place and most data corruption becomes impossible.

- **`NOT NULL`** — column cannot be null. **Apply this to >70% of columns by default**, omitting only where null is genuinely meaningful. A column that's nullable by accident invites bugs: a script with a bug forgets to set the field, the row goes in with `NULL`, and reads downstream silently break.
- **`UNIQUE`** — no two rows can share this value. The classic example is `email`.
- **`CHECK`** — arbitrary condition that must hold. `CHECK (priority BETWEEN 1 AND 5)`, `CHECK (total_cents >= 0)`, `CHECK (email LIKE '%@%')`.
- **`PRIMARY KEY`** — implicitly `NOT NULL` + `UNIQUE`, plus the table's canonical identifier (used for foreign-key references and auto-indexed).
- **`REFERENCES`** — foreign key (covered below).
- **`DEFAULT`** — value to use when none is supplied. Used heavily with `NOW()` for timestamps and with enum defaults like `'active'`.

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

Notice how much the schema *itself* tells you: which columns are mandatory, what values are allowed for `status` and `priority`, what happens when the parent project or assigned user is deleted, and where defaults kick in.

## Foreign keys and referential integrity

A foreign key says "this column points to a row in another table." Postgres won't let you insert a value that doesn't match an existing row in the referenced table — and won't let you delete a referenced row in a way that would break that promise.

```sql
project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE
```

Or, since `id` is the primary key, you can omit it:

```sql
project_id UUID NOT NULL REFERENCES projects ON DELETE CASCADE
```

The `ON DELETE` clause decides what happens when the *parent* row (the project) is deleted while a *child* row (this task) still references it. Four options:

| Option | Effect |
|---|---|
| `ON DELETE RESTRICT` | Refuse to delete the parent if any child references it. The delete fails with an error. |
| `ON DELETE CASCADE` | Delete all the children too. |
| `ON DELETE SET NULL` | Set the child's FK to `NULL` (requires the column to be nullable). |
| `ON DELETE SET DEFAULT` | Set the child's FK to its declared default. |

Pick deliberately:

- **`CASCADE`** for "the child only exists because of the parent": tasks belong to a project; project members belong to a project; order items belong to an order. Deleting the parent should clean up the children automatically.
- **`RESTRICT`** for "this is a real entity that shouldn't disappear without thought": if a user owns projects, refuse to delete them until someone explicitly handles the projects.
- **`SET NULL`** for "the relationship is optional and the child can outlive the parent without one": when a user is deleted, tasks they were assigned to become unassigned (`assigned_to = NULL`), but the tasks remain.

There's a subtle but important benefit to FK constraints: they also **reject inserts of nonsense**. Try to insert a task with `project_id = '...some random UUID...'` that doesn't match any project, and Postgres rejects it. No orphan rows. No silent corruption.

## Schema design — the relationship patterns you'll use

The bread-and-butter of relational design is three relationship patterns. We'll walk through them using a project-management schema (organizations, users, projects, tasks, project members) — same domain as the [Part 26 API design walkthrough](./part-26-openapi.md).

### One-to-one

When a user has *at most one* profile, you have a **one-to-one** relationship. Why split into two tables instead of putting profile fields on `users`?

- **Volatility.** The core `users` row (id, email, password hash) is touched rarely — sign-up, password reset. Profile data (bio, avatar URL, phone, social links, preferences) gets edited frequently, and the set of fields keeps growing as the product evolves. Splitting it keeps the high-traffic core table stable while the profile table can change without disrupting it.
- **Optional data.** A user can sign up without filling in a profile; profile rows are sparse, with most columns nullable.
- **Access patterns.** If most reads only need core user info, the smaller table is faster to scan.

The pattern: use the **parent's primary key as the child's primary key** — no extra `id` column needed. The FK *is* the PK.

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

A project has many tasks; a task belongs to one project. The "many" side carries a **foreign key** to the "one" side. This is the most common relationship in any backend.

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

Notice the deliberate `ON DELETE` choices: deleting a project cascades to its tasks; deleting a user is restricted (they own projects); deleting an assigned user nulls out the assignment but keeps the task.

### Many-to-many

A user can be in many projects; a project can have many users. **Neither side can hold the foreign key alone** — you can't store an array of user IDs on the project (you lose FK integrity, indexability, and the ability to attach data to the relationship).

The solution: a **linking table** (also called a join table or junction table). One row per pair.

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

- **Composite primary key** `PRIMARY KEY (project_id, user_id)`. The pair is what's unique — a user can't be in the same project twice. This *also* gives you `NOT NULL` and `UNIQUE` for free (the implicit constraints of a primary key).
- **The linking table can carry data about the relationship itself.** `role` belongs here, not in `users` or `projects` — it only has meaning *in the context of* a particular user being a member of a particular project.

When the relationship grows attributes — joined-at, invited-by, permissions — they go on the linking table.

## Migrations — versioning your schema

You don't go into production by opening a GUI and clicking "create table." You use **migrations** — versioned SQL files, applied in order, tracked in version control alongside your code.

A migration tool (`dbmate`, `golang-migrate`, Alembic, Flyway, Liquibase, Django migrations) walks a folder of files like:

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

`up` is what to apply; `down` is how to revert. The tool tracks which migrations have been applied in a table named `schema_migrations` (or similar) inside your database. When you run `dbmate up` (or the equivalent), it applies any migration whose version isn't yet in that tracking table.

**Why migrations?**

- **History.** Every schema change is a file in git. You can see who added a column, when, and why (commit message). Diff between any two points in time.
- **Reproducibility.** Spin up a new environment (CI, staging, a teammate's laptop), run all migrations, and you have an identical schema.
- **Rollback.** Something broke? Run the `down` for the last migration to revert. (In practice, "rolling forward" with a fix is more common than rolling back, but the option matters.)
- **Coordination.** No more "who ran which ALTER on prod?" Everything goes through the migration pipeline.

The tool typically offers `up`, `down`, `status` (which migrations are applied), and `new <name>` (create a new file with the right timestamp).

### Migration safety

Some migrations are dangerous. The ones that have caused major outages:

- **Adding a `NOT NULL` column with no default to a huge table** — Postgres rewrites the whole table, taking a strong lock for the duration. On a 1-billion-row table this can lock writes for hours. Workaround: add as nullable, deploy code that handles null, backfill in batches, then add `NOT NULL` and a default in a separate migration.
- **Renaming a column** — running app instances still query the old name, error out. Use the *expand-and-contract* pattern: add new column → dual-write → migrate readers → drop old column.
- **Changing a column type** — may rewrite the table; may lose data on cast.
- **Dropping an "unused" index** — and then a query you didn't know about gets slow. Verify with `pg_stat_user_indexes` before dropping.

**Best practices:**

- Check migrations into version control.
- Make every migration reversible (`down`). Document exceptions.
- Run migrations in CI/CD, not by hand.
- Keep schema backward-compatible during a deploy so old and new app code can briefly coexist.
- Don't ship schema changes on Friday afternoon.

## Seeding — test data for development

In production, real data flows in through real user actions. In development and CI, you need data to test against. **Seeding** is the practice of inserting test rows via a dedicated migration (or a separate script).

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

Two things to notice:

- The CTE (`WITH inserted_users AS (...)`) lets you grab IDs of rows you just inserted and use them in the next statement, all in one query.
- Keep seeds in a separate migration from schema changes so you can clearly tell what's structural and what's data.

For larger seed datasets, consider a separate seeding tool or script outside the migration system entirely — but the principle (test data is committed code, not manual setup) is the same.

## Querying — joins and embedding

A `LEFT JOIN` to embed related data, returned as an embedded JSON object — exactly what most "list users with their profile" endpoints want:

```sql
SELECT u.*,
       to_jsonb(up.*) AS profile
  FROM users u
  LEFT JOIN user_profiles up ON u.id = up.user_id
 ORDER BY u.created_at DESC;
```

Two craftsmanship notes:

- **`LEFT JOIN`, not `INNER JOIN`.** A user without a profile row should still appear in the list (with `profile = null`). `INNER JOIN` would silently drop those users.
- **`to_jsonb(up.*)`** converts a row into a JSONB object. Combined with embedding it as a single column, you get the joined data shaped exactly the way the API will return it — no row-shaping in the application layer.

For a single user lookup, add a `WHERE`:

```sql
SELECT u.*, to_jsonb(up.*) AS profile
  FROM users u
  LEFT JOIN user_profiles up ON u.id = up.user_id
 WHERE u.id = $1;
```

That `$1` is the next critical topic.

## Parameterized queries — and why string concatenation is dangerous

**Never build SQL by string-concatenating user input.** Ever.

```python
# CATASTROPHIC. Don't do this.
db.execute(f"SELECT * FROM users WHERE id = '{user_id}'")
```

If `user_id` is `"' OR 1=1 --"`, the resulting query is:

```sql
SELECT * FROM users WHERE id = '' OR 1=1 --'
```

— which returns every user. With a slightly more clever payload, the attacker can drop tables, exfiltrate data, or escalate privileges. This is **SQL injection**, and it's one of the oldest, simplest, and most damaging vulnerabilities in software.

The fix: **parameterized queries** (also called prepared statements). You write the query with placeholders; you pass the values separately; the database treats them as **data**, not as SQL.

```python
# Safe.
db.execute("SELECT * FROM users WHERE id = $1", [user_id])
```

Now if `user_id` is `"' OR 1=1 --"`, the database treats that entire string as the value to compare `id` against — not as SQL syntax. No injection possible.

Every database driver in every modern language supports parameterized queries:

- **Python** (`psycopg`): `cur.execute("SELECT ... WHERE id = %s", (user_id,))`
- **Node** (`pg`): `client.query("SELECT ... WHERE id = $1", [user_id])`
- **Go** (`database/sql`): `db.Query("SELECT ... WHERE id = $1", userId)`
- **Rust** (`sqlx`): `sqlx::query("SELECT ... WHERE id = $1").bind(user_id)`
- **ORMs** parameterize automatically when you use their query builder. Drop to raw SQL? Still parameterize.

**Rule:** every value coming from outside your application — request bodies, query strings, headers, file uploads, even other databases — gets passed as a parameter, not interpolated. There is no exception. There is no "but this value is safe." Just always parameterize.

## Pagination, sorting, filtering — at the database level

The API conventions for pagination, sorting, and filtering are covered in [Part 26](./part-26-openapi.md). On the database side:

```sql
SELECT u.*, to_jsonb(up.*) AS profile
  FROM users u
  LEFT JOIN user_profiles up ON u.id = up.user_id
 WHERE u.full_name ILIKE $1 || '%'              -- filter
 ORDER BY u.created_at DESC                     -- sort (with sane default)
 LIMIT $2 OFFSET $3;                            -- paginate
```

A few practical points:

- **`ILIKE`** is case-insensitive `LIKE`. `'jane%'` matches `'Jane Doe'` and `'JANE SMITH'`.
- **Always have a default `ORDER BY`** in list queries. Without one, row order is undefined and can change between runs (Postgres makes no promises).
- **`OFFSET` is page-1-zero-indexed.** Backend page=1 → DB `OFFSET 0`; page=2 → `OFFSET limit`. Convert at the edge.
- **Allowlist sort columns.** Don't pipe an arbitrary `sort_by` from the URL into `ORDER BY` — it's a different injection risk and lets clients trigger expensive sorts on unindexed columns. Map the request's `sort_by` to a fixed set of approved column names in code.

For very large tables, `OFFSET` becomes slow (Postgres scans skipped rows). Switch to **cursor pagination**: `WHERE id > $last_id ORDER BY id LIMIT N`. Constant-time at any size, but doesn't support arbitrary page jumps.

## Triggers — automate `updated_at` (and similar)

Every row has `created_at` and `updated_at`. `created_at` is easy — set it once with `DEFAULT NOW()`. But `updated_at` should change on every modification, and remembering to set it manually in every `UPDATE` statement is a recipe for stale timestamps.

The Postgres-native solution: a **trigger**. Triggers run a function automatically when a specified event happens to a specified table.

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

After this, any `UPDATE` on those tables — from the application, from a script, from a manual SQL statement — automatically refreshes `updated_at`. You can never forget.

Triggers can do much more (audit logging, denormalized counter maintenance, enforcing complex invariants). The downside is that logic in triggers is invisible from the application — debug at 2 AM and you'll wish it was in code, not in the database. **Use triggers for genuinely cross-cutting database concerns** (timestamps, audit trails) and keep business logic in your service layer.

## Indexes — the most important performance topic

A database index is a separate data structure (typically a B-tree) that lets the database find rows by a column value without scanning the entire table.

### The mental model

Imagine a 500-page book. To find chapter 4, you don't flip every page. You go to the index at the back, see "Chapter 4 — page 54," and jump straight there. The index is a small, sequentially-organized lookup table: chapter → page number.

A database index is the same:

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

### When to add an index — three triggers

A column is a candidate for an index if it appears in:

1. **`WHERE` clauses** — `WHERE email = $1`, `WHERE status = 'pending'`.
2. **`JOIN` conditions** — `ON tasks.project_id = projects.id`.
3. **`ORDER BY` clauses** — `ORDER BY created_at DESC`.

Two automatic indexes you get for free:

- **Primary keys are auto-indexed.** Postgres creates the index when you declare `PRIMARY KEY`.
- **`UNIQUE` constraints are auto-indexed** (the index is what enforces uniqueness).

**Foreign keys are NOT auto-indexed in Postgres.** This is a famous footgun: the parent table's PK is indexed, but the child's FK isn't. Joins from child to parent are fast; joins from parent to child are slow until you add the index. **Always index your foreign keys.**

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

A compound index `(a, b, c)` works for queries on `a`, on `(a, b)`, on `(a, b, c)`. It does **not** efficiently serve queries on `b` alone, on `c` alone, or on `(b, c)` — the index is sorted by `a` first.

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

Indexes are not free:

- **Every `INSERT`, `UPDATE`, and `DELETE` updates every relevant index.** Ten indexes on a table means each write touches eleven structures (the table + ten indexes).
- **Indexes consume disk and memory.** A heavy index can be larger than the table it indexes.
- **Bad indexes don't help and still cost.** A rarely-used index is pure overhead.

So: **don't index every column "just in case."** Index what your real queries need. Use `EXPLAIN ANALYZE` (below) to verify the planner is using the indexes you expect. If a query is slow, add an index. If a write is slow, see if you have indexes that aren't pulling their weight (`pg_stat_user_indexes`).

A reasonable starting policy: **index every foreign key, every `UNIQUE` constraint (already auto), every column you frequently filter or sort by, and the columns that participate in your default `ORDER BY`.** Add more as queries warrant.

## Query optimization — `EXPLAIN ANALYZE`

When a query is slow, the answer almost always starts with `EXPLAIN ANALYZE`:

```sql
EXPLAIN ANALYZE
SELECT u.name, COUNT(o.id) AS order_count
  FROM users u
  LEFT JOIN orders o ON o.user_id = u.id
 WHERE u.created_at > '2026-01-01'
 GROUP BY u.id, u.name;
```

The output shows the query plan: which indexes were used, how many rows were scanned at each step, how long each step took. Reading it well is a learnable skill — the highest-leverage one in this whole chapter.

### Common slow-query patterns

- **Missing index on a `WHERE` column** → sequential scan on millions of rows. Fix: add the index.
- **N+1 queries** — 1 query for the parent rows, then 1 query each for their children. See below.
- **Unbounded `LIMIT`** — page sizes of 100,000 are rarely intentional. Cap them.
- **`OR` over multiple columns** — the planner often can't combine indexes well; rewrite as `UNION` if needed.
- **`SELECT *`** when you need 3 columns — wastes bandwidth and prevents index-only scans.
- **Function in `WHERE`** — `WHERE LOWER(email) = 'foo'` won't use an index on `email`. Either index `LOWER(email)` (expression index) or store the normalized value.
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

"More connections = more performance" is wrong. Past a point — Postgres struggles past ~100 active — more connections add lock contention, context switching, and memory pressure. Starting point: `(cores × 2) + spindles`. Then measure.

### PgBouncer — the external pool

For Postgres at any real scale, run **PgBouncer** between your apps and the database. Each app instance opens cheap connections to PgBouncer; PgBouncer multiplexes them onto a small pool of expensive Postgres connections. Essential when you have many app instances (containers, serverless functions).

## Transactions and ACID

A **transaction** groups multiple statements so they succeed or fail together.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

Without atomicity, you might deduct from account 1, crash, and lose the credit to account 2. With it, the database guarantees either both happen or neither does.

**ACID** defines the four guarantees of a trustworthy transaction:

- **Atomicity** — all or nothing.
- **Consistency** — every transaction takes the DB from one valid state to another. Constraints and triggers hold.
- **Isolation** — concurrent transactions don't interfere; the result is as if they ran one at a time. The strictness is tunable via the *isolation level* (below).
- **Durability** — committed data survives crashes.

Classic relational databases (PostgreSQL, MySQL with InnoDB) are ACID. Most NoSQL is weaker by default; MongoDB became ACID for multi-document transactions in 4.0 (2018). Cassandra is famously eventually consistent with tunable per-query consistency.

### Isolation levels

| Level                    | Dirty reads | Non-repeatable reads | Phantom reads |
|--------------------------|-------------|----------------------|---------------|
| Read Uncommitted         | possible    | possible             | possible      |
| Read Committed (default) | prevented   | possible             | possible      |
| Repeatable Read          | prevented   | prevented            | possible      |
| Serializable             | prevented   | prevented            | prevented     |

Higher isolation = more correctness, more contention (locks, retries). Defaults are fine for most workloads. Crank up to `Serializable` only when you have a specific anomaly to prevent.

### Optimistic vs pessimistic locking

For "two users editing the same record at once":

- **Pessimistic**: lock when reading (`SELECT ... FOR UPDATE`). Others wait. Safe but causes contention and deadlocks.
- **Optimistic**: don't lock. Add a `version` column. On update, check `WHERE version = X`. If someone else updated first, your `UPDATE` affects 0 rows — surface a conflict (HTTP 409) and let the user retry.

```sql
UPDATE orders
   SET status = 'shipped', version = version + 1
 WHERE id = 42 AND version = 7;
```

If someone bumped to version 8 first, the `UPDATE` matches 0 rows — surface `409 Conflict`. Optimistic is the default for most modern apps; reach for pessimistic only on hot, contended rows (counters, balances) where retries spin.

## CAP theorem (background for distributed databases)

Eric Brewer (2000), formalized by Gilbert & Lynch (2002): **a distributed data store cannot simultaneously provide all three** of:

- **Consistency** (every read sees the latest write — different from ACID's "C"),
- **Availability** (every request gets a non-error response),
- **Partition tolerance** (continues despite network partitions).

Partitions *will* happen, so distributed systems choose:

- **CP** — when partitioned, refuse some requests rather than serve stale data. (HBase, MongoDB default, Spanner.)
- **AP** — when partitioned, keep serving but possibly stale; reconcile later. (Cassandra, DynamoDB default, Riak.)

**PACELC** extends CAP: "Else, when there's no partition, what do you trade between Latency and Consistency?" Most systems live on a spectrum with knobs you tune per query.

When you pick a distributed datastore, understand its trade-off. A bank's database returning a stale balance during a partition is a feature *only if* the application can handle it.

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

**Cons:** easy to write N+1 queries by accident; hidden complexity (`.save()` may issue surprising sequences); awkward for complex analytical queries; performance overhead.

**When to lean on it:** standard CRUD, schema-aware code, cross-cutting concerns (soft delete, auditing, multi-tenancy filters).

**When to drop to SQL:** complex reports / analytics, bulk operations on millions of rows, multi-join / window functions / CTEs, performance-critical hot paths.

Good ORMs let you mix.

### Active Record vs Data Mapper

- **Active Record** (Django ORM, Rails ActiveRecord): models contain data and persistence (`user.save()`).
- **Data Mapper** (SQLAlchemy): models are pure data; a separate session handles persistence (`session.add(user); session.commit()`).

Active Record is faster to learn; Data Mapper scales better as the domain grows complex.

## A pre-deploy checklist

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

## Exercises

1. Design a schema for a small e-commerce app: users, products, orders, order items, addresses. Specify primary keys, foreign keys with the right `ON DELETE`, NOT NULL constraints, CHECK constraints, and at least three indexes. For each design choice, justify it in one sentence.

2. A `users` table with 100 million rows; the query `SELECT * FROM users WHERE LOWER(email) = LOWER('aanya@example.com')` takes 8 seconds. Diagnose why. Propose two fixes (one with an expression index, one with a normalized stored value), and the trade-offs of each.

3. Add a `tier` column defaulting to `'free'` to a 1-billion-row table. Outline a multi-step plan that doesn't lock the table for hours. (Hint: add nullable, deploy code that handles null, backfill in batches, add `NOT NULL` and the default in a follow-up migration.)

4. Write the migration for the project-management schema (users + user_profiles + projects + tasks + project_members) from scratch. Include the enum types, all constraints, and the indexes. Then write the corresponding `down` migration that fully reverses it.

5. A junior engineer writes `db.execute(f"SELECT * FROM users WHERE name = '{name}'")` because "the parameterized syntax is annoying." Explain in concrete terms what could go wrong, and rewrite it correctly using your favorite language's driver.

When ready, continue to [Part 11: Business Logic Layer](./part-11-business-logic.md).
