# Chapter 037 - Understand OAuth and OpenID Connect

## Goal

OAuth 2.0 is an authorization framework that lets a client obtain limited access to a protected service. OpenID Connect builds an identity layer on OAuth 2.0. This chapter introduces the roles, common authorization-code flow, security checks, and important differences between tokens.

## The roles

- **Resource owner:** the person or system whose data is protected.
- **Client:** the application requesting access.
- **Authorization server:** authenticates the resource owner and issues tokens according to an authorization grant.
- **Resource server:** hosts the protected API and validates access tokens.

One product can contain multiple logical roles, but the roles help describe the trust boundaries.

## OAuth is about delegated authorization

OAuth lets a client access selected resources with a granted scope, without giving the client the user's password for the resource service. It answers questions such as which client received access, which resources are in scope, and how long a token is valid.

OAuth alone is not a user sign-in protocol for a client. OpenID Connect adds an identity layer and defines an ID token for communicating authentication information to the client.

## Authorization Code flow with PKCE

For applications acting on behalf of a user, a common modern pattern is Authorization Code with Proof Key for Code Exchange, called PKCE. A simplified flow is:

1. The client creates a random PKCE verifier and derives a challenge from it.
2. The client sends the user to the authorization server with the requested scopes, redirect URI, state value, and PKCE challenge.
3. The user authenticates and approves or denies access.
4. The authorization server redirects back with a short-lived authorization code.
5. The client exchanges the code and original PKCE verifier at the token endpoint.
6. The authorization server validates the exchange and issues tokens.
7. The client sends the access token to the resource server for permitted API requests.

PKCE helps ensure that a client redeeming a captured authorization code also has the verifier created for that authorization attempt. Use a cryptographically secure random verifier and the supported secure challenge method. Public clients must use PKCE, and confidential clients should use it as well.

## State, redirect URI, and nonce

The `state` value binds the authorization response to the request the client initiated and helps defend against request forgery. It should be unpredictable and transaction-specific. The redirect URI should be registered and matched exactly according to the authorization server's rules.

OpenID Connect uses a `nonce` to bind an ID token to an authentication request and help prevent replay. It should also be unique to the transaction. Do not reuse constant state, nonce, or PKCE values.

## Scopes and audiences

A scope describes a permission or class of access requested by a client. Request only what the application needs. The authorization server can grant fewer scopes than requested, so clients should inspect the actual grant.

An audience identifies the resource server for which a token is intended. A resource server should reject tokens intended for a different API. Scope and audience solve different problems: what access is granted and where the token may be used.

## Token roles

- An **access token** is presented to an API.
- An **ID token** is consumed by the client to learn authentication claims in OpenID Connect.
- A **refresh token** can be exchanged for new access tokens under the authorization server's rules.

Do not send an ID token or refresh token to an API in place of an access token. Do not assume every access token is a JWT. The client should treat access tokens as opaque unless the contract says otherwise.

## Security practices

- Use a maintained implementation instead of writing the protocol yourself.
- Use HTTPS and validate certificates at every token and API endpoint.
- Use Authorization Code with PKCE for appropriate user-facing clients.
- Validate redirect URIs and use transaction-specific state and PKCE values.
- Request minimal scopes and restrict tokens to the intended audience.
- Keep tokens private, avoid logging them, and use suitable lifetimes and rotation.
- Do not use deprecated or insecure flows such as the implicit grant or password grant for new designs.
- Validate ID token issuer, audience, signature, expiration, and nonce when using OpenID Connect.

OAuth deployment choices depend on client type. Browser, native, and server-side applications have different credential storage capabilities. Use a documented profile for the client rather than assuming a secret embedded in a public application can remain secret.

## Solved exercises

### Exercise 1: OAuth or OpenID Connect?

A client needs delegated access to a user's calendar. Which framework provides the authorization model?

**Solution:** OAuth 2.0 provides delegated authorization. If the client also needs a standardized identity assertion for sign-in, OpenID Connect adds that identity layer.

### Exercise 2: Which token goes to the API?

Should a client normally send its ID token or access token to a protected resource API?

**Solution:** It should send the access token. The ID token is intended for the client to consume as authentication information.

### Exercise 3: Should a public client embed a client secret?

Can a mobile or browser application keep a static client secret private from its users?

**Solution:** No. Public clients cannot reliably protect a secret embedded in distributed code. They should use an appropriate public-client flow such as Authorization Code with PKCE.

## Solved coding challenge: Trace a secure authorization flow

**Challenge:** A mobile app needs read-only access to a user's saved books. Outline a suitable flow and state the least-privilege scope.

**Solution:**

```text
1. Register the mobile app as a public client with an exact redirect URI.
2. Start Authorization Code flow with PKCE and a unique state value.
3. Request only the read-saved-books scope.
4. Let the authorization server handle user authentication and consent.
5. Exchange the returned authorization code using the transaction's PKCE verifier.
6. Send the resulting access token to the intended API over HTTPS.
7. Validate responses and keep tokens out of logs.
```

The API validates the token's signature or introspection result, issuer, audience, expiration, and scope before returning saved books.

## Chapter checkpoint

- OAuth provides delegated authorization; OpenID Connect adds an identity layer.
- Understand the resource owner, client, authorization server, and resource server roles.
- Authorization Code with PKCE is a common secure user authorization pattern.
- Use unique state, PKCE values, and nonce where applicable.
- Distinguish access tokens, ID tokens, and refresh tokens.
- Next, learn how cookies and sessions carry browser context.

## References

- [OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
