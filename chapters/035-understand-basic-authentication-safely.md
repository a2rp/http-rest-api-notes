# Chapter 035 - Understand Basic Authentication Safely

## Goal

HTTP Basic authentication sends a username and password in an `Authorization` header using Base64 encoding. Base64 is an encoding format, not encryption. This chapter explains the header shape, transport requirements, and why credentials need careful handling.

## Header shape

A Basic authentication header has the form:

```http
Authorization: Basic encoded-credentials-placeholder
```

The encoded value represents a username and password joined in the format defined by Basic authentication. The placeholder above is not usable credentials. A client library should construct the header rather than hand-encoding secrets in application code.

## Base64 does not protect a password

Base64 converts bytes into printable characters. Anyone who obtains the value can decode it. It does not provide confidentiality, integrity, or protection from replay.

Therefore, Basic authentication must be used over HTTPS with correct certificate validation. Do not send Basic credentials over unencrypted HTTP.

Even with HTTPS, credentials can still leak through unsafe application logs, screenshots, browser extensions, debugging tools, or compromised client devices. Redact the header and keep passwords out of diagnostics.

## How a request may look

```http
GET /v1/profile HTTP/1.1
Host: accounts.example.test
Authorization: Basic credentials-placeholder
Accept: application/json
```

The server validates the credentials, identifies the principal, and checks authorization for `/v1/profile`. Authentication does not itself grant access to every resource.

## Server responsibilities

A server implementing Basic authentication should:

- Require HTTPS and reject insecure credential transport.
- Validate credentials using a secure password-verification process.
- Avoid storing passwords in plaintext.
- Use rate limits and monitoring to reduce guessing attempts.
- Return appropriate authentication challenges and error behavior.
- Avoid revealing whether a username or password was the specific failure.
- Redact credentials from logs and error reports.

Basic authentication does not include a built-in logout or expiration mechanism for the credential. The client sends the credential with each applicable request. For interactive applications, a token or session design may offer better lifecycle control.

## Client responsibilities

Clients should obtain credentials through a secure flow, avoid hard-coding them in source code, and store them only in protected credential storage when persistence is needed. Do not ask users to reuse their account password for unrelated services unless the system is explicitly designed for that purpose.

Do not place credentials in a URL. Do not print full authorization headers when debugging.

## Basic authentication versus Base64

These statements are different:

```text
Base64 encodes bytes so they can be represented as text.
TLS encrypts traffic between the client and server.
```

Encoding a password does not make it safe to send over an unencrypted connection. Both the client and server must use HTTPS and protect credentials at rest and in logs.

## Solved exercises

### Exercise 1: Is Base64 encryption?

The authorization value begins with `Basic`. Does Base64 encryption protect the password?

**Solution:** No. Base64 is reversible encoding. TLS is needed to protect the credential in transit.

### Exercise 2: Does a successful login authorize every action?

A user has authenticated successfully. Can they automatically delete every account in the system?

**Solution:** No. The server must perform authorization checks for the specific action and resource.

### Exercise 3: Is an HTTPS header safe to log?

The request used HTTPS. Is it acceptable to store the complete `Authorization` value in a shared log?

**Solution:** No. HTTPS protects transport, not log storage. Credentials must be redacted from logs.

## Solved coding challenge: Review a Basic authentication setup

**Challenge:** A sample program sends Basic credentials using plain HTTP and logs every request header. List the required corrections.

**Solution:**

```text
1. Change the endpoint to HTTPS and keep certificate validation enabled.
2. Remove full Authorization values from logs and redact them in diagnostics.
3. Load credentials from protected configuration instead of source code.
4. Use a maintained HTTP client to create the header.
5. Add rate limiting and secure credential verification on the server.
6. Check authorization separately for every protected operation.
```

## Chapter checkpoint

- Basic authentication places encoded credentials in an authorization header.
- Base64 is reversible encoding, not encryption.
- Require HTTPS and validate certificates when sending credentials.
- Do not hard-code or log passwords.
- Authentication and authorization remain separate checks.
- Next, explore bearer tokens and token formats.

## References

- [RFC 7617: HTTP Basic Authentication](https://www.rfc-editor.org/rfc/rfc7617)
