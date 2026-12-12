# Chapter 062 - Use a Practical API Debugging Checklist

## Goal

API debugging becomes faster when you collect facts before changing code. This checklist helps separate client mistakes, HTTP responses, browser policies, intermediaries, server errors, and dependency failures.

## First capture the exchange

Record a safe summary of:

- Approximate time and environment.
- Method and path, with private values removed.
- Request content type and body shape.
- Response status, headers, and sanitized body.
- Client type and negotiated HTTP version when relevant.
- Request or trace ID.
- Whether the problem is repeatable and how often it occurs.

Do not collect passwords, access tokens, cookies, private keys, or unrelated personal data. Use a test account and fabricated values whenever possible.

## Step 1: Did an HTTP response arrive?

### No response or connection failure

Check DNS resolution, network access, TLS certificate validation, client proxy settings, connection timeout, and whether the server is listening. A failure before response headers is not automatically an API status code.

### An HTTP status arrived

Use the status and response body as evidence. Confirm whether the response came from the application, gateway, proxy, CDN, or load balancer. Check headers, request IDs, and logs at each layer.

## Step 2: Is the request correct?

Compare the actual request with the contract:

1. Correct method and path?
2. Correct path, query, and header values?
3. Correct `Content-Type` for the body?
4. Correct `Accept` value for the desired representation?
5. Valid JSON or multipart formatting?
6. Required fields present and types correct?
7. Request size within the documented limit?
8. Credential present and valid, without being copied into a report?

Use the browser Network panel or a command-line client to reproduce. Change one variable at a time so the cause remains clear.

## Step 3: Interpret common statuses

- **400:** Inspect syntax, required fields, types, and validation rules.
- **401:** Check whether authentication is missing, expired, or malformed.
- **403:** Confirm the caller is authenticated, then inspect permission and ownership rules.
- **404:** Verify the path and resource ID. Some APIs intentionally hide unauthorized resources as not found.
- **405:** Confirm the method is supported for that path and inspect the `Allow` header if provided.
- **409:** Check whether the resource state or version changed, or a uniqueness constraint was hit.
- **413:** Check request or file size limits at the proxy and application.
- **415:** Check request media type and accepted representations.
- **422:** Inspect semantic validation failures if the API uses this status.
- **429:** Check rate limits, retry guidance, and whether the client is retrying too aggressively.
- **500:** Search service logs by request ID and inspect safe error context.
- **502/503/504:** Inspect gateway, load balancer, service health, dependency errors, and timeouts.

Status conventions differ between APIs. Use the API's documented error shape and avoid assuming one status reveals the entire cause.

## Step 4: Check browser-only problems

If a command-line client succeeds but a browser page fails, inspect:

- CORS preflight and allowed origin, method, and headers.
- Browser mixed-content or content-security restrictions.
- Cookies, credential mode, and same-site behavior.
- Service worker, browser cache, and redirects.
- The actual request payload and JavaScript console error.

The command-line client does not enforce browser CORS rules. A successful CLI request therefore does not prove that a page is allowed to read the response.

## Step 5: Follow intermediaries

Trace the request through each hop: CDN, reverse proxy, gateway, load balancer, application, and dependencies. Find which component first records or rejects the request. Compare their timeouts, body limits, allowed methods, TLS configuration, and routing rules.

An error may be generated before application code runs. If a request ID is missing from service logs, inspect the edge component logs and verify that the ID is forwarded across trusted hops.

## Step 6: Check server and dependency health

Use metrics, logs, and traces to inspect:

- Recent deployment or configuration changes.
- Error rates, latency percentiles, saturation, and queue depth.
- Database connection pool, query latency, and transaction failures.
- Downstream service timeouts and retry volume.
- Whether the failure affects all users, one region, one route, or one account.
- Whether the server completed the operation before the client timed out.

For state-changing requests, do not retry blindly after a timeout. The operation may have succeeded. Check its status or use idempotency support.

## Step 7: Reproduce safely and isolate

Start with a minimal reproduction. Use the same method, path, relevant headers, and fabricated body. Remove unrelated headers one at a time. Compare a known-good request with the failing one. Test in a non-production environment where possible.

Never run destructive test requests against production data unless an approved procedure explicitly requires it. If an incident is active, preserve relevant logs and follow the service's incident process before making ad hoc changes.

## Example diagnosis: 401 vs 403

1. Confirm the request reaches the expected service.
2. For `401`, verify the credential is present, unexpired, and accepted by the correct identity configuration.
3. For `403`, verify the caller identity is established and inspect role, resource ownership, and policy rules.
4. Do not paste the credential into logs or a support report.

## Example diagnosis: slow response

1. Compare client elapsed time with server and gateway timings.
2. Inspect trace spans to locate the slow step.
3. Check whether the delay is queueing, database work, downstream calls, or response transfer.
4. Review recent traffic and saturation metrics.
5. Apply a focused fix and verify the relevant latency percentile improves.

## Example diagnosis: duplicate create

1. Check whether the client retried after a timeout.
2. Search logs and stored records by request ID or idempotency key.
3. Determine whether the server completed the first operation before the connection ended.
4. If supported, repeat with the same idempotency key and confirm the existing result is returned.
5. Add or repair server-side deduplication instead of asking clients to guess.

## Common debugging mistakes

- Changing multiple settings at once, making the result hard to interpret.
- Assuming a missing server log means the client never sent a request.
- Treating a browser CORS error as proof the API is offline.
- Retrying non-idempotent actions repeatedly after an ambiguous timeout.
- Sharing a full trace that exposes credentials or private data.
- Ignoring gateways and proxies because the API code looks correct.
- Disabling TLS verification to suppress a certificate error.
- Fixing a symptom in production without a tested rollback path.

## Exercises with solutions

### Exercise 1: No status code

**Question:** A client reports a timeout and has no response headers. What category should you investigate first?

**Solution:** Investigate the connection path, client timeout, gateway, and server timing. No response headers means the client did not receive a complete HTTP response; it does not prove that the server did nothing.

### Exercise 2: Request rejected by browser

**Question:** A command-line test succeeds, but a browser page reports a CORS error. What should you inspect?

**Solution:** Inspect the browser's preflight and response CORS headers, origin, requested method, and requested headers. The CLI does not enforce the browser's CORS policy.

### Exercise 3: Resource ownership

**Question:** A user gets `403` when reading a record. What should be checked after confirming authentication?

**Solution:** Check object ownership, role permissions, and field-level access rules. Do not solve the issue by exposing the record unless the authorization policy allows it.

### Exercise 4: Duplicate after retry

**Question:** A create operation produced two records after the client timed out and retried. What design change prevents this class of problem?

**Solution:** Add idempotency or deduplication keyed to the original operation, and ensure the stored outcome is returned for retries with the same key.

### Exercise 5: Gateway returns 503

**Question:** The application has no matching request log. Which evidence should you seek?

**Solution:** Inspect gateway and load balancer logs, upstream health, route configuration, connection failures, and whether the request was forwarded. The gateway may have generated the response before the application received it.

## Coding challenge: Build a diagnostic decision helper

Write pseudocode that classifies a failed API call as a transport failure, HTTP response failure, browser policy failure, or successful response needing body validation.

### Solved challenge

```text
function classifyApiResult(result):
    if result.browserPolicyError:
        return {
            "category": "browser_policy",
            "next": "inspect CORS, preflight, and browser console"
        }

    if result.responseHeadersReceived is false:
        return {
            "category": "transport_or_timeout",
            "next": "inspect DNS, TLS, proxy, timeout, and server logs"
        }

    if result.status < 200 or result.status >= 300:
        return {
            "category": "http_response_failure",
            "status": result.status,
            "next": "inspect response body and the component that generated it"
        }

    if not matchesExpectedSchema(result.body):
        return {
            "category": "response_contract_mismatch",
            "next": "compare response with schema and deployed application version"
        }

    return {"category": "success", "next": "no immediate issue found"}
```

This helper classifies evidence; it does not decide whether a request should be retried. Before retrying a state-changing operation, check idempotency support and whether the original operation may have completed.

## Key takeaways

- First determine whether the client received an HTTP response.
- Compare the actual request with the contract and change one variable at a time.
- Check browser policy and every intermediary in the request path.
- Use request IDs, logs, metrics, and traces together, with sensitive data redacted.
- Treat timeouts as ambiguous for state-changing operations and retry safely.
- Reproduce in a safe environment and preserve a rollback path for changes.

## References

- [MDN: HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
