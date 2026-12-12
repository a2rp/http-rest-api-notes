# Chapter 022 - Choose Useful Status Codes

## Goal

An API should use status codes consistently so clients can respond correctly. This chapter compares common statuses for reads, creation, validation, authentication, conflicts, rate limits, and temporary failures.

## Success statuses

### 200 OK

Use `200 OK` when an operation succeeded and a response representation is available or appropriate.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":42,"title":"The Quiet Forest"}
```

### 201 Created

Use `201 Created` when a request successfully creates a resource. A `Location` header can identify the new resource.

### 202 Accepted

Use `202 Accepted` when the server accepted work for later processing but has not completed it. The response should explain how the client can learn the outcome if that matters.

### 204 No Content

Use `204 No Content` when the operation succeeded and no response body is being returned. Clients should not parse a body that is not there.

## Redirect and conditional statuses

### 304 Not Modified

`304 Not Modified` is used with conditional requests to indicate that a cached representation remains current. It is not an ordinary response body containing the resource.

### Other redirects

Other 3xx statuses communicate that the client may need to use a different location or take another action. Redirect behavior should be intentional and documented for API clients.

## Client error statuses

### 400 Bad Request

The request is malformed or cannot be processed as supplied. A structured error body can identify a correctable issue.

### 401 Unauthorized

Authentication is absent, invalid, or not accepted. Despite the name, this usually concerns authentication rather than a simple permission denial. A server can include a challenge describing how to authenticate.

### 403 Forbidden

The server understands the request but refuses to perform it for the caller. The API may choose not to reveal whether the resource exists.

### 404 Not Found

The requested resource or route is not available. A service may also use this response to avoid revealing the existence of a protected resource.

### 405 Method Not Allowed

The resource does not support the requested method. An `Allow` header can list supported methods.

### 409 Conflict

The request conflicts with the resource's current state. For example, a client may try to reserve a slot that has just been taken.

### 415 Unsupported Media Type

The server does not support the request body's media type for this operation.

### 422 Unprocessable Content

The request content can be parsed but does not satisfy the API's processing rules, such as a missing required field or a value outside the allowed range.

### 429 Too Many Requests

The caller has made requests too frequently according to a limit. A response can include retry guidance such as `Retry-After`.

## Server error statuses

### 500 Internal Server Error

An unexpected server-side problem prevented completion. Do not include stack traces or secrets in a public error body.

### 502 Bad Gateway

A gateway or proxy received an invalid response from an upstream service.

### 503 Service Unavailable

The service is temporarily unable to handle the request. A retry delay may be included when known.

### 504 Gateway Timeout

A gateway did not receive a timely response from an upstream service.

## Choose status by the actual outcome

Do not choose a status only because it appears familiar. Decide what happened:

1. Was the request received and understood?
2. Was the operation completed, accepted for later, or rejected?
3. Is the issue with request content, authentication, permission, current state, or the service?
4. Is there a response representation or a location the client should use?
5. Should the client retry, correct input, authenticate, or stop?

The same situation should produce consistent statuses across endpoints. Error bodies can provide machine-readable codes and safe descriptions for user-facing messages.

## Do not leak sensitive existence information

For protected resources, returning `403` versus `404` can reveal whether an identifier exists. The API should choose a policy deliberately and apply it consistently. Security and product requirements may prefer a uniform not-found response for unauthorized callers.

## Solved exercises

### Exercise 1: Select the creation status

A new record is created and returned to the caller. Which status is a common choice?

**Solution:** `201 Created`.

### Exercise 2: Differentiate 401 and 403

A caller supplied no valid credentials. Which status is commonly used? What if the caller is authenticated but not allowed to perform the action?

**Solution:** Missing or invalid authentication commonly produces `401`. An authenticated caller who is refused permission commonly receives `403`, subject to the service's disclosure policy.

### Exercise 3: Identify an invalid media type

A client sends XML to an endpoint that only accepts JSON. Which status may be appropriate?

**Solution:** `415 Unsupported Media Type` may be appropriate.

## Solved coding challenge: Match outcomes to statuses

**Challenge:** Choose a status for each outcome: note created, invalid title, no credentials, authenticated caller lacks permission, too many requests, temporary outage.

**Solution:**

```text
Note created                         -> 201 Created
Invalid title                        -> 400 or 422, according to API convention
No valid credentials                 -> 401 Unauthorized
Authenticated caller lacks permission -> 403 Forbidden, or a deliberate disclosure-safe 404
Too many requests                    -> 429 Too Many Requests
Temporary outage                     -> 503 Service Unavailable
```

The API should choose and document a consistent validation convention, especially when deciding between `400` and `422`.

## Chapter checkpoint

- `200`, `201`, `202`, and `204` describe different success outcomes.
- `400`, `401`, `403`, `404`, `409`, `415`, `422`, and `429` represent different request or access conditions.
- `500`, `502`, `503`, and `504` indicate server-side or gateway problems.
- Choose a status based on what actually happened and keep behavior consistent.
- Next, learn REST constraints and the reasoning behind resource-oriented APIs.

## References

- [RFC 9110: Status Codes](https://www.rfc-editor.org/rfc/rfc9110#name-status-codes)
