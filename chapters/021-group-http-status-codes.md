# Chapter 021 - Group HTTP Status Codes

## Goal

An HTTP status code is a three-digit signal in a response. Its first digit places it in a broad class, which helps clients understand whether the response is informational, successful, a redirect, a client error, or a server error.

## The five status classes

| First digit | Class | General meaning |
| --- | --- | --- |
| 1 | Informational | The request is continuing or protocol negotiation is in progress |
| 2 | Success | The request was received, understood, and handled successfully |
| 3 | Redirection | More action or another location may be involved |
| 4 | Client error | The request could not be fulfilled as sent or is not allowed |
| 5 | Server error | The server failed to handle an apparently valid request |

The class is a useful first clue, not the whole API contract. Clients often need to distinguish individual codes within a class.

## Informational responses: 1xx

Informational responses are protocol-level signals that do not usually represent the final result of an API operation. Many application developers rarely handle them directly because an HTTP client library manages the details.

Do not mistake an informational response for the final success or error. The client should use the final response provided by its HTTP library.

## Success responses: 2xx

Common success codes include:

- `200 OK`: a request succeeded, often with a response representation.
- `201 Created`: a resource was created.
- `202 Accepted`: work was accepted but may not be complete yet.
- `204 No Content`: the request succeeded and the response has no body.
- `206 Partial Content`: the response contains a selected portion of a representation.

The client should still check whether the response contains a body and which media type it uses. A `204` should not be parsed as JSON.

## Redirection responses: 3xx

Redirection responses can direct a client to another location or indicate that a cached representation remains valid. A client library may follow some redirects automatically. For API requests, inspect redirect behavior carefully, especially when credentials or request bodies are involved.

An API should document whether clients can expect redirects. Do not assume every HTTP client forwards sensitive headers to a different host in the same way.

## Client error responses: 4xx

Common client error codes include:

- `400 Bad Request`: the request could not be processed as sent.
- `401 Unauthorized`: valid authentication is missing or not accepted.
- `403 Forbidden`: the server refuses the operation for this caller.
- `404 Not Found`: the resource or route is not available.
- `405 Method Not Allowed`: the target does not support that method.
- `409 Conflict`: the request conflicts with current resource state.
- `415 Unsupported Media Type`: the body format is not supported.
- `422 Unprocessable Content`: the body may be understood but violates processing rules.
- `429 Too Many Requests`: a rate limit applies.

The names are historical and can be confusing. Read the numeric code and API-specific error details rather than interpreting a word in isolation.

## Server error responses: 5xx

Common server error codes include:

- `500 Internal Server Error`: an unexpected server failure occurred.
- `502 Bad Gateway`: a gateway received an invalid response from an upstream service.
- `503 Service Unavailable`: the service cannot handle the request temporarily.
- `504 Gateway Timeout`: a gateway did not receive an upstream response in time.

Clients should avoid exposing stack traces or internal systems to end users. They can show a safe message and, if appropriate, a retry option based on the API's guidance.

## Status is not the whole response

Two responses can have the same status but different useful metadata. The body can carry an error code, a validation field list, or a request identifier. Headers can include a retry delay or a location. The API contract should define how clients use those details.

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json

{"error":{"code":"rate_limited","message":"Try again later."}}
```

The status communicates the broad result. The header and body provide additional information.

## Client handling pattern

A client can group responses before handling individual cases:

```text
if status is in 200 range:
    handle success and parse body only when present
else if status is in 300 range:
    handle redirect or validation behavior defined by the client library
else if status is in 400 range:
    report an input, authentication, permission, or rate-limit issue
else if status is in 500 range:
    report a service-side failure and follow retry guidance
```

The exact logic should use the API contract. Not all 4xx errors are fixed by changing input, and not all 5xx errors are safe to retry.

## Solved exercises

### Exercise 1: Identify the class

Which class contains status `404`?

**Solution:** `404` is in the 4xx client error class.

### Exercise 2: Identify creation success

Which status commonly indicates that the server created a resource?

**Solution:** `201 Created` commonly indicates successful resource creation.

### Exercise 3: Is every 5xx safe to retry immediately?

Should a client instantly repeat every request that receives a 5xx response?

**Solution:** No. The operation might have completed before the error, retrying could duplicate work, and the service may provide a retry delay. Follow method semantics and the API's retry guidance.

## Solved coding challenge: Route status handling

**Challenge:** Write pseudocode that handles a 204 success, a 422 validation error, and a 503 service error differently.

**Solution:**

```text
if status == 204:
    report success without parsing a body
else if status == 422:
    parse the documented validation details and help correct the input
else if status == 503:
    show a temporary service message and honor documented retry guidance
```

The client should not parse a body blindly. It should check whether the response includes content and follow its declared media type.

## Chapter checkpoint

- The first digit groups a status into one of five classes.
- 2xx means success, 3xx involves redirection, 4xx reports request or access problems, and 5xx reports server-side failures.
- Individual status codes and API contracts matter more than the broad class alone.
- Check headers and bodies for useful details, but do not expose internal diagnostics.
- Next, learn how to choose common status codes consistently.

## References

- [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
