# Chapter 050 - Design and Secure Webhooks

## What you will learn

A webhook lets one application notify another application when an event happens. Instead of repeatedly asking, “Has anything changed?”, the receiver provides an endpoint and the sender makes an HTTP request when there is something to report.

After this chapter, you will be able to describe a webhook flow, verify that an event came from the expected sender, handle retries and duplicate deliveries, and build a receiver that responds reliably.

## Polling and webhooks

With polling, a client asks for updates on a schedule:

```text
Client: Any new events?
Server: No.
Client: Any new events?
Server: No.
Client: Any new events?
Server: Yes, one event.
```

With a webhook, the receiver registers an endpoint and the sender calls it when an event occurs:

```text
Event happens -> sender sends HTTP request -> receiver processes event
```

Webhooks can reduce unnecessary checks and deliver updates quickly. They also require the receiver to be reachable, secure, and prepared for retries.

## A webhook request

A sender might make a request like this:

```http
POST /hooks/orders HTTP/1.1
Content-Type: application/json
X-Event-Id: evt_8f2a
X-Event-Type: order.paid
X-Signature: v1=<signature-value>

{"event_id":"evt_8f2a","type":"order.paid","data":{"order_id":"ord_41","amount":2599,"currency":"INR"}}
```

The names and formats of headers are design choices. A robust webhook contract documents the event identifier, event type, timestamp format, signature method, retry rules, and expected response behavior.

## Delivery is usually at least once

Networks fail in ambiguous ways. A sender may deliver an event, the receiver may process it, and the response may be lost. The sender cannot know whether processing happened, so it may retry. As a result, a receiver should expect the same event to arrive more than once.

This is often described as at-least-once delivery. Do not promise exactly-once processing simply because each event has a unique ID. Use idempotent processing so repeated delivery has the same intended effect as one delivery.

### Deduplicate by event ID

Store processed event IDs with a uniqueness constraint. When an ID has already been handled, return a successful acknowledgement without repeating the business action.

```text
if eventId already exists in processed_events:
    acknowledge as already handled
else:
    process event and record eventId atomically
```

The update and event-ID record should be coordinated transactionally when possible. Otherwise, a crash between the business action and recording the ID can still cause a repeated effect.

## Verify the sender with signatures

An endpoint URL is not a secret. Anyone who discovers it might try to send fake events. A common design signs the exact request body with a shared secret using a message authentication code, then sends the signature in a header.

A receiver should:

1. Read the exact raw request bytes required by the signature format.
2. Compute the expected signature using its secret key.
3. Compare signatures using a constant-time comparison function.
4. Reject missing, malformed, or invalid signatures before changing business data.
5. Check a signed timestamp or nonce when the design includes one, to limit replay of old requests.
6. Keep signing secrets out of source code, logs, and error responses.

Parsing and re-serializing JSON before signature verification can change whitespace or key formatting. If the signature is defined over raw bytes, verify those bytes before parsing the body.

### Timestamp and replay protection

A valid signed message can be copied and sent again. Event-ID deduplication prevents the same event from being applied repeatedly. A timestamp window or nonce can also reject old captured requests. The timestamp must itself be covered by the signature. Keep the allowed clock difference small enough for normal delivery delays, and document the policy.

## Respond quickly and process reliably

Webhook senders often have a timeout and retry when they do not receive a success response quickly. A receiver can validate and persist the event, place it on a durable queue, and return an acknowledgement. A worker can then perform slower work.

```text
HTTP receiver -> verify -> save event/queue job -> return success
worker -> process event -> record completion
```

Only acknowledge after the event has been durably accepted. If the receiver returns success before storing the event, a crash could lose it. If processing can safely finish within the sender's timeout, synchronous processing may be simpler, but the receiver must still be duplicate-safe.

## Retries and failure handling

Senders commonly retry temporary failures such as timeouts or selected server errors, often with increasing delays. Exact policies differ. Receivers should not assume a particular retry schedule unless the sender's contract specifies it.

Useful operational practices include:

- Return a success response after durable acceptance.
- Return a retryable failure when the event was not accepted.
- Keep a delivery log containing event ID, attempt count, timestamps, and outcome.
- Provide a way to inspect or replay failed events with suitable access controls.
- Alert on repeated failures and queue growth.
- Avoid retrying permanent validation errors forever.

## Validate payloads and control side effects

Treat webhook bodies as untrusted input even when signatures are valid. A trusted sender can still send malformed, outdated, or unexpected data because of bugs or schema changes.

Check the event type, required fields, value ranges, and expected state transition. Avoid trusting an amount or account identifier without confirming the relevant business record. Use parameterized database operations and apply authorization rules to any follow-up action.

## If your system sends webhooks

If you are building the sender side, protect the delivery process too:

- Require HTTPS for destination endpoints.
- Sign each delivery and document how receivers rotate secrets.
- Retry temporary failures with bounded backoff and a maximum retention period.
- Give each event a stable unique ID across attempts.
- Limit request size and delivery timeouts.
- Prevent server-side request forgery by validating destination addresses, blocking private or reserved network ranges where appropriate, and checking resolved addresses at connection time.
- Revalidate redirects and DNS results so a destination cannot redirect delivery into an internal service.
- Provide delivery status and safe secret rotation controls.

The SSRF protections matter because the sender makes network requests to destinations supplied by a customer or account administrator. Do not let a webhook feature become a way to reach internal services or cloud metadata endpoints.

## Common misconceptions

- **“The endpoint URL is enough to authenticate a sender.”** URLs can leak; verify a signature or another strong credential.
- **“The sender only delivers an event once.”** Retries and ambiguous network failures make duplicates normal.
- **“A valid signature means every field is safe.”** Signatures establish origin and integrity, not correctness or authorization for every action.
- **“Returning success means processing completed.”** It should mean the event was accepted according to the documented contract.
- **“A receiver can parse and normalize the body before checking its raw-body signature.”** Re-serialization can change signed bytes.
- **“A webhook sender can call any destination URL.”** Unrestricted destinations create SSRF risk.

## Exercises with solutions

### Exercise 1: Polling or webhook?

**Question:** A service should notify a store shortly after a payment is completed. Which approach avoids asking for updates every few seconds?

**Solution:** A webhook can notify the store when the payment event occurs. The store must expose a protected receiver endpoint and handle retries.

### Exercise 2: Handle duplicate delivery

**Question:** Event `evt_8f2a` was processed, but the sender did not receive the acknowledgement and retries it. What should the receiver do?

**Solution:** Look up the stable event ID. If it was already processed, do not repeat the business action and return a successful acknowledgement.

### Exercise 3: Signature order

**Question:** The signature covers raw request bytes. Should the receiver parse JSON and serialize it again before verification?

**Solution:** No. Verify the exact raw bytes defined by the signature scheme, then parse the verified body.

### Exercise 4: Decide when to acknowledge

**Question:** A receiver puts an event on a durable queue but does not yet run the long report generation. Can it return success?

**Solution:** Yes, if the event is durably accepted and the documented contract defines success as acceptance. A background worker can perform the report generation.

### Exercise 5: Identify sender-side risk

**Question:** A customer sets a destination to a private internal address and the webhook sender blindly posts to it. What class of risk is this?

**Solution:** This is server-side request forgery. The sender should validate and constrain destinations, including redirects and resolved addresses.

## Coding challenge: Build a duplicate-safe receiver

Write pseudocode for a receiver that verifies a signature, validates the event, stores it once, and acknowledges duplicates. It must not log secrets.

### Solved challenge

```text
function receiveWebhook(rawBody, headers):
    signature = headers["X-Signature"]
    if signature is missing:
        return response(401, {"error": "invalid_signature"})

    expected = signWithHmacSha256(activeSecret, rawBody)
    if not constantTimeEqual(expected, signature):
        logWarning("webhook_signature_rejected")
        return response(401, {"error": "invalid_signature"})

    event = parseJson(rawBody)
    if not isValidEventShape(event):
        return response(400, {"error": "invalid_event"})

    beginTransaction()
    if processedEventExists(event.event_id):
        rollbackTransaction()
        return response(200, {"status": "already_accepted"})

    insertProcessedEvent(event.event_id, status="queued")
    insertDurableJob(event)
    commitTransaction()

    return response(202, {"status": "accepted"})
```

The event record and durable job must be committed together, or use a transactional outbox so the event cannot be recorded without its work item. Production code should also validate timestamp and event type, handle secret rotation, limit body size, and map duplicate-key races to a successful duplicate acknowledgement. Do not log the shared secret or full signature.

## Key takeaways

- Webhooks push event notifications to a receiver instead of requiring frequent polling.
- Delivery can happen more than once, so use a stable event ID and idempotent handling.
- Verify signed raw request bytes before parsing when the signature format requires it.
- Acknowledge only after durable acceptance, and use a queue for slow work.
- Treat payloads as untrusted input even after signature verification.
- Webhook senders must restrict destinations to prevent requests into private networks.

## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
