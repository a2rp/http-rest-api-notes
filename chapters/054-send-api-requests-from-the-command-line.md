# Chapter 054 - Send API Requests from the Command Line

## What you will learn

A command-line HTTP client is a quick way to inspect an API without first writing an application. You can send different methods, add headers, submit JSON, inspect response headers, and reproduce a reported problem.

This chapter uses `curl` style commands. On Windows, use `curl.exe` in PowerShell to avoid the historical PowerShell alias named `curl` on some versions.

## Send a simple GET request

Assume a local development API is available at a base address stored in `API_BASE`. Request a collection:

```sh
curl "$API_BASE/tasks"
```

This sends a `GET` request by default and prints the response body. For a simple local example, set the base address in a shell first:

```sh
API_BASE="http://localhost:3000"
```

In PowerShell:

```powershell
$env:API_BASE = "http://localhost:3000"
curl.exe "$env:API_BASE/tasks"
```

The command-line client does not know the API's business meaning. It sends the request and shows the response that the server returns.

## Inspect status and response headers

Use a verbose trace while debugging connection and header details:

```sh
curl --verbose "$API_BASE/tasks"
```

Verbose output can include sensitive request or response headers. Review it before sharing. To print response headers while keeping the body visible, use:

```sh
curl --include "$API_BASE/tasks"
```

To show only response headers:

```sh
curl --head "$API_BASE/tasks"
```

Some APIs do not support `HEAD` exactly like `GET`, so a failed `HEAD` request does not prove that `GET` is broken.

For a compact result, write both status and body:

```sh
curl --silent --show-error --output response.json --write-out "status=%{http_code}\n" "$API_BASE/tasks"
```

Inspect `response.json` separately. A successful network connection can still return an HTTP error status such as `404` or `500`.

## Choose a method and send headers

Specify a method explicitly when it is not `GET`:

```sh
curl --request DELETE "$API_BASE/tasks/task-123"
```

Add a header with `--header`:

```sh
curl --header "Accept: application/json" "$API_BASE/tasks"
```

Headers are often case-insensitive in HTTP, but keep their spelling conventional and consistent. Avoid putting secrets directly into a command that will be saved in shell history.

## Send a JSON body

Use the content type header and provide a JSON request body:

```sh
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"title":"Prepare demo"}' \
  "$API_BASE/tasks"
```

On one line, the same command is:

```sh
curl --request POST --header "Content-Type: application/json" --data '{"title":"Prepare demo"}' "$API_BASE/tasks"
```

If the JSON is stored in `request.json`, submit the file:

```sh
curl --request POST \
  --header "Content-Type: application/json" \
  --data-binary @request.json \
  "$API_BASE/tasks"
```

`--data` and `--data-binary` differ in how input is handled. For exact file bytes, `--data-binary` is often the clearer choice. Ensure the file contains valid JSON.

## Include authentication safely

An API may require an access token. Prefer an environment variable populated by a secure local method rather than placing a real token in the command text:

```sh
curl --header "Authorization: Bearer $API_TOKEN" "$API_BASE/profile"
```

In PowerShell:

```powershell
curl.exe --header "Authorization: Bearer $env:API_TOKEN" "$env:API_BASE/profile"
```

Environment variables can still be exposed through process inspection or logs in some environments. Use short-lived development credentials, do not commit them, and clear them when no longer needed. Never paste verbose traces containing credentials into an issue or chat.

## Upload a file

For multipart form data, let the client construct the boundary:

```sh
curl --request POST \
  --form "category=invoice" \
  --form "file=@./invoice.pdf" \
  "$API_BASE/documents"
```

Do not manually set `Content-Type: multipart/form-data` for this command. The client adds the boundary parameter that matches the generated body.

## Follow redirects carefully

`--location` follows redirects:

```sh
curl --location "$API_BASE/old-path"
```

Use it when redirects are expected. Be careful with credentials and cross-host redirects because clients may change or forward headers according to their behavior and options. Do not follow a redirect blindly when testing an untrusted destination.

## Timeouts and failure visibility

Set a connection timeout and an overall timeout so a command does not wait forever:

```sh
curl --connect-timeout 3 --max-time 15 "$API_BASE/tasks"
```

To make an HTTP error status cause a non-zero command result, supported curl versions provide `--fail-with-body`. If unavailable, inspect the printed status code explicitly:

```sh
curl --silent --show-error --output response.json --write-out "%{http_code}\n" "$API_BASE/tasks"
```

Remember the difference:

- A DNS or connection error means no usable HTTP response was received.
- A timeout means the client stopped waiting before completion.
- An HTTP `4xx` or `5xx` means the server or an intermediary returned an HTTP response.
- A `2xx` response does not guarantee the body contains the data your application expected.

## Common command-line mistakes

- Forgetting quotes around a URL or JSON body with special shell characters.
- Omitting `Content-Type: application/json` for a JSON request.
- Setting multipart content type manually and leaving out the boundary.
- Confusing a network failure with an HTTP error status.
- Sharing a verbose output that contains an access token or cookie.
- Assuming an HTTP error status makes every curl version return a failing process status.
- Testing a destructive request against production data instead of a safe environment.
- Using `HEAD` to infer behavior that the API only defines for `GET`.

## Exercises with solutions

### Exercise 1: Request JSON

**Question:** What header should accompany a JSON request body?

**Solution:** Use `Content-Type: application/json` so the server knows how to interpret the body.

### Exercise 2: Inspect the status

**Question:** A command prints a response body but you cannot see whether it was `200` or `404`. What can you add?

**Solution:** Use `--include` to show response headers, or use `--write-out "%{http_code}"` to print the status code.

### Exercise 3: Fix multipart upload

**Question:** A multipart upload fails because the server cannot find its boundary. What should you change?

**Solution:** Use the client's `--form` option and remove a manually supplied multipart content-type header so curl can generate the matching boundary.

### Exercise 4: Protect a token

**Question:** A terminal command works with a pasted real token. Is it safe to commit that command to a shared script?

**Solution:** No. Use a secure runtime secret source or environment variable, avoid logging the token, and rotate it if it was exposed.

### Exercise 5: Diagnose a timeout

**Question:** The client reports that it timed out and shows no status code. Did the API necessarily return `504`?

**Solution:** No. The client may have stopped waiting without receiving any HTTP response. Check client timeout settings, network path, intermediaries, and server logs.

## Coding challenge: Reproduce a task creation request

Write a shell command that creates a task with a JSON body, requests JSON, prints the HTTP status, and saves the response body to a file. It should not put an access token in the command.

### Solved challenge

```sh
curl --silent --show-error \
  --request POST \
  --header "Accept: application/json" \
  --header "Content-Type: application/json" \
  --data '{"title":"Review API notes"}' \
  --output response.json \
  --write-out "status=%{http_code}\n" \
  "$API_BASE/tasks"
```

The body is saved in `response.json`, and the status is printed separately. For a protected endpoint, supply a short-lived development token through the environment rather than hard-coding it. Confirm that `API_BASE` points to a safe test environment before running a request that changes data.

## Key takeaways

- A command-line HTTP client can reproduce requests and expose response status and headers.
- Set the method, content type, and body to match the API contract.
- Use multipart form options so the client generates a correct boundary.
- Separate HTTP error responses from connection, DNS, and timeout failures.
- Protect credentials from shell history, logs, and shared transcripts.
- Run state-changing commands only against the intended safe environment.

## References

- [curl command line manual](https://curl.se/docs/manpage.html)
