# Chapter 019 - Remove and Inspect Resources

## Goal

`DELETE` requests removal of a resource. `OPTIONS` asks about communication options supported for a target. This chapter explains their purpose, common responses, authorization needs, and how to avoid unsafe assumptions.

## DELETE requests removal

A client can request removal of one resource by targeting it directly:

```http
DELETE /v1/tasks/31 HTTP/1.1
Host: tasks.example.test
Authorization: Bearer example-token
```

The token shown is a placeholder. A real credential must be protected and never placed in public notes or logs.

The API should verify the caller's identity and permission, check business rules, and then apply its documented removal behavior. Removal may be immediate, soft deletion, archival, or another policy. The endpoint contract should state what users can expect.

## Possible DELETE responses

An API may report success in several ways:

```http
HTTP/1.1 204 No Content
```

This reports success without a body.

Another API may return a representation describing the result:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":31,"deleted":true}
```

If removal is accepted but will finish later, the API could report an accepted operation and provide a way to check progress. The correct status depends on actual behavior and should be documented.

## DELETE is idempotent in intended effect

The HTTP method semantics define `DELETE` as idempotent. Repeating the same request should have the same intended effect as applying it once. A repeated request may return a different status, such as not found, because the resource has already been removed. Idempotence concerns the intended final state, not identical response bytes for every repetition.

Clients should still be careful about retries and should not assume that an error response proves no change happened. Authorization, audit records, and business rules can also affect repeated behavior.

## Protect destructive operations

The server should check authorization for every deletion. Depending on the risk, the product may require additional confirmation, retention, or audit steps. A client-side confirmation dialog is useful for preventing mistakes, but the server must still enforce access rules.

Do not trigger deletion through `GET`. Safe retrieval can happen automatically in several contexts. A destructive operation should use a method that communicates the requested state change.

## OPTIONS asks about communication options

`OPTIONS` asks which communication options are available for a target. A response can include an `Allow` header listing supported methods:

```http
OPTIONS /v1/tasks/31 HTTP/1.1
Host: tasks.example.test
```

Possible response:

```http
HTTP/1.1 204 No Content
Allow: GET, PATCH, DELETE, OPTIONS
```

This can describe supported methods, but clients should not rely on it as the only source of API documentation or authorization. A method being supported does not mean every caller is allowed to use it.

## OPTIONS and cross-origin requests

Browsers can send an `OPTIONS` preflight request before some cross-origin requests. The preflight asks the server whether a browser origin, method, and headers are allowed. This is part of browser cross-origin behavior and is not a replacement for API authentication or authorization. A later chapter explains CORS.

## Solved exercises

### Exercise 1: Choose a removal method

A client wants to request removal of task 31. Which method and path are a common resource-oriented choice?

**Solution:** `DELETE /v1/tasks/31` is a common choice.

### Exercise 2: Interpret 204

A successful delete request returns `204 No Content`. Should the client expect a JSON body?

**Solution:** No. The response indicates success with no content. The client should not attempt to parse a missing body.

### Exercise 3: Does Allow grant permission?

The response says `Allow: GET, DELETE`. Does that guarantee the current user is authorized to delete the resource?

**Solution:** No. `Allow` describes methods supported for the resource. The server must still authenticate and authorize each request.

## Solved coding challenge: Design a delete and inspect exchange

**Challenge:** Write an `OPTIONS` request and a possible response showing that a task resource supports reading, partial updates, and removal. Then show the request to remove task 31.

**Solution:**

```http
OPTIONS /v1/tasks/31 HTTP/1.1
Host: tasks.example.test
```

Possible response:

```http
HTTP/1.1 204 No Content
Allow: GET, PATCH, DELETE, OPTIONS
```

Removal request:

```http
DELETE /v1/tasks/31 HTTP/1.1
Host: tasks.example.test
```

The server must still check the caller's permissions and return the status defined by the API contract.

## Chapter checkpoint

- `DELETE` requests removal of a target resource.
- A successful delete may return a body or no content, depending on the contract.
- `DELETE` is idempotent in intended effect, though repeated responses may differ.
- `OPTIONS` can describe supported communication methods.
- Supported does not mean authorized, and browser preflight is not authentication.
- Next, study safe, idempotent, and cacheable method properties.

## References

- [RFC 9110: DELETE](https://www.rfc-editor.org/rfc/rfc9110#name-delete)
