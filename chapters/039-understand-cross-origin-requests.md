# Chapter 039 - Understand Cross-Origin Requests

## Goal

Cross-Origin Resource Sharing, or CORS, is a browser mechanism that controls whether page code from one origin may read responses from another origin. This chapter explains origins, preflight requests, response headers, credentials, and why CORS is not authentication.

## What is an origin?

An origin is the combination of scheme, host, and port. These are different origins:

```text
https://app.example.test
https://api.example.test
http://app.example.test
https://app.example.test:8443
```

The host, scheme, or port differs. A browser applies same-origin rules to page scripts and web resources.

## What CORS does

If a page from one origin uses browser JavaScript to request another origin, the browser checks whether the API response permits that origin. The server sends CORS response headers that grant or deny browser access to the response.

The browser enforces the policy. A command-line client or server-to-server program is not subject to the browser's same-origin policy in the same way. CORS does not stop all network requests, and it does not authenticate a caller.

## A simple cross-origin request

A browser page at `https://app.example.test` requests an API at `https://api.example.test`. The API may respond with:

```http
Access-Control-Allow-Origin: https://app.example.test
```

The browser compares the allowed origin with the page's origin. If it does not match, page script is not allowed to read the response. The request may still have reached the server.

## Preflight requests

For some cross-origin requests, the browser first sends an `OPTIONS` preflight request to ask whether the method and headers are allowed:

```http
OPTIONS /v1/profile HTTP/1.1
Origin: https://app.example.test
Access-Control-Request-Method: PATCH
Access-Control-Request-Headers: content-type, authorization
```

The server can reply with the permitted origin, methods, and headers:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.test
Access-Control-Allow-Methods: GET, PATCH
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 600
```

The browser then decides whether it may send the actual request. The browser may cache preflight results according to the response policy.

Not every cross-origin request uses preflight. The browser's rules determine when it is needed.

## Credentialed requests

Requests that include cookies or other browser credentials need explicit server permission and matching client configuration. The server must name the allowed origin instead of using a wildcard origin when credentialed access is enabled.

```http
Access-Control-Allow-Origin: https://app.example.test
Access-Control-Allow-Credentials: true
```

Allowing credentials for an origin does not replace authentication or authorization. It tells the browser that the response can be exposed to page code from that origin when the request credentials were included.

## CORS is not an access-control system for all clients

CORS is a browser response-sharing policy. A command-line client can send a request without asking the browser for permission. Therefore, a server must still authenticate and authorize every protected API operation.

Do not treat `Access-Control-Allow-Origin` as proof that a caller is trusted. It is not a secret and can be forged by a non-browser client.

## Configure narrowly

Good CORS configuration should:

- Allow only origins that need browser access.
- Allow only required methods and headers.
- Avoid reflecting arbitrary `Origin` values without validation.
- Use credential support only when needed.
- Avoid wildcard origin with credentials.
- Include appropriate cache variation when responses depend on the origin.
- Keep authentication and authorization checks independent.

Development and production often use different web origins. Configure each intentionally and avoid broad rules that accidentally expose private responses to every website.

## Debugging a CORS problem

When a browser reports a CORS error:

1. Inspect the browser network panel for the preflight and actual request.
2. Check the `Origin` request header.
3. Check whether the preflight response permits the requested method and headers.
4. Confirm credential settings match on the client and server.
5. Verify that the API response includes the required CORS fields.
6. Check whether the request also failed due to authentication, routing, or server errors.

A CORS message can hide the actual response from page script. Inspect network details and server logs without exposing credentials.

## Solved exercises

### Exercise 1: Identify different origins

Are `https://shop.example.test` and `https://api.example.test` the same origin?

**Solution:** No. Their hosts differ, so they are different origins.

### Exercise 2: Does CORS block a command-line request?

An API allows only one browser origin. Does this prevent a command-line program from sending an HTTP request to the API?

**Solution:** Not by itself. CORS is enforced by browsers. The API needs its own authentication and authorization controls.

### Exercise 3: Wildcard and credentials

Can a server use `Access-Control-Allow-Origin: *` for a credentialed browser request?

**Solution:** No. Credentialed access requires an explicit allowed origin rather than a wildcard.

## Solved coding challenge: Configure a preflight response

**Challenge:** A trusted browser application at `https://portal.example.test` needs to send `PATCH` requests with `Content-Type` and `Authorization`. Write an illustrative preflight response without enabling credentials.

**Solution:**

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://portal.example.test
Access-Control-Allow-Methods: PATCH
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 600
```

The server should ensure the origin is on an explicit allowlist. If the API uses cookies, it must use a separate credentialed configuration with an explicit origin and appropriate CSRF defenses.

## Chapter checkpoint

- An origin is scheme, host, and port.
- CORS controls whether browser page code can read a cross-origin response.
- Preflight requests ask permission for some methods and headers.
- Credentialed CORS requires an explicit origin, not a wildcard.
- CORS does not authenticate callers or replace server-side authorization.
- Next, revisit TLS and secure transport for API data.

## References

- [MDN: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
