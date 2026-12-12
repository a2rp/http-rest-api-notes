# Chapter 018 - Update Resources with PUT and PATCH

## Goal

`PUT` and `PATCH` both request a change to a resource, but they express different update patterns. This chapter explains the distinction, shows example representations, and describes validation and retry considerations.

## PUT commonly replaces a representation

`PUT` targets a known resource and commonly supplies the complete representation the client wants the resource to have:

```http
PUT /v1/profiles/204 HTTP/1.1
Host: accounts.example.test
Content-Type: application/json

{"displayName":"Mira Sen","language":"en","newsletter":false}
```

The server applies the replacement behavior defined by its contract. If a field is omitted, it may be cleared, reset, or rejected, depending on the contract. Clients must know whether the representation is complete before using `PUT`.

Some APIs allow `PUT` to create a resource at a known client-selected URI when it does not exist. This behavior must be documented. Many APIs use `POST` when the server assigns an identifier.

## PATCH commonly changes part of a resource

`PATCH` requests a partial modification:

```http
PATCH /v1/profiles/204 HTTP/1.1
Host: accounts.example.test
Content-Type: application/json

{"newsletter":true}
```

This example intends to change the newsletter setting while leaving other profile fields alone. The exact patch format and meaning are defined by the API. A plain JSON object is one common custom pattern, but standardized patch formats also exist.

The API must clarify how omitted properties, `null`, arrays, and invalid values behave. Without those rules, clients can accidentally erase data or make inconsistent updates.

## Side-by-side example

Suppose a profile is:

```json
{"displayName":"Mira","language":"en","newsletter":false}
```

A replacement request might include all fields:

```json
{"displayName":"Mira Sen","language":"en","newsletter":false}
```

A partial update might include only the changed field:

```json
{"displayName":"Mira Sen"}
```

If the server treats a partial body as a full replacement, fields not included may be lost. Use the method and format that the API contract defines.

## Validation and authorization

For both methods, the server should:

- Authenticate the caller when required.
- Check permission to change the target resource.
- Validate the body and allowed fields.
- Apply business rules and concurrency rules.
- Return a status and representation that match the contract.

Clients should not be allowed to change protected fields such as account ownership merely by adding them to JSON. The server should use an allowlist of fields that can be changed in that operation.

## Idempotence and retries

`PUT` is defined as idempotent: repeating the same request should have the same intended effect as applying it once. `PATCH` is not necessarily idempotent. For example, a patch that says “set quantity to 5” can be idempotent, while a patch that says “increase quantity by 1” changes the value each time.

If a connection fails before the client receives a response, it must still reason carefully about the operation and the API contract. Idempotent semantics make repeating a request safer, but do not remove the need for authorization, validation, or concurrency protection.

## Concurrency and lost updates

Two clients can read the same resource and then submit changes. If the second write does not know that the resource changed, it may overwrite the first update. APIs can use conditional requests, version fields, or other concurrency controls to detect stale writes. Later chapters discuss entity tags and conditional requests.

## Responses

A successful update can return the updated representation, or it can return a success status without a body. For example:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":204,"displayName":"Mira Sen","language":"en","newsletter":true}
```

An API might instead return `204 No Content`. Clients should follow the endpoint's documented response behavior.

## Solved exercises

### Exercise 1: Full replacement or partial change?

A client has the complete new representation of a profile and wants to replace the stored representation at a known URI. Which method commonly expresses this?

**Solution:** `PUT` commonly expresses replacement at a known target.

### Exercise 2: Change one field

A client wants to change only `newsletter` while preserving the other profile fields. Which method commonly expresses a partial change?

**Solution:** `PATCH` commonly expresses a partial modification, provided the API defines how the patch body is interpreted.

### Exercise 3: Is every PATCH safe to repeat?

A patch instruction means “add 1 to the counter.” If applied twice, does it have the same intended effect as applying once?

**Solution:** No. The counter increases twice. That patch operation is not idempotent.

## Solved coding challenge: Update a task

**Challenge:** A task has `title`, `done`, and `priority`. Write a partial request that marks the task complete without replacing its other fields.

**Solution:**

```http
PATCH /v1/tasks/31 HTTP/1.1
Host: tasks.example.test
Content-Type: application/json
Accept: application/json

{"done":true}
```

This is a partial-update design. The API contract must say that an omitted field stays unchanged and that `done` accepts a boolean. The server should reject attempts to modify fields the caller is not permitted to change.

## Chapter checkpoint

- `PUT` commonly replaces a representation at a known resource target.
- `PATCH` commonly requests a partial modification, with patch semantics defined by the API.
- Omitted fields, nulls, and arrays need explicit rules.
- `PUT` is idempotent by definition, while `PATCH` depends on the operation.
- Use concurrency controls to avoid overwriting newer changes.
- Next, learn `DELETE` and methods that inspect capabilities.

## References

- [RFC 9110: PUT](https://www.rfc-editor.org/rfc/rfc9110#name-put)
