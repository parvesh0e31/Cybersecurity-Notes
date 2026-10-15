# Authentication for Cybersecurity — Complete Notes

## 1. Learning Objectives

After completing these notes, you should be able to:

- Explain how web applications verify a user's identity.
    
- Understand login, registration, and password-reset flows.
    
- Distinguish passwords, password hashes, sessions, and authentication tokens.
    
- Understand MFA, JWT, OAuth 2.0, and OpenID Connect at a basic level.
    
- Recognize common authentication vulnerabilities.
    
- Inspect authentication requests and responses using DevTools and Burp Suite.
    

---

## 2. What Is Authentication?

**Authentication** is the process of verifying a user's identity.

Example: A user enters an email address and password. The server checks the credentials and decides whether to authenticate the user.

### Authentication vs Authorization

|Concept|Question|Example|
|---|---|---|
|Authentication|Who are you?|Verify login credentials|
|Session management|How is login state maintained?|Session identifier|
|Authorization|What are you allowed to do?|Check permission to access an account|

A user may be authenticated successfully but still be unauthorized to access another user's data.

### Typical login flow

```
User submits credentials
         ↓
Server validates credentials
         ↓
Are credentials valid?
     ↙          ↘
   No            Yes
   ↓              ↓
Reject login   Establish authenticated state
                  ↓
             Issue session or token
                  ↓
             User requests a resource
                  ↓
             Server checks permissions
```

---

## 3. Authentication Factors

Authentication can use different types of evidence.

|Factor|Meaning|Example|
|---|---|---|
|Something you know|Knowledge|Password or PIN|
|Something you have|Possession|Security key|
|Something you are|Biometric characteristic|Fingerprint|

### Single-factor authentication

Uses one factor, such as a password.

### Multi-factor authentication (MFA)

Uses two or more different authentication factors.

For example, a password plus a hardware security key.

**Important:** A password and a PIN are both knowledge factors, so using both does not constitute MFA.

MFA can reduce the risk of account compromise, although protection depends on the method and implementation.

---

## 4. How Password Authentication Works

A simplified login process:

```
User enters username and password
              ↓
Browser sends credentials over HTTPS
              ↓
Server retrieves account information
              ↓
Server verifies the submitted password
              ↓
Accept or reject login
```

A secure application does not store passwords as ordinary plaintext.

### Password hashing

During registration, the server typically:

1. Receives the password over a protected connection.
    
2. Generates a unique salt.
    
3. Processes the password using a suitable password-hashing algorithm.
    
4. Stores the resulting hash and necessary parameters.
    

During login, the server verifies the submitted password using the stored information.

### Hashing vs encryption

|Hashing|Encryption|
|---|---|
|Designed to be one-way|Designed to be reversible with the correct key|
|Used for password verification|Used when data must later be recovered|
|Appropriate password-hashing algorithms are deliberately expensive|Encryption alone is not appropriate password storage|

Common password-hashing algorithms include Argon2id, scrypt, and bcrypt.

Plain SHA-256 alone is not an appropriate password-storage scheme because it is designed to be fast, making large-scale password guessing easier.

### Password security principles

- Use HTTPS for credential transmission.
    
- Store passwords using a suitable password-hashing algorithm.
    
- Use unique salts.
    
- Avoid logging passwords.
    
- Support long passwords.
    
- Apply appropriate protections against automated login attempts.
    

---

## 5. Registration and Login Flows

### Registration

A typical registration flow:

```
User submits registration details
              ↓
Server validates input
              ↓
Server checks account-creation rules
              ↓
Password is securely hashed
              ↓
Account is created
              ↓
Optional email verification
```

Security questions to consider:

- Does the application validate input on the server?
    
- Does it store passwords securely?
    
- Does it handle duplicate accounts appropriately?
    
- Does email verification work as intended?
    
- Can unverified accounts access protected functionality?
    

### Login

A typical login flow:

```
User submits credentials
              ↓
Server verifies credentials
              ↓
Invalid → Reject login
              ↓
Valid → Establish authenticated state
              ↓
Return appropriate response
```

A successful response may set a session cookie, return a token, redirect the browser, or use another design.

### Logout

Logout should invalidate the relevant authenticated state according to the application's design.

For server-managed sessions, simply hiding the user interface or deleting the browser's cookie is not necessarily sufficient. The server should invalidate the session.

---

## 6. Authentication Tokens

A token is a value used by an application or protocol to represent or grant access.

Example:

```
GET /api/profile HTTP/1.1
Host: example.com
Authorization: Bearer REDACTED_TOKEN
```

The `Authorization` header carries a bearer token in this example.

A bearer token can grant access to whoever possesses a valid token, within its permitted scope and lifetime.

### Common token types

|Token|Purpose|
|---|---|
|Session ID|Identifies a server-managed session|
|Access token|Grants access to protected resources|
|Refresh token|Obtains new access tokens in supported designs|
|Password-reset token|Authorizes a password-reset operation|
|Email-verification token|Supports account verification|

These tokens have different purposes and must not be treated as interchangeable.

### Token security

- Keep tokens secret when possession grants access.
    
- Avoid exposing them in URLs, logs, or public screenshots.
    
- Validate tokens on the server.
    
- Enforce suitable expiration and permissions.
    
- Use appropriate revocation or rotation mechanisms.
    

---

## 7. JWT — JSON Web Token

JWT is a structured token format used in many web applications.

A common signed JWT has three Base64URL-encoded sections separated by dots:

```
header.payload.signature
```

### Header

Contains metadata, often including the token type and signing algorithm.

### Payload

Contains claims, such as the subject, issuer, expiration, or other application data.

### Signature

Allows the recipient to verify integrity and authenticity when the token is validated correctly.

### Important security facts

- A signed JWT is not necessarily encrypted.
    
- Its payload may be readable by anyone who obtains it.
    
- The server must verify the signature correctly.
    
- The server should validate relevant claims, including issuer, audience, and expiration where applicable.
    
- Applications must not trust a token merely because it has the expected format.
    

### JWT vs server-side session

|Server-side session|JWT-based design|
|---|---|
|Session state is commonly stored server-side|Claims may be carried inside the token|
|Client often holds a session identifier|Client may hold an access token|
|Server commonly looks up session state|Server validates the token and applicable claims|
|Session can be invalidated server-side|Immediate revocation may require additional mechanisms|

Neither approach is automatically more secure. Correct implementation matters.

---

## 8. OAuth 2.0 and OpenID Connect

These terms commonly appear in applications that support third-party login or delegated access.

### OAuth 2.0

OAuth 2.0 is an authorization framework that enables an application to obtain limited access to resources.

Example: A photo-printing application receives permission to access selected photos from another service.

### OpenID Connect (OIDC)

OpenID Connect builds on OAuth 2.0 and adds an identity layer for authentication.

Example: A website provides a “Sign in with Google” option using an OIDC flow.

### Remember

- OAuth 2.0 focuses on delegated authorization.
    
- OpenID Connect adds standardized identity information.
    
- An access token and an ID token have different purposes.
    
- Applications must validate tokens and use them according to their intended roles.
    

At this stage, understand the purpose of each technology rather than memorizing every protocol message.

---

## 9. Common Authentication Vulnerabilities

### A. Brute-force attacks

An attacker repeatedly guesses passwords.

**Risk:** Account compromise if a password is guessed.

**Defenses:** Rate limiting, monitoring, MFA, and suitable protections against automated attempts.

### B. Credential stuffing

An attacker tries username/password pairs previously exposed in data breaches.

**Why it works:** People sometimes reuse passwords across websites.

**Defenses:** MFA, compromised-password detection, and rate limiting.

**Difference:** Brute force repeatedly guesses credentials; credential stuffing reuses previously exposed credential pairs.

### C. Username enumeration

An application reveals whether an account exists.

Example:

```
Existing account: "Incorrect password"
Unknown account:  "Account does not exist"
```

The different messages may help an attacker identify valid accounts.

**Defenses:** Use appropriately consistent responses and assess differences in response content, status codes, and timing.

### D. Weak password-reset process

A password-reset process may be vulnerable if its tokens are predictable, reusable, insufficiently protected, or not bound to the intended account.

**Defenses:**

- Generate unpredictable reset tokens.
    
- Set suitable expiration.
    
- Invalidate tokens after use.
    
- Validate the token server-side.
    
- Protect reset URLs and tokens from unnecessary exposure.
    

### E. Authentication bypass

An application allows access to protected functionality without properly verifying authentication.

**Testing question:** Does the server enforce authentication on the actual endpoint, or does the application only hide the page in the frontend?

### F. Weak MFA implementation

MFA may be ineffective if it is inconsistently enforced, poorly recovered, or incorrectly implemented.

Review whether sensitive actions and relevant login flows enforce the intended MFA requirements.

### G. Session-management weaknesses

Authentication may work correctly while the resulting session is poorly managed.

Examples include inadequate session rotation, excessive session lifetime, and failure to invalidate sessions at logout.

These issues overlap with the Cookies & Sessions topic.

---

## 10. Authentication vs Client-Side Restrictions

Consider this JavaScript:

```
if (isLoggedIn) {
    showDashboard();
}
```

This controls what the browser displays. It does not prove that the server protects the dashboard's data or API endpoints.

Similarly:

```
if (userRole === "admin") {
    showAdminPanel();
}
```

This is not sufficient authorization enforcement.

**Security rule:** The server must verify authentication and enforce permissions for protected operations. Client-side controls are for user experience, not a replacement for backend security.

---

## 11. Practical Lab: Inspect Login Traffic

Use a local test application or an authorized training lab.

### Step 1: Open DevTools

1. Open the application.
    
2. Open browser DevTools.
    
3. Select the Network tab.
    
4. Enable Preserve log if available.
    
5. Submit a test login form.
    

### Step 2: Inspect the request

Record:

- Request URL.
    
- HTTP method.
    
- Content-Type.
    
- Request body format.
    
- Relevant request headers.
    

Use a test account and redact passwords.

### Step 3: Inspect the response

Record:

- Status code.
    
- Response body.
    
- Redirects.
    
- Any `Set-Cookie` header.
    
- Any token-related response fields.
    

### Step 4: Compare outcomes

In your authorized environment, compare:

- Successful login.
    
- Failed login.
    
- Logout.
    
- Access to a protected page after logout.
    

Observe whether the server behaves according to the intended security design.

### Step 5: Record findings

```
Application:
Endpoint:
HTTP method:
Request format:
Successful response:
Failed response:
Session/token mechanism:
Logout behavior:
Security observations:
Evidence:
Conclusion:
```

Do not save actual passwords, cookies, or tokens.

---

## 12. Burp Suite: Authentication Review

Use Burp Suite Community Edition with an authorized PortSwigger lab or your own test application.

1. Configure the browser using Burp's documented setup.
    
2. Open the test application.
    
3. Submit a test login.
    
4. Find the request in HTTP history.
    
5. Inspect the endpoint, method, headers, and body.
    
6. Inspect the corresponding response.
    
7. Compare successful and unsuccessful authentication flows.
    
8. Record what the application does and what security control you observe.
    

If HTTPS inspection is required, follow the official setup instructions for your test environment.

**Important:** A request or response alone does not prove a vulnerability. Base conclusions on observed behavior and the application's intended security requirements.

---

## 13. Authentication Security Checklist

- Credentials are transmitted over HTTPS.
    
- Passwords are stored using an appropriate password-hashing algorithm.
    
- Automated login attempts are appropriately controlled.
    
- Account-enumeration risks are considered.
    
- MFA is used where appropriate.
    
- Authentication tokens are validated correctly.
    
- Password-reset tokens are protected, expire, and become unusable after use.
    
- Session handling follows the application's security requirements.
    
- Logout invalidates the relevant authenticated state.
    
- Protected endpoints enforce authentication server-side.
    
- Authentication and authorization are checked separately.
    

---

## 14. Quick Revision

|Term|Meaning|
|---|---|
|Authentication|Verifies identity|
|MFA|Uses multiple different authentication factors|
|Password hashing|One-way processing used for password verification|
|Salt|Unique value used with password hashing|
|Bearer token|Token whose possession can grant access|
|JWT|Structured token format|
|OAuth 2.0|Framework for delegated authorization|
|OpenID Connect|Identity layer built on OAuth 2.0|
|Brute force|Repeatedly guessing credentials|
|Credential stuffing|Trying previously exposed credentials|
|Enumeration|Discovering valid account identifiers|
|Authentication bypass|Accessing protected functionality without proper authentication|

---

## 15. Practice Questions

1. What is the difference between authentication and authorization?
    
2. Why should passwords be hashed instead of stored in plaintext?
    
3. What is the difference between a session ID and a JWT?
    
4. Why is a bearer token sensitive?
    
5. How does credential stuffing differ from brute force?
    
6. Why should a password-reset token expire and become unusable after use?
    
7. Why is hiding an admin button not an authentication or authorization control?
    
8. Which parts of a login request and response should you inspect?
    

### Answers

1. Authentication verifies identity; authorization checks permissions.
    
2. Password hashing reduces the risk of direct password disclosure if the password database is exposed.
    
3. A session ID commonly references server-side state; a JWT is a structured token carrying claims and cryptographic protection that must be validated.
    
4. Possession of a valid bearer token can grant access.
    
5. Credential stuffing uses previously exposed credential pairs; brute force repeatedly guesses credentials.
    
6. Expiration and single-use behavior limit the opportunity to misuse leaked or stolen tokens.
    
7. Frontend controls do not replace server-side enforcement.
    
8. Inspect the endpoint, method, body, relevant headers, response, redirects, and session or token mechanism.
    

---

## 16. Completion Checklist

- I understand authentication and MFA.
    
- I understand password hashing.
    
- I can recognize session IDs, bearer tokens, and JWTs.
    
- I understand OAuth 2.0 and OpenID Connect at a basic level.
    
- I can explain common authentication weaknesses.
    
- I can inspect login traffic using DevTools.
    
- I can inspect requests and responses in Burp Suite in an authorized lab.
    
- I understand why server-side authentication checks are essential.
    

## 17. What Comes Next?

**Next topic: Authorization & Access Control for Cybersecurity**

You will learn about:

1. Roles, permissions, and resource ownership.
    
2. Horizontal and vertical privilege escalation.
    
3. IDOR and Broken Object Level Authorization (BOLA).
    
4. Broken Function Level Authorization (BFLA).
    
5. Server-side access-control checks.
    
6. Testing access controls using your own accounts in authorized PortSwigger labs.
    

**Final mental model:** Authentication establishes who the user is. Session management maintains the authenticated state. Authorization determines what that user is allowed to access.