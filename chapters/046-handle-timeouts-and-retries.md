# Chapter 046 - Handle Timeouts and Retries

## Goal

Networks and services can be slow or temporarily unavailable. Timeouts prevent a client from waiting forever, while retries can recover from some temporary failures. A retry can also duplicate a state change, so this chapter explains how to decide when and how to retry.

## Timeout types

- **Connection timeout:** how long to wait while establishing a connection.
- **TLS timeout:** how long to allow secure connection setup to complete, when separately configurable.
- **Response or read timeout:** how long to wait for response data after sending a request.
- **Overall deadline:** the maximum time for the entire operation, including retries.

Names and controls vary by HTTP client. Configure limits appropriate to the operation instead of using an infinite wait.

## Why a timeout does not prove failure

Suppose a client sends `POST /orders`. The server creates the order, but the response is delayed and the client times out. The client does not know whether creation succeeded. Sending the same request again might create a second order.

```text
Client sends request -> server completes operation -> response is lost or delayed
Client sees timeout, but the server may have changed state
```

A timeout is an observation about the client connection, not a guarantee that the server did nothing.

## Retry only when appropriate

Before retrying, consider:

1. Is the error likely temporary?
2. Did the client receive an HTTP response or only a network failure?
3. Is the operation safe or idempotent?
4. Does the API support idempotency keys or another deduplication rule?
5. Is there a `Retry-After` instruction?
6. Is there time left in the overall deadline?

Do not retry validation, authentication, or permission errors without changing the request or credentials. A retry policy should be limited and documented.

## Exponential backoff

Exponential backoff increases the wait between attempts:

```text
base delay: 0.5 seconds
attempt 1: about 0.5 seconds
attempt 2: about 1 second
attempt 3: about 2 seconds
```

Add random jitter so many clients do not retry at the same exact time. Cap the maximum delay and total number of attempts. Respect a server-provided `Retry-After` when present.

## Retryable method considerations

- Repeating `GET` is commonly safe, subject to deadlines and service guidance.
- Repeating a `PUT` can be appropriate when the same complete replacement is sent and the API follows its semantics.
- Repeating a `DELETE` has the same intended final state, although the response may differ.
- Repeating `POST` can duplicate creation or processing.
- Repeating `PATCH` depends on whether the patch operation is idempotent.

Method semantics help, but the API's real behavior matters. A poorly designed endpoint can violate expected semantics, so follow the contract.

## Idempotency keys

For a non-idempotent operation such as creating an order, an API can support an idempotency key. The client generates a unique key for one logical operation and reuses it when retrying that same operation. The server stores the outcome and avoids processing the same key twice within its defined scope and lifetime.

Do not generate a new key for every retry. A new key may be interpreted as a new operation. The API must define key scope, expiration, duplicate behavior, and how request-body mismatches are handled.

## Circuit breaking and concurrency

When a dependency repeatedly fails, a client or service can stop sending requests temporarily, known as circuit breaking. Limiting concurrent calls also prevents an overloaded downstream service from creating a cascade of failures. These controls complement timeouts and bounded retries.

## Solved exercises

### Exercise 1: What does a timeout prove?

A client times out after sending an update. Does this prove the update was not applied?

**Solution:** No. The server may have applied it while the response was delayed or lost. The client must treat the result as uncertain.

### Exercise 2: Retry a validation error

Should a client retry the exact same request after receiving a validation error for a missing title?

**Solution:** No. It should correct the input first. Repeating unchanged invalid data is not useful.

### Exercise 3: Reuse an idempotency key

A payment request times out and the client retries the same logical payment. Should it reuse the same idempotency key or create a new one?

**Solution:** It should reuse the same key for the same logical operation, following the API contract, so the server can deduplicate the retry.

## Solved coding challenge: Build a bounded retry policy

**Challenge:** Write pseudocode for a client with a three-attempt maximum, a five-second total deadline, backoff with jitter, and no retry for validation errors.

**Solution:**

```text
deadline = now + 5 seconds
attempt = 0

while attempt < 3 and now < deadline:
    response = send request with remaining deadline
    if response is successful:
        return response
    if response is a validation, authentication, or permission error:
        return response
    if operation is unsafe to repeat and has no idempotency protection:
        return uncertain-outcome result

    delay = Retry-After if supplied, otherwise exponential backoff plus jitter
    if now + delay >= deadline:
        stop
    wait delay
    attempt = attempt + 1

return final failure or uncertain-outcome result
```

The client should preserve the original idempotency key across attempts and avoid retrying beyond the caller's deadline.

## Chapter checkpoint

- Configure connection and overall operation deadlines.
- A timeout does not prove that the server did not complete a request.
- Retry only transient failures and only when operation semantics allow it.
- Use bounded exponential backoff, jitter, and `Retry-After` guidance.
- Use idempotency keys for supported non-idempotent operations.
- Next, learn idempotency keys in detail.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
