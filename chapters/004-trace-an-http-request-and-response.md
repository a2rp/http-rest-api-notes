# Chapter 004 - Trace an HTTP Request and Response

## Goal

An HTTP exchange is more than a line of text sent to a server. The client prepares a request, establishes a route to the server, sends the message, and interprets the response. This chapter follows that journey in order.

## The exchange at a glance

```text
1. Client decides what resource and action it needs
2. Client resolves the server name and establishes a connection
3. Client sends an HTTP request
4. Server parses, validates, and handles the request
5. Server sends an HTTP response
6. Client checks the result and updates its behavior
```

Some details depend on the protocol version and the existing connection. The sequence above is a learning model, not a promise that every request creates a new connection.

## Step 1: Build the request

The client selects a method, destination, headers, and optional body based on the API contract. For example, a request to read one product might be:

```http
GET /products/18 HTTP/1.1
Host: shop.example
Accept: application/json
```

The client asks to read product 18 and says that JSON is an acceptable response format. The request has no body in this example.

## Step 2: Find and reach the server

The client uses the destination hostname to identify where the server can be reached. A name lookup can translate a hostname into network address information. The client then establishes or reuses a network connection. For an HTTPS destination, TLS protects the connection and verifies the server identity according to certificate rules.

DNS, connections, and TLS each have their own detailed chapters later. At this stage, remember that a request can fail before the server's application code receives it. A name lookup failure, connection refusal, or certificate problem is different from an HTTP error response.

## Step 3: Send the HTTP message

The client sends the request over the connection. Headers describe metadata, such as the host, accepted response formats, or authentication context. If the operation needs input, the request can also include a body.

For example, creating a task might use:

```http
POST /tasks HTTP/1.1
Host: tasks.example
Content-Type: application/json
Accept: application/json

{"title":"Review API notes"}
```

`Content-Type` describes the request body. `Accept` describes a format the client can receive. These headers answer different questions.

## Step 4: Process the request on the server

The server may perform several checks before changing anything:

1. Parse the HTTP message.
2. Route the method and path to the correct handler.
3. Authenticate the caller when required.
4. Check whether the caller may perform the operation.
5. Validate headers, query parameters, and body fields.
6. Apply business rules and interact with data stores or other services.
7. Prepare a status code, response headers, and optional body.

Not every API has the same internal design. The contract should still make the externally visible behavior predictable.

## Step 5: Return a response

A response reports what happened. For a newly created task, the server might return:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"id":31,"title":"Review API notes"}
```

The status communicates that the server created a resource. The response body includes its identifier and fields. Another API may return a different representation, so clients should follow the actual contract.

## Step 6: Interpret the result

The client should check the response status before treating the operation as successful. It can then parse a body if one exists and if its format is supported.

Possible outcomes include:

- A success status and useful response data.
- A client error, such as invalid input or missing permission.
- A server error, such as a temporary failure while processing the request.
- No HTTP response because the request could not reach an HTTP server or the connection ended unexpectedly.

These cases should not be treated as interchangeable. For example, a timeout after sending a create request does not prove that the server did nothing. The client may need an idempotency strategy before safely retrying. That topic appears later.

## Status response versus network failure

An HTTP status exists only if the client received an HTTP response. A status such as `404` means a server or intermediary returned an HTTP message saying the resource was not found. A DNS failure is not a `404`; it occurs before an HTTP response is available.

```text
Name lookup fails      -> no HTTP status received
Server returns 404     -> HTTP response received with status 404
Server returns 503     -> HTTP response received with status 503
```

This distinction makes troubleshooting much clearer.

## Solved exercises

### Exercise 1: Put the steps in order

Arrange these stages: server processes request, client builds request, client reads response, server returns response.

**Solution:** The client builds the request, the server processes it, the server returns a response, and the client reads the response.

### Exercise 2: Interpret a response

A request to create a note receives status `201` and a JSON object containing `id: 8`. What does the status tell the client, and why is the identifier useful?

**Solution:** Status `201` reports that a resource was created. The identifier lets the client refer to the new note in later requests, such as reading or updating it.

### Exercise 3: Distinguish failure types

A hostname cannot be resolved. Should the client report that it received HTTP status `404`?

**Solution:** No. The client did not receive an HTTP response, so there is no HTTP status to report. It should describe a name resolution or connectivity failure.

## Solved coding challenge: Trace a search request

**Challenge:** A client searches for books whose titles contain the word `forest`. Show a possible request, a successful response, and the client's next step.

**Solution:**

```http
GET /books?title=forest HTTP/1.1
Host: library.example
Accept: application/json
```

Possible response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"items":[{"id":42,"title":"The Quiet Forest"}],"count":1}
```

The client checks for a successful status, parses the JSON according to the API contract, and displays the matching book. If the request fails before an HTTP response arrives, it should show a connection-related message rather than pretending the search returned no matches.

## Chapter checkpoint

- The client builds a request, reaches a server, sends it, and interprets the response.
- The server routes and validates the request before performing its operation.
- Headers describe request or response metadata; bodies carry optional content.
- HTTP status codes are different from failures that happen before an HTTP response.
- Next, inspect the parts of a URL.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
