# Chapter 007 - Understand Ports, TCP, and TLS

## Goal

Before an HTTP message can reach an API, a client needs a network path to the right service. Ports help select a service, TCP provides a reliable connection for many HTTP exchanges, and TLS protects HTTPS communication. This chapter explains these ideas without requiring detailed networking knowledge.

## Address and port

An address identifies a network destination. A port identifies a service endpoint on that destination. You can think of an address as a building and a port as a particular office inside it.

```text
Destination address + port -> network service
```

For example, a local development URL might be:

```text
http://localhost:8080/api/tasks
```

`localhost` refers to the same computer. `8080` is the port the local service is expected to listen on. If the server is not listening there, the client may receive a connection-refused error before any HTTP response exists.

## TCP connection basics

TCP is a transport protocol that provides ordered, reliable delivery of a byte stream between endpoints. HTTP messages can be carried over TCP in common HTTP/1.1 and HTTP/2 deployments. Newer HTTP/3 uses a different transport, covered later in the course.

The client first establishes a connection with the server. Data sent over the connection is delivered in order, or the connection reports a failure. The application still needs HTTP rules to interpret the bytes as requests and responses.

```text
TCP connection: carries bytes reliably
HTTP: defines how those bytes represent requests and responses
```

TCP does not know that a body is JSON or that a method is `GET`. Those are application-level details.

## HTTPS and TLS

HTTPS means HTTP communication protected by TLS. TLS helps provide confidentiality and integrity in transit and helps the client verify the server's identity through certificate validation.

```text
HTTP message -> protected TLS channel -> network
```

Without encryption, someone able to observe a network path may be able to read or alter traffic. TLS reduces this risk when correctly configured and verified. It does not make every application secure: a server can still have authorization bugs, weak input validation, or exposed data.

Use HTTPS for APIs that carry credentials, personal data, or other sensitive information. Clients should validate certificates and should not disable verification just to suppress an error.

## A simplified connection sequence

For an HTTPS API, a simplified sequence is:

1. Resolve the hostname using DNS.
2. Connect to the server's address and port.
3. Establish TLS and validate the server certificate.
4. Send the HTTP request through the protected channel.
5. Receive and interpret the HTTP response.

Connection reuse can make later requests skip some setup. HTTP/3 has a different transport setup. The sequence is a conceptual guide to distinguish common failure stages.

## Common failure clues

| Symptom | Possible stage | Did the client receive HTTP? |
| --- | --- | --- |
| Hostname lookup fails | DNS | Usually no |
| Connection refused | Address or port | No |
| Certificate validation fails | TLS setup | No valid HTTP exchange should proceed |
| Status `401` | HTTP application response | Yes |
| Status `503` | HTTP response from service or intermediary | Yes |

Error messages vary by client and network. Use them as clues and inspect the actual response when one exists.

## Encryption does not replace authorization

TLS protects data while it travels between endpoints. Authentication identifies a caller, and authorization decides what that caller may do. A secure connection does not mean every caller should read every record.

```text
TLS: protect the connection
Authentication: identify the caller
Authorization: decide permitted actions
```

An API commonly needs all three, each configured correctly.

## Solved exercises

### Exercise 1: Identify the port

In `http://localhost:8080/api/tasks`, what number is the port?

**Solution:** The port is `8080`.

### Exercise 2: Separate TCP from HTTP

Which layer carries bytes reliably in a common HTTP/1.1 deployment, and which defines methods and status codes?

**Solution:** TCP provides reliable ordered byte delivery. HTTP defines methods, paths, headers, status codes, and message semantics.

### Exercise 3: What does TLS prove?

If an HTTPS connection validates a certificate successfully, does that prove the requested API action is authorized?

**Solution:** No. TLS helps protect the connection and verify server identity. The API must still authenticate the caller and check authorization for the requested action.

## Solved coding challenge: Classify connection outcomes

**Challenge:** Classify each situation as a likely DNS, connection, TLS, or HTTP-stage issue: unknown host, refused local port, invalid certificate, response status `403`.

**Solution:**

```text
Unknown host          -> DNS stage, usually no HTTP response
Refused local port    -> connection stage, no HTTP response
Invalid certificate   -> TLS stage, do not bypass verification
Status 403            -> HTTP response received, access was denied
```

The distinction helps choose the right next debugging step instead of treating every failure as an API response problem.

## Chapter checkpoint

- A port selects a service on a destination host.
- TCP carries bytes reliably for many HTTP deployments.
- HTTPS protects HTTP communication with TLS.
- TLS, authentication, and authorization solve different problems.
- DNS, connection, TLS, and HTTP failures occur at different stages.
- Next, learn the general shape of an HTTP message.

## References

- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
