# Chapter 060 - Practice with Solved HTTP and API Exercises

## How to use this chapter

Try each question before reading its solution. For coding-style exercises, write a short answer or pseudocode first, then compare it with the explanation. These exercises review the central skills used when reading and designing HTTP APIs.

## Exercise 1: Choose the method

**Question:** A client wants to read a product without changing it. Which method is the best fit?

**Solution:** Use `GET`. Retrieval should not have hidden state-changing effects. A `GET` request can be cached, repeated, or prefetched by clients and intermediaries.

## Exercise 2: Choose a creation response

**Question:** A `POST /orders` request creates an order and returns the new order representation. What status is a common fit?

**Solution:** `201 Created` is a common fit. The response can include the representation and a `Location` header identifying the new resource if the API uses that convention.

## Exercise 3: Accepted work

**Question:** An API stores a report-generation job in a durable queue but has not generated the report yet. What status can communicate that the work was accepted for later processing?

**Solution:** `202 Accepted` can communicate that the request was accepted but processing is not complete. The API should explain how the client checks job progress or receives the eventual result.

## Exercise 4: Find the parameter location

**Question:** In `GET /customers/c-17/orders?limit=25`, which value is path data and which is query data?

**Solution:** `c-17` is the customer identifier in the path. `limit=25` is a query parameter controlling the collection response.

## Exercise 5: Fix a missing content type

**Question:** A server rejects a JSON body even though the JSON is valid. The request has no content type header. What should the client add?

**Solution:** Add `Content-Type: application/json`. The content type tells the server how to interpret the request body.

## Exercise 6: Separate authentication from authorization

**Question:** A valid user signs in but tries to read a private record owned by someone else. Which check should reject the request?

**Solution:** Authorization should deny access. Authentication has established who the caller is; authorization determines whether that caller may read the specific record.

## Exercise 7: Make retry safe

**Question:** A create request times out after the server may have completed it. How can the client retry without accidentally creating a duplicate?

**Solution:** The API can support an idempotency key scoped to the authenticated caller and request intent. The server stores the outcome and returns it for a retry using the same key.

## Exercise 8: Fix an unsafe query

**Question:** An API accepts `GET /login?password=...`. Why is this unsafe, and what is a better pattern?

**Solution:** Query values can appear in browser history, access logs, monitoring tools, and referrer data. Use a request body for a login operation, protect it with HTTPS, and avoid logging the credential.

## Exercise 9: Choose pagination

**Question:** A collection may contain millions of records and changes often. Why might cursor pagination be better than a very large offset?

**Solution:** A cursor can continue from a stable position without scanning or skipping a huge number of rows. With a deterministic ordering, it can behave more predictably as records are inserted or removed.

## Exercise 10: Understand a CORS error

**Question:** A browser shows a CORS error for a cross-origin `PATCH`, and the Network panel shows a failed `OPTIONS` request. What is likely happening?

**Solution:** The browser sent a preflight request and did not receive permission for the origin, method, or headers. The browser may therefore skip the actual `PATCH`. Check the preflight exchange and server CORS policy. CORS does not replace authentication or authorization.

## Exercise 11: Protect a webhook

**Question:** A webhook receiver accepts any JSON sent to its endpoint. Name two improvements.

**Solution:** Verify a signature over the exact bytes defined by the sender's scheme and deduplicate events by stable event ID. Also validate the payload and acknowledge only after durable acceptance.

## Exercise 12: Handle a large upload

**Question:** Why should an API enforce upload size while reading the request stream instead of relying only on a declared content length?

**Solution:** The declared length can be missing or untrustworthy. Counting bytes during streaming enforces the real limit and helps avoid memory and storage exhaustion.

## Exercise 13: Diagnose an intermediary error

**Question:** A client receives `502`, but the application has no matching request log. Which components should you inspect?

**Solution:** Inspect the reverse proxy, API gateway, load balancer, and upstream health. An intermediary may have failed before forwarding the request to the application.

## Exercise 14: Pick an observability signal

**Question:** You need to find which downstream call consumed most of a single request's time. Which signal is most useful?

**Solution:** A distributed trace shows timed spans for downstream calls. Metrics can reveal how often the delay occurs, and logs can provide event details.

## Exercise 15: Review a file access rule

**Question:** A user can download a private file by guessing its ID. What control is missing?

**Solution:** The download endpoint needs object-level authorization. It must verify that the authenticated caller is allowed to access the file; an opaque or random ID is not a permission check.

## Exercise 16: Design a stable error

**Question:** What is more suitable for client program logic: matching the text `"That note is missing"` or checking a documented code such as `note_not_found`?

**Solution:** A stable machine-readable code is more suitable. Human-readable text can be improved or translated without changing the program contract.

## Exercise 17: Identify a breaking contract change

**Question:** The API removes a response field that existing clients use. Is this safely additive?

**Solution:** No. Removing a field can break clients. Treat it as potentially breaking, communicate a migration, and use a compatibility or versioning plan.

## Exercise 18: Choose a safe metric label

**Question:** Which is a better metric label: `route=/users/{userId}` or `userId=customer-4928`?

**Solution:** A route template is better. It has bounded cardinality and avoids placing user-specific identifiers into metric dimensions.

## Exercise 19: Review a command

**Question:** A developer runs a verbose request and pastes its full output into a public issue. What should be checked immediately?

**Solution:** Check whether the output contains authorization headers, cookies, private response data, or personal information. Remove or restrict the artifact and rotate any exposed usable credential.

## Exercise 20: Distinguish client timeout from server response

**Question:** A client times out without receiving headers. Can the client conclude that the server returned `504`?

**Solution:** No. A client-side timeout may happen before any HTTP response arrives. Inspect client settings, gateway and server logs, and whether the operation might have completed before the connection ended.

## Coding challenge: Build an API request review checklist

Write pseudocode that evaluates a proposed operation. It should check that the method is allowed, a state-changing action is not exposed as `GET`, the body size is bounded, authentication is present when required, and every resource lookup is scoped to the caller.

### Solved challenge

```text
function reviewRequest(operation, request, caller):
    if operation.method not in operation.allowedMethods:
        return reject(405, "method_not_allowed")

    if operation.changesState and operation.method == "GET":
        return reject(400, "unsafe_method_for_change")

    if size(request.body) > operation.maxBodyBytes:
        return reject(413, "request_too_large")

    if operation.requiresAuthentication and caller is missing:
        return reject(401, "authentication_required")

    if operation.resourceId is present:
        resource = loadResource(
            id=operation.resourceId,
            ownerId=caller.id
        )
        if resource is missing:
            return reject(404, "resource_not_found")

    return allow()
```

The review helper is a teaching outline, not a complete security framework. Authentication must be validated before using `caller.id`; request size should be limited while streaming; and permission checks may need to consider roles, relationships, and allowed fields in addition to ownership.

## Key takeaways

- Select methods and status codes based on the intended behavior.
- Distinguish authentication, authorization, CORS, and transport failures.
- Design for retries, duplicate webhook delivery, pagination, and large payloads.
- Inspect all intermediaries and telemetry when debugging failures.
- Keep secrets and private data out of URLs, logs, metrics, and shared traces.
- Convert every API contract rule into a positive or negative test.

## References

- [MDN: HTTP documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP)
