# Chapter 055 - Inspect Requests in Browser Developer Tools

## What you will learn

Browser developer tools show HTTP requests made by a web page. They help answer questions such as: Did the browser send the request? Which status came back? Was the response blocked by the browser? How long did each step take?

The exact labels vary by browser, but the workflow is similar: open the developer tools, select the Network panel, reload or repeat the action, and inspect the relevant request.

## Capture a request

1. Open the page you are testing.
2. Open developer tools and choose the Network panel.
3. If available, enable preservation of the log so navigation does not erase earlier requests.
4. Clear the existing list to make new activity easier to spot.
5. Perform the action that triggers the API call.
6. Filter to Fetch/XHR or search for a path fragment.
7. Select the request and inspect its details.

If the request list is empty, confirm recording is active, clear filters, and repeat the action. The request may have been served from a service worker or cache, or the page may not have made a network request at all.

## Inspect the request

Useful request details include:

- **Request URL and method:** Which resource and operation were requested?
- **Status:** Did the server return a success or error response?
- **Request headers:** Was the expected content type, accept header, cookie, or authorization mechanism present?
- **Query string:** Were filters and paging parameters encoded correctly?
- **Payload:** Did the browser send the expected JSON or form fields?
- **Initiator:** Which script or page action caused the request?
- **Timing:** How long did connection, waiting, and transfer steps take?

Some fields are hidden or redacted by the browser. Do not treat missing display as proof that a header was not sent.

## Inspect the response

Check:

- HTTP status and response headers.
- Response content type.
- Parsed JSON or raw response body.
- Whether the response was served from cache or a service worker.
- Redirect chain and final request.
- Timing and transfer size.

Compare the response with the API's documented contract. The browser's formatted preview is convenient, but the raw response can reveal malformed JSON or unexpected whitespace and encoding behavior.

## Read the waterfall

The timing waterfall shows requests on a shared timeline. It can reveal whether the delay is mostly before the server responds, while downloading a large body, or while waiting for another request to complete.

For example, a long wait before response bytes arrive can point to network latency, queueing, or slow server work. A long transfer after the first byte can point to a large response or low bandwidth. These clues narrow the investigation but do not identify the exact cause by themselves.

Look for repeated sequential requests that could have been combined or parallelized. Also check whether a request is blocked on a preflight request, a connection, or another page resource.

## Understand browser CORS messages

Cross-origin resource sharing (CORS) is a browser-enforced policy that controls whether page scripts can read responses from a different origin. A server may receive a request and send a response, but the browser can prevent page code from accessing it if the response does not satisfy the CORS policy.

For some cross-origin requests, the browser first sends an `OPTIONS` preflight to ask whether the method and headers are allowed. Inspect both the `OPTIONS` request and the actual request. If preflight fails, the actual request may never be sent.

Useful checks include:

- Does the preflight response allow the requesting origin?
- Does it allow the method and request headers?
- If credentials are included, is the response configured for credentialed access correctly?
- Is the server returning the required CORS headers on error responses as well as success responses?

CORS is not an authentication system. It limits what browser scripts can read; it does not prevent command-line tools or other servers from making requests. The API still needs authentication, authorization, and input validation.

## Disable cache and compare behavior

Developer tools may offer a temporary disable-cache option while the panel is open. Use it to compare cached and uncached behavior, but remember that it affects only the local debugging session. Also inspect response cache headers and service-worker behavior. A page reload does not always mean every request reached the origin.

If an API response appears stale, compare:

1. The request's cache-related headers.
2. The response's cache policy and age indicators, if present.
3. Whether the response came from a memory cache, disk cache, service worker, CDN, or origin.
4. Whether a cache key varies by relevant request headers or identity.

## Exporting request traces safely

Browser tools can export network traces, often including request and response headers, cookies, request bodies, and private response data. Treat exports as sensitive. Before sharing one:

- Remove authorization headers, cookies, API keys, and session identifiers.
- Remove private or personal response data.
- Keep only the requests needed to explain the issue.
- Use a test account and fabricated data where possible.
- Store the file only in an approved location and delete it when it is no longer needed.

## Common debugging mistakes

- Inspecting the wrong request because multiple calls use similar paths.
- Forgetting that a filter hides the request.
- Assuming a CORS message means the server never received anything.
- Treating a browser preview as the only form of the response.
- Ignoring redirects, preflight requests, service workers, or caches.
- Sharing a network trace containing credentials or personal data.
- Blaming the API when the browser blocked mixed-content or policy-violating behavior before the request was sent.
- Assuming a long timing bar identifies which component is slow without checking server-side timing.

## Exercises with solutions

### Exercise 1: Find the request payload

**Question:** A form submission returns `400`. Which browser panel details help verify what the client sent?

**Solution:** Inspect the request method, URL, content type, query string, and payload. Compare required fields and value formats with the API contract.

### Exercise 2: Diagnose failed preflight

**Question:** The Network panel shows a failed `OPTIONS` request and no `POST`. What should you inspect?

**Solution:** Inspect the preflight request's origin, requested method, and requested headers, then compare them with the server's preflight response. The browser may not send the actual `POST` until preflight succeeds.

### Exercise 3: Interpret an empty Network list

**Question:** Clicking a button appears to do nothing and no request is visible. Name two checks.

**Solution:** Confirm Network recording is active and clear any filters. Then inspect the Console for client-side errors and verify the button handler actually ran. The request may also be served locally or never triggered.

### Exercise 4: Spot a sensitive trace

**Question:** A HAR export includes an authorization header and a private profile response. Is it safe to attach to a public issue?

**Solution:** No. Remove credentials and private response data, or create a minimal sanitized reproduction using test data.

### Exercise 5: Separate CORS from authentication

**Question:** If a non-browser command can read an endpoint but a page script cannot, does that prove the endpoint has no authentication checks?

**Solution:** No. A browser CORS restriction and server authentication are separate controls. Test the endpoint's authentication and authorization behavior independently.

## Coding challenge: Write a useful bug report from a captured request

Create a concise, safe report template for an API request that fails in the browser. It should capture enough details to reproduce the problem while excluding secrets.

### Solved challenge

```text
Title: [short action and observed failure]

Environment:
  Browser and version: [value]
  App build: [value]
  Test account: [non-sensitive identifier]

Steps:
  1. [action]
  2. [action]

Request:
  Method: [GET/POST/etc.]
  Path: [/api/example]
  Safe query parameters: [values with personal data removed]
  Body shape: [example with fabricated values]

Observed:
  Status: [status or no response]
  Error code: [stable code if available]
  Timing: [approximate duration]

Expected:
  [documented behavior]

Diagnostics:
  Preflight involved: [yes/no]
  Cache or service worker involved: [known details]
  Request ID: [safe correlation ID]

Redaction check:
  Authorization, cookies, private data, and session IDs removed: [yes]
```

Attach only a sanitized minimal trace if text details are insufficient. Verify the redaction by opening the exported file and searching for token and cookie field names before sharing it.

## Key takeaways

- The Network panel reveals what the browser sent and what it received.
- Inspect method, path, headers, payload, status, body, initiator, and timing.
- Check preflight requests when browser CORS blocks an operation.
- CORS controls browser access to responses and does not replace API security.
- Cache and service workers can change what appears to be a network request.
- Network exports can contain secrets and private data, so sanitize them before sharing.

## References

- [MDN: Network monitor](https://developer.mozilla.org/en-US/docs/Tools/Network_Monitor)
