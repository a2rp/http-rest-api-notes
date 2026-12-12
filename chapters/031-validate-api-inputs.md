# Chapter 031 - Validate API Inputs

## Goal

Every value from a client is untrusted input. Server-side validation checks that a request has the expected shape and values before the service uses them. Good validation improves data quality, security, and error messages.

## Validate every input source

Input can come from several parts of a request:

- Path parameters, such as `/orders/8031`.
- Query parameters, such as `?limit=20`.
- Headers, such as a content type or conditional value.
- Request bodies, such as JSON or form data.
- Uploaded files and their metadata.

Validation should cover all relevant sources. A server must not assume that a browser form or client library has already checked a value.

## Syntax and business rules

Validation has more than one layer:

1. **Parsing:** Can the body be read as the declared media type?
2. **Shape:** Is the root an object or array as expected?
3. **Type:** Are fields strings, numbers, booleans, or other expected types?
4. **Constraints:** Are lengths, ranges, formats, and allowed values valid?
5. **Business rules:** Is the operation allowed in the resource's current state?
6. **Authorization:** May this caller perform this operation on this resource?

For example, the JSON below parses correctly but may still be invalid:

```json
{"quantity":-4,"itemId":"unknown"}
```

If quantity must be positive and the item must exist, the server should reject it.

## Define field rules

For each input field, document:

- Whether it is required.
- Its type and allowed format.
- Minimum and maximum length or value.
- Whether null is allowed.
- Whether unknown fields are rejected or ignored.
- Whether the client may set or change it.

Example contract:

```text
title: required string, 1 to 120 characters after trimming
priority: optional integer from 1 through 3, default 2
done: optional boolean, default false
```

Defaults should be explicit. Avoid silently converting invalid values into defaults when that could hide a client bug.

## Normalize carefully

Some values need normalization, such as trimming extra spaces from a display name or converting a case-insensitive code to a canonical form. Normalize only when the contract says it is appropriate. Avoid changing user data unexpectedly.

For identifiers, dates, and numeric values, parse using a well-defined format. Do not rely on locale-specific interpretations such as whether `04/05/2026` means April 5 or May 4.

## Validate before using data

Validate values before using them in database queries, file paths, commands, or HTML output. Use parameterized database operations and context-appropriate output encoding. Validation is not a replacement for safe query APIs or output encoding, but it can reduce invalid input and clarify errors.

Avoid generic rules that reject valid international names or text. Validation should enforce the actual product requirement instead of assuming one language or script.

## File validation

An uploaded file's extension and declared media type can be forged. Apply file size limits, inspect content safely, generate server-side storage names, and store uploads where they cannot be executed as code. Do not trust a client-provided path.

## Error reporting

When validation fails, return a consistent client error and describe which field needs correction. Do not echo unsafe raw input or reveal internal implementation details.

Example:

```json
{
  "error": {
    "code": "validation_failed",
    "message": "One or more fields need attention.",
    "fields": {
      "quantity": "Must be greater than zero."
    }
  }
}
```

The exact shape depends on the API contract. Keep machine-readable codes stable and human messages clear.

## Solved exercises

### Exercise 1: Find the invalid field

The contract requires `age` to be an integer from 0 through 120. Is `{"age":"25"}` valid?

**Solution:** No. The value is a JSON string, not an integer. The server should reject it or apply a documented conversion rule.

### Exercise 2: Is client validation sufficient?

A web page prevents users from entering a negative price. Can the server skip the same rule?

**Solution:** No. A caller can bypass the page or construct a request directly. The server must enforce the rule.

### Exercise 3: Validate an optional field

The field `priority` is optional but must be from 1 to 3 when present. What should happen if the client sends 5?

**Solution:** The server should reject the value with a clear validation error. It should not silently accept an out-of-range value.

## Solved coding challenge: Validate a task request

**Challenge:** A task creation body contains `title`, `priority`, and `done`. Write language-neutral validation steps for a title from 1 to 120 characters, priority from 1 to 3, and a boolean `done` value.

**Solution:**

```text
1. Parse the body as JSON. If parsing fails, return a documented client error.
2. Confirm the JSON root is an object.
3. Confirm title is a string, trim it according to the contract, and require 1 to 120 characters.
4. If priority is present, confirm it is an integer from 1 through 3.
5. If done is present, confirm it is a boolean.
6. Reject unknown or protected fields according to the contract.
7. Check caller permission and business rules before saving.
8. Return a field-specific validation response if any check fails.
```

## Chapter checkpoint

- Validate path, query, header, body, and file inputs as appropriate.
- Parsing, schema checks, business rules, and authorization are distinct checks.
- Define required fields, types, ranges, formats, and null behavior.
- Client validation improves feedback but does not secure the server.
- Use safe database and output-handling practices in addition to validation.
- Next, design consistent API errors.

## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
