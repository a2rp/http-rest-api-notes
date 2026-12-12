# Chapter 012 - Send Bodies and Choose Content Types

## Goal

An HTTP body carries content when an operation needs to send or return data. The `Content-Type` header tells the receiver how to interpret that content. This chapter compares common body formats and explains how to handle empty bodies.

## What a body is for

A body can contain structured input, a text document, form fields, an uploaded file, or a server response. A body is optional. A request that only retrieves a resource may not need one, while creating or updating a resource often does.

```http
POST /v1/notes HTTP/1.1
Content-Type: application/json

{"title":"Plan the week"}
```

The JSON object is the body. The blank line before it marks the boundary between headers and content in this readable HTTP/1.1 example.

## Media types

A media type names a content format. It has a type and subtype, sometimes followed by parameters.

| Media type | Common purpose |
| --- | --- |
| `application/json` | Structured data represented as JSON |
| `text/plain` | Plain text |
| `text/html` | HTML document content |
| `application/xml` | XML data |
| `application/x-www-form-urlencoded` | Form fields encoded as key-value pairs |
| `multipart/form-data` | Form fields that may include files |
| `application/octet-stream` | Generic binary content |

Use the media type that matches the body and the API contract. A file extension alone does not define the HTTP media type.

## JSON request body

JSON can represent objects, arrays, strings, numbers, booleans, and null. For example:

```http
POST /v1/tasks HTTP/1.1
Content-Type: application/json

{"title":"Call the library","done":false,"priority":2}
```

The server should parse JSON and validate its shape. A value that is syntactically valid JSON can still violate the API contract. For example, `{"priority":"high"}` may be invalid if the contract expects a number.

Use a JSON serializer in application code instead of concatenating strings. A serializer correctly handles quotes, backslashes, Unicode text, and other special characters.

## Form-encoded data

Traditional HTML forms can send fields using `application/x-www-form-urlencoded`:

```text
title=Read+the+API+guide&done=false
```

Special characters are encoded so that separators are not confused with field values. Form-encoded data is convenient for simple fields, but APIs should clearly document its expected field names and types.

## Multipart data and files

`multipart/form-data` can carry several named parts in one request, including text fields and files. A client library should construct the multipart boundaries and headers. Do not hand-write boundary values unless you have a very specific protocol need.

File upload endpoints should define allowed file types, maximum sizes, naming rules, and security checks. A file name supplied by a client is untrusted input. Avoid trusting the extension or declared media type as proof of the file's actual content.

## Binary data

Some APIs send or receive raw binary bytes. `application/octet-stream` can be used when the data is generic binary content. The contract should explain how clients identify the file, set size limits, and handle partial failures.

## Body format is not the same as body meaning

The media type says how to parse content. The API schema says what fields mean and which are valid.

```json
{"title":"Plan the week","done":false}
```

JSON syntax tells a parser that `title` is a string and `done` is a boolean. The API contract must still say whether `title` is required and whether `done` can be changed by the caller.

## Empty bodies

An operation can succeed without returning a body. For example, a response with status `204` indicates no response content. A client should check whether a body exists before attempting to parse it.

Likewise, not every request method should carry a body. Follow the method semantics and API contract. Some intermediaries and clients may handle unusual combinations inconsistently.

## Size and validation

Large bodies consume bandwidth, memory, and processing time. APIs should set reasonable size limits, reject malformed content safely, and avoid expensive processing before basic validation. Clients should handle size limits and validation errors gracefully.

Never assume that a content type supplied by the client is accurate. Validate and safely process uploaded content on the server.

## Solved exercises

### Exercise 1: Match body and media type

A request body is a JSON object. Which `Content-Type` should ordinarily describe it?

**Solution:** `application/json`.

### Exercise 2: Is valid JSON necessarily valid input?

The request body `{"age":"twenty"}` parses as JSON, but the API expects `age` to be an integer. Is the request valid for that API?

**Solution:** No. It is syntactically valid JSON but violates the API's field type rule.

### Exercise 3: Handle an empty response

A client receives a successful response with status `204`. What should it do before parsing JSON?

**Solution:** It should recognize that the response has no content and skip body parsing.

## Solved coding challenge: Choose a request body format

**Challenge:** A client needs to send a task title and a boolean completion value. Choose a suitable format and write the request body and content type.

**Solution:**

```http
Content-Type: application/json

{"title":"Review the chapter","done":false}
```

JSON is a suitable format for this structured object. The client should serialize it with a JSON library. The server should validate that `title` is a string and `done` is a boolean before using the values.

## Chapter checkpoint

- A body carries optional message content.
- `Content-Type` names the body's media type.
- JSON syntax and API validation are separate checks.
- Form-encoded, multipart, and binary bodies serve different use cases.
- Do not parse a body when the response has no content.
- Next, learn JSON structures in more detail.

## References

- [MDN: MIME types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types)
