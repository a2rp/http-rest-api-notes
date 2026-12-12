# Chapter 034 - Protect APIs with API Keys

## Goal

An API key is a credential used to identify or authorize a client application. Keys can be useful for controlled service integrations, but a key does not automatically prove a human user's identity or provide fine-grained authorization. This chapter explains safe handling and common mistakes.

## What an API key can do

An API key can help a service associate requests with a registered client, apply usage limits, or grant defined access. A key is a secret bearer credential: anyone who obtains it may be able to use it according to its permissions.

Keys are often appropriate for server-to-server integrations where the credential can remain private. A key embedded in a public browser application or mobile binary can be extracted by users. Do not use a public client key as the only protection for private data or privileged operations.

## Send keys securely

Use HTTPS. Follow the service's documented header scheme, for example:

```http
GET /v1/catalog HTTP/1.1
Host: catalog.example.test
X-Api-Key: example-key-placeholder
```

The value shown is a placeholder. Never use a real key in a public example.

Avoid putting keys in URL query parameters. URLs can appear in browser history, server logs, analytics, monitoring, and copied links. Headers can also be logged, so redact sensitive values from logs.

## Limit key permissions

Use separate keys for separate services and environments. Grant only the necessary permissions, such as read-only access to a catalog. Apply quotas, allowed network sources, expiration, or scopes when supported and suitable.

Do not use one all-powerful key across development, staging, and production. If one key leaks, separate credentials reduce the impact and make revocation easier.

## Store keys safely

On a server, load keys from a secret-management system or protected environment configuration. Do not commit secrets to source control, include them in container images, or write them in logs.

When a service stores keys for verification, it should avoid storing recoverable secrets when a secure hash-based verification design is appropriate. Generate keys with sufficient randomness and provide a way to revoke or rotate them.

## Rotate and revoke

A rotation process replaces an old key with a new one without unnecessary downtime:

1. Create a new limited key.
2. Configure the client to use it securely.
3. Verify the client works with the new key.
4. Revoke the old key.
5. Review logs for unexpected use.

If a key is exposed, revoke it promptly and investigate how it was exposed. Removing it from the latest source file does not remove it from the repository's history or logs.

## API keys are not always enough

An API key may identify an application but not an end user. For a service acting on behalf of individual users, use an authentication design that represents the user and limits access appropriately. The API should still authorize every operation and resource.

Keys can be replayed if stolen. HTTPS protects them in transit, but not from compromised servers, unsafe logs, or public client bundles.

## Solved exercises

### Exercise 1: Where should a private key go?

Should a private API key be placed in a URL query string or in the documented request header over HTTPS?

**Solution:** Use the documented header over HTTPS. Avoid query strings because they are commonly recorded in logs and histories. The header value must also be redacted from logs.

### Exercise 2: Can a browser app hide a key?

A developer places a key in a public JavaScript bundle and minifies it. Is it secret?

**Solution:** No. Users can inspect downloaded code and recover the key. Public clients cannot keep embedded credentials secret.

### Exercise 3: One key or several?

Should development and production share an unrestricted API key?

**Solution:** No. Use separate credentials with only the permissions each environment needs. Revoke and rotate them independently.

## Solved coding challenge: Plan a key leak response

**Challenge:** A production API key was accidentally committed. Write an ordered response plan.

**Solution:**

```text
1. Revoke the exposed key immediately.
2. Create a replacement with the minimum required permissions.
3. Update the production secret configuration and verify the service.
4. Remove the key from current files and prevent it from reappearing.
5. Review repository history, logs, and usage for exposure or misuse.
6. Notify affected maintainers and improve secret scanning or review controls.
```

Deleting the latest copy is not enough because the credential may remain in history, caches, or logs. Revocation is the critical first action.

## Chapter checkpoint

- API keys are bearer credentials and must be treated as secrets.
- They are most useful when private server-side storage is possible.
- Use HTTPS, documented headers, least privilege, separate environments, and rotation.
- Never rely on a key hidden inside a public client bundle.
- Revoke leaked keys and inspect how they were exposed.
- Next, learn the limits and risks of Basic authentication.

## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
