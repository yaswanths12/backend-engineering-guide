# Part 14: Search with Elasticsearch

## A story from 2005

You're a backend engineer at an e-commerce startup. The catalog has 5,000 products. Search is one line:

```sql
SELECT * FROM products
WHERE name ILIKE '%laptop%' OR description ILIKE '%laptop%';
```

Fifty milliseconds. Everyone's happy.

Two years later the catalog has millions of products. The same query takes 30 seconds. Three new asks land:

- Make it **faster**.
- Make it **smarter** — "laptop" should rank a MacBook Pro above a laptop bag.
- Make it **forgiving** — "laptpp" should still find laptops.

`ILIKE` is not the right tool. You need a **search engine**.

---

## Why `LIKE` fails at scale

Two fatal flaws:

1. **It scans everything.** `WHERE name LIKE '%phone%'` can't use a B-tree index (the leading wildcard defeats it) — Postgres does a sequential scan and character-by-character match on every row.
2. **It has no sense of relevance.** Matches are returned in any order. "Best match first" isn't a concept the database understands.

---

## The inverted index

Instead of scanning each document for a word, build a lookup from each word to the documents it appears in:

```
doc 1: "the quick brown fox"
doc 2: "the lazy dog"
doc 3: "the quick dog"
```

Inverted:

```
the    → [1, 2, 3]
quick  → [1, 3]
brown  → [1]
fox    → [1]
lazy   → [2]
dog    → [2, 3]
```

To find documents with both "quick" and "dog": look up each term, intersect sorted lists → `[3]`. A few hash lookups and set intersections replace scanning every document. Adding a million more documents barely moves the lookup cost.

The index also stores term positions (phrase queries), frequencies (relevance scoring), and per-field info.

### Apache Lucene

**Apache Lucene** is the Java library implementing this approach — the foundation of open-source search for 25 years. **Elasticsearch** (and its Apache-licensed fork, **OpenSearch**) wrap Lucene with clustering, replication, a REST/JSON API, and tooling. Postgres's built-in full-text search uses the same approach (GIN indexes on `tsvector`).

### Benchmark (50,000 review documents)

| Query               | Postgres `ILIKE '%laptop%'` | Elasticsearch `match` |
|---------------------|-----------------------------|-----------------------|
| "laptop"            | ~3–4 seconds                | ~1 second             |
| Repeat (warm cache) | ~7 seconds                  | ~500 ms               |

The gap widens as the corpus grows.

---

## Relevance: BM25

When multiple documents match, Elasticsearch ranks them using **BM25**. The score considers:

- **Term frequency (TF)** — how often the query term appears in the document.
- **Inverse document frequency (IDF)** — how rare the term is across the corpus. "the" contributes little; "elasticsearch" contributes a lot.
- **Field length norm** — a term in a 4-word title matters more than the same term in a 10,000-word body.
- **Field boosting** — you weight fields: `fields: ["title^3", "description^2", "body"]`.

> A document scores higher when it contains more occurrences of rare query terms in shorter, relevant fields.

Treat BM25 and its parameters as knobs you turn when results don't feel right. Becoming a BM25 expert isn't required.

---

## How Elasticsearch works under the hood

### Analyzers: text → terms

Documents and queries both flow through an **analyzer** before indexing or matching:

1. **Character filters** — strip HTML, replace characters.
2. **Tokenizer** — split into tokens.
3. **Token filters** — lowercase, remove stop words, stem, expand synonyms.

`"The Quick Brown Foxes"` → `[quick, brown, fox]`. The same analyzer runs at index and query time, so `"foxes"` in a document matches the query `"fox"`.

Common analyzers:

- **Standard** — generic, multilingual default.
- **English** (and other language analyzers) — language-specific stemming and stop words.
- **Keyword** — no analysis; one token. Used for IDs, tags, enum-like fields, and exact match.
- **Edge n-gram** — generates prefixes `hel`, `hell`, `hello` for fast type-ahead.

A common pattern: one field, two analyzers via subfields — `name` (analyzed for search) and `name.keyword` (unanalyzed for exact match, sort, and aggregation).

### Segments

Each index is made of **segments** — immutable on-disk inverted indexes. Writes go to a memory buffer, then flush as new segments. **Merges** combine small segments in the background. A delete is a tombstone, not an in-place edit (disk is only reclaimed on merge). Bulk indexing is dramatically faster than one-doc-at-a-time.

### Shards and replicas

An index is split into **shards** — each a self-contained inverted index. Documents route by hashing the ID. A search hits all shards in parallel; partial results merge.

```
Index "products"   →   shard 0 (node A)
                       shard 1 (node B)
                       shard 2 (node C)
```

Each shard has **replicas** for redundancy and read scaling. Node failure → replicas promote, cluster keeps serving:

```
shard 0: primary on A, replica on B
shard 1: primary on B, replica on C
shard 2: primary on C, replica on A
```

> **Primary shard count is fixed at index creation** — changing it requires a full reindex. For most small apps: 1 primary, 1 replica is fine. Aim for 10–50 GB per shard.

---

## When to reach for Elasticsearch

| Situation | Start with |
|---|---|
| Modest corpus, search is a feature not the product | **Postgres FTS** (`tsvector`, `tsquery`, GIN indexes) |
| Large corpus, search is core UX, you need fuzzy matching / aggregations / faceting | **Elasticsearch** |
| Already running ELK for logs | **Elasticsearch** — the cluster is already there |
| Sub-second response over hundreds of millions of docs | **Elasticsearch** |
| Vector search alongside keyword search | Elasticsearch (8.x) or **OpenSearch** |

Master your relational database first. Elasticsearch is a tool you reach for when the workload matches.

### ELK / OpenSearch stack

The **ELK stack** — **Elasticsearch + Logstash + Kibana** (with Beats for lightweight shippers) — powers a large portion of the world's log and observability infrastructure. If your company already runs ELK for logs, using Elasticsearch for product search too is often the pragmatic choice. More in [Part 17: Observability](./part-17-observability.md).

---

## Common use cases

- **Type-ahead / autocomplete** — edge n-gram analyzers or the `completion` suggester (a finite-state machine optimized for prefixes).
- **Full-text search** — blog posts, products, social content, documentation.
- **Typo-tolerant search** — "treding topics" still returns results for "trending topics."
- **Log analytics** — the ELK use case.
- **Faceted search** — "Brand: Apple (24), Samsung (18) | Color: Black (40)..." Each facet is an aggregation.
- **Geo search** — "restaurants within 1 km, sorted by distance." First-class geo types.
- **Recommendations / similarity** — "more like this"; vector search for ML embeddings.

---

## Indexing documents

Documents are JSON. They live in **indices** (think tables) with a **mapping** (schema, more flexible).

```json
PUT /products
{
  "mappings": {
    "properties": {
      "id":         { "type": "keyword" },
      "name":       { "type": "text", "analyzer": "english",
                      "fields": { "keyword": { "type": "keyword" } } },
      "description":{ "type": "text", "analyzer": "english" },
      "price":      { "type": "double" },
      "category":   { "type": "keyword" },
      "tags":       { "type": "keyword" },
      "in_stock":   { "type": "boolean" },
      "created_at": { "type": "date" },
      "location":   { "type": "geo_point" }
    }
  }
}
```

`keyword` for filter/aggregate fields (exact match); `text` for full-text search (analyzed). `name.keyword` lets you both search *and* sort/aggregate on the same data.

```python
from elasticsearch import Elasticsearch
es = Elasticsearch("http://localhost:9200")

es.index(index="products", id="42", document={
    "id": "42",
    "name": "Wireless Headphones",
    "description": "Noise-cancelling Bluetooth headphones with 30-hour battery life",
    "price": 199.99,
    "category": "audio",
    "tags": ["bluetooth", "wireless", "noise-cancelling"],
    "in_stock": True,
    "created_at": "2026-01-15T10:00:00Z",
    "location": {"lat": 37.7749, "lon": -122.4194}
})
```

> **Always bulk when you can.** Per-doc HTTP overhead is enormous; bulk is easily 10–100× faster:

```python
from elasticsearch.helpers import bulk

actions = [
    {"_index": "products", "_id": p["id"], "_source": p}
    for p in product_batch
]
bulk(es, actions, chunk_size=1000)
```

---

## Basic search

```python
# Match (full-text, analyzed)
es.search(index="products", query={
    "match": {"description": "wireless bluetooth"}
})

# Term (exact match on keyword)
es.search(index="products", query={
    "term": {"category": "audio"}
})

# Bool — combining clauses
es.search(index="products", query={
    "bool": {
        "must":     [{"match": {"description": "headphones"}}],
        "filter":   [{"term": {"in_stock": True}},
                     {"range": {"price": {"lte": 250}}}],
        "should":   [{"term": {"tags": "wireless"}}],
        "must_not": [{"term": {"category": "accessories"}}]
    }
})
```

- `must` — required, contributes to score.
- `filter` — required, **no score** (cached, fast).
- `should` — optional, boosts score.
- `must_not` — required absence.

> **Use `filter` for yes/no conditions** (in stock, category, date range). Faster than `must` — no scoring, uses cached bitsets.

---

## Relevance scoring and boosting

Per-field boost in a multi-match:

```python
es.search(index="products", query={
    "multi_match": {
        "query": "wireless headphones",
        "fields": ["name^3", "description"]   # name is 3× weighted
    }
})
```

`function_score` blends BM25 with custom signals (popularity, recency, business rules):

```python
es.search(index="products", query={
    "function_score": {
        "query": {"match": {"description": "headphones"}},
        "functions": [
            {"field_value_factor": {"field": "popularity", "modifier": "log1p"}},
            {"gauss": {"created_at": {"origin": "now", "scale": "30d"}}}
        ],
        "score_mode": "sum"
    }
})
```

`gauss` favors newer docs; `field_value_factor` blends in a popularity signal.

---

## Filtering, sorting, pagination

```python
es.search(index="products", body={
    "query": {
        "bool": {
            "must":   [{"match": {"description": "headphones"}}],
            "filter": [{"term": {"in_stock": True}},
                       {"range": {"price": {"gte": 50, "lte": 300}}}]
        }
    },
    "sort": [{"price": "asc"}],
    "from": 0,
    "size": 20
})
```

### Pagination warning

`from` + `size` degrades sharply at depth — returning rows 10,000–10,020 requires collecting and ranking the top 10,020 from every shard. ES forbids `from + size > 10000` by default.

For deep pagination:

- **`search_after`** — ID-based cursor, stateless. Recommended for user-facing paging.
- **Scroll API** — stateful snapshot. Only for batch exports.
- **Point-in-time (PIT) + `search_after`** — the modern, preferred approach for consistent pagination over changing data.

---

## Aggregations

```python
es.search(index="products", size=0, aggs={
    "by_category": {
        "terms": {"field": "category", "size": 10},
        "aggs": {
            "avg_price": {"avg": {"field": "price"}}
        }
    },
    "price_histogram": {
        "histogram": {"field": "price", "interval": 100}
    }
})
```

`size: 0` skips returning documents. A `terms` aggregation on user IDs or URLs can blow up memory — easy to over-cardinalize.

---

## Fuzzy and partial matching

```python
es.search(index="products", query={
    "match": {"name": {"query": "ifone", "fuzziness": "AUTO"}}
})
```

Levenshtein-based. `AUTO` allows up to 1 edit for short words, 2 for longer. Each query term expands into all variants within edit distance — useful but expensive. For prefix type-ahead, prefer **edge n-gram indexing** — pay the cost once at index time.

---

## Kibana

Open-source UI (OpenSearch Dashboards in the fork):

- **Discover** — explore documents.
- **Dashboards** — visualizations.
- **Dev Tools / Console** — REPL for raw queries; indispensable during development.
- **Stack Management** — index templates, mappings, ILM policies, security.

---

## Best practices

- **Use explicit field mappings.** ES can infer, but it gets it wrong (digits → `long`, weird date → `text`). Always define for production.
- **Plan shard count up front.** Estimate growth: docs and storage in 6 months, 1 year, 3 years. Aim for 10–50 GB per shard.
- **Batch indexing.** Use the bulk API. 1,000–5,000 docs (or 5–15 MB per batch) is typical.
- **Avoid leading wildcards.** `name:*phone*` scans every term in the index. Use n-grams at index time for substring matching.
- **`keyword` for filters/aggregations; `text` for searches.** Most fields you care about will be both.
- **Don't use ES as your primary database.** No joins, no transactions, soft-real-time consistency (writes searchable only after the next refresh, default 1 s). Source of truth stays in your DB; ES is a derived index.
- **Reindex when the mapping changes.** Create a new index, copy via `_reindex`, atomically swap an alias. **Always index against an alias, not a concrete index name.**

  ```
  products-v1   ←   alias: "products"
  [reindex into v2]
  products-v2
  [switch alias atomically]
  products-v2   ←   alias: "products"
  ```

- **Use Index Lifecycle Management** for time-series data — roll over indices, move old ones to cheaper warm/cold tiers, delete after retention.
- **Set realistic refresh intervals.** Default 1 s. For high-throughput log ingestion, raise to 30 s+. For user-facing search where the user must see their own writes, use `?refresh=wait_for` on those writes.

---

## Common mistakes

- **Indexing one doc at a time.** Always bulk.
- **Wrong field type.** Phone number as `long` loses leading zeros. UUID as `text` does many token lookups.
- **`from` + `size` for deep pagination.** Use `search_after` or PIT.
- **Sorting by date by default.** Kills relevance ranking. Sort by `_score` for search; sort by date only when the user asked.
- **Using ES as your database.** Joins, transactions, atomicity aren't its job. Mirror from a real DB.
- **One giant shard / many tiny shards.** > 50 GB shards are hard to relocate; hundreds of tiny shards waste cluster overhead.
- **Forgetting aliases.** You'll regret it on the first reindex.
- **Open clusters on the public internet.** Always use auth, TLS, and a firewall/VPC.
- **Variable schemas in one index.** A `logs` index where every service writes different fields → mapping explosion. Split by source or use a strict mapping with a `tags` keyword array.
- **Not monitoring cluster health.** Yellow/red status, JVM heap, shard balance — set alerts.

---

## Exercises

**1. Mapping design** — Sketch a mapping for a catalog with `name`, `description`, `category`, `price`, `tags`. Justify each type and analyzer choice. Where do you put a sub-field, and why?

**2. Zero-results debug** — A user types "hedphones" and gets zero results from a `match` query. Walk through three fixes (fuzzy matching, edge n-grams, type-ahead). Trade-offs of each: index size, query speed, false positives?

**3. Latency investigation** — Latency creeps from 50 ms to 2 s after 6 months. List five things you'd investigate in order, and the command or metric you'd check for each.

**4. Postgres vs ES decision** — Your team needs a search bar over 200,000 products. Make the call between Postgres FTS and Elasticsearch. What criteria drive the decision, and what does the migration path look like if you outgrow your first choice?

When you're ready, continue to [Part 15: Error Handling](./part-15-error-handling.md).
