# Chapter 005 - Read and Build a URL

## Goal

A URL identifies where a client should send a request and may include information used to locate a resource. Learning to read its parts helps you construct requests, understand routing, and avoid putting sensitive data in the wrong place.

## A URL example

```text
https://api.example.test:8443/v1/books/42?include=author&language=en#details
```

The parts are:

| Part | Example | Meaning |
| --- | --- | --- |
| Scheme | `https` | How the client communicates with the destination |
| Host | `api.example.test` | The server name |
| Port | `8443` | A network service port, when explicitly written |
| Path | `/v1/books/42` | The route or resource location on the server |
| Query | `include=author&language=en` | Optional parameters after `?` |
| Fragment | `details` | A client-side location after `#` |

The example uses a reserved `.test` name for demonstration. It is not intended to identify a public API.

## Scheme

The scheme tells the client what kind of access to use. `https` is the usual choice for an HTTP API because it protects communication with TLS. `http` does not provide that transport encryption by itself and should not be used for sensitive production traffic.

When a user enters a URL without a scheme, a browser may guess one. API clients should use an explicit scheme in their configuration so the destination and security expectations are clear.

## Host and port

The host identifies the destination server name. DNS can help resolve that name to network addresses. A port identifies a particular service at the destination. If a URL omits the port, the scheme's conventional port is used by the client. Explicit ports are common in local development and some internal systems.

```text
https://api.example.test/catalog
http://localhost:8080/catalog
```

The second example points to a service on the same computer, listening on port `8080`. A local address is useful for practice, but it is not automatically reachable by someone else's computer.

## Path

The path identifies a route or resource within the service. An API might use:

```text
/books
/books/42
/books/42/reviews
```

Paths are interpreted by the server. These examples suggest a collection of books, one book, and reviews associated with a book. The path alone does not specify what operation to perform. The HTTP method also matters.

## Query parameters

Query parameters begin after `?`. Multiple parameters are commonly separated by `&`:

```text
/books?author=lee&limit=10
```

Here, `author` and `limit` are parameter names. Their meanings and allowed values come from the API contract. Query parameters are often used for filtering, sorting, search terms, pagination, or optional expansions.

The order of query parameters usually does not change their meaning, but a particular API can define special behavior. Always follow its contract.

## Fragments

A fragment begins with `#` and is generally handled by the client rather than sent as part of an HTTP request to the server. For that reason, do not place an API filter or a secret in a fragment and expect the server to receive it.

In the earlier URL, the server receives the scheme, host, path, and query as part of the request target. The fragment `details` is typically used by a browser to navigate within a document.

## Encoding special characters

Some characters have structural meaning in URLs. A space or a literal `&` inside a value must be encoded so that it is not mistaken for a separator. A client library should perform URL encoding for query parameter values.

For example, a search phrase such as `quiet forest` may be represented in an encoded query value:

```text
/books?search=quiet%20forest
```

The exact encoding rules depend on the URL component. Avoid manually concatenating untrusted values into a URL. Use a URL builder so values are encoded correctly.

## Do not put secrets in URLs

URLs can be stored in browser history, server logs, monitoring systems, analytics, copied messages, and proxy logs. Avoid placing passwords, private tokens, or sensitive personal information in a path or query parameter. Use the authentication mechanism defined by the API, usually a protected header or secure cookie, and always use HTTPS for sensitive traffic.

Search words and pagination values are usually reasonable query parameters. Credentials are not.

## Relative and absolute URLs

An **absolute URL** contains enough information to identify the destination:

```text
https://api.example.test/v1/books/42
```

A **relative URL** leaves out some destination components and is resolved against a base URL:

```text
/v1/books/42
```

Relative paths can be convenient when the API host is configured separately. Be careful when combining a base URL and a path because a trailing slash or leading slash can change the final result.

## Solved exercises

### Exercise 1: Identify the query parameters

In `/orders?status=open&limit=25`, name the query parameters and their values.

**Solution:** The parameter `status` has value `open`. The parameter `limit` has value `25`.

### Exercise 2: Should a token be placed in a query string?

A developer wants to send a private access token as `?token=...`. Is this a good default design?

**Solution:** No. URLs are commonly recorded in histories and logs. The API should use its documented authentication mechanism, typically in a protected header or secure cookie over HTTPS.

### Exercise 3: Which part usually stays client-side?

In `https://docs.example.test/guide#install`, which portion is typically not sent to the server as part of the HTTP request?

**Solution:** The fragment `#install` is typically handled by the client and is not part of the request target sent to the server.

## Solved coding challenge: Build a search URL

**Challenge:** Create a URL for a book API that searches for the phrase `quiet forest`, limits results to 8, and requests JSON. Avoid manually inserting a private credential.

**Solution:** One possible request is:

```http
GET /books?search=quiet%20forest&limit=8 HTTP/1.1
Host: api.example.test
Accept: application/json
```

The search phrase and limit are query parameters. The `Accept` header describes a response format. Authentication, if needed, belongs in the mechanism defined by the API contract, not in the URL.

## Chapter checkpoint

- URLs contain a scheme, host, optional port, path, optional query, and optional fragment.
- Paths identify routes or resources; methods describe the requested operation.
- Query parameters commonly express filters, search, and pagination.
- A fragment is generally handled by the client and is not sent to the server.
- Use a URL builder for values and keep credentials out of URLs.
- Next, learn how hostnames are resolved.

## References

- [RFC 3986: URI Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986)
