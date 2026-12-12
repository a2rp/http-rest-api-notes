# Chapter 011 - Use HTTP Headers with Purpose

## Goal

Headers carry metadata alongside an HTTP request or response. They describe context such as the content format, accepted formats, caching instructions, or authentication. This chapter shows how to read and choose headers without treating them as arbitrary text.

## Header structure

A human-readable HTTP/1.1 header is written as a name, a colon, and a value:

```http
Accept: application/json
```

The name identifies the field. The value follows the colon. Header names are case-insensitive, so `Content-Type` and `content-type` refer to the same field. Use a consistent style in examples to make them easier to scan.

Headers appear after the start line and before the blank line separating headers from a body:

```http
POST /v1/tasks HTTP/1.1
Host: tasks.example.test
Content-Type: application/json
Accept: application/json

{"title":"Review the API contract"}
```

## Request headers

Request headers provide context about what the client is sending or can receive.

### Host or authority

The intended hostname helps route the request when infrastructure serves more than one host. The exact wire representation depends on the HTTP version.

### Accept

`Accept` describes response media types the client can process:

```http
Accept: application/json
```

It does not declare the format of the request body.

### Content-Type

`Content-Type` describes the media type of the body being sent:

```http
Content-Type: application/json
```

Include it when the request has content and the server needs to know how to parse that content.

### Authorization

`Authorization` carries credentials using an authentication scheme specified by the API:

```http
Authorization: Bearer example-token
```

This is a placeholder, not a real credential. Keep real tokens private, use HTTPS, and avoid logging them.

## Response headers

Response headers describe the returned message or how it should be handled.

### Content-Type

It describes the response body's media type, such as `application/json` or `text/plain`.

### Location

`Location` can identify a newly created resource or another relevant destination:

```http
Location: /v1/tasks/31
```

### Cache-Control

`Cache-Control` communicates caching instructions. For example, `no-store` tells caches not to store the response. Choose directives based on privacy and freshness requirements.

### ETag

An `ETag` can identify a particular representation version. A client can later send a conditional request using it. This can help avoid transferring unchanged data or overwriting a newer version.

## Two important content headers

Keep these two roles separate:

```http
Content-Type: application/json
Accept: application/json
```

- `Content-Type` answers: what format is the body in this message?
- `Accept` answers: what response format can this client handle?

For a request carrying JSON and expecting JSON back, both headers may be useful. For a request with no body, a request `Content-Type` may not be needed.

## Multiple values and repeated headers

Some header fields allow multiple values. Some can be combined into a comma-separated list, while others have rules that make repeated lines meaningful. The rules belong to each header's definition. Do not combine or split header values blindly.

An `Accept` example might list more than one supported format:

```http
Accept: application/json, text/plain
```

The server can choose a supported format according to the negotiation rules and its API contract.

## Header safety

Treat header values as input. Validate values that affect routing, authorization, or application behavior. Do not trust a client to send well-formed or authorized values.

Avoid recording sensitive headers such as `Authorization` in plain application logs. If debugging requires request metadata, redact credentials and private data before storing or sharing the logs.

## Do not invent headers casually

Custom headers can be useful when a contract defines them, but adding a header does not automatically make the server understand it. Document custom behavior and use standard fields where they already express the requirement. Keep names and semantics consistent across endpoints.

## Solved exercises

### Exercise 1: Choose the correct content header

A client sends a JSON request body. Which header declares the body's format?

**Solution:** `Content-Type: application/json` declares the request body's format.

### Exercise 2: Choose the response preference header

A client can parse JSON and asks the server to return JSON if available. Which header expresses this preference?

**Solution:** `Accept: application/json` expresses the response media type the client can process.

### Exercise 3: Should a real token be logged?

An engineer wants to copy a full `Authorization` header into a shared debugging log. Is this safe?

**Solution:** No. It can expose a credential. Redact the value and keep real credentials out of logs and screenshots.

## Solved coding challenge: Add the right headers

**Challenge:** A client creates a note by sending JSON and wants a JSON response. Write the relevant headers and explain each one.

**Solution:**

```http
Content-Type: application/json
Accept: application/json
```

`Content-Type` describes the JSON body being sent. `Accept` says the client can handle a JSON response. Authentication headers should be added only if the API contract requires them, and their values must be protected.

## Chapter checkpoint

- Headers add metadata to a request or response.
- Header names are case-insensitive.
- `Content-Type` describes a body, while `Accept` describes acceptable response formats.
- `Authorization` values are sensitive and should be redacted from logs.
- Use standard headers where possible and document custom behavior.
- Next, examine request bodies and content types.

## References

- [MDN: HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
