# Chapter 063 - Review Essential HTTP and API Terms

## Core web and API terms

- **API:** A defined way for software components to request behavior or data from one another.
- **Client:** The software that sends a request, such as a browser, mobile app, or service.
- **Server:** The software that receives requests and returns responses or performs work.
- **Endpoint:** An API operation identified by a path and method, along with its rules.
- **Resource:** A thing an API exposes, such as a customer, order, or document.
- **REST:** An architectural style that uses resources and a uniform interface, commonly with HTTP semantics.
- **HTTP:** A protocol used for requests and responses between clients and servers.
- **URI:** An identifier that names a resource. A URL is a locator form commonly used to reach it.
- **Origin:** The combination of scheme, host, and port used by browsers when applying same-origin and cross-origin rules.
- **Path:** The hierarchical portion of a request target that selects a resource location.
- **Query parameter:** A name and value in the query part of a request target, often used for filtering, sorting, or pagination.

## Request terms

- **Request:** A message sent by a client, containing a method, target, headers, and sometimes a body.
- **Method:** The request operation, such as `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`.
- **Safe method:** A method intended to retrieve information without requesting a state change. `GET` is the common example.
- **Idempotent method:** A method whose intended effect is the same when the same request is repeated. Idempotency does not mean the response bytes must be identical.
- **Header:** A metadata field in a request or response, such as content type, accepted format, or cache policy.
- **Request body:** Data sent with a request, commonly JSON or multipart form data.
- **Content-Type:** A header that describes the representation format of the body being sent.
- **Accept:** A header that communicates which response media types the client can process.
- **Path parameter:** A variable value inside a route, such as `{orderId}`.
- **Authentication:** The process of establishing who or what the caller is.
- **Authorization:** The process of deciding what an authenticated caller may do.
- **Credential:** Evidence used to authenticate, such as a password, token, certificate, or key.
- **Bearer token:** A credential that grants access to whoever possesses it, so it must be protected.

## Response terms

- **Response:** A message returned by a server or intermediary after a request.
- **Status code:** A numeric result such as `200`, `404`, or `503` that communicates a broad outcome.
- **Status class:** The first digit grouping of a status code: `1xx` informational, `2xx` successful, `3xx` redirection, `4xx` client-side error, and `5xx` server-side error.
- **Response body:** The representation returned to the client, such as a JSON object or file bytes.
- **Media type:** A label describing a representation format, such as `application/json`.
- **Representation:** A specific form of a resource returned or accepted by an API.
- **Content negotiation:** A process in which client preferences and server capabilities determine the response representation.
- **Error code:** A stable machine-readable value in an error body, such as `validation_failed`.
- **Redirect:** A response directing the client to another location or resource.

## Data and contract terms

- **JSON:** A text format for structured values such as objects, arrays, strings, numbers, booleans, and null.
- **Schema:** A description of allowed data shape, field types, required properties, and constraints.
- **API contract:** The agreed, documented behavior of an API, including inputs, outputs, errors, and security requirements.
- **OpenAPI description:** A machine-readable description of HTTP API operations, parameters, bodies, responses, schemas, and security schemes.
- **Validation:** Checking that input conforms to the expected format, range, and business rules.
- **Serialization:** Converting an in-memory value into a representation that can be sent or stored.
- **Deserialization:** Parsing a representation into an in-memory value.
- **CRUD:** Create, read, update, and delete, the common basic operations on data.
- **Pagination:** Dividing a collection response into smaller portions.
- **Offset pagination:** Selecting a page using a starting position and a count.
- **Cursor pagination:** Continuing through a collection using an opaque position marker.
- **Idempotency key:** A client-provided key that lets a server recognize a retry of the same operation.
- **Optimistic concurrency:** Detecting that data changed since a client read it, often with a version or validator.

## Security and networking terms

- **TLS:** A protocol that protects a connection with encryption and server authentication when configured and validated correctly.
- **HTTPS:** HTTP carried over a TLS-protected connection.
- **CORS:** Browser-enforced rules that control whether page scripts may access cross-origin responses.
- **Preflight request:** A browser `OPTIONS` request that checks whether a cross-origin operation is permitted before sending the actual request.
- **Rate limiting:** Restricting how many requests a caller can make in a time window or under a quota.
- **Replay attack:** Reuse of a previously valid message or credential to repeat an operation without proper authorization.
- **Webhook:** An HTTP request a sender makes to notify another system about an event.
- **Signature:** A cryptographic value used to verify message integrity and, depending on the scheme, sender authenticity.
- **SSRF:** Server-side request forgery, where an attacker causes a server to make requests to unintended destinations.
- **Reverse proxy:** A component that receives traffic for one or more services and forwards it to an upstream destination.
- **Forward proxy:** A component that sends requests on behalf of clients to destinations.
- **Load balancer:** A component that distributes work across service instances.
- **CDN:** A distributed network that can serve cached content closer to users.
- **Cache:** A stored copy of a response or resource used to avoid fetching or computing it again.

## Reliability and debugging terms

- **Timeout:** A limit on how long a client or service waits for an operation.
- **Retry:** Another attempt after a failure or uncertain outcome. Retries should be bounded and safe.
- **Backoff:** A delay strategy, often increasing between retries to reduce pressure.
- **Availability:** The degree to which a service can be used when needed.
- **Latency:** The time taken for an operation or request to complete.
- **Throughput:** The amount of work processed in a period of time.
- **Percentile:** A value below which a given fraction of observations falls. The 95th percentile latency describes the point below which 95 percent of measured requests completed.
- **Log:** A time-stamped record of an event.
- **Metric:** A numeric measurement collected over time.
- **Trace:** A connected record of timed work across one request and its dependencies.
- **Span:** One timed operation within a trace.
- **Request ID:** A correlation identifier used to find related records. It is not proof of identity.
- **Health check:** A check that reports whether a service process is alive or ready to handle traffic.
- **Readiness:** Whether an instance should receive traffic now.
- **Liveness:** Whether a process should continue running or be restarted.

## Exercises with solutions

### Exercise 1: Identify the credential

**Question:** A request includes a bearer token. Is that authentication or authorization?

**Solution:** The token is a credential used in authentication. The server then uses the authenticated identity and policy to make authorization decisions.

### Exercise 2: Classify a request detail

**Question:** In `GET /events?limit=15`, is `limit` a path parameter or a query parameter?

**Solution:** It is a query parameter because it appears in the query part after the question mark.

### Exercise 3: Differentiate signals

**Question:** Which is a numeric time series, a record of an event, and a path of timed operations: metric, log, trace?

**Solution:** A metric is a numeric time series, a log is an event record, and a trace connects timed operations across a request.

### Exercise 4: Distinguish browser policy

**Question:** Does CORS authenticate a user?

**Solution:** No. CORS controls browser script access to cross-origin responses. Authentication establishes identity, and authorization checks permissions.

### Exercise 5: Explain an idempotency key

**Question:** A client resends a payment request with the same idempotency key. What should the server ideally do?

**Solution:** Recognize the repeated operation and return its previously stored outcome rather than charging a second time.

## Coding challenge: Match terms to descriptions

Write a small routine that maps descriptions to glossary terms. The input descriptions are already normalized. Return `unknown` when there is no match.

### Solved challenge

```text
function classifyTerm(description):
    if description == "numeric measurement collected over time":
        return "metric"
    if description == "time-stamped record of an event":
        return "log"
    if description == "connected timed path across service calls":
        return "trace"
    if description == "decision about what an identified caller may do":
        return "authorization"
    if description == "establishing who the caller is":
        return "authentication"
    return "unknown"
```

Expected results:

```text
classifyTerm("numeric measurement collected over time") -> "metric"
classifyTerm("establishing who the caller is") -> "authentication"
classifyTerm("unrecognized description") -> "unknown"
```

The routine uses exact phrases to stay simple. A real study tool could normalize punctuation and case, but should still handle ambiguous descriptions carefully.

## Key takeaways

- Request, response, resource, endpoint, and contract describe different parts of an API.
- Authentication establishes identity; authorization checks access.
- Methods and status codes describe intent and outcome, while headers and bodies carry metadata and data.
- CORS, TLS, rate limits, and idempotency solve different problems.
- Logs, metrics, and traces provide complementary views of system behavior.

## References

- [MDN: HTTP glossary](https://developer.mozilla.org/en-US/docs/Glossary/HTTP)
