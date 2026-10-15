# Authentication Vulnerabilities — Beginner Practical Guide

## 1. Learning Objectives

By the end of this note, you should be able to:

- Explain how authentication works in a web application.
    
- Recognize common authentication weaknesses.
    
- Understand brute force, credential stuffing, and username enumeration.
    
- Investigate login and password-reset flows using Burp Suite.
    
- Understand secure session handling and MFA.
    
- Recommend practical authentication defenses.
    

## 2. What Is Authentication?

**Authentication verifies the identity of a user or system.**

A typical login process looks like this:

```
User Enters Credentials
          |
          v
Server Validates Credentials
          |
          v
Authentication Successful?
       /          \
     Yes           No
      |             |
      v             v
Create Session    Reject Login
      |
      v
User Accesses Protected Features
```

After login, the application commonly maintains the authenticated state using a server-managed session and a browser cookie, or another appropriate token mechanism.

Authentication is different from authorization:

- Authentication: Who are you?
    
- Authorization: What are you allowed to access?
    
- Session management: How is your authenticated state maintained?
    

A correct login does not guarantee that the application enforces authorization correctly.

---

## 3. Common Authentication Vulnerabilities

|Vulnerability|Meaning|
|---|---|
|Brute force|Repeatedly guessing credentials|
|Credential stuffing|Trying credentials exposed in other breaches|
|Username enumeration|Learning whether an account exists|
|Weak password-reset flow|Resetting an account without adequate verification|
|Authentication bypass|Accessing protected functionality without valid authentication|
|Weak MFA implementation|Circumventing or improperly handling an additional authentication factor|
|Session fixation|Causing a victim to use a session identifier known or chosen by an attacker|
|Insecure session handling|Failing to protect, expire, rotate, or invalidate sessions correctly|

These weaknesses have different root causes and require different tests and defenses.

---

## 4. Brute Force vs Credential Stuffing

### Brute force

An attacker repeatedly tries possible passwords for an account.

**Defenses include:**

- Rate limiting
    
- Progressive delays or risk-based restrictions
    
- Monitoring suspicious login activity
    
- MFA
    
- Secure password storage
    

### Credential stuffing

An attacker tries username-password pairs obtained from another service's data breach.

This works when users reuse passwords across websites.

**Defenses include:**

- Blocking known compromised passwords where appropriate
    
- MFA or passkeys
    
- Monitoring suspicious sign-in patterns
    
- Rate limiting
    
- Encouraging unique passwords
    

Rate limiting must be designed carefully: overly aggressive account lockouts can allow attackers to deny service to legitimate users.

---

## 5. Username Enumeration

Username enumeration occurs when an application reveals whether an account exists.

For example, an application might display different messages for:

- An unknown username
    
- A known username with an incorrect password
    

Differences in response time, response content, or other observable behavior can sometimes reveal account existence.

### How to investigate in a lab

1. Read the lab description.
    
2. Observe the response for a provided test username.
    
3. Compare it with another lab-provided test value.
    
4. Examine status codes, response bodies, redirects, and timing where relevant.
    
5. Determine whether the application reveals meaningful account information.
    

Do not use real users' addresses or credentials in unauthorized tests.

### Prevention

- Use appropriately generic authentication and recovery messages.
    
- Avoid unnecessary differences in response behavior.
    
- Monitor suspicious request patterns.
    
- Balance anti-enumeration protections with usability and accessibility.
    

---

## 6. Password-Reset Vulnerabilities

Password recovery is another authentication boundary.

A secure recovery process should verify that the requester is entitled to reset the account before allowing a password change.

Common design weaknesses include:

- Predictable or reusable reset tokens
    
- Tokens that do not expire appropriately
    
- Reset links that leak through unsafe handling
    
- Trusting user-controlled account identifiers without verification
    
- Failing to invalidate relevant sessions after a reset
    
- Revealing whether an account exists unnecessarily
    

### Security questions

- Is the reset token generated securely?
    
- Is it bound to the correct account?
    
- Is it single-use?
    
- Does it expire?
    
- Is the token handled safely?
    
- Does the server verify authorization before changing the password?
    

Use only the credentials and reset flows provided by an authorized lab.

---

## 7. Session Fixation and Session Hijacking

These concepts concern how applications maintain authenticated state.

### Session fixation

A session fixation vulnerability can occur when an application does not properly replace an existing session identifier after authentication.

A secure design should rotate the session identifier when the user authenticates and at other important privilege transitions where appropriate.

### Session hijacking

Session hijacking involves obtaining or abusing another user's valid session credentials or token.

Potential contributing weaknesses include:

- Exposed session tokens
    
- Cross-site scripting
    
- Insecure transport
    
- Weak token generation
    
- Incorrect session invalidation
    

### Important cookie protections

|Attribute|Purpose|
|---|---|
|`Secure`|Restricts cookie transmission to HTTPS|
|`HttpOnly`|Prevents browser JavaScript from reading the cookie|
|`SameSite`|Controls certain cross-site cookie-sending behavior|
|`Max-Age` / `Expires`|Controls cookie lifetime|

These attributes reduce particular risks, but none independently guarantees secure session management.

---

## 8. Authentication vs Authorization

Consider a web application with ordinary users and administrators.

A user may successfully log in but still be forbidden from performing administrator-only actions.

Authentication answers whether the user has established an identity. Authorization checks whether that identity has permission for the requested action.

The server must enforce both controls independently.

Do not treat a hidden login form, a client-side role value, or a browser redirect as proof that authentication is secure.

---

## 9. Investigating Authentication with Burp Suite

Use an authorized training lab.

### Workflow

1. Open the lab in your configured testing browser.
    
2. Observe the normal login process.
    
3. Inspect the login request in **Proxy → HTTP history**.
    
4. Identify the submitted fields and relevant headers.
    
5. Inspect the response and any redirects.
    
6. Observe whether a session cookie or token is issued.
    
7. If the lab calls for it, investigate a specific authentication weakness using the provided test data.
    
8. Record the evidence and the intended security rule.
    

### Example request

```
POST /login HTTP/1.1
Host: lab.example.test
Content-Type: application/x-www-form-urlencoded

username=test-user&password=REDACTED
```

This is an illustrative request. Never publish real credentials or session tokens in notes.

### What to inspect

- Request method and endpoint
    
- Login fields
    
- Response status and message
    
- Redirect behavior
    
- Session creation or rotation
    
- Cookies and token handling
    
- Rate-limiting or verification responses, where relevant
    

A redirect or a `200 OK` response does not, by itself, prove that authentication succeeded. Verify the resulting authenticated state.

---

## 10. PortSwigger Authentication Labs

Start here:

[PortSwigger Web Security Academy — Authentication](https://portswigger.net/web-security/authentication)

A useful progression is:

1. Read the authentication overview.
    
2. Study password-based login and common design weaknesses.
    
3. Attempt a beginner username-enumeration lab.
    
4. Study brute-force defenses and account protection.
    
5. Explore password-reset vulnerabilities.
    
6. Study MFA weaknesses.
    
7. Review session management and authentication together.
    

Follow each lab's instructions and use only its designated environment.

If you get stuck, revisit the relevant concept, inspect the baseline request, and formulate a hypothesis before consulting the solution.

---

## 11. How Developers Secure Authentication

### Password storage

Passwords should be stored using an appropriate password-hashing algorithm, such as Argon2id, scrypt, or bcrypt, with suitable parameters and salts.

Fast general-purpose hashes such as plain SHA-256 are not suitable as standalone password-storage mechanisms.

### MFA and passkeys

Use appropriately implemented multi-factor authentication or passkeys to reduce the risk of account compromise.

### Rate limiting and monitoring

Detect and limit abusive login attempts without making account denial-of-service attacks too easy.

### Secure recovery

Use unpredictable, short-lived, appropriately single-use recovery tokens. Bind them to the correct account and invalidate them after use.

### Session protection

Rotate session identifiers after authentication, protect cookies, expire sessions appropriately, and invalidate server-side sessions when necessary.

### Server-side enforcement

Verify authentication and authorization for protected actions on the server. Never rely solely on client-side checks.

---

## 12. Lab Notes Template

# Authentication Lab — [Lab Name]

## Objective

Which authentication weakness does the lab demonstrate?

## Normal Behavior

What happens during a normal login or recovery flow?

## Relevant Request

Which endpoint and parameters are involved? Redact secrets.

## Hypothesis

What security control might be missing or incorrectly implemented?

## Observation

What behavior did the authorized test demonstrate?

## Root Cause

Why does the weakness occur?

## Impact

What could happen if the weakness were exploited?

## Remediation

What server-side or design change would address the issue?

## Retest

Can I reproduce the reasoning and verify the expected behavior?

---

## 13. Common Beginner Mistakes

- Confusing authentication with authorization.
    
- Assuming a redirect proves login success.
    
- Assuming HTTPS alone protects accounts.
    
- Treating every login error as a vulnerability.
    
- Forgetting to examine session rotation after authentication.
    
- Ignoring password-reset and recovery flows.
    
- Testing against real accounts without permission.
    
- Saving credentials or session tokens in lab notes.
    
- Copying a lab solution without understanding the underlying flaw.
    

---

## 14. Quick Revision

- Authentication verifies identity.
    
- Authorization determines permitted actions.
    
- Brute force guesses possible passwords; credential stuffing reuses exposed credentials.
    
- Username enumeration reveals whether accounts exist.
    
- Password-reset tokens must be securely generated, bound, and invalidated.
    
- Session fixation and session hijacking are different weaknesses.
    
- MFA, secure password hashing, rate limiting, and sound session management provide complementary protections.
    
- Verify authentication behavior in an authorized lab before reporting a finding.
    

---

## 15. Completion Checklist

- I can explain authentication vs authorization.
    
- I can distinguish brute force from credential stuffing.
    
- I understand username enumeration.
    
- I can explain password-reset security requirements.
    
- I understand session fixation and session hijacking.
    
- I can inspect login traffic using Burp Suite.
    
- I have attempted a beginner PortSwigger authentication lab.
    
- I can explain the root cause and remediation of the lab's vulnerability.
    

## What Comes Next?

**File Upload Vulnerabilities — Beginner Practical Guide.**

You'll learn how applications accept uploaded files, why trusting filenames or client-supplied MIME types is unsafe, and how to assess upload validation and storage controls in authorized labs.