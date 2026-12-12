# Chapter 020 - Understand Safe, Idempotent, and Cacheable Methods

## Goal

HTTP method properties help clients and intermediaries make decisions about retries, caching, and automatic requests. This chapter distinguishes three ideas that beginners often mix up: safe, idempotent, and cacheable.

## Safe methods

A method is **safe** when the requested operation is intended to be read-only with respect to the target resource. `GET`, `HEAD`, and `OPTIONS` are safe by definition.

Safe does not mean that absolutely nothing happens anywhere. A server may write an access log, update a metric, or count a view. It means the client did not request a resource state change as the operation.

Do not use a safe method for an action such as placing an order or deleting a record. Automated link previews, crawlers, prefetching, and monitoring can issue retrieval requests without a person explicitly clicking a destructive control.

## Idempotent methods

A method is **idempotent** when repeating the same request has the same intended effect on server state as making it once.

Common idempotent methods include:

- `GET`, `HEAD`, `OPTIONS`, and `TRACE` by their defined semantics.
- `PUT`, because repeating a replacement should leave the same intended representation.
- `DELETE`, because requesting removal repeatedly should have the same intended final state.

`POST` is not generally idempotent. A repeated create operation can create multiple resources. `PATCH` depends on the particular patch operation.

Idempotence is about intended effect, not identical responses. A first `DELETE` may return success, while a repeated one may report that the resource is already absent. The final state can still be the same.

## Cacheable responses

A response is **cacheable** when HTTP rules and response directives allow a cache to store and reuse it. `GET` responses are commonly cacheable when permitted. `HEAD` can also be cached. Other method responses may be cacheable only under the applicable rules and explicit conditions.

Cacheability depends on the response, request fields, freshness, authorization context, and cache directives. Do not assume that every `GET` response should be stored. A private profile or account response may need restrictive directives.

## Compare the ideas

| Idea | Main question | Example |
| --- | --- | --- |
| Safe | Does the requested operation intend to change resource state? | `GET /books/42` should read only |
| Idempotent | Does repeating the request have the same intended final effect? | Repeating `PUT /profiles/4` with the same representation |
| Cacheable | May a cache store and reuse this response under its rules? | A public `GET /catalog` response with freshness metadata |

These properties answer different questions. A method can be idempotent without being safe. `DELETE` is idempotent but not safe because it requests a state change. A response can also be non-cacheable even when its method is safe.

## Retries and uncertain outcomes

Suppose a client sends a request and the connection ends before the response arrives. The client may not know whether the server completed the operation. Method semantics help assess whether repeating is reasonable, but an API-specific policy is still needed.

- Repeating a `GET` is commonly safe.
- Repeating the same `PUT` can be safe when it truly replaces the same resource state.
- Repeating a `DELETE` has the same intended final state, although the response may differ.
- Repeating a `POST` may duplicate an operation unless the API supports deduplication.
- Repeating a `PATCH` depends on whether the patch operation is idempotent.

Use timeouts and retries carefully. A client should not transform every error into an automatic retry.

## Safe does not mean public

A safe request can still require authentication and authorization. Reading a private account is not a state-changing action, but the server must verify that the caller may see the data. Safe describes the method's intended effect, not whether a resource is confidential.

## Solved exercises

### Exercise 1: Is DELETE safe?

Is `DELETE /tasks/31` safe?

**Solution:** No. It requests a state change by removing a resource. It is idempotent in intended effect, but it is not safe.

### Exercise 2: Are the responses identical after repeating DELETE?

Must the first and second response to the same `DELETE` request be identical for the method to be idempotent?

**Solution:** No. The method is idempotent when the repeated request has the same intended effect on final state. The response can differ, such as success the first time and not found the second time.

### Exercise 3: Is every GET response cacheable?

Should a client cache every `GET` response, including private account data?

**Solution:** No. Caching depends on response directives, privacy, authorization, and HTTP cache rules. Private data may require strict restrictions.

## Solved coding challenge: Choose retry behavior

**Challenge:** A client times out after sending each of these requests: reading a catalog, creating an order, replacing a profile. Explain the retry decision for each.

**Solution:**

```text
GET /catalog
  Usually safe to retry, while still respecting retry limits and service guidance.

POST /orders
  Do not blindly retry. The order may already exist. Use an API-supported idempotency key or another documented recovery process.

PUT /profiles/4
  Repeating the same complete replacement is generally idempotent if the API follows PUT semantics. Check for concurrency rules and use the contract's retry guidance.
```

This challenge shows why method choice and operation semantics matter when network outcomes are uncertain.

## Chapter checkpoint

- Safe describes whether the requested operation intends to change resource state.
- Idempotent describes the intended effect of repeating a request.
- Cacheable describes whether a response may be stored and reused under HTTP rules.
- These properties are related but not interchangeable.
- Authentication and authorization still apply to safe reads.
- Next, study HTTP status code families.

## References

- [RFC 9110: Method Properties](https://www.rfc-editor.org/rfc/rfc9110#name-method-properties)
