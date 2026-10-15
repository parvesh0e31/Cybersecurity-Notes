# JSON Web Token (JWT) Security Vulnerabilities — Beginner Practical Guide

## 1. What Is a JWT?

A JSON Web Token (JWT) is a compact format for representing claims between systems.

JWTs are commonly used in authentication and authorization systems.

A typical signed JWT has three Base64URL-encoded parts separated by periods:

```
header.payload.signature
```

The three parts are:

1. **Header:** Metadata about the token and its cryptographic algorithm.
    
2. **Payload:** Claims, such as a subject identifier or expiration time.
    
3. **Signature:** Protects the integrity of the token when correctly implemented and verified.
    

## 2. Important: JWT Does Not Automatically Mean Encrypted

A typical signed JWT is readable by anyone who obtains it.

For example, its payload might contain:

```
{
  "sub": "user123",
  "role": "user",
  "exp": 1900000000
}
```

This payload is not confidential merely because it is encoded.

**Never place passwords, private keys, or unnecessary sensitive information in a readable JWT payload.**

A signed JWT provides integrity and authenticity when its signature is correctly verified. Encryption is a separate capability provided by other token formats, such as JWE.

## 3. How JWT Authentication Works

A typical application may:

1. Authenticate a user.
    
2. Issue a token containing relevant claims.
    
3. Send the token to the client.
    
4. Receive the token on subsequent requests.
    
5. Validate the token before granting access.
    

A token's presence alone should never be treated as proof that the request is authorized.

The server must validate the token and enforce authorization rules.

## 4. Common JWT Vulnerabilities

### A. Weak or Exposed Signing Keys

If an attacker obtains a weak or exposed signing key, they may be able to create forged tokens that pass verification.

**Prevention:** Use strong, securely generated keys and protect them using appropriate secrets management.

### B. Algorithm Confusion or Unsafe Algorithm Handling

A verifier that accepts unexpected algorithms or fails to enforce its configured algorithm policy may incorrectly accept a token.

**Prevention:** Explicitly configure acceptable algorithms and use a maintained JWT library.

### C. Missing Signature Verification

If an application accepts a modified token without correctly verifying its signature, attackers may alter claims.

**Prevention:** Require correct signature verification and reject invalid tokens.

### D. Insufficient Claim Validation

A correctly signed token can still be invalid for a particular application.

Important checks may include:

- `iss` — issuer
    
- `aud` — intended audience
    
- `exp` — expiration time
    
- `nbf` — not-before time
    
- `sub` — subject identity
    

Validate the claims required by the application and protocol.

### E. Sensitive Information in the Payload

A JWT payload may expose information because Base64URL encoding is not encryption.

**Prevention:** Minimize claims and never treat encoding as confidentiality.

### F. Token Replay and Poor Lifecycle Management

A stolen token may be reused while it remains valid.

**Prevention:** Protect token storage, use appropriate lifetimes, secure transport, and implement revocation or rotation strategies where appropriate.

## 5. JWT Structure in Practice

A JWT header might look like:

```
{
  "alg": "HS256",
  "typ": "JWT"
}
```

A payload might contain:

```
{
  "sub": "user123",
  "role": "user",
  "exp": 1900000000
}
```

The header and payload are JSON structures encoded using Base64URL.

Changing a claim invalidates the original signature unless a valid signature is produced under the application's accepted verification rules.

## 6. How to Inspect JWTs Safely

Use a JWT from your own test account or a PortSwigger lab.

1. Capture an authorized request in Burp Suite.
    
2. Identify whether a request contains a JWT.
    
3. Inspect its header and payload using Burp's supported tools or a local decoder.
    
4. Identify the claims and expiration.
    
5. Determine whether the server validates the token correctly by following the lab's intended steps.
    
6. Record the security control that failed and the appropriate fix.
    

Do not paste real production tokens into public decoding websites. A token may grant access to an account.

## 7. JWT vs. Session Cookies

|JWT-based approach|Traditional server-side session|
|---|---|
|May carry claims in a token|Often carries an opaque session identifier|
|The server verifies the token|The server looks up or validates the session|
|Revocation requires suitable token lifecycle design|Server-side sessions can often be invalidated centrally|
|Token storage and verification are important|Cookie protection and session management are important|

Neither approach is automatically secure. Correct implementation matters more than the format.

## 8. Prevention Checklist

- Use a maintained JWT library.
    
- Allow only explicitly approved algorithms.
    
- Verify signatures correctly.
    
- Validate issuer, audience, expiration, and other required claims.
    
- Keep signing keys secret and rotate them appropriately.
    
- Avoid sensitive information in readable payloads.
    
- Use HTTPS and secure token storage.
    
- Enforce authorization independently of token contents.
    
- Plan for revocation, expiration, and key rotation.
    

## 9. PortSwigger Practice

Official learning materials:

- [JWT Attacks](https://portswigger.net/web-security/jwt)
    
- [Authentication Vulnerabilities](https://portswigger.net/web-security/authentication)
    

Start with the introductory JWT material, then complete the labs in order.

## 10. Quick Revision

- JWT commonly consists of header, payload, and signature.
    
- Base64URL encoding does not provide confidentiality.
    
- A signed JWT must have its signature verified correctly.
    
- Claims must be validated for the intended application.
    
- Exposed keys, unsafe verification, and poor token lifecycle management can create vulnerabilities.
    

## 11. Completion Checklist

- I can explain the three JWT components.
    
- I understand encoding versus encryption.
    
- I can identify common JWT security weaknesses.
    
- I know why signature and claim validation matter.
    
- I can inspect a token safely in a lab.
    
- I understand how to protect signing keys and tokens.
    

## What Comes Next?

**API Security Testing — Deep Dive**

The next note covers API discovery, endpoint authorization, object-level access control, mass assignment, excessive data exposure, and practical API testing using Burp Suite.