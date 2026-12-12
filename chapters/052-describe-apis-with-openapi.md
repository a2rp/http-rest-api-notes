# Chapter 052 - Describe an API with OpenAPI

## What you will learn

An API is easier to use when its behavior is written down in a consistent, machine-readable form. OpenAPI is a format for describing HTTP APIs. A document can describe available paths, methods, parameters, request bodies, response codes, schemas, and authentication requirements.

This chapter introduces the core pieces and shows how a clear contract helps people and tools understand an API.

## Why write an API contract?

Without a contract, a client developer may need to guess:

- Which path and method should be used?
- Is an identifier in the path or query string?
- Which body fields are required?
- What does the API return after success or failure?
- Does a field allow `null`?
- Which authentication scheme is required?

A useful contract answers these questions before a client sends a request. It can support documentation, request validation, mock servers, client generation, and contract checks. Generated tools are only as accurate as the description, so the document must match real behavior.

## A small OpenAPI-shaped example

This YAML-style example describes a read endpoint. It is an illustrative fragment; a complete document also needs root-level metadata and a declared OpenAPI format version.

```yaml
paths:
  /books/{bookId}:
    get:
      summary: Get one book
      parameters:
        - name: bookId
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Book found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Book'
        '404':
          description: Book does not exist
components:
  schemas:
    Book:
      type: object
      required:
        - id
        - title
      properties:
        id:
          type: string
        title:
          type: string
        available:
          type: boolean
```

The `paths` section groups operations by URL path. The method describes an operation. `parameters` describe values in a path, query, header, or cookie. `responses` document possible outcomes and their content. `components` stores reusable pieces such as schemas and security definitions.

## Paths, operations, and parameters

A path identifies a resource location. A path template uses braces for a variable segment, such as `/books/{bookId}`. A path parameter is required because the URL cannot be constructed without it.

Query parameters are useful for optional filtering, sorting, or pagination:

```yaml
parameters:
  - name: limit
    in: query
    required: false
    schema:
      type: integer
      minimum: 1
      maximum: 100
```

The contract should define defaults and bounds where they are meaningful. Document whether unknown values are ignored or rejected if clients depend on that behavior.

## Request bodies and schemas

Operations that accept structured data describe a request body and its media type:

```yaml
requestBody:
  required: true
  content:
    application/json:
      schema:
        type: object
        required:
          - title
        properties:
          title:
            type: string
            minLength: 1
          tags:
            type: array
            items:
              type: string
```

Schema details should be precise. Mark required fields, distinguish nullable values where supported by the chosen document version, describe ranges and formats, and avoid saying a field is optional if the server rejects requests without it.

## Responses and errors

Document meaningful success and error responses. A response may contain headers, a media type, and a schema. For example, a create operation can return a created resource and a `Location` header, while invalid input can return a structured error.

```yaml
responses:
  '201':
    description: Book created
    headers:
      Location:
        schema:
          type: string
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Book'
  '400':
    description: Request validation failed
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/ApiError'
```

Do not document only the ideal response. Include expected authentication, authorization, validation, not-found, conflict, rate-limit, and server failure cases that clients need to handle. Avoid exposing internal exception details in examples.

## Reuse schemas and parameters

Reusable definitions reduce drift. If several operations return the same `ApiError`, define it once and reference it. Reuse is helpful when the structures truly share the same contract. Avoid creating an abstract schema so generic that readers cannot tell which fields each endpoint actually returns.

## Describe authentication carefully

The contract can define a security scheme and apply it globally or to individual operations. For instance, an operation can declare that it uses an HTTP bearer token scheme. Public health checks can explicitly have no security requirement.

Document which operations require authentication and what authorization outcome clients may see. Do not put real passwords, tokens, or private keys in examples. Use obviously fake placeholders and keep secrets outside the contract.

## Examples make the contract concrete

An example request and response help a learner understand field shape and expected behavior. Examples should:

- Match the schema and the deployed endpoint.
- Use realistic but fictional data.
- Show boundary cases when they matter.
- Avoid real personal data and credentials.
- Explain whether a value is optional, generated, or server-controlled.

For example, if an `id` is assigned by the server, show it in the response and do not imply that the client must send it in a create request.

## Contract-first and code-first workflows

In a contract-first workflow, the team agrees on the API description before implementing the endpoint. This helps client and server work proceed in parallel. In a code-first workflow, the team generates or maintains the description from implementation. Either approach can work if there is a review process that keeps the contract accurate.

A practical workflow is:

1. Agree on resource paths, methods, request fields, and response behavior.
2. Describe success, validation, and authorization failures.
3. Review the contract with API consumers.
4. Validate the document with a parser or linter.
5. Test representative requests against the described schema.
6. Update the contract whenever behavior changes.

## Common contract mistakes

- Omitting error responses, causing clients to guess.
- Marking a field optional in the document when the server requires it.
- Using a path parameter without declaring it.
- Describing a `200` response for an operation that actually returns `204`.
- Treating example data as if it were guaranteed production data.
- Copying real credentials or private data into an example.
- Claiming authentication is required globally when some endpoints are public, or the reverse.
- Generating clients from an unreviewed document and assuming the result is automatically correct.

## Exercises with solutions

### Exercise 1: Find the parameter location

**Question:** For `/customers/{customerId}/orders?limit=10`, where should `customerId` and `limit` be described?

**Solution:** `customerId` is a path parameter. `limit` is a query parameter.

### Exercise 2: Describe a create result

**Question:** A `POST /books` creates a book and returns the new representation. Which success status is a common fit?

**Solution:** `201 Created` is a common fit. The response can include the created book and a `Location` header if the API contract supports it.

### Exercise 3: Make a schema honest

**Question:** The server rejects a create request without `title`. Should `title` be listed as required?

**Solution:** Yes. The schema and required list should match the server's actual validation behavior.

### Exercise 4: Document an error

**Question:** A client needs to handle malformed JSON consistently. What should the contract describe?

**Solution:** Describe the relevant client-error status, the response media type, and the error body shape, including stable fields such as an error code and human-readable message if those are part of the API contract.

### Exercise 5: Review a credential example

**Question:** A sample bearer token was copied from a staging environment. What should happen before committing the document?

**Solution:** Remove and rotate the credential if it may be usable. Replace it with a clearly fake placeholder and check the repository history and related logs for accidental exposure.

## Coding challenge: Sketch a contract for a task endpoint

Describe `GET /tasks/{taskId}` and `POST /tasks`. The read endpoint should document a not-found response. The create endpoint should require a title, return a created task, and document invalid input.

### Solved challenge

```yaml
paths:
  /tasks/{taskId}:
    get:
      summary: Get a task
      parameters:
        - name: taskId
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Task found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '404':
          description: Task not found
  /tasks:
    post:
      summary: Create a task
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [title]
              properties:
                title:
                  type: string
                  minLength: 1
      responses:
        '201':
          description: Task created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '400':
          description: Invalid task input
components:
  schemas:
    Task:
      type: object
      required: [id, title]
      properties:
        id:
          type: string
        title:
          type: string
```

This is an illustrative fragment. A complete document needs top-level metadata and a declared format version. A real API may also document authentication, other error responses, examples, and whether fields such as task status are returned.

## Key takeaways

- OpenAPI describes paths, operations, parameters, bodies, responses, schemas, and security.
- A contract is useful only when it matches the API's actual behavior.
- Document error cases and required fields, not just the happy path.
- Reuse schemas when structures truly match and provide safe, realistic examples.
- Validate and review contract changes alongside implementation changes.

## References

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
