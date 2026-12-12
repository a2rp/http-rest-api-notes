# Chapter 016 - Use GET and HEAD for Reading

## Goal

`GET` retrieves a representation of a resource. `HEAD` asks for response metadata without the representation body. Both are safe methods by design, which means the requested operation is not intended to change application state.

## GET retrieves a representation

A `GET` request asks the server for information at a target:

```http
GET /v1/books/42 HTTP/1.1
Host: library.example.test
Accept: application/json
```

A successful response might be:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":42,"title":"The Quiet Forest","available":true}
```

The representation is the data returned for the resource. It may be JSON, text, or another media type supported by the API.

## Use query parameters to refine a read

To filter or paginate a collection, an API commonly uses query parameters:

```http
GET /v1/books?author=sen&limit=10 HTTP/1.1
Host: library.example.test
Accept: application/json
```

The API contract should define the meaning and allowed values. A server should validate query values and enforce reasonable limits.

## GET should be safe

Safe means the requested operation is not intended to change the resource state. A server may still record logs, metrics, or access timestamps. Those incidental effects do not change the intended semantics of retrieval.

Do not make `GET` delete a record, charge a payment, or change an important setting. Links can be followed by users, automated previews, or other clients. Use a method that matches the action and require appropriate authorization.

## GET should not depend on a request body

Some implementations may allow a `GET` body, but it is not a dependable general pattern for API input. Clients, intermediaries, and tooling may not handle it consistently. Put ordinary filters and search terms in the query string, or design an appropriate operation for complex search input.

If search criteria are large or sensitive, review the API design carefully. A body is not automatically private, and a `POST` search endpoint should be documented with clear semantics.

## HEAD checks metadata

`HEAD` is like `GET`, except that the server does not send the representation body. It can be useful to inspect headers such as content length, content type, or validators before fetching a larger representation.

```http
HEAD /v1/manual.pdf HTTP/1.1
Host: files.example.test
```

A successful response can include metadata headers and no body:

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Length: 58200
ETag: "manual-v4"
```

The server should provide the same relevant headers that a corresponding `GET` response would provide, subject to normal protocol rules. Clients should not expect a body from `HEAD`.

## Caching and conditional reads

Responses to `GET` can be cached when the server's caching rules allow it. Conditional request headers can let a client ask whether a representation changed since a previous response. This can save bandwidth, but the cache policy must respect privacy and freshness needs.

Do not assume every response is safe to cache. Personalized responses may require restrictive cache directives. Later chapters explain caching and entity tags in detail.

## Error responses

A `GET` can return errors like any other HTTP request. For example:

- `404` can indicate that the requested resource is not found.
- `401` can indicate missing or invalid authentication.
- `403` can indicate that the caller is not allowed to access it.
- `429` can indicate that a rate limit was exceeded.
- `503` can indicate a temporary service problem.

The exact response depends on the API contract and security policy. Do not reveal whether a protected resource exists if that detail would expose sensitive information.

## Solved exercises

### Exercise 1: Choose GET or HEAD

A client needs to download a document's contents. Which method should it use?

**Solution:** `GET` retrieves the representation body.

### Exercise 2: Choose a method to check metadata

A client wants to inspect the document's content type and entity tag without downloading its body. Which method can it use?

**Solution:** `HEAD` can request response metadata without the representation body, if the server supports it for that resource.

### Exercise 3: Is a state change appropriate for GET?

An endpoint increments a user's paid credits every time `GET /credits/add` is called. Does that match safe `GET` semantics?

**Solution:** No. The requested operation changes application state. It should use an appropriate state-changing method and secure authorization.

## Solved coding challenge: Inspect before downloading

**Challenge:** Write two example requests for first checking metadata about a report and then retrieving the report. Use the same resource path.

**Solution:**

```http
HEAD /v1/reports/2026-summary.pdf HTTP/1.1
Host: files.example.test
```

If the metadata is acceptable, retrieve the representation:

```http
GET /v1/reports/2026-summary.pdf HTTP/1.1
Host: files.example.test
Accept: application/pdf
```

The `HEAD` response should be handled without parsing a body. The `GET` response can be downloaded if its status and media type match expectations.

## Chapter checkpoint

- `GET` retrieves a representation and is safe by design.
- Do not attach destructive side effects to `GET`.
- Query parameters commonly refine reads; a `GET` body is not a dependable general pattern.
- `HEAD` retrieves metadata without the representation body.
- Read responses can be cached or conditional according to server policy.
- Next, learn how `POST` submits data.

## References

- [RFC 9110: GET and HEAD](https://www.rfc-editor.org/rfc/rfc9110#name-get)
