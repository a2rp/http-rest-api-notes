# Chapter 047 - Make Repeated Requests Safe with Idempotency Keys

## Goal

An idempotency key lets a client identify repeated attempts for the same logical operation. A server can use it to return the original result instead of processing a duplicate. This is especially useful when a client cannot tell whether a request completed before a timeout.

## The uncertain outcome problem

A client sends a request to create an order. The server completes the order, but the response is lost. The client sees a timeout and does not know whether it should retry.

```text
Request reaches server -> order is created -> response is lost
Client sees timeout -> retry might create a second order
```

An idempotency key gives the server a way to recognize that the retry belongs to the same intended operation.

## A request with an idempotency key

An API may define a header such as:

```http
POST /v1/orders HTTP/1.1
Host: shop.example.test
Idempotency-Key: 6f0a-example-key
Content-Type: application/json

{"cartId":"cart-82","shippingMethod":"standard"}
```

The example key is illustrative only. A client should generate a sufficiently unique value for each new logical order operation. When retrying that same operation, it should reuse the same key and request data.

## Server-side behavior

A robust server can:

1. Scope the key to the authenticated principal or client and operation.
2. Record the key and a fingerprint of the request.
3. Atomically mark the operation as in progress or completed.
4. Process the operation once.
5. Store the outcome for the documented retention period.
6. Return the stored outcome when the same key and request are repeated.
7. Reject a repeated key used with incompatible request data.

The storage and operation update must be designed to avoid race conditions. If two identical requests arrive at nearly the same time, both must not create independent orders.

## Define the contract

The API should document:

- Which operations accept idempotency keys.
- How the key is scoped, for example per account and endpoint.
- How long the result is retained.
- What happens when the same key is sent with different request data.
- What response is returned while the first operation is still running.
- Whether failed outcomes are recorded and replayed.
- How clients should handle key expiration.

Without these rules, clients cannot safely predict duplicate behavior.

## Client rules

- Generate one key per intended operation.
- Reuse it for retries of that same operation.
- Generate a new key for a genuinely new operation.
- Persist the key with the pending operation if a client may restart before retrying.
- Do not use a predictable key that another user could guess or collide with.
- Follow the API's key length and character requirements.

An idempotency key is not an authentication credential. The server must still authenticate and authorize the request.

## Idempotency key versus HTTP idempotent method

HTTP method semantics describe whether repeating a request has the same intended effect. An idempotency key adds application-level duplicate detection for a particular operation, often a `POST` that would otherwise create something more than once.

An idempotency key does not automatically make an operation safe. The server must implement it correctly and atomically, and the client must reuse the key consistently.

## Privacy and retention

Do not store unnecessary sensitive request bodies just to implement deduplication. A request fingerprint can help compare repeated input, but it must be designed carefully. Protect idempotency records, expire them according to the contract, and avoid logging keys if they can expose operation details.

## Solved exercises

### Exercise 1: New key or same key?

A client retries the same order request after a timeout. Should it reuse the original key?

**Solution:** Yes. Reuse the same key for retries of the same logical order operation.

### Exercise 2: New logical operation

A customer intentionally places a second, separate order with identical items. Should the client reuse the first order's key?

**Solution:** No. This is a new logical operation and should use a new key.

### Exercise 3: Key is not authorization

A caller knows a valid idempotency key used by another user. Does that authorize the caller to retrieve the order?

**Solution:** No. The key is for duplicate detection, not authentication or authorization. The server must apply normal access checks.

## Solved coding challenge: Retry an uncertain order safely

**Challenge:** Write a request sequence for creating an order when the first response times out. Show how the client retries and what the server should do.

**Solution:**

```text
1. Client creates key K for one order operation.
2. Client sends POST /orders with key K and the order body.
3. Client times out before receiving the response.
4. Client retries the same POST with the same key K and same body.
5. Server finds the existing record for K and returns the recorded outcome.
6. Server does not create a second order.
```

If the same key arrives with a different body, the server should follow a documented conflict behavior rather than treating it as an unrelated new operation.

## Chapter checkpoint

- A key identifies one logical operation across retries.
- Reuse the key and request data when retrying the same operation.
- The server must store and check idempotency records atomically.
- Define scope, retention, conflict, and in-progress behavior in the contract.
- An idempotency key is not authentication or authorization.
- Next, compare HTTP versions.

## References

- [RFC 9110: Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110#name-idempotent-methods)
