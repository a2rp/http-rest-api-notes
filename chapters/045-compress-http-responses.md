# Chapter 045 - Compress HTTP Responses

## Goal

Compression can reduce the number of bytes transferred between an API and a client. This chapter explains content negotiation for compression, the request and response headers, performance tradeoffs, and safe handling of sensitive responses.

## Why compress?

Text-based data such as JSON often contains repeated patterns that compress well. Smaller responses can reduce network transfer time and bandwidth use. Compression also uses CPU and can add processing delay, so it should be measured and configured deliberately.

Images, video, and already-compressed archive formats may gain little from additional compression. Recompressing them can waste CPU without making the response meaningfully smaller.

## Ask for supported encodings

A client can advertise encodings it can decode using `Accept-Encoding`:

```http
GET /v1/catalog HTTP/1.1
Host: shop.example.test
Accept: application/json
Accept-Encoding: gzip, br
```

The server or an intermediary chooses an acceptable encoding when available. The exact supported encodings depend on the client, server, and deployment.

## Identify the encoding of the response

The response can include `Content-Encoding`:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Encoding: gzip
Vary: Accept-Encoding

compressed response bytes
```

The body is compressed. The HTTP client library usually decompresses it automatically. `Content-Type` still describes the underlying representation format, while `Content-Encoding` describes a transformation applied to it.

## Content encoding versus transfer framing

`Content-Encoding` describes a coding applied to the representation. Transfer framing is a separate protocol detail used to send messages over a connection. Most application code should let the HTTP library handle both rather than manually changing wire-level framing.

## Vary by Accept-Encoding

If a server can return both compressed and uncompressed representations, caches need to know that the request's `Accept-Encoding` affects the response. A response can include:

```http
Vary: Accept-Encoding
```

Without the right cache variation, an intermediary could reuse an incompatible variant. Cache configuration should account for every request header that changes the representation.

## Avoid double compression

If an application compresses a body and a proxy compresses it again, clients may receive invalid or inefficient content. Define which layer owns compression and verify that the final response headers match the actual body encoding.

Do not manually set `Content-Encoding` unless the bytes are actually encoded that way. Incorrect metadata can make a response unreadable.

## Sensitive data and compression side channels

Compression can create side-channel risks when secrets and attacker-controlled text are compressed together and an attacker can repeatedly observe response sizes. The risk depends on the protocol, application behavior, and attacker capabilities. Avoid mixing secrets with reflected untrusted input in compressed responses, and follow a security review for sensitive endpoints.

Compression is not encryption. Use HTTPS to protect data in transit.

## Response size limits

Servers and clients should define reasonable response-size limits. Compression can make a response small on the network but very large after decompression. Clients should guard against decompression bombs or unexpectedly large payloads when consuming untrusted services.

## Solved exercises

### Exercise 1: What does Accept-Encoding mean?

Does `Accept-Encoding: gzip` tell the server that the JSON body is compressed already?

**Solution:** No. It tells the server that the client can accept a response using that content coding.

### Exercise 2: What does Content-Encoding mean?

A response has `Content-Encoding: gzip`. What does that describe?

**Solution:** It says the response representation has been gzip-compressed. The HTTP client usually decompresses it before application code reads the body.

### Exercise 3: Is compression encryption?

Does a smaller compressed response protect its contents from network observers?

**Solution:** No. Compression reduces size. HTTPS with TLS provides transport protection.

## Solved coding challenge: Review a compressed API response

**Challenge:** A server compresses JSON based on `Accept-Encoding` but omits `Vary`. What should be added, and what must the deployment verify?

**Solution:**

```http
Vary: Accept-Encoding
```

The deployment should verify that the response body is encoded as declared, that caches keep variants separate, and that compression is applied only when beneficial and safe for the response content.

## Chapter checkpoint

- Compression can reduce transfer size but costs CPU and can have security implications.
- `Accept-Encoding` advertises client support; `Content-Encoding` describes the response transformation.
- `Content-Type` continues to describe the underlying media type.
- Use `Vary: Accept-Encoding` when the representation changes by encoding.
- Compression is not encryption and does not remove response size risks.
- Next, manage timeouts and retries.

## References

- [MDN: Content-Encoding header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Encoding)
