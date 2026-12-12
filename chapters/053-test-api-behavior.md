# Chapter 053 - Test API Behavior

## What you will learn

API tests check that a service accepts valid requests, rejects invalid ones, protects data, and returns a predictable response. Good tests cover both the normal path and the situations clients will encounter when something goes wrong.

This chapter introduces test layers, test case design, response assertions, isolation, and a solved example for a small task API.

## Start with a concrete contract

Suppose an API exposes:

```text
POST /tasks
GET /tasks/{taskId}
```

A create request requires a non-empty title. A successful create returns `201` and a representation with an ID and title. A read returns `200` for an existing task and `404` for an unknown ID. Tests should encode this observable contract rather than the internal function names or database implementation.

## Test layers

### Unit tests

Unit tests check a small piece of application logic in isolation. For example, a function that validates a task title can be tested with empty, whitespace-only, and valid values. Unit tests are usually fast and do not need a running HTTP server.

### Integration tests

Integration tests check that components work together, such as an HTTP route, validation, and a test database. They can catch serialization, database query, and middleware wiring errors.

### Contract tests

Contract tests check that requests and responses match a published API contract. They are useful when separate teams own a client and a service.

### End-to-end tests

End-to-end tests send requests through a system close to the real deployed path. They may include authentication, a gateway, and persistence. They provide valuable confidence but are slower and can be more sensitive to environment failures.

A balanced test suite uses many focused unit tests, useful integration and contract tests, and a smaller number of end-to-end tests for critical flows.

## Positive and negative cases

For each operation, test more than one success example:

- A valid request with the minimum required fields.
- Optional fields omitted and provided.
- Boundary values such as the shortest allowed string or maximum page size.
- Invalid JSON or a wrong media type where relevant.
- Missing authentication and insufficient permission.
- Unknown resource IDs.
- Duplicate requests when the operation can be repeated.
- Dependency failure, timeout, or unavailable storage where the system promises a response.

Negative tests ensure the service fails safely and consistently. They should also confirm that failed requests do not create partial or unauthorized changes.

## Assert status, headers, and body

A test should verify the parts of the response that are part of the contract:

```text
response.status == 201
response.header["Content-Type"] begins with "application/json"
response.body.id is present
response.body.title == "Prepare demo"
```

For a missing task:

```text
response.status == 404
response.body.error == "task_not_found"
```

Do not assert incidental details that are not guaranteed, such as exact JSON key order, internal stack traces, or timestamps that change every run. If a field is time-dependent, use a range or structural assertion.

## Use isolated test data

Tests should not depend on a developer's personal database or mutate production data. Use a temporary database, transaction rollback, isolated schema, or deterministic test fixture. Give each test unique IDs when tests can run in parallel.

Clean up after tests and avoid shared mutable fixtures. One test should not pass only because another test ran first.

## Mocks and real dependencies

A mock can simulate a slow or failing dependency so an error path can be tested reliably. Mocks are helpful for unit tests, but they can hide integration problems if every test replaces every real component. Keep some integration tests using the real database engine or compatible local service where practical.

When a dependency is mocked, verify the behavior that matters. For example, if a payment provider times out, check that the API returns the documented error and does not mark the order as paid.

## Authentication and security tests

For protected endpoints, test:

- No credential provided.
- Invalid or expired credential.
- Valid caller with permission.
- Valid caller without permission.
- Attempt to access another user's resource.
- Malformed or oversized input.
- Rate limits or abuse controls where relevant.

Tests should use fake credentials and sanitized fixtures. Never print real tokens in test logs. A test that only checks whether a token exists does not prove that authorization is correct.

## Deterministic tests and CI

A deterministic test gives the same result from the same code and controlled inputs. Avoid relying on real current time, random ordering, external services, or network availability unless the test is explicitly checking those behaviors.

Use an injectable clock, fixed test data, and stable dependencies. Run formatting, unit tests, integration tests, and contract validation in the project’s automated checks. Report failures clearly and preserve enough context to reproduce them without leaking secrets.

## Common testing mistakes

- Testing only successful responses.
- Asserting implementation details rather than public behavior.
- Using shared test data that makes test order matter.
- Depending on a live external service for every test run.
- Mocking every dependency and never testing integration.
- Checking only the status code while ignoring an incorrect body or side effect.
- Logging real authorization headers when a test fails.
- Making tests pass by weakening the API contract instead of fixing a real defect.

## Exercises with solutions

### Exercise 1: Test a required field

**Question:** `POST /tasks` requires a title. Name one valid and two invalid test inputs.

**Solution:** A valid input is `{"title":"Prepare demo"}`. Invalid inputs include `{}` and `{"title":"   "}` if whitespace-only titles are rejected.

### Exercise 2: Assert a not-found behavior

**Question:** What should a test check when reading an unknown task ID?

**Solution:** Check the documented not-found status, the stable error shape or code, and that no unrelated record is returned. If the API promises no mutation, confirm the request did not create data.

### Exercise 3: Choose a test layer

**Question:** You need to test that a route serializes a database record into the documented JSON response. Which test layer is appropriate?

**Solution:** An integration test is appropriate because it exercises the route and serialization with the database boundary. A contract test can additionally validate the response against the schema.

### Exercise 4: Avoid brittle assertions

**Question:** A response contains an array of results in an order the contract does not define. Should the test assert exact array order?

**Solution:** No. Assert the expected items or set membership. Only assert order if the API contract specifies it, such as when a sorting parameter is used.

### Exercise 5: Test access control

**Question:** User A creates a private task. What is a useful authorization test for user B?

**Solution:** Authenticate as user B and request user A's task. Assert the documented denial or not-found behavior and verify no private task details are disclosed.

## Coding challenge: Write a behavior-focused test set

Write pseudocode tests for creating and reading a task. Cover a valid create, a missing title, reading the created task, and reading an unknown task. Verify response status and meaningful body fields.

### Solved challenge

```text
test "creates and then reads a task":
    createResponse = request(
        method="POST",
        path="/tasks",
        json={"title": "Prepare demo"}
    )

    assert createResponse.status == 201
    assert createResponse.body.title == "Prepare demo"
    assert createResponse.body.id is not empty

    taskId = createResponse.body.id
    readResponse = request(method="GET", path="/tasks/" + taskId)

    assert readResponse.status == 200
    assert readResponse.body.id == taskId
    assert readResponse.body.title == "Prepare demo"

test "rejects a task without a title":
    response = request(method="POST", path="/tasks", json={})

    assert response.status == 400
    assert response.body.error == "title_required"
    assert database.countTasks() == 0

test "returns not found for an unknown task":
    response = request(method="GET", path="/tasks/does-not-exist")

    assert response.status == 404
    assert response.body.error == "task_not_found"
```

The test database should be isolated and reset for each test. In a real suite, do not assume the database has zero tasks globally. Count only records created in the test's isolated scope, and ensure cleanup also happens when an assertion fails.

## Key takeaways

- Test externally visible behavior across success, invalid input, authorization, and failure cases.
- Use unit, integration, contract, and end-to-end tests for different purposes.
- Check status, headers, body, and important side effects.
- Make test data isolated and deterministic so tests can run in any order.
- Use mocks for controlled failure scenarios, but retain real integration checks.
- Keep real credentials and private data out of test fixtures and logs.

## References

- [Postman API testing](https://learning.postman.com/docs/tests-and-scripts/write-scripts/test-scripts/)
