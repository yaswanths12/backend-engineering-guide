# Part 4: Serialization and Deserialization

Client and server communicate over HTTP — that part is covered. The question one level deeper:

> When the client sends data and the server reads it (and vice versa), **how do the two sides actually make sense of the data?**

---

## Why it's a real problem

Say the client is a JavaScript app and the server is Rust:

```js
{ name: "some string" }
```

JavaScript is dynamic and untyped. Rust is statically typed and compiled. **Their data types are completely different.** A JS object is not a Rust struct. They don't share memory layouts, encodings, or even what "string" means at the byte level.

How does data created in one runtime travel over the internet, reach a machine running a different runtime, and get understood well enough to run business logic — then send a response back that the client can render?

### A quick OSI note

Both client and server have an **application layer** at the top and a **physical layer** at the bottom, with several layers in between. Data starts at the top of one stack, walks down through every layer (getting wrapped, fragmented, encoded), travels over the wire, and walks back up on the other side.

We care about exactly one of those layers: **the application layer at the top**. The rest is the network's problem.

---

## The solution: a common standard

Pick a neutral format that doesn't belong to either runtime. Both sides agree to use it:

```
JS app                                                Rust server
  │                                                       │
  │   1. JS object  →  convert to common format           │
  │                                                       │
  │  ─────────────  send over the wire  ─────────────►   │
  │                                                       │
  │                       2. read common format  →  Rust struct
  │                       3. run business logic
  │                       4. Rust struct  →  convert to common format
  │                                                       │
  │  ◄─────────────  send over the wire  ─────────────   │
  │                                                       │
  │   5. read common format  →  JS object                 │
  │   6. render in the UI                                 │
```

> **Going *out* is serialization; coming back *in* is deserialization.** Converting data to and from a common format so it's understandable across languages and environments — whether that data is being **transmitted** over a network or **stored** to disk.

---

## Categories of serialization formats

Two buckets:

- **Text-based** — human-readable when you inspect the bytes. **JSON**, **YAML**, **XML**. JSON is the dominant choice for HTTP request/response bodies. YAML and XML are common for config files rather than over-the-wire HTTP.
- **Binary** — compact, fast, not human-readable. **Protobuf** is the most popular; **Avro**, **MessagePack** also exist. Usually paired with gRPC or message brokers, not REST.

**For HTTP between web clients and servers, JSON is used roughly 80% of the time.**

---

## JSON

**JSON** stands for JavaScript Object Notation. The name comes from the syntax — it looks like a JavaScript object literal — but it isn't tied to JavaScript. You'll find it in HTTP request/response bodies, configuration files, log files, and almost any place a system needs structured human-readable data.

Two reasons it dominates:

- **Human-readable.** Open a JSON file in any editor and understand it.
- **Universal types.** Every value type maps cleanly to something every language already has.

### Rules

- Starts with `{` … `}` (or `[` … `]` for a top-level array).
- All **keys are strings, in double quotes**. No number or other type as a key.
- A **value** can be: `string`, `number`, `boolean`, `null`, `array`, or `object`.
- Objects nest arbitrarily — a value can itself be a full object following the same rules.

```json
{
  "id": 42,
  "name": "Aanya Sharma",
  "active": true,
  "tags": ["admin", "beta"],
  "address": {
    "country": "India",
    "phone": 9876543210
  }
}
```

Top-level `{ }`, every key in double quotes, mixed value types (number, string, boolean, array, nested object), and the nested `address` object follows the exact same rules as the outer one.

---

## End-to-end demo

`POST /api/books` — client creates a book, server returns the updated list.

**Request body** the client sends:

```json
{
  "id": 1,
  "title": "The Pragmatic Programmer",
  "author": "Andy Hunt"
}
```

Client wrote a JS object → HTTP client serialized it into JSON text → put it in the request body.

**Response body** the server returns:

```json
{
  "data": [
    { "id": 1, "title": "The Pragmatic Programmer", "author": "Andy Hunt" },
    { "id": 2, "title": "Designing Data-Intensive Applications", "author": "Martin Kleppmann" }
  ]
}
```

Server deserialized the request, ran business logic, serialized the result back to JSON → client deserializes and renders in the UI.

---

## The mental model

JSON gets wrapped into TCP segments, IP packets, ethernet frames, and eventually 0s and 1s on copper or optical fiber. All of that happens. **None of it is your concern as a backend engineer.**

```
[ client app ]                              [ server app ]
       │                                          │
       │  JSON  ───►  (network magic)  ───►  JSON │
       │                                          │
       │  JSON  ◄───  (network magic)  ◄───  JSON │
```

> **Your responsibility ends at the application layer — JSON in, JSON out.** Everything below is somebody else's problem.

---

## Exercises

**1. JS object → JSON** — A frontend developer hands you `{ user: { id: 7, name: "Aanya", isAdmin: true, roles: ["editor", "reviewer"] } }`. Write the exact JSON the HTTP client will send and identify each value's type.

**2. Why not send JS objects directly?** — Your colleague asks "since both sides understand JS, why not just send JS objects directly?" Answer in two to three sentences using the language-agnosticism argument from this part.

**3. The one layer that matters** — Without looking it up, name the single OSI layer you actually care about as a backend engineer when working on JSON request/response bodies, and explain in one line why everything below it is "not your problem."

When you're ready, head to [Part 5: Authentication and Authorization](./part-05-auth.md).
