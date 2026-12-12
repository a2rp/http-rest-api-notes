# Chapter 013 - Read and Write JSON

## Goal

JSON is a text format commonly used to exchange structured data. This chapter teaches its basic value types, objects, arrays, syntax rules, and how an API client should parse and create JSON safely.

## JSON values

JSON supports these value kinds:

- **String:** text in double quotes, such as `"Mira"`.
- **Number:** an integer or decimal, such as `7` or `3.5`.
- **Boolean:** `true` or `false`.
- **Null:** `null`, meaning no value is supplied for that field.
- **Object:** a set of named properties surrounded by braces.
- **Array:** an ordered list of values surrounded by brackets.

Example:

```json
{
  "id": 42,
  "title": "The Quiet Forest",
  "available": true,
  "rating": null,
  "tags": ["fiction", "nature"]
}
```

## Objects

An object has key-value pairs. Keys are strings in double quotes. A colon separates a key and value, and commas separate pairs.

```json
{
  "name": "Asha",
  "member": true
}
```

Objects are useful for representing records with named fields. The API contract determines which fields are required and what their values mean.

## Arrays

An array is an ordered collection. Its elements can be values of the same or different kinds, though API designs are easier to understand when a collection has a consistent shape.

```json
[
  {"id": 1, "title": "First note"},
  {"id": 2, "title": "Second note"}
]
```

An API often wraps a collection in an object so it can include pagination information:

```json
{
  "items": [
    {"id": 1, "title": "First note"},
    {"id": 2, "title": "Second note"}
  ],
  "nextCursor": "cursor-example"
}
```

The cursor string above is illustrative only.

## JSON syntax rules

- Strings and property names use double quotes.
- A colon separates each key from its value.
- Commas separate entries, but there is no trailing comma after the final entry.
- `true`, `false`, and `null` are lowercase.
- Comments are not part of JSON syntax.
- Numbers are not wrapped in quotes unless the API intentionally defines a string field.

Invalid example:

```text
{title: 'Forest', available: True,}
```

Valid JSON version:

```json
{"title":"Forest","available":true}
```

## JSON and HTTP

When an HTTP message body contains JSON, the message commonly declares:

```http
Content-Type: application/json
```

A client that can process a JSON response may send:

```http
Accept: application/json
```

The API contract should define the response schema. A parser can confirm that the text is syntactically valid JSON, but it cannot know by itself whether the API returned all required fields or the right field types.

## Parse and validate separately

Consider this response:

```json
{"id":"42","available":"yes"}
```

It is valid JSON. It may still violate a contract that expects `id` to be a number and `available` to be a boolean. Application code should parse the JSON and validate the resulting values against the API's expectations.

## Use serializers and parsers

Do not build JSON by concatenating strings. If a title contains a quotation mark, newline, or backslash, manual concatenation can produce invalid or unsafe output. Use the language's JSON serializer to convert data into JSON and a parser to read it back.

```text
Application object -> JSON serializer -> JSON text
JSON text -> JSON parser -> application values
```

Treat data returned by a server as external input. Validate values before using them in file paths, commands, HTML, or database operations.

## Null, missing, and empty are not identical

These examples can communicate different meanings:

```json
{}
{"nickname":null}
{"nickname":""}
{"nickname":"Asha"}
```

A missing property may mean it was not provided. `null` may mean explicitly unknown or cleared. An empty string is a supplied string with no characters. A non-empty string is a value. The API contract should explain which meanings apply.

## Solved exercises

### Exercise 1: Find the boolean

In `{"ready":false,"count":3}`, which value is a boolean?

**Solution:** `false` is the boolean value. `3` is a number.

### Exercise 2: Repair invalid JSON

Repair this text: `{ "name": 'Asha', }`.

**Solution:** `{"name":"Asha"}`. JSON strings use double quotes and the final property has no trailing comma.

### Exercise 3: Is this valid API data?

The response `{"count":"5"}` parses as JSON. The contract says `count` must be a number. Is it valid according to the contract?

**Solution:** No. The JSON parser sees a string value, not a number. The client should treat the schema mismatch as an unexpected response.

## Solved coding challenge: Design a paged task response

**Challenge:** Write JSON for two tasks and include the total count. Each task must have a numeric ID, title, and boolean completion value.

**Solution:**

```json
{
  "items": [
    {"id": 10, "title": "Read the contract", "done": true},
    {"id": 11, "title": "Try the examples", "done": false}
  ],
  "total": 2
}
```

The `items` property is an array of task objects. Each object follows the same shape. `total` is a number. A real API should document whether `total` means all matching records or only the returned page size.

## Chapter checkpoint

- JSON includes strings, numbers, booleans, null, objects, and arrays.
- Property names and strings use double quotes, and JSON has no comments.
- Parsing checks syntax; schema validation checks expected fields and types.
- Missing, null, and empty values may mean different things.
- Use JSON libraries instead of string concatenation.
- Next, learn how paths and query parameters locate API data.

## References

- [RFC 8259: JSON](https://www.rfc-editor.org/rfc/rfc8259)
