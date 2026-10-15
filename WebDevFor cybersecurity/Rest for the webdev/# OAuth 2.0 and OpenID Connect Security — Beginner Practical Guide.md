# OAuth 2.0 and OpenID Connect Security — Beginner Practical Guide

## 1. What Is OAuth 2.0?

OAuth 2.0 is an authorization framework that allows an application to obtain limited access to a resource without asking the user to share their password with that application.

Example:

You use a photo-printing website and choose to import pictures from a cloud account. You authorize the website to access permitted photos instead of giving it your cloud account password.

OAuth can issue an **access token** that grants specific permissions.

## 2. What Is OpenID Connect?

OpenID Connect (OIDC) is an identity layer built on OAuth 2.0.

- **OAuth 2.0:** Primarily authorization — what can the application access?
    
- **OpenID Connect:** Authentication — who is the user?
    

OIDC commonly provides an ID token that communicates authentication information to the client.

Do not confuse an ID token with an access token. They serve different purposes and should be validated and used according to their intended roles.

## 3. Main Components

|Component|Purpose|
|---|---|
|Resource owner|Usually the user|
|Client|Application requesting access|
|Authorization server|Authenticates the user and issues tokens|
|Resource server|Hosts the protected API or data|
|Access token|Grants authorized access|
|ID token|Communicates authentication information in OIDC|
|Redirect URI|Destination to which the authorization server sends the browser after authorization|

## 4. Typical Authorization Code Flow

1. The client redirects the user to the authorization server.
    
2. The user authenticates and grants consent when required.
    
3. The authorization server redirects the browser with an authorization code.
    
4. The client exchanges the code for tokens.
    
5. The client uses the appropriate token for its intended purpose.
    

Modern implementations should use the Authorization Code flow with **PKCE** where applicable, especially for public clients such as browser-based and mobile applications.

## 5. Important Security Parameters

### `state`

Helps bind the authorization response to the request initiated by the client and helps prevent certain cross-site request forgery attacks against the authorization flow.

### `nonce`

Used in OIDC to associate an ID token with the authentication request and help detect replay or substitution in relevant scenarios.

### PKCE

Proof Key for Code Exchange helps prevent an intercepted authorization code from being redeemed by an unauthorized party.

### Redirect URI

The authorization server should validate redirect URIs strictly. Weak validation may allow authorization codes or tokens to be sent to an unintended destination.

## 6. Common OAuth and OIDC Vulnerabilities

- Weak redirect URI validation.
    
- Missing or incorrectly validated `state`.
    
- Missing or incorrectly validated OIDC `nonce`.
    
- Incorrect PKCE implementation.
    
- Accepting tokens without validating their issuer, audience, signature, or relevant claims.
    
- Leaking authorization codes or tokens through URLs, logs, or browser history.
    
- Confusing authentication with authorization.
    
- Using an ID token as if it were an API access token.
    

The exact checks depend on the flow and implementation.

## 7. Safe Testing with Burp Suite

Use an authorized PortSwigger lab.

1. Start the lab and identify the login or third-party authorization flow.
    
2. Capture the initial authorization request.
    
3. Identify parameters such as `client_id`, `redirect_uri`, `response_type`, and `state`.
    
4. Observe the callback and token exchange where available.
    
5. Compare the behavior with the lab's intended security checks.
    
6. Follow the lab instructions to test the specific weakness.
    
7. Record the root cause and mitigation.
    

Do not reuse captured tokens or authorization codes against real accounts or third-party systems.

## 8. Token Security

Treat access tokens, refresh tokens, and authorization codes as sensitive credentials.

Recommended controls include:

- Use TLS.
    
- Keep token lifetimes appropriate to their purpose.
    
- Store tokens securely.
    
- Validate token issuer and audience.
    
- Validate signatures and relevant claims.
    
- Restrict scopes and permissions.
    
- Protect refresh tokens and implement suitable rotation or revocation strategies.
    
- Avoid placing long-lived tokens in URLs.
    

A JWT is a token format, not a synonym for OAuth. OAuth tokens do not have to be JWTs.

## 9. Prevention Checklist

- Use established OAuth/OIDC libraries.
    
- Use Authorization Code with PKCE where applicable.
    
- Validate redirect URIs exactly.
    
- Validate `state` and, for OIDC, `nonce` appropriately.
    
- Validate tokens according to the protocol and intended recipient.
    
- Keep tokens out of logs and unnecessary browser-visible locations.
    
- Request only the permissions the application needs.
    

## 10. PortSwigger Practice

- [OAuth Authentication](https://portswigger.net/web-security/oauth)
    
- [Authentication Vulnerabilities](https://portswigger.net/web-security/authentication)
    

Begin with the introductory labs and study the request/response flow before attempting advanced attacks.

## 11. Quick Revision

- OAuth 2.0 handles delegated authorization.
    
- OpenID Connect adds an authentication layer.
    
- Access tokens and ID tokens have different purposes.
    
- `state`, `nonce`, PKCE, and strict redirect URI validation help protect authorization flows.
    
- Tokens must be handled like credentials.
    

## 12. Completion Checklist

- I can explain OAuth 2.0 and OIDC.
    
- I understand the Authorization Code flow.
    
- I can identify `state`, `nonce`, and PKCE.
    
- I can distinguish access tokens from ID tokens.
    
- I can inspect an authorization flow in an authorized lab.
    

## What Comes Next?

**JSON Web Token (JWT) Security Vulnerabilities — Beginner Practical Guide**