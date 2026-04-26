# Part 27: Webhooks

A webhook is the inverse of an API call: instead of you asking "did anything happen?", the other system POSTs to your URL when it does. Stripe, GitHub, Slack, Twilio all work this way.

You'll be on both sides — receiving from third parties and sending to your customers. Patterns and failure modes are well-established.

## What webhooks are

A **webhook** is an outbound HTTP request triggered by an event on the sender's side. The receiver provides a URL; on the event, the sender POSTs to it.

```
[Sender]                       [Receiver]
   │  Event happens
   ├── POST /webhooks/...
   │   { "event": "user.created", "data": {...} }
   ├──────────────────────────►
   │                           ◄────── 200 OK
```

The contract: "I'll POST to your URL when X happens."

The simplicity hides the hard parts: the sender doesn't know if you got it; the network might drop; you might be down or process the same event twice.

## Webhooks vs polling

**Polling**: periodically `GET /events?since=last_seen_id`. Simple; you control timing. But latency, wasted requests, and load on the other side.

**Webhooks**: the sender calls you. Low latency, efficient. But you need a public URL and must handle delivery failures.

**Rule**: webhooks for low-latency notification; polling for "I'll catch up eventually" or when you can't expose a public endpoint.

Common hybrid: webhooks for primary delivery + a poll-based "list events since X" endpoint for catching up after downtime. Stripe and GitHub both do this.

## Use cases

- **Receiving from third parties**: Stripe (`payment_intent.succeeded`), GitHub (`push`), Slack (messages), Twilio (SMS / call status), Mailgun / SendGrid (delivery / bounce / open), Shopify (orders).
- **Sending to your customers**: B2B SaaS notifying customers of new comments, status changes, processed assets.
- **Internal event distribution**: pub/sub or message buses are usually better, but webhooks come up.
- **Integration glue**: Zapier, Make, n8n.

## Components of a webhook

### Subscription

The receiver tells the sender: "send events of type X to URL Y." Configured via API, dashboard UI, or OpenAPI 3.1 declaration. A subscription typically includes:

- The destination URL.
- A list of event types to subscribe to.
- A signing secret (used by the sender to authenticate the webhook).
- Optionally: filters, an active/disabled flag.

### Event triggers

When something happens on the sender's side (a payment succeeds, a file is processed), the sender enqueues a delivery for each matching subscription.

### Payload

The body of the POST. Almost always JSON:

```json
{
  "id": "evt_3a2f1c89",
  "type": "payment.succeeded",
  "created_at": "2026-04-26T12:00:00Z",
  "data": { "payment_id": "pay_abc123", "amount": 1099, "currency": "USD" }
}
```

Key fields: `id` (idempotency), `type` (dispatch), `created_at` (ordering), `data` (content).

### HTTP method and headers

Always **POST**. Typical headers:

- `Content-Type: application/json`
- `User-Agent: Stripe/1.0` (or `GitHub-Hookshot/...`) — identifies the sender.
- A signature header: `X-Hub-Signature-256`, `Stripe-Signature`, etc.
- A timestamp header for replay protection.
- Event ID and type headers (so receivers can dispatch without parsing the body).

### Response handling

The receiver responds with an HTTP status. The sender uses it to decide what to do next:

- **2xx**: success.
- **4xx**: receiver rejected (bad signature, malformed payload). Don't retry.
- **5xx or timeout**: retry with exponential backoff.

The response body is usually ignored — the status code is what matters.

## Receiving webhooks

### Verify signatures

The single most important practice. Without it, **anyone can POST pretending to be the legitimate sender**.

Common mechanism: HMAC of the body with a shared secret, compared in constant time.

```python
import hmac, hashlib

def verify_signature(payload: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(secret.encode(), payload, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)

@app.post("/webhooks/stripe")
def stripe_webhook(request):
    if not verify_signature(request.body, request.headers["Stripe-Signature"], STRIPE_WEBHOOK_SECRET):
        return Response(status=400)
    process_stripe_event.delay(json.loads(request.body))
    return Response(status=200)
```

Use `hmac.compare_digest` for **constant-time comparison** (prevents timing attacks). Use the provider's library when one exists (`stripe.Webhook.construct_event`, `slack_sdk.signature.SignatureVerifier`) — it handles timestamp validation and signature versioning.

### Use HTTPS only

HTTP-accepting URLs leak payloads (and any tokens within). Mandate HTTPS.

### Respond quickly; process asynchronously

Senders expect a response in 5–30 seconds. Take longer and they retry — and you process the same event multiple times.

**Pattern: acknowledge fast; queue the work** ([Part 13](./part-13-task-queues.md)). The handler verifies, queues, returns 200 in milliseconds; a worker does the work.

### Handle duplicates (idempotency)

Even with fast acknowledgment, you'll get duplicates. **Always design handlers to be idempotent.**

```python
def process_stripe_event(event):
    if processed_events.exists(event["id"]):
        return
    with db.transaction():
        do_the_work(event)
        processed_events.insert(event["id"])
```

A unique constraint on the event ID enforces this at the storage layer — even races between workers can't double-process. Webhooks are a major use case for idempotency ([Part 13](./part-13-task-queues.md)).

### Log everything

Event ID, type, signature result, processing outcome, timing. When something goes wrong, the logs are how you reconstruct what happened. Some providers (Stripe, GitHub) keep full delivery history — use it to verify what you actually received.

### When the queue is broken

If the worker fails and retries, multiple workers may handle the same event after partial failures. Idempotency saves you. If the queue itself is broken when the webhook arrives:

- **Persist before queueing**: write the raw event to a "received" table inside the transaction that returns 200; a worker drains it later.
- **Return 5xx and let the sender retry**: simpler, but only works if the sender's retry policy is acceptable.

### Validate event types you don't know

Don't crash on a new type; log a warning and return 200 (don't make the sender retry forever something you'll never handle).

```python
HANDLERS = { "payment.succeeded": handle_succeeded, "payment.failed": handle_failed }

def process_event(event):
    handler = HANDLERS.get(event["type"])
    if handler is None:
        log.warning("unknown event type", event_type=event["type"])
        return
    handler(event)
```

### Don't trust the payload contents

Even after signature verification, validate shape and content. Defensive parsing keeps one malformed event from crashing your handler.

## Sending webhooks

### Sign every payload

Per-subscription (or per-endpoint) secret, HMAC-SHA256, signature in a known header:

```
X-MyApp-Signature: t=1714123456,v1=abcd1234...
```

Document exactly how to verify, with example code.

### Include a timestamp

Prevent replay attacks by including the timestamp in the signed material:

```
signature = HMAC(secret, timestamp + "." + body)
```

Receivers reject requests with timestamps older than ~5 minutes.

### Define a stable payload schema

Use OpenAPI 3.1's `webhooks` section to formally describe each event type. Treat new types as additive: new fields are fine; existing fields shouldn't change semantics.

### Retry with exponential backoff

When the receiver returns 5xx, times out, or doesn't respond:

- Retry after 1 min, 5 min, 30 min, 2 hr, 8 hr, 24 hr…
- Cap retries at a generous limit (Stripe goes 3 days).
- Add jitter to avoid thundering herds.

After exhausting retries, mark the event failed in the dashboard for manual replay.

### Disable failing endpoints

If an endpoint returns errors for many consecutive deliveries (say 50 in 24 hours), automatically disable it and alert the customer. Continuing to deliver to a dead endpoint wastes resources.

### Provide a dashboard

Customers should see recent deliveries (timestamp, event, status), inspect payloads, manually replay failures, send test payloads, and pause/unpause subscriptions. Table stakes for a serious product (Stripe's dashboard is the gold standard).

### Provide a polling fallback

Even with great reliability, events get missed. Offer an `events` API to poll for events since a given ID — for catching up after downtime.

### Send from a known IP range or dedicated subdomain

Helps customers configure firewalls. Many providers (Stripe, GitHub) publish their webhook IP ranges.

### Don't include too much data

Webhooks should be small: just `event_type`, `id`, key fields. Receivers fetch additional data via your API. Smaller payloads are faster and safer (webhooks may be logged everywhere) and avoid consistency issues.

The "thin event" pattern: send `{"id": "pay_abc123", "type": "payment.succeeded"}`; receiver fetches `GET /payments/pay_abc123` for the full state.

## Real-world examples

### Stripe

Per-endpoint signing secret, `Stripe-Signature` header containing `t=<timestamp>,v1=<hmac>`. The signed payload is `timestamp + "." + body`, HMAC-SHA256. Retries every failed delivery (non-2xx, timeout) for up to 3 days with exponential backoff. Event IDs (`evt_xxx`) are idempotent. Dashboard shows every delivery with full payload and a replay button. The `stripe listen --forward-to localhost:8000/webhook` CLI tunnels webhooks to your dev machine. The reference implementation for this entire pattern.

### GitHub

Per-webhook secret. `X-Hub-Signature-256` is `sha256=<hmac>`. `X-GitHub-Event` indicates type (`push`, `pull_request`, etc.); `X-GitHub-Delivery` is a unique delivery UUID. Retries up to 8 hours on 5xx/timeout. Dashboard shows all deliveries with a "Redeliver" button.

### Slack

Per-app signing secret. `X-Slack-Signature` is `v0=<hmac>`; `X-Slack-Request-Timestamp` is the timestamp. Signed payload is `v0:<timestamp>:<body>`. Slack rejects requests older than 5 minutes (you should too). Some event subscriptions require a 200 within 3 seconds — async processing is mandatory. Interactive components (buttons, modals) POST back to a `response_url` you reply to within 3 seconds.

### Twilio

HMAC-SHA1 of the URL + sorted POST parameters with your auth token. `X-Twilio-Signature` carries the result. Twilio expects TwiML (XML) for voice/SMS responses — not just a 200. Distinct enough that you'll want their helper libraries.

## Webhooks in OpenAPI 3.1

A new top-level `webhooks` field describes events your API sends out:

```yaml
openapi: 3.1.0
webhooks:
  payment.succeeded:
    post:
      summary: Sent when a payment succeeds
      requestBody:
        content:
          application/json:
            schema: { $ref: '#/components/schemas/PaymentEvent' }
      responses:
        '200': { description: Acknowledged }
```

Symmetric to inbound endpoints. Codegen produces typed parsers for receivers; doc tools render webhook events as a first-class concept.

## Common mistakes

- **No signature verification.** Anyone POSTs pretending to be the sender.
- **Synchronous processing in the handler.** Times out, retries, customer billed twice. Acknowledge fast; queue the work.
- **No idempotency.** Duplicate events cause duplicate side effects. Track processed event IDs.
- **Returning 4xx for unknown event types.** Sender retries forever. Return 200 and log.
- **Logging raw payloads at INFO.** Payloads contain PII and tokens. Filter.
- **No replay capability.** Customer endpoint down for an hour = data lost forever. Offer replay.
- **Huge payloads.** Bog down receivers, expose more than needed. Keep small.
- **No monitoring of delivery success rates.** A receiver started 503'ing yesterday and you didn't notice. Alert on degradation.
- **HTTP instead of HTTPS.** Payloads and tokens exposed.
- **No replay protection.** Captured webhooks get replayed by attackers. Verify timestamps.

## Exercises

1. Design a webhook system for a "Tasks" SaaS sending `task.created`, `task.updated`, `task.completed`. Specify payload, headers, signature scheme, retry policy, dashboard. What happens when a customer's endpoint is down for 6 hours?

2. Write a webhook receiver in Python (Flask or FastAPI) for the Stripe-style scheme: HMAC-SHA256 verification with timestamp, reject replays older than 5 minutes, dedupe on `event.id`, queue processing, return 200 within milliseconds. Identify three subtle bugs from skipping any of these steps.

3. You discover the handler has been processing some events twice (silently — they were idempotent). Trace possible causes: sender retry policy, network, your queue, your handler. For each, name the cause and the data point you'd check.

When ready, continue to [Part 28: DevOps Concepts Every Backend Engineer Should Know](./part-28-devops.md).
