# Chapter 033 - Separate Authentication and Authorization

## Goal

Authentication and authorization are related but different security checks. Authentication asks who or what is making a request. Authorization asks whether that identity may perform the requested action on the target resource.

## Authentication identifies the caller

An API may identify a caller using credentials such as a password, an API key, a session cookie, or a token. The exact mechanism depends on the application and should follow a documented security design.

```text
Request presents credentials
           |
           v
Authentication verifies a principal
```

A **principal** is the identity the system uses for access decisions. It can represent a person, a service, or another actor.

## Authorization decides what is allowed

After identifying the caller, the server decides whether the principal can perform the requested operation:

```text
Principal: member 204
Action: delete
Resource: note 73
Decision: allow or deny according to policy
```

The same principal might be able to read a note but not delete it. Permissions can depend on resource ownership, roles, organization membership, resource state, and other rules.

## The request flow

1. Parse the incoming request.
2. Authenticate the caller if the endpoint requires it.
3. Check authorization for the requested method and resource.
4. Validate the input and apply business rules.
5. Perform the operation only if all checks pass.
6. Return a response that does not expose unnecessary security details.

The exact order may vary internally, but the server must not perform a protected operation before its required checks.

## Authentication is not permission

Knowing who a user is does not mean they can access every record. A signed-in member might read their own profile but not another member's private profile. The server must check the specific target on each relevant request.

```text
Authenticated does not mean authorized for every resource.
```

Do not rely on a hidden button or client-side check. A caller can send a request directly, so the server must enforce permissions.

## Least privilege

Grant only the permissions needed for a task. A read-only integration should not receive write access. A short-lived token with limited scope is safer than a long-lived credential that can administer the entire service.

Review credentials periodically, revoke those that are no longer needed, and avoid sharing personal credentials among services or people.

## Denials and information disclosure

An API may return `401` when authentication is missing or invalid and `403` when an authenticated caller is refused. Some systems use `404` for protected resources to avoid confirming their existence. Choose a policy deliberately and apply it consistently.

Do not return private data in an error just to explain why access was denied. Error bodies should be useful without leaking secrets or resource details.

## Audit and privacy

Security logs can record who performed an operation, what resource was affected, and when it happened. Avoid logging passwords, full tokens, or unnecessary sensitive data. Restrict access to logs and define retention according to the application's needs.

## Solved exercises

### Exercise 1: Classify the check

A server checks whether a bearer token is valid. Is that authentication or authorization?

**Solution:** Authentication. The server is verifying the presented credential and identifying the caller.

### Exercise 2: Check ownership

A signed-in user requests `DELETE /notes/73`, but note 73 belongs to another user. Which check determines whether deletion is allowed?

**Solution:** Authorization. The server must check the principal's permission for that specific resource and operation.

### Exercise 3: Is a hidden button enough?

A user interface hides the delete button for read-only users. Can the API omit its own permission check?

**Solution:** No. The API must enforce authorization because a caller can construct a request without using the interface.

## Solved coding challenge: Write an access decision

**Challenge:** Write language-neutral pseudocode for an API endpoint that allows an owner to update a note and denies other users.

**Solution:**

```text
principal = authenticate(request)
if principal is missing:
    return authentication-required response

note = find note identified by request path
if note does not exist or is not visible under the disclosure policy:
    return not-found response

if principal.id is not note.ownerId:
    return access-denied response

validate permitted fields
apply update
return documented success response
```

The server should also restrict which fields can be changed and avoid returning private ownership details in denial responses.

## Chapter checkpoint

- Authentication identifies the caller.
- Authorization decides whether the identified caller may perform an operation.
- Check permissions for the particular resource and method.
- Client-side restrictions are not a security boundary.
- Apply least privilege and keep credentials out of logs.
- Next, compare API keys with other credential mechanisms.

## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
