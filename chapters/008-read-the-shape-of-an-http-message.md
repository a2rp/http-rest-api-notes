# Chapter 008 - Read the Shape of an HTTP Message

## Goal

HTTP requests and responses have a recognizable structure. Knowing that structure makes API documentation, logs, and debugging output easier to read. This chapter introduces the shared message layout before later chapters examine each field in detail.

## The general message pattern

An HTTP message is made from a starting line, headers, a blank line, and an optional body.

```text
Start line
Header name: header value
Another-Header: another value

Optional message body
```

The blank line separates the header section from the body. Without recognizing that boundary, it is easy to mistake body text for another header.

## Request message

A request start line commonly identifies the method, request target, and protocol version. The headers follow it.

```http
GET /v1/books/42 HTTP/1.1
Host: api.example.test
Accept: application/json

```

There is no body shown here. A read request often has no body, although protocol rules and API contracts should be followed rather than relying on assumptions.

A request that carries JSON has a body after the blank line:

```http
POST /v1/books HTTP/1.1
Host: api.example.test
Content-Type: application/json
Accept: application/json

{"title":"The Quiet Forest"}
```

The body is not another header. It is the JSON data supplied to the server.

## Response message

A response start line commonly includes the protocol version, a status code, and a short reason phrase. Headers follow, then a blank line and an optional body.

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /v1/books/42

{"id":42,"title":"The Quiet Forest"}
```

The code `201` reports that a resource was created. `Content-Type` describes the response body format. `Location` identifies the created resource in this example.

## Headers are metadata

Headers add information about a message. Depending on the header, they can describe the destination, content format, accepted formats, caching rules, authentication context, or other behavior.

Request example:

```http
Accept: application/json
Authorization: Bearer example-token
```

Response example:

```http
Content-Type: application/json
Cache-Control: no-store
```

The token above is a placeholder only. Never copy real credentials into example notes, public logs, or screenshots.

Header names are case-insensitive in HTTP. Keep a consistent readable capitalization style in documentation. Some headers can appear more than once or contain multiple values according to their defined syntax.

## The body can be absent

Many messages have no body. A response can report a result using only a status and headers, and some methods are specifically used to inspect metadata without receiving the representation body. When a body exists, its format should be identified with the appropriate metadata, usually `Content-Type`.

Do not guess a body format from its appearance when the response provides a content type. Parse it according to the API contract and the declared media type.

## Message boundaries and real network transport

The examples in this course are human-readable representations. A real HTTP implementation handles message framing and transport details. HTTP/1.1 text messages conventionally use a blank line between headers and body. Other HTTP versions encode fields differently on the wire while preserving the same core request and response meaning.

Use a maintained HTTP client library for application code. Manually assembling raw network messages is error-prone and usually unnecessary.

## Read the structure top to bottom

When inspecting a message, read it in this order:

1. Identify whether it is a request or response.
2. Read the start line to find the method and target, or the status.
3. Read headers for metadata relevant to the question.
4. Find the blank line.
5. Interpret the body using its declared format and the API contract.

This order prevents confusing a status code with a body value or an HTTP header with JSON data.

## Solved exercises

### Exercise 1: Find the body boundary

In the request below, where does the body begin?

```http
POST /notes HTTP/1.1
Content-Type: application/json

{"title":"Plan the week"}
```

**Solution:** The body begins after the blank line. It is `{"title":"Plan the week"}`.

### Exercise 2: Read the response status

What is the response status code, and what does its content type describe?

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"items":[]}
```

**Solution:** The status code is `200`. `Content-Type: application/json` describes the format of the response body.

### Exercise 3: Is this a header?

In the following message, is `{"active":true}` a header or the body?

**Solution:** It is the body because it appears after the blank line that ends the headers.

## Solved coding challenge: Annotate a message

**Challenge:** Annotate each part of this exchange as request line, header, response status line, or body.

```http
GET /tasks/31 HTTP/1.1
Host: tasks.example.test
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json

{"id":31,"title":"Review"}
```

**Solution:**

```text
GET /tasks/31 HTTP/1.1     request start line
Host: ...                  request header
Accept: ...                request header
HTTP/1.1 200 OK            response status line
Content-Type: ...          response header
{"id":31,...}             response body
```

The empty line before the response separates request headers from any request body. The empty line before the JSON separates response headers from the response body.

## Chapter checkpoint

- A message has a start line, headers, a blank line, and an optional body.
- Requests and responses have different start-line meanings.
- Headers describe message metadata; the body carries optional content.
- `Content-Type` describes a body's media type.
- Next, inspect request start lines and request components in more detail.

## References

- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
