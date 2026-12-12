# Chapter 006 - Understand DNS, Hostnames, and Addresses

## Goal

People use names such as `api.example.test`. Networks deliver traffic using addresses. The Domain Name System, or DNS, helps clients find address information for a hostname. This chapter explains the basic lookup process and shows how DNS fits into an API request.

## Hostname and network address

A **hostname** is a readable name for a host or service. A **network address** identifies where traffic can be routed. An application normally uses the hostname from a URL, and the operating system or a resolver performs the necessary lookup.

```text
URL hostname: api.example.test
        |
        v
DNS lookup asks for address information
        |
        v
Client can attempt a network connection to the returned address
```

The example domain ending in `.test` is reserved for documentation and practice. It does not name a production API.

## Why DNS exists

An address can be difficult to remember and may change as a service's infrastructure changes. DNS lets a service use a stable name while its published address information can be updated. A client can continue using the hostname in its API configuration while DNS provides current routing information.

DNS does not decide what an API request means. It helps the client find a destination. HTTP routing and application behavior happen later.

## A simplified lookup

1. The client asks a configured resolver for information about a hostname.
2. The resolver may already have a valid cached answer.
3. If needed, it obtains an answer through the DNS hierarchy.
4. The answer can include address records and a time-to-live value.
5. The client uses an address to attempt a network connection.

This is simplified. Real systems can involve local caches, recursive resolvers, authoritative servers, multiple addresses, and additional record types.

## Common DNS record ideas

- **A record:** associates a name with an IPv4 address.
- **AAAA record:** associates a name with an IPv6 address.
- **CNAME record:** gives an alias that points to another canonical name.
- **TXT record:** carries text used for various verification or policy purposes.

These records help manage names. They do not contain the API's JSON response or its business data.

## DNS caching and time to live

DNS answers can be cached for a period called the **time to live**, or TTL. Caching reduces repeated lookups and improves efficiency. It also means that after a DNS change, some clients may continue using a cached answer until its TTL expires.

An application should avoid assuming every hostname always maps to exactly one fixed address. Services can use multiple addresses and change infrastructure over time.

## DNS and the HTTP Host value

When multiple hostnames share network infrastructure, the server needs to know which hostname the client intended to reach. HTTP carries host information as part of the request format. With modern HTTP versions, the protocol represents this information using the applicable authority field. The exact wire format differs by version, but the logical hostname remains important for routing.

```http
GET /v1/books HTTP/1.1
Host: api.example.test
Accept: application/json
```

DNS helps reach an address. The HTTP host value helps the server or intermediary select the intended service at that destination.

## DNS failures versus HTTP failures

If DNS lookup fails, the client usually cannot establish the connection to send an HTTP request. Therefore, it has not received an HTTP status such as `404` or `500`.

```text
Unknown hostname             -> name lookup error, no HTTP response
Known host, path not found    -> HTTP response may contain status 404
Known host, server unavailable -> HTTP response may contain status 503
```

An error message can vary by client library, but the important diagnostic question is whether an HTTP response was received.

## Practical troubleshooting

If an API hostname cannot be reached:

1. Check that the hostname is spelled correctly.
2. Confirm that the application is using the intended environment, such as local, test, or production.
3. Check whether the host is expected to be available from the current network.
4. Check DNS configuration and cached answers using trusted system tools.
5. After name resolution succeeds, check connection, port, TLS, and HTTP behavior separately.

Do not expose internal hostnames, addresses, or diagnostic details in a public error response unless there is a clear reason. Detailed diagnostics belong in access-controlled operational logs.

## Solved exercises

### Exercise 1: Match the terms

Which item is the human-readable service name, and which system helps find address information: hostname or DNS?

**Solution:** The hostname is the readable service name. DNS is the naming system that helps find address information for it.

### Exercise 2: Does DNS return the API body?

A lookup returns an address for `api.example.test`. Does that answer include the API's list of books?

**Solution:** No. DNS lookup helps the client find where to connect. The client must make an HTTP request to obtain the API response.

### Exercise 3: Is this an HTTP status?

A client reports that it could not resolve a hostname. Did it receive HTTP status `404`?

**Solution:** No. A DNS lookup failure happens before an HTTP response is available. It is a name resolution problem, not an HTTP status.

## Solved coding challenge: Diagnose a failed API request

**Challenge:** A request to `https://api.example.test/v1/books` fails with a hostname resolution error. Write a short diagnostic sequence that does not assume the API returned an empty list.

**Solution:**

```text
1. Verify the configured hostname and environment name.
2. Check name resolution using an approved local diagnostic tool.
3. If lookup fails, fix DNS or network configuration before examining API data.
4. If lookup succeeds, test connection and TLS separately.
5. Only after an HTTP response arrives, inspect its status and response body.
```

The correct conclusion is that the client has no API response yet. It should report a connectivity problem rather than display an empty result set.

## Chapter checkpoint

- A hostname is a readable name. DNS helps resolve address information for it.
- DNS helps a client find a destination but does not provide the API's data.
- DNS answers may be cached according to their TTL.
- A name resolution failure occurs before an HTTP status response.
- Next, learn how ports, TCP, and TLS support a connection.

## References

- [RFC 1034: Domain Names](https://www.rfc-editor.org/rfc/rfc1034)
