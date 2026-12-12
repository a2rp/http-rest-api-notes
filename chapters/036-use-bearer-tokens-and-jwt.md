# Chapter 036 - Use Bearer Tokens and JWT

## Goal

A bearer token is a credential that grants access to whoever possesses it. A JSON Web Token, or JWT, is one possible token format. This chapter explains how tokens are sent, what JWT parts mean, and which checks a server must perform.

## Bearer token basics

The word *bearer* means that possession of the token is enough to present it as a credential. If an attacker obtains a valid token, the attacker may be able to use it until it expires or is revoked.

A client commonly sends a bearer token in the `Authorization` header:

```http
GET /v1/profile HTTP/1.1
Host: accounts.example.test
Authorization: Bearer example-token-placeholder
Accept: application/json
```

The value is a placeholder only. Send bearer tokens over HTTPS with certificate validation enabled. Keep tokens out of URLs, logs, screenshots, and public source code.

## What is a JWT?

A JWT is a compact token format that can carry claims, which are statements such as subject, issuer, audience, and expiration. A common signed JWT has three Base64URL-encoded parts separated by periods:

```text
header.payload.signature
```

The header describes the token and signing algorithm. The payload contains claims. The signature helps a verifier detect changes when the token is correctly validated.

Base64URL encoding is not encryption. Anyone who can read the token may be able to decode its header and payload. Do not place secrets or private personal data in an ordinary signed token unless the token is also encrypted using an appropriate design.

## Signed does not mean encrypted

A digital signature or message authentication code can protect integrity and authenticity when validated correctly. It does not hide the payload. If confidentiality is required, use an appropriate encrypted token design or avoid placing the sensitive data in the token.

Do not build token security by hand. Use a maintained library and a well-reviewed issuer and verifier configuration.

## Important JWT validation checks

A resource server should validate, according to its token profile:

- The signature using an explicitly allowed algorithm and trusted key.
- The issuer, to ensure the token came from the expected authorization system.
- The audience, to ensure the token was intended for this API.
- The expiration and not-before times, with an appropriate clock-skew policy.
- Required scopes or permissions for the operation.
- The token type and intended use, so one kind of token is not accepted in the wrong place.

Do not trust claims just because the token can be decoded. Decoding is not verification. Reject unexpected algorithms and malformed tokens.

## Access token, ID token, and refresh token

These token roles are not interchangeable:

- An **access token** is presented to a resource server to request access.
- An **ID token** communicates authentication information to a client in an identity protocol.
- A **refresh token** is used with an authorization server to request new access tokens under defined rules.

An API should accept only the token type intended for it. A client should not send a refresh token to a resource endpoint.

## Short lifetime and limited scope

Tokens should have the minimum lifetime and permissions appropriate for their use. Scopes can limit what an access token permits, while an audience restriction limits which service should accept it. Short-lived tokens reduce the time available for misuse if a token leaks.

Revocation and rotation behavior depends on the architecture. Stateless verification can make immediate revocation difficult unless the system adds a denylist, short expiration, key rotation, or another control. Design for the actual threat model.

## Browser storage and logs

Protect tokens wherever they are held. Browser applications face additional risks because script-accessible storage can be exposed by cross-site scripting. Cookies can reduce some exposure but create other concerns, such as cross-site request forgery, unless configured and used carefully. Choose storage based on the client architecture and security design.

Never log full tokens. Redact `Authorization` values in reverse proxies, application logs, error reports, and observability tools.

## Solved exercises

### Exercise 1: Is a decoded JWT verified?

A program Base64URL-decodes the JWT payload and reads `role: admin`. Has it verified that claim?

**Solution:** No. Decoding only reveals encoded content. The server must validate the signature, issuer, audience, time claims, token purpose, and authorization rules before trusting claims.

### Exercise 2: Is a signed payload private?

Does a normal signed JWT hide its payload from someone who obtains the token?

**Solution:** No. Signing protects integrity when verified, but the payload is generally readable after decoding. Do not include secrets in it.

### Exercise 3: Where should a bearer token go?

Should a client put the token in the URL or send it in the documented `Authorization` header over HTTPS?

**Solution:** Use the documented authorization header over HTTPS. URLs are more likely to be recorded in histories and logs.

## Solved coding challenge: Review a JWT verifier

**Challenge:** A verifier only decodes the token, trusts its `admin` claim, and accepts any signing algorithm named by the token. List the necessary corrections.

**Solution:**

```text
1. Use a maintained JWT library.
2. Configure an explicit allowlist of acceptable algorithms.
3. Verify the signature with a trusted key.
4. Check the expected issuer and audience.
5. Enforce expiration and any not-before time.
6. Validate token purpose and required scopes.
7. Apply authorization rules to the requested resource and action.
8. Redact the token from logs and use HTTPS with certificate validation.
```

## Chapter checkpoint

- A bearer token is usable by whoever possesses it, so protect it like a secret.
- JWT is a token format, not an authentication system by itself.
- Decoding is not verification, and a signed JWT is not necessarily encrypted.
- Validate signature, algorithm, issuer, audience, time, and intended use.
- Distinguish access, ID, and refresh tokens.
- Next, understand OAuth and OpenID Connect flows.

## References

- [RFC 6750: OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
