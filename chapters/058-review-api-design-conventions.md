# Chapter 058 - Review Practical API Design Conventions

## What you will learn

An API is easier to learn and maintain when similar operations follow similar rules. This chapter collects practical conventions for naming resources, using HTTP methods, designing pagination and errors, evolving a contract, and reviewing an endpoint before release.

Conventions are decisions a team documents and applies consistently. They are not a substitute for understanding the needs of a particular resource.

## Model resources in paths

Use clear resource names and keep path structure predictable:

```text
GET    /customers
POST   /customers
GET    /customers/{customerId}
PATCH  /customers/{customerId}
DELETE /customers/{customerId}
GET    /customers/{customerId}/orders
```

Paths commonly use nouns for resources, while the HTTP method describes the action. Prefer one consistent naming style, such as lowercase plural collection names. Avoid embedding an entire business sentence in a path.

Choose nesting only when it clarifies the relationship. A nested path can mean “orders belonging to this customer.” If an order has a stable ID that can be addressed independently, a separate `/orders/{orderId}` path can also be useful.

## Use methods according to their intent

- `GET` retrieves a representation and should not perform a business change.
- `POST` commonly creates a resource or submits an operation whose result is not naturally identified by the request URI.
- `PUT` commonly replaces a resource representation at a known URI.
- `PATCH` applies a partial update according to a documented patch format.
- `DELETE` requests removal or deactivation of a resource.

Safe methods should not have hidden state-changing side effects. A `GET` request that charges a card or changes account settings creates security, caching, and retry problems.

Document whether an operation is idempotent. `PUT` and `DELETE` are designed to be idempotent in their intended effect, while repeated `POST` operations may create duplicates unless the API provides idempotency support.

## Choose status codes consistently

Use status codes to communicate the outcome. For example:

- `200 OK` for a successful response with a representation.
- `201 Created` when a resource was created.
- `202 Accepted` when work was accepted for later processing.
- `204 No Content` when the operation succeeded and has no response body.
- `400 Bad Request` for malformed or invalid input.
- `401 Unauthorized` when valid authentication is missing.
- `403 Forbidden` when the caller is known but not allowed.
- `404 Not Found` when the resource is absent or deliberately hidden.
- `409 Conflict` when the request conflicts with current resource state.
- `422 Unprocessable Content` when the request is syntactically valid but fails semantic validation, if this is part of the API's chosen convention.
- `429 Too Many Requests` when rate limits apply.
- `500` or `503` for unexpected server failure or temporary unavailability.

The most important rule is to use a consistent, documented set and avoid returning success for a failed operation. Do not reveal sensitive details in error messages.

## Design a stable error body

Clients benefit from an error format that stays consistent:

```json
{
  "error": {
    "code": "validation_failed",
    "message": "One or more fields are invalid",
    "requestId": "req_4bc1",
    "details": [
      {"field": "email", "code": "invalid_format"}
    ]
  }
}
```

Use stable machine-readable codes for program decisions. Human-readable messages can change for clarity or localization. Never return stack traces, secrets, SQL text, internal hostnames, or other implementation details.

## Add filtering, sorting, and pagination

Use query parameters for collection options:

```text
GET /products?category=books&sort=price&direction=asc&limit=25
```

Define allowed filters, sorting fields, defaults, and maximum page sizes. Reject or safely ignore unsupported values according to a documented convention.

### Offset pagination

An offset and limit are simple for small or relatively stable collections:

```text
GET /products?offset=50&limit=25
```

However, insertions or deletions between requests can shift page boundaries, and large offsets may be expensive.

### Cursor pagination

A cursor points to a position in a stable ordering:

```text
GET /products?after=cursor-value&limit=25
```

Cursor pagination can be more reliable for large or frequently changing lists. Treat cursors as opaque values, document whether they expire, and do not let a cursor bypass authorization.

Return a consistent envelope if useful:

```json
{
  "items": [{"id": "p1", "name": "Notebook"}],
  "nextCursor": "opaque-value"
}
```

## Versioning and compatibility

Prefer additive changes when they can be introduced safely. Adding an optional response field is usually less disruptive than renaming or removing an existing one, but clients may still reject unknown fields if they were written with strict assumptions.

Potentially breaking changes include removing a field, changing its type, changing a method's meaning, tightening validation, or changing error behavior that clients rely on. Plan a migration, communicate a deprecation period, and measure old-version usage before removal.

Versioning may be expressed in a path, header, or media type. Choose a policy that clients and operators can understand. Support for multiple versions adds testing and maintenance cost, so do not create versions without a migration and retirement plan.

## Handle concurrency and repeated requests

Two clients may update the same record. Use a version field, entity tag, or another concurrency mechanism when lost updates would matter. A client can send the version it read; the server rejects the update if the resource changed in the meantime.

For a create or payment request that may be retried after a timeout, consider an idempotency key. Bind it to the authenticated caller and request intent, store the result safely, and define how long it remains valid. Do not reuse a key for a different operation.

## Design for authorization, not only naming

Every endpoint should answer:

- Who can call it?
- Which resource can this caller access?
- Which fields may this caller read or change?
- Can a caller infer the existence of another user's resource?
- Is the operation safe to retry?

Use object-level checks. A valid user should not gain access to another user's record simply by changing an ID in the path. Avoid overly broad response objects that include fields the caller does not need.

## API review checklist

Before releasing an operation, review:

1. Is the resource and path clear?
2. Does the method match the operation's intended behavior?
3. Are required inputs and limits defined?
4. Are success, validation, authentication, authorization, conflict, and server outcomes described?
5. Is pagination bounded and stable enough for the use case?
6. Are authorization checks made for every resource and field?
7. Are retries safe, or is idempotency protection needed?
8. Is the change compatible with existing clients?
9. Are examples and machine-readable contracts accurate?
10. Are logs, rate limits, and monitoring planned?

## Common design mistakes

- Using a `GET` request for a state-changing action.
- Returning different error body formats across endpoints without reason.
- Allowing unbounded page size or arbitrary sorting expressions.
- Exposing sequential IDs as the only protection for private records.
- Changing a field type without a compatibility plan.
- Retrying a create operation without deduplication support.
- Returning `200` for every outcome and hiding failures in a response body.
- Maintaining multiple API versions without deprecation and retirement plans.

## Exercises with solutions

### Exercise 1: Choose a collection path

**Question:** Which path is clearer for listing a customer's orders: `/getCustomerOrders` or `/customers/{customerId}/orders`?

**Solution:** `/customers/{customerId}/orders` is clearer as a resource path and pairs naturally with a `GET` method.

### Exercise 2: Identify a breaking change

**Question:** An API changes `price` from a number to a string. Could an existing client break?

**Solution:** Yes. The response type changed and client code may parse or calculate the numeric value. Treat it as potentially breaking and plan compatibility or version migration.

### Exercise 3: Choose pagination

**Question:** A very large event stream changes continuously. Which pagination style is often more stable than a large offset?

**Solution:** Cursor pagination is often more stable for large, changing collections when it uses a deterministic ordering.

### Exercise 4: Handle a lost update

**Question:** Two users load the same account settings and save different changes. What API mechanism can detect that one saved stale data?

**Solution:** Use a version number, entity tag, or another optimistic concurrency token and reject an update based on an outdated version.

### Exercise 5: Make retries safe

**Question:** A client times out after creating an order and does not know whether the server completed it. What can prevent a retry from creating a second order?

**Solution:** Use an idempotency key scoped to the caller and operation, and return the stored result when that same request is retried.

## Coding challenge: Review an endpoint proposal

Review this proposal and identify at least four problems:

```text
GET /chargeCard?number=...&amount=...
Response: 200 {"ok": false, "message": "stack trace ..."}
```

### Solved challenge

Problems and improvements:

1. `GET` is intended for safe retrieval and can be cached, repeated, logged, or prefetched. Use a state-changing method such as `POST` for a charge operation.
2. Card details in a query string can leak through logs, browser history, and monitoring. Use an appropriately protected request body and avoid storing sensitive payment data unnecessarily.
3. The response always uses `200` even when the operation failed. Return a status that reflects the result and a stable error format.
4. A stack trace should never be returned to a client. Return a generic safe error and keep diagnostic details in access-controlled logs.
5. A payment request needs authentication, authorization, input validation, and idempotency protection against retries.
6. The API should define how callers learn whether a charge succeeded and how duplicate requests are handled.

One possible shape is `POST /payments` with validated payment intent data, a documented success representation, a stable error body, authorization checks, and an idempotency key. The actual design must follow the system's payment and compliance requirements.

## Key takeaways

- Consistency makes APIs easier to discover and operate.
- Use resource-oriented paths and methods that match their semantics.
- Document stable errors, bounded pagination, and compatibility expectations.
- Apply object-level authorization and protect retries with idempotency where needed.
- Review the endpoint contract, security, failure modes, and operational plan before release.

## References

- [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/)
