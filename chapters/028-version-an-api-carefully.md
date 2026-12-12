# Chapter 028 - Version an API Carefully

## Goal

An API version communicates which contract a client expects. Versioning can help teams make breaking changes while supporting existing clients, but each version adds maintenance work. This chapter explains when a version is needed and how to plan a migration.

## What is a breaking change?

A change is breaking when an existing client that follows the old contract can stop working correctly. Examples include:

- Removing or renaming a field clients depend on.
- Changing a field's type or meaning.
- Changing a required request field without a safe default.
- Changing endpoint behavior in a way that alters existing results.
- Removing a supported method or response format.

Some additions are often compatible, such as adding an optional response field, but clients should be designed to tolerate unknown fields. Compatibility depends on the contract and client behavior.

## Common versioning approaches

### Version in the path

```text
/v1/books/42
/v2/books/42
```

This is visible and straightforward to route, cache, and debug. It can create duplicate route sets that need support during migration.

### Version in a header

A request header can select a contract version:

```http
API-Version: 2026-01
```

This keeps the resource path stable but makes the version less visible when a person reads a URL. The service must document how versions are selected and how missing values behave.

### Version through media type negotiation

An API can use media type parameters or vendor media types to identify a representation version. This can be expressive, but it adds complexity to request and response negotiation.

Query-based versioning is also used by some APIs. Whatever approach is selected, apply it consistently and document it clearly.

## Do not version every small change

If every additive field requires a new major version, clients and maintainers face unnecessary work. Define compatibility rules. Prefer additive changes that preserve existing meaning, and avoid silently changing field semantics.

An API can also evolve through optional features, capability negotiation, or separate endpoints when that fits the contract. Versioning is one tool, not the only way to manage change.

## Support multiple versions deliberately

When a new version is released, plan:

1. Which old versions remain supported.
2. How clients learn about changes.
3. How long migration time will last.
4. How issues and adoption are measured.
5. What happens when support ends.

Supporting every old version forever increases security and maintenance costs. Removing a version without notice can break clients. A published schedule helps users plan.

## Deprecation lifecycle

Deprecation means a feature or version is discouraged and may be removed later. A useful process includes:

- Communicate what is changing and why.
- Identify affected endpoints, fields, and clients.
- Provide a migration path with examples.
- Give a realistic deadline and support window.
- Use response headers or documentation metadata to signal deprecation when the design supports it.
- Monitor usage and communicate again before removal.

Do not treat a deprecation label as an immediate shutdown. Give clients a clear path and enough time to adapt.

## Version data and behavior together

The public contract includes more than JSON fields. It also includes status codes, authentication rules, limits, pagination, error formats, and side effects. A version plan should account for any behavior that clients rely on.

If a `v2` endpoint changes from returning all results to returning only the first page, that behavior needs documentation even if every individual item has the same fields.

## Solved exercises

### Exercise 1: Identify a breaking change

An API renames `displayName` to `name` and removes the old field immediately. Could existing clients break?

**Solution:** Yes. Clients reading `displayName` may stop working. The change is breaking unless a migration or compatibility period preserves the old contract.

### Exercise 2: Should an optional field always require a new version?

An API adds an optional `subtitle` field while leaving all existing fields and behavior intact. Must it always create a new major version?

**Solution:** Not necessarily. If the contract allows additive response fields and clients tolerate unknown fields, the change can be compatible. The API's compatibility policy should say so.

### Exercise 3: What does deprecation mean?

Does marking an endpoint deprecated mean clients should expect it to stop working immediately?

**Solution:** No. Deprecation signals that clients should migrate and that removal may happen later. The service should communicate a timeline and migration path.

## Solved coding challenge: Plan a version migration

**Challenge:** An API will remove the response field `fullName` and replace it with `displayName`. Write a safe migration outline for clients and server maintainers.

**Solution:**

```text
1. Introduce displayName while keeping fullName available.
2. Document the replacement and update client examples.
3. Mark fullName as deprecated and provide a removal schedule.
4. Monitor requests or client reports to find remaining users.
5. Release a new contract version if removing fullName is breaking.
6. Remove the old field only after the announced support period.
```

The exact versioning mechanism depends on the API. The key is to preserve a predictable transition rather than silently changing existing behavior.

## Chapter checkpoint

- Versioning communicates a contract change, especially when a change is breaking.
- Path, header, media type, and query approaches have different tradeoffs.
- Compatible additive changes may not require a new major version.
- Plan support windows, deprecation notices, and migration guidance.
- Next, learn to paginate large collections.

## References

- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines/blob/vNext/Guidelines.md)
