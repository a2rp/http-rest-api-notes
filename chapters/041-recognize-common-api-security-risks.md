# Chapter 041 - Recognize Common API Security Risks

## Goal

APIs expose data and operations to clients, so security mistakes can reveal private records or allow unauthorized changes. This chapter surveys common risk patterns and the controls that reduce them. It focuses on defensive design and authorized testing.

## Object-level authorization failures

An API may accept an object identifier such as `/invoices/1042`. The server must check whether the authenticated principal may access that specific invoice. Hiding or changing identifiers in the client is not a security control.

```text
Request: GET /invoices/1042
Required check: may this principal read invoice 1042?
```

Perform object-level authorization for every request that uses a client-supplied identifier, including nested paths and query parameters.

## Function-level authorization failures

Users may have permission to read ordinary records but not to use administrative operations. Check authorization for each function and method. Do not rely on obscure paths or hidden interface controls to protect privileged operations.

## Property-level authorization and mass assignment

A request body may contain fields the caller is not allowed to set, such as `role`, `ownerId`, or `isVerified`. Use an allowlist of accepted fields for each operation. Return only properties the caller is permitted to see.

```json
{"displayName":"Asha","role":"administrator"}
```

The server should not accept a privileged property merely because it appears in a valid JSON object.

## Broken authentication and credential handling

Weak token validation, insecure password handling, missing rate limits, and leaked API keys can let attackers impersonate users. Use established authentication flows, validate tokens correctly, rotate secrets, protect transport, and redact credentials from logs.

## Unrestricted resource consumption

Requests consume network, CPU, memory, storage, and downstream service capacity. Limit request sizes, page sizes, execution time, concurrent work, and expensive operations. Apply quotas and rate limits. Set safe bounds on image processing, exports, and search.

## Sensitive business flows

Some endpoints can be abused at scale even when each request is authorized, such as purchasing scarce items, creating many trial accounts, or repeatedly redeeming a promotion. Add business-level limits, concurrency controls, fraud signals, and monitoring appropriate to the operation.

## Server-side request forgery

If an API fetches a URL supplied by a caller, an attacker may try to make the server access internal services or local resources. Prefer allowlisted destinations, restrict network egress, validate redirects and resolved addresses, and avoid accepting arbitrary URLs when a safer design exists.

## Injection and unsafe data handling

Treat input as data. Use parameterized database queries, safe serializers, output encoding, and allowlists for structured options. Never concatenate user input into SQL, shell commands, or executable templates.

## Security misconfiguration

Examples include overly broad CORS rules, public debug endpoints, default credentials, verbose errors, outdated components, and exposed administrative routes. Use secure defaults, environment-specific configuration, and deployment checks.

## Inventory and unsafe integrations

Teams should know which API versions, hosts, routes, and dependencies are deployed. Forgotten test endpoints and unsupported versions can remain exposed. Track API inventory, remove obsolete assets, and review third-party API responses as untrusted input.

## Logging and monitoring

Record enough information to detect abuse and investigate incidents, while redacting secrets and minimizing personal data. Monitor unusual access patterns, authorization failures, spikes, and upstream errors. Protect logs from unauthorized access and tampering.

## Solved exercises

### Exercise 1: Guessable identifier

A user changes `/documents/51` to `/documents/52` and receives another user's document. What control failed?

**Solution:** Object-level authorization failed. The server trusted the identifier without checking whether that user could access document 52.

### Exercise 2: Extra JSON property

A profile update accepts `{ "displayName": "Asha", "isAdmin": true }`. What should the server do with `isAdmin` if users cannot change it?

**Solution:** Reject or ignore the unapproved property according to the API contract. The server should use an allowlist and never allow a caller to set privileged properties.

### Exercise 3: Unbounded page size

An endpoint accepts `limit=1000000000`. Which risk does this create, and what control helps?

**Solution:** It creates resource-consumption risk. Validate and cap page sizes, and apply rate and execution limits.

## Solved coding challenge: Secure a document endpoint

**Challenge:** A document endpoint accepts an ID and returns a record. Write a defensive request-handling checklist.

**Solution:**

```text
1. Authenticate the caller.
2. Parse and validate the identifier.
3. Load the document using a safe data-access method.
4. Check that the principal may read this particular document.
5. Select only fields that principal may see.
6. Return a minimal representation with a suitable status.
7. Log a safe request identifier and outcome, without secrets or document contents.
8. Apply rate and resource limits.
```

Test only systems you own or are explicitly authorized to assess. Use synthetic records in practice environments.

## Chapter checkpoint

- Check authorization at object, function, and property levels.
- Validate input and avoid mass assignment, injection, and unsafe URL fetching.
- Limit resource consumption and sensitive business flows.
- Maintain an inventory and secure integrations and deployments.
- Log safely and monitor for abuse.
- Next, protect API capacity with rate limits.

## References

- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
