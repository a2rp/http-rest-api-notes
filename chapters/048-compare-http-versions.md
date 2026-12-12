# Chapter 048 - Compare HTTP/1.1, HTTP/2, and HTTP/3

## What you will learn

HTTP has changed over time to move web traffic more efficiently. The versions share the same familiar ideas: requests, responses, methods, headers, status codes, and optional bodies. They differ mainly in how messages travel between a client and a server.

After this chapter, you will be able to describe the practical differences between HTTP/1.1, HTTP/2, and HTTP/3, choose useful clues when debugging, and avoid assuming that a newer version changes what an API endpoint means.

## Start with the shared model

An application still asks for a resource or sends data. For example, a client can request a profile with `GET`, send a new order with `POST`, and receive a status such as `200`, `201`, or `404`. Headers can describe content type, authorization, caching, and other request or response details.

Think of the HTTP version as the rules for packaging and transporting those messages. It usually does not change the meaning of `GET /products` or the JSON returned by that endpoint.

## HTTP/1.1: familiar text messages

HTTP/1.1 is the long-established version that many learners first see in examples. A request is represented in a readable text form, conceptually like this:

```http
GET /api/products HTTP/1.1
Host: shop.example
Accept: application/json
```

The response has a status line, headers, a blank line, and possibly a body:

```http
HTTP/1.1 200 OK
Content-Type: application/json

[{"id":1,"name":"Notebook"}]
```

HTTP/1.1 can reuse a connection, but requests on a single connection are generally handled in order. Browsers and clients may open multiple connections to reduce waiting when many resources are requested.

### When the order causes delay

Imagine one connection is carrying requests for a large image and a small icon. If the large response occupies the connection first, the small response may have to wait behind it. Opening additional connections can help, but uses more connection resources.

## HTTP/2: multiple streams on a connection

HTTP/2 keeps the same application-level HTTP concepts but sends data using binary frames rather than the HTTP/1.1 text layout. It can interleave frames from multiple streams over one connection. This is called multiplexing.

For example, a browser can request a page, a stylesheet, and several images. Their data can make progress on separate streams over the same connection instead of each response needing to wait for the previous response to finish.

HTTP/2 also compresses repeated header information to reduce overhead. It uses stream and connection flow control to help manage how much data is in flight. These are transport details; the endpoint's method, path, status, and representation still matter to the application.

### Why multiplexing helps

Suppose a page needs three resources:

1. `GET /page-data`
2. `GET /theme.css`
3. `GET /logo.svg`

With HTTP/2, each request is associated with a stream. Frames from different streams can be interleaved. A slow response does not necessarily prevent all other streams from making progress. The connection itself is still shared, so network congestion or a broken connection can affect every stream on it.

## HTTP/3: HTTP semantics over QUIC

HTTP/3 carries HTTP over QUIC, a transport protocol built on UDP. QUIC provides encrypted connections and independent streams. This design can reduce delays when a packet for one stream is lost, because unrelated streams can continue without waiting for that lost packet to be retransmitted for the whole connection.

The use of UDP does not mean that an application developer must manually build UDP packets. A browser, operating system, networking library, and server handle the transport. API code still works with methods, URLs, headers, status codes, and bodies.

HTTP/3 commonly uses TLS as part of the QUIC connection setup. A client and server may negotiate which HTTP version they can use. The actual choice depends on support and network conditions, so an application should not assume every connection uses the newest version.

## Compare the versions

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
| --- | --- | --- | --- |
| Message framing | Readable text syntax | Binary frames | Binary frames carried by QUIC |
| Multiplexing | Typically multiple connections are used to handle concurrent work | Multiple streams share a connection | Independent streams share a QUIC connection |
| Transport | TCP | TCP | QUIC over UDP |
| Header compression | Limited connection reuse, no HTTP/2-style header compression | Header compression | Header compression adapted for HTTP/3 |
| Encryption | Can be used with or without TLS, depending on deployment | Commonly deployed with TLS in browsers | QUIC connections are encrypted |
| Application concepts | Methods, paths, headers, status, bodies | Same | Same |

This table is a practical overview. Implementations and deployments can differ, and the protocol version is usually negotiated by client and server software.

## A practical example

The following is an application-level request description. It is useful whether the connection uses HTTP/1.1, HTTP/2, or HTTP/3:

```text
Method: GET
Path: /api/books/42
Accept: application/json
```

An appropriate response might be:

```text
Status: 200
Content-Type: application/json
Body: {"id":42,"title":"River Maps"}
```

Changing the negotiated HTTP version does not automatically change the JSON structure, route, or status code. If one version appears to fail, compare the actual request and response first, then inspect connection negotiation, proxy support, and server logs.

## Common misconceptions

- **“HTTP/2 means the API needs new routes.”** Routes and HTTP semantics can remain unchanged.
- **“HTTP/3 means application code must send UDP.”** The client and server's networking stack handle QUIC and UDP.
- **“Multiplexing makes every request faster.”** It can improve concurrent transfers, but distance, congestion, server work, payload size, and device performance still matter.
- **“A server supports HTTP/3, so every user will use it.”** Clients and networks need compatible support, and negotiation can select another version.
- **“If the response body differs, the protocol version must be the cause.”** First inspect application changes, caches, content negotiation, and the exact request.
- **“HTTP/1.1 is insecure by definition.”** Security depends on configuration and the full connection setup, including whether encryption is used.

## Debugging checklist

When a client reports a protocol-related problem:

1. Record the method, path, request headers, status, response headers, and a safe sample of the body.
2. Check which HTTP version the client actually negotiated.
3. Compare behavior with another supported client or network, if available.
4. Check whether a proxy, gateway, load balancer, or server supports the negotiated version.
5. Check server and intermediary logs for connection, timeout, or negotiation errors.
6. Avoid logging passwords, access tokens, or private personal data while collecting evidence.

## Exercises with solutions

### Exercise 1: Identify the shared concepts

**Question:** Which items normally keep their application meaning across HTTP versions: method, status code, JSON body, or frame encoding?

**Solution:** Method, status code, and JSON body are application-level concepts that keep their meaning. Frame encoding is a protocol transport detail and differs by version.

### Exercise 2: Pick a likely benefit

**Question:** A page requests many small resources. Which HTTP/2 feature can let their data make progress over one connection?

**Solution:** Multiplexing multiple streams over one connection can allow the resource transfers to make progress without requiring each response to finish before another begins.

### Exercise 3: Understand HTTP/3 wording

**Question:** Does an API developer need to manually create UDP packets to use HTTP/3?

**Solution:** No. The HTTP client and server networking implementations handle QUIC and UDP. The API developer uses the HTTP client interface.

### Exercise 4: Diagnose a changed response

**Question:** A request returns a different JSON field after a deployment. What should you inspect before blaming HTTP/2?

**Solution:** Compare the exact request, application version, route, content negotiation headers, cache state, server logs, and response headers/body. A different protocol version does not by itself imply a different JSON schema.

### Exercise 5: Choose a safe diagnostic

**Question:** Which is safer to store in a bug report: the negotiated protocol version and status code, or a complete authorization header?

**Solution:** Store the protocol version and status code. Do not include a complete authorization header because it may expose a usable credential.

## Coding challenge: Compare two captured responses

Write a small language-neutral routine that accepts two captured API exchanges and reports whether their application-level behavior matches. Ignore transport version and frame details. Compare method, path, status, content type, and parsed JSON body.

### Solved challenge

```text
function sameApiBehavior(first, second):
    if first.method != second.method:
        return false

    if first.path != second.path:
        return false

    if first.status != second.status:
        return false

    if normalizeMediaType(first.contentType) != normalizeMediaType(second.contentType):
        return false

    firstJson = parseJson(first.body)
    secondJson = parseJson(second.body)

    return firstJson == secondJson

function normalizeMediaType(value):
    if value is missing:
        return ""
    return lowercase(trim(text before first semicolon in value))
```

For example, `application/json; charset=utf-8` and `application/json` normalize to the same media type. The routine deliberately ignores HTTP version because this comparison is about application behavior. In production, handle invalid JSON and missing fields explicitly, and avoid placing secret values in diagnostic output.

## Key takeaways

- HTTP versions share the core request and response concepts used by APIs.
- HTTP/1.1 uses readable message syntax and often relies on multiple connections for concurrency.
- HTTP/2 uses binary frames and multiplexed streams over a connection.
- HTTP/3 uses QUIC over UDP and independent streams.
- A protocol version can affect transport behavior without changing an endpoint's intended API contract.
- Debug the exact exchange and negotiated version, and keep credentials out of diagnostic logs.

## References

- [HTTP specifications: HTTP/1.1, HTTP/2, HTTP/3](https://www.rfc-editor.org/rfc/rfc9110)
