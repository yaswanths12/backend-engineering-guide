# Part 23: Real-Time Backend Systems

HTTP request/response works for most things — pages, forms, APIs. It doesn't work for **real-time**: chat, collaborative editing, stock tickers, multiplayer games, dashboards that update as data changes, push notifications.

Real-time backends use different primitives — **WebSockets** and **Server-Sent Events** — that let the server push data to the client. Above them, **publish/subscribe** is how servers fan out events.

## Why request/response isn't enough

Three patterns let the user see new info without making a request.

### Polling

Client repeatedly asks "anything new?":

```
Client: GET /messages?since=12:00:01
Server: 200 OK { messages: [] }    ← nothing new
[1 second later]
Client: GET /messages?since=12:00:01
Server: 200 OK { messages: [...] } ← here's what's new
```

Simple but wasteful. Latency = polling interval.

### Long polling

Client makes a request the server holds open until something happens:

```
Client: GET /messages/wait
Server: [holds connection open... waiting for data]
[15 seconds later, an event fires]
Server: 200 OK { messages: [...] }
Client: GET /messages/wait   ← immediately re-opens
```

Lower latency, less waste. But each message costs a TCP handshake and HTTP overhead.

### Server-pushed protocols

A persistent connection where the server sends messages whenever they happen:

- **WebSockets** — full-duplex; both sides can send.
- **Server-Sent Events (SSE)** — server-to-client only, over a long-lived HTTP response.

The modern answer.

## WebSockets

A separate protocol (`ws://`/`wss://`) on TCP, started via HTTP upgrade:

```
Client → Server:
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13

Server → Client:
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

After the handshake, it's no longer HTTP. Both sides send arbitrary messages (text or binary) at any time until one closes.

Use cases: chat, multiplayer games, collaborative editing, live dashboards with bidirectional control — anything where the client also sends frequent messages.

A FastAPI server:

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()
clients: set[WebSocket] = set()

@app.websocket("/chat")
async def chat(ws: WebSocket):
    await ws.accept()
    clients.add(ws)
    try:
        while True:
            msg = await ws.receive_text()
            for client in clients:
                if client is not ws:
                    await client.send_text(msg)
    except WebSocketDisconnect:
        clients.discard(ws)
```

Browser:

```javascript
const ws = new WebSocket("wss://example.com/chat");
ws.onopen = () => ws.send("hello!");
ws.onmessage = (e) => console.log("got:", e.data);
ws.onclose = () => console.log("disconnected");
```

### Considerations

- **Authentication** — WebSockets can't send headers like AJAX. Common: token in URL, token as the first message, or signed cookie if same-origin.
- **Reconnection** — connections die. Client must auto-reconnect (exponential backoff) and re-subscribe.
- **Backpressure** — a slow client backs up the send buffer. Drop, slow producers, or close.
- **Heartbeats** — proxies, load balancers, and mobile NATs close idle connections. Send a ping every ~30s.
- **Scaling** — one TCP connection per client. 100k users = 100k connections per server. Use async runtimes (asyncio, Node, Go, Erlang/Elixir/Phoenix); thread-per-connection collapses at thousands.
- **Sticky sessions or shared state** — clients are stuck on the server they connected to. To broadcast across servers, use pub/sub. To migrate, disconnect and reconnect.
- **Load balancers** — modern ones (Nginx, ALB, HAProxy) support WebSocket-aware routing. Older configs need explicit upgrade-header passthrough.

## Server-Sent Events (SSE)

A simpler primitive for "server pushes; client doesn't push back."

A normal HTTP GET that the server holds open and writes to:

```
Client → Server:
GET /notifications
Accept: text/event-stream

Server → Client:
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive

event: message
data: {"id": 1, "text": "hello"}

event: message
data: {"id": 2, "text": "you have a new follower"}

[continues sending events as they happen]
```

Browser:

```javascript
const es = new EventSource("/notifications");
es.onmessage = (e) => console.log(JSON.parse(e.data));
es.onerror = () => console.log("connection lost; will retry");
```

SSE is built into browsers, auto-reconnects, supports event IDs for resume, rides over normal HTTP/HTTPS. No upgrade.

Use cases: live notifications, server-pushed progress, live feeds (tickers, scores), log streaming dashboards — anything where the client only receives.

### SSE vs WebSockets

| | SSE | WebSocket |
|---|---|---|
| Direction | Server → client only | Bidirectional |
| Protocol | HTTP (normal request) | Custom (after upgrade) |
| Browser API | `EventSource` (auto-reconnect, event IDs) | `WebSocket` (manual) |
| Auto-reconnect | Yes | No (client must implement) |
| Works through proxies | Generally yes | Often yes; some need config |
| Binary support | No (text only) | Yes |
| Per-connection cost | Same as long-poll | Same |
| Use when | One-way pushes | Two-way or low-latency |

For one-way push, SSE is simpler. WebSockets when the client also sends frequently.

### Server example (FastAPI / Starlette)

```python
from starlette.responses import StreamingResponse
import asyncio, json

async def event_stream(user_id):
    queue = subscribe_user_events(user_id)
    try:
        while True:
            event = await queue.get()
            yield f"event: {event['type']}\ndata: {json.dumps(event['payload'])}\n\n"
    except asyncio.CancelledError:
        unsubscribe_user_events(user_id, queue)

@app.get("/notifications")
async def notifications(user_id: int):
    return StreamingResponse(event_stream(user_id),
                             media_type="text/event-stream")
```

The handler stays alive as long as the client is connected.

## HTTP/2 push and HTTP/3 streams

HTTP/2's "server push" is deprecated (underused, complex). HTTP/3's QUIC streams support efficient long-lived bidirectional channels but most real-time apps still use WebSockets/SSE on top. **WebTransport** is a newer standard — modern, multi-stream, WebSocket-like over HTTP/3. Worth watching; not yet ubiquitous.

## Publish/subscribe

Real-time systems rarely have one server. To deliver events across many servers, use a coordination layer.

```
[Producer] ──publish──▶ [Topic / Channel] ──deliver──▶ [Subscribers]
                                                          • subscriber 1
                                                          • subscriber 2
                                                          • subscriber 3
```

A producer publishes to a topic. All current subscribers receive it. Producers and subscribers don't know about each other.

### Pub/sub for real-time

A common topology: each app server keeps a pool of WebSocket connections. When something happens, the relevant server publishes to a pub/sub channel; *all* app servers subscribe and forward to their connected clients.

```
[user A]──ws──▶ [server 1]
[user B]──ws──▶ [server 1]      ┌─▶ Redis: PUBLISH room-42 "hello"
[user C]──ws──▶ [server 2]──────┘   ┌──── server 1 SUBSCRIBE room-42 → push to A, B
[user D]──ws──▶ [server 3]          ├──── server 2 SUBSCRIBE room-42 → push to C
                                    └──── server 3 SUBSCRIBE room-42 → push to D
```

Without pub/sub, every server would need every other server's connections — O(N²). With pub/sub, each server only knows its own clients and the channels they care about.

### Backends

- **Redis Pub/Sub** — `PUBLISH channel message`. No persistence; if no one's subscribed, the message is gone. Fine for ephemeral notifications.
- **Redis Streams** — like Pub/Sub but persistent, with consumer groups. Better when missed messages must still arrive.
- **NATS** — high-performance, cloud-native pub/sub.
- **Apache Kafka** — log-based; events stored durably; consumers can rewind. Heavier; great for replayable streams.
- **AWS SNS / Google Pub/Sub / Azure Service Bus** — managed.
- **MQTT** — popular for IoT; lightweight; topic hierarchies.

For typical chat-room broadcasting, Redis Pub/Sub is often enough.

## Use cases

- **Live notifications** — open the app, open an SSE stream, new notifications arrive instantly.
- **Collaborative tools** — Google Docs-style. WebSockets + operational transform or CRDT.
- **Real-time dashboards** — live metrics, log streams, alerts. Usually SSE.
- **Live activity feeds** — Twitter "new tweets" indicator, stock prices, sports scores, auction bids.
- **Multiplayer games and shared experiences** — chess, virtual whiteboards. WebSockets for bidirectional, low-latency.
- **Real-time analytics** — Kibana's live tail uses SSE/WebSockets to pipe filtered events as they're indexed.

## Architectural patterns

### Per-connection state

Each connection ties to a user, maybe a room, possibly an auth token. Server tracks in memory:

```python
class ConnectionManager:
    def __init__(self):
        self.user_connections: dict[int, set[WebSocket]] = defaultdict(set)

    def add(self, user_id, ws): self.user_connections[user_id].add(ws)
    def remove(self, user_id, ws): self.user_connections[user_id].discard(ws)
    async def send_to_user(self, user_id, message):
        for ws in self.user_connections[user_id]:
            try:
                await ws.send_json(message)
            except Exception:
                pass  # connection dead; will be cleaned up on next access
```

### Subscribing from your own backend

When a `Message` is created, connected clients in that room should see it:

1. Handler creates the message; writes to DB.
2. After commit, publishes `room.42.message` to Redis.
3. Each app server subscribed to `room.42.*` receives it and forwards to its clients in that room.

```python
# In the message creation handler
@app.post("/rooms/{room_id}/messages")
async def post_message(room_id: int, body: dict):
    msg = await msgs_service.create(room_id, body)
    await redis.publish(f"room.{room_id}", json.dumps(msg))
    return msg

# In a separate subscriber task started at app boot
async def fanout_subscriber():
    pubsub = redis.pubsub()
    await pubsub.psubscribe("room.*")
    async for message in pubsub.listen():
        if message["type"] == "pmessage":
            channel = message["channel"]
            room_id = int(channel.split(".")[1])
            await connections.broadcast_to_room(room_id, message["data"])
```

### Per-event authorization

Authentication is at connect time. Authorization may need to be per-event: a user might be in 50 rooms but only see some. Either don't subscribe them to channels they shouldn't see (server-side checks at subscription), or re-check before forwarding each event. The first is more efficient; the second is more secure if permissions can change. A combination is common.

### Presence and typing indicators

- Each connection registers in Redis (`SADD online_users user_42`) with a TTL, refreshed every 10s.
- A scheduled job removes stale entries (or rely on TTL).
- Other users subscribe to a "presence" channel for the room.

Same primitives — pub/sub plus shared state.

## Scaling real-time

Real-time scales differently from request/response APIs:

- **Connection count is the dominant metric**, not RPS. 50k WebSockets uses far more memory than CPU.
- **Horizontal scaling needs pub/sub** for cross-server fanout.
- **Sticky sessions** at the load balancer (a client stays on one server). Or accept reconnects and rely on pub/sub.
- **Shedding load** = refuse new connections at capacity; existing keep working.

For very large systems, **real-time-as-a-service** platforms (Pusher, Ably, PubNub, Soketi, AWS API Gateway WebSockets) handle connections for you. Worth considering when connection count is the bottleneck.

## When *not* to use real-time

A common over-engineering trap.

If updates are rare or stale-by-30s is fine, **polling is simpler and cheaper**. WebSockets/SSE add complexity (connection management, reconnection, pub/sub, observability). Use real-time when:

- Polling latency would be unacceptable (chat, gaming, live editing).
- Polling rates would generate too much load.
- Updates are interesting and noticeable (a "new message" badge).

Match the tool to the need.

## Common mistakes

- **No auto-reconnect.** A connection dies; the user thinks the app is broken. Reconnect with exponential backoff and re-fetch missed state.
- **No heartbeats.** Middleboxes silently close idle connections; users see "phantom disconnects." Ping every 30s.
- **Scaling WebSockets without pub/sub.** Multiple servers, no coordination → user A on server 1 doesn't see user B's message on server 2.
- **No cleanup on disconnect.** Connection objects, Redis subscriptions, state structures leak; eventual OOM.
- **Per-connection state in process memory at scale.** Fine for thousands; falls over at hundreds of thousands. Externalize (Redis presence, etc.).
- **No rate limiting on inbound messages.** A misbehaving client floods your server.
- **Huge messages.** A 5 MB JSON over WebSocket blocks the send queue. Send small frequent messages; use a separate channel (S3 link) for big payloads.
- **WebSockets when SSE would do.** WebSockets are more brittle than they look. Server-only push? Use SSE.
- **Auth on connect but not on action.** A user authenticated 4 hours ago may have had their session revoked. Re-check on sensitive actions.
- **No backpressure.** Slow clients back up the send queue; OOM or hang. Drop, throttle, or close.

## Exercises

1. Design a real-time notification feature: a user receives a message and sees a notification without refreshing. List the components — client API, server endpoint, persistence, pub/sub, authentication. Choose between WebSockets and SSE and justify.

2. Your WebSocket server holds 50,000 connections per process. You want to deploy a new version. Walk through the deploy. How do clients survive? What pub/sub or sticky-session decisions matter? How do you avoid a thundering herd of reconnects?

3. A user reports: "Sometimes when I send a chat message, my friend doesn't see it for 30 seconds, then it appears." Walk through the failure points (client, network, server, pub/sub, fanout, recipient's connection) and how you'd diagnose where the delay is.

When you're ready, continue to [Part 24: Testing and Code Quality](./part-24-testing.md).
