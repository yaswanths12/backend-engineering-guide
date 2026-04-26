# Part 4: Serialization and Deserialization

## The setup

Picture the familiar client-server diagram. On the left, a client — a browser running a JavaScript app (React, Angular, Vue, doesn't matter). On the right, a server — running on `localhost` during development, or somewhere in AWS / GCP / Azure in production. They communicate over the network: HTTP, gRPC, WebSocket — different options for different needs. We're sticking with HTTP/REST in this series, since it's still the most common form of client-server communication.

The client makes an HTTP request — method, URL, headers, request body — and the server responds. We've already covered all of that.

The interesting question is *one level deeper*:

> When the client sends data and the server reads it (and vice versa), **how do the two sides actually make sense of the data?**

## Why it's a real problem

Concretely. Say the client is a JavaScript app and the server is built in Rust. The client wants to send:

```js
{ name: "some string" }
```

JavaScript is dynamic, untyped, never compiled. Rust is strict, statically typed, compiled. **Their data types are completely different.** A JS object is not a Rust struct. They don't share memory layouts, encodings, or even what "string" means at the byte level.

So how does data created in one runtime travel over the internet, reach a machine running a totally different runtime, and get understood well enough that the server can run business logic on it — and then send a response back that the client can render?

### A quick OSI nod

You don't need to master the OSI model — going deep into IP packets, data frames, ethernet, voltage signals on optical fiber is out of scope here. But it helps to know there *is* a stack. Both client and server have an **application layer** at the top and a **physical layer** at the bottom, with several layers in between. Data starts at the top of one stack, walks down through every layer (getting wrapped, fragmented, encoded), travels over the wire, and walks back up through every layer on the other side.

We care about exactly one of those layers: the **application layer** at the top. The rest is the network's problem.

## Imagine you had to solve it

Imagine you were handed this problem from scratch. Two machines, in different places, connected over the internet, written in different languages. You have to design a way for them to exchange data so that **either side can parse what the other sends, regardless of what language it's written in**.

The obvious answer: **pick a common standard**. Some neutral format that doesn't belong to either runtime. Both sides agree to use it. The flow becomes:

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

That's it. **Going *out* is serialization; coming back *in* is deserialization.** A single sentence:

> Serialization and deserialization are converting data to and from a common format so it's understandable across languages and environments — whether that data is being **transmitted** over a network or **stored** to disk.

## A pragmatic note

Backend is enormous. There are hundreds of technologies covering every concept, and you can't learn them all up front. Throughout this series we pick whichever option is most-used in the industry — once you have the concept and one implementation, the rest are easy to pick up later.

So: HTTP for transport. Postgres for the database (later). And for serialization — JSON.

## Categories of serialization formats

Two big buckets:

- **Text-based** — human-readable when you `cat` the bytes. **JSON**, **YAML**, **XML**. JSON is the dominant choice for HTTP request/response bodies. YAML and XML are common too but more often for config files than over-the-wire HTTP.
- **Binary** — compact, fast, not human-readable. **Protobuf** is the most popular; **Avro**, **MessagePack** also exist. Usually paired with gRPC or message brokers, not REST.

For HTTP between web clients and servers, **JSON is used roughly 80% of the time**. We'll focus there for the rest of this part.

## JSON

JSON stands for **JavaScript Object Notation**. The name comes from the syntax — it looks like a JavaScript object literal — but it isn't tied to JavaScript. You'll find JSON in HTTP request/response bodies, configuration files, log files, and almost any place a system needs to write structured data in a human-readable form.

Two things make it stick:

- **Human-readable.** You can open a JSON file in any editor and understand it.
- **Fundamental types.** Every type maps cleanly to something every language already has.

### The rules

A JSON document is small to specify:

- It starts with `{` and ends with `}` (or `[` … `]` for an array at the top).
- All **keys are strings, in double quotes**. You can't use a number or any other type as a key.
- A **value** can be one of: a `string`, a `number`, a `boolean`, `null`, an `array`, or another `object`.
- Objects can be nested arbitrarily — a value can itself be a full object with its own keys and values, following the same rules.

A typical example:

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

Notice: top-level `{ … }`, every key in double quotes, mixed value types (number, string, boolean, array, nested object), and the nested `address` object follows the exact same rules as the outer one.

That's pretty much the whole spec.

## A demo

Take the same `POST /api/books` request from the routing video and look at it through the serialization lens.

**Request body** the client sends:

```json
{
  "id": 1,
  "title": "The Pragmatic Programmer",
  "author": "Andy Hunt"
}
```

JSON: opening `{`, every key in double quotes, values are a number and two strings. The client wrote a JS object, the HTTP client serialized it into this JSON text, and put it in the request body.

**Response body** the server returns:

```json
{
  "data": [
    { "id": 1, "title": "The Pragmatic Programmer", "author": "Andy Hunt" },
    { "id": 2, "title": "Designing Data-Intensive Applications", "author": "Martin Kleppmann" }
  ]
}
```

Same rules: outer `{ … }`, one key (`"data"`), value is an array of objects, each object follows the same JSON rules. The client receives this text, deserializes it back into a JS object, and renders it in the UI.

## The mental model for a backend engineer

This is the most important takeaway of the entire video.

If you went deep into the OSI model, you saw that JSON gets wrapped into TCP segments, IP packets, ethernet frames, and eventually 0s and 1s carried as voltage on copper or pulses on optical fiber. All of that happens. **None of it is your concern as a backend engineer.**

The mental model to carry around is this:

```
[ client app ]                              [ server app ]
       │                                          │
       │  JSON  ───►  (network magic)  ───►  JSON │
       │                                          │
       │  JSON  ◄───  (network magic)  ◄───  JSON │
```

You write JSON at the application layer. The OS and the network stack do their job. By the time bytes reach the server's application layer, they're back to being JSON. The server does its work, writes JSON back, and the same thing happens in reverse.

**Your responsibility ends at the application layer — JSON in, JSON out.** Everything below that is somebody else's problem.

## Wrap-up

Serialization and deserialization don't have many concepts. They are a phenomenon you need to know exists:

- The client and server agree on a **common standard** (for us, JSON).
- The client serializes its native objects into JSON and sends them.
- The server deserializes JSON into its own native types, runs business logic, serializes the result back to JSON.
- The client deserializes the response and renders.

That round trip — that's serialization and deserialization. It exists so two machines in different languages, in different parts of the world, can understand each other.

## Exercises

1. A frontend JavaScript developer hands you this object and asks "what does this look like in the request body?" Write the exact JSON the HTTP client will send. Identify each value's type.

```js
{ user: { id: 7, name: "Aanya", isAdmin: true, roles: ["editor", "reviewer"] } }
```

2. Your colleague asks why we don't just send JavaScript objects directly between client and server, "since both sides understand JS." Answer in two or three sentences using the language-agnosticism argument from this part.

3. The OSI model has seven layers. Without looking it up, name the *one* layer you actually care about as a backend engineer when working on JSON request/response bodies, and explain in one line why everything else is "not your problem."

When you're ready, head to [Part 5: Authentication and Authorization](./part-05-auth.md).
