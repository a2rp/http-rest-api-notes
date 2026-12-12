# Chapter 010 - Understand an HTTP Response

## Goal

An HTTP response tells a client what happened to its request and may include information or data needed for the next step. This chapter explains the status line, headers, body, and the choices a client should make after receiving a response.

## Response structure

A response commonly contains a status line, headers, a blank line, and an optional body:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"id":42,"title":"The Quiet Forest"}
```

The status line reports the outcome. Headers describe metadata. The blank line separates headers from the body. The JSON body contains the representation returned by the API.

## Status line

In a readable HTTP/1.1 example, the status line includes the protocol version, a three-digit status code, and a reason phrase. The status code is the key signal for program behavior. A reason phrase such as `OK` is descriptive text and should not be the only thing a client checks.

```text
HTTP/1.1 200 OK
```

The numeric status is `200`. A client library often exposes it as a number or enum. Response reason phrases may differ or be absent in other protocol versions.

## Response headers

Response headers can describe the body, caching rules, resource location, or other behavior. Examples include:

- `Content-Type: application/json` says the body is JSON.
- `Location: /books/42` can identify a newly created resource.
- `Cache-Control: no-store` gives caching instructions.
- `ETag: "v3"` can identify a representation version.

Headers are part of the API behavior. Clients should read the ones relevant to the operation rather than assuming every response has the same properties.

## Response body

A response body can contain JSON, plain text, an image, a file, or no content. The status code and headers help the client decide whether and how to parse it.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"items":[{"id":42,"title":"The Quiet Forest"}]}
```

Do not parse every response as JSON automatically. An empty response or a different media type may be correct for a particular operation.

## Common response patterns

### Successful read

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":42,"title":"The Quiet Forest"}
```

The client can parse the body and display the book if it understands the declared format.

### Successful creation

```http
HTTP/1.1 201 Created
Location: /books/42
Content-Type: application/json

{"id":42,"title":"The Quiet Forest"}
```

The response indicates that the server created a resource. The `Location` header can help the client address it later.

### Successful operation without a body

```http
HTTP/1.1 204 No Content
```

The status indicates success with no response representation. A client should not try to parse a missing body as JSON.

### Rejected input

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"error":{"code":"invalid_title","message":"Title is required."}}
```

The API reports that the request could not be accepted as supplied. The client can show a useful correction message, while avoiding raw internal details.

## Client response handling

A robust client should:

1. Distinguish a received HTTP response from a connection failure.
2. Inspect the status code.
3. Check the content type before parsing a body.
4. Handle an empty body when the response has no content.
5. Present a helpful result without exposing private technical details.
6. Record safe diagnostics when appropriate, excluding passwords and tokens.

Do not assume a request succeeded merely because the server replied. Error statuses are still valid HTTP responses.

## Parse according to media type

If the response declares JSON, parse it as JSON and handle malformed content as an error. If the response is plain text, do not feed it to a JSON parser. If the response is empty, skip body parsing.

The API contract should tell the client which media types and schemas to expect for success and failure responses.

## Solved exercises

### Exercise 1: Locate the status code

In `HTTP/1.1 404 Not Found`, what number should a client inspect?

**Solution:** The client should inspect the numeric status code `404`. The text `Not Found` is a human-readable reason phrase.

### Exercise 2: Handle an empty response

An API returns `204 No Content`. Should a client attempt to parse a JSON object from the response body?

**Solution:** No. The response indicates that it has no content. The client should treat the operation as successful without attempting to parse a missing body.

### Exercise 3: Select a parser

A response has `Content-Type: text/plain`. Should the client parse its body as JSON?

**Solution:** No. The client should follow the declared media type and the API contract. A plain text response should not be sent to a JSON parser.

## Solved coding challenge: Write a response handler

**Challenge:** Write language-neutral pseudocode that handles a successful JSON response, an empty success, an error response, and a network failure.

**Solution:**

```text
if no HTTP response was received:
    show a connection problem
else if status indicates failure:
    read a supported error body if present
    show a safe, useful error
else if response has no body:
    finish successfully without parsing
else if content type is JSON:
    parse JSON and use the returned data
else:
    handle the declared content type or report it is unsupported
```

This separates transport errors, HTTP errors, and parsing errors instead of treating all failures alike.

## Chapter checkpoint

- A response can include a status, headers, and an optional body.
- The numeric status is more useful for program logic than the reason phrase.
- `Content-Type` tells the client how to interpret a body.
- A successful response may have no body.
- Next, learn how to choose and interpret HTTP headers.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
