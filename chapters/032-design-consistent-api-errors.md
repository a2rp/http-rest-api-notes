# Chapter 032 - Design Consistent API Errors

## Goal

Errors are part of an API contract. A consistent error response helps clients identify what failed, show useful guidance, and decide whether to retry. This chapter explains status codes, structured error bodies, safe details, and client handling.

## Use an appropriate status code

Start with the HTTP status that best describes the result. For example:

- `400` for a malformed request or invalid general input.
- `401` when valid authentication is missing or not accepted.
- `403` when the caller is authenticated but not allowed.
- `404` when a resource is not available.
- `409` when the request conflicts with current state.
- `422` when content can be parsed but fails processing rules, if that is the API's convention.
- `429` when the caller exceeds a rate limit.
- `5xx` for a server-side problem.

Choose a consistent convention. Do not use `200 OK` with an error object for a failed operation, because generic clients may incorrectly treat it as success.

## Structured error body

A JSON error body can include a stable code, a safe message, and field details:

```json
{
  "error": {
    "code": "validation_failed",
    "message": "Check the highlighted fields.",
    "fields": {
      "title": "A title is required."
    },
    "requestId": "req-example-42"
  }
}
```

The code is intended for program logic. The message is intended to help a person or developer understand the issue. A request identifier can help support staff find safe diagnostic records.

## Keep error codes stable

Clients should branch on documented machine-readable codes or statuses, not parse a human sentence. Messages may be edited for clarity or translated. A stable code such as `validation_failed` can remain consistent across wording changes.

Document whether an error can include field names, retry guidance, or an identifier. Avoid changing the structure unpredictably between endpoints.

## Do not expose internal details

Public errors should not reveal stack traces, SQL text, internal hostnames, file paths, secrets, or private data. Record detailed diagnostics in protected logs, with credentials and sensitive values redacted.

An error should tell the client enough to respond correctly without exposing how the server is implemented or making an attack easier.

## Validation errors

For invalid input, identify the fields or rules that the client can correct:

```json
{
  "error": {
    "code": "validation_failed",
    "fields": {
      "quantity": "Must be a positive whole number."
    }
  }
}
```

Do not echo raw input if it may contain passwords, tokens, or other sensitive data. Use clear field names that correspond to the documented request schema.

## Authentication and permission errors

An authentication error should not reveal whether a guessed credential belongs to a real user. A permission error should not disclose private resource data. Choose `401`, `403`, or a disclosure-safe response according to the authentication scheme and API policy.

## Retry guidance

Some temporary failures can be retried, but not every error should be. A response may include a retry delay for rate limiting or temporary unavailability. Clients should respect such guidance and use backoff rather than sending repeated requests rapidly.

For non-idempotent operations, a failed response or timeout may leave the outcome uncertain. Use the API's documented idempotency or recovery process before retrying.

## Client error handling

A client can:

1. Check whether it received an HTTP response.
2. Inspect the status code.
3. Parse an error body only if one exists and the media type is supported.
4. Use stable codes for program decisions.
5. Show a safe, localized, actionable message where possible.
6. Preserve user input when correction is likely.
7. Avoid retrying permanent validation or permission errors.

Network failures and malformed response bodies should be handled separately from documented API errors.

## Solved exercises

### Exercise 1: What should program logic inspect?

Should a client search the message text for the phrase `title is required` or inspect a stable error code?

**Solution:** It should inspect the documented stable code, such as `validation_failed`, and use field details for display. Human text can change or be translated.

### Exercise 2: Should stack traces be returned?

An unexpected database failure occurs. Should the API return the full stack trace to a public client?

**Solution:** No. Return a safe server error and record detailed diagnostics in protected logs with sensitive values removed.

### Exercise 3: Should a 422 be retried?

The server reports that a required field is missing. Should the client automatically repeat the exact same request?

**Solution:** No. The request must be corrected first. Repeating unchanged invalid input will not solve the validation error.

## Solved coding challenge: Handle an API error

**Challenge:** Write pseudocode that handles a structured validation error and an unexpected 500 response without leaking internal diagnostics to the user.

**Solution:**

```text
if status indicates validation failure:
    parse the documented error body if present
    show field-specific correction guidance
    preserve the user's form values
else if status is 500:
    show a generic temporary problem message
    record the request ID if available
    do not display stack traces or server internals
```

The client should also avoid logging authorization credentials while recording the request ID or other safe debugging context.

## Chapter checkpoint

- Errors are part of the API contract.
- Use accurate statuses and a consistent structured body.
- Keep machine-readable error codes stable and human messages clear.
- Do not expose stack traces, secrets, or private data.
- Retry only when the operation and response guidance make it safe.
- Next, separate authentication from authorization.

## References

- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
