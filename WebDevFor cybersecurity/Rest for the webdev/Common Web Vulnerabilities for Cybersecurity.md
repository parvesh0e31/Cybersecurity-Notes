# Common Web Vulnerabilities for Cybersecurity — Complete Notes

## 1. Learning Objectives

After completing these notes, you should be able to:

- Explain the major web vulnerability classes.
    
- Understand why vulnerabilities occur.
    
- Recognize common signs during authorized testing.
    
- Distinguish similar vulnerabilities.
    
- Understand their impact and prevention.
    
- Connect these concepts to Burp Suite and PortSwigger labs.
    

---

## 2. What Is a Web Vulnerability?

A **web vulnerability** is a weakness in a web application's design, implementation, configuration, or security controls that could allow unintended behavior.

For example, an application might allow one user to view another user's private documents because it fails to check ownership.

A vulnerability can exist in the frontend, backend, API, database interaction, or deployment configuration.

### Basic web application flow

```
Browser
   |
   | HTTP Request
   v
Web Application / API
   |
   +---- Authentication
   |
   +---- Authorization
   |
   +---- Business Logic
   |
   +---- Database / External Services
   |
   v
HTTP Response
```

A security tester examines whether each component behaves as intended.

---

## 3. Broken Access Control

**Broken access control** occurs when an application fails to enforce the permissions required for an action or resource.

Examples:

- A normal user can access an administrator function.
    
- A user can download another user's private document.
    
- A user can modify an object they do not own.
    

### Horizontal privilege escalation

A user accesses another user's resources at the same privilege level.

Example:

- User A accesses User B's private order.
    

### Vertical privilege escalation

A user gains access to a function intended for a higher privilege level.

Example:

- A regular user can perform an administrator-only operation.
    

### IDOR

**Insecure Direct Object Reference (IDOR)** is a common access-control weakness in which an application exposes an object reference but fails to check whether the requester is authorized to access that object.

Example:

```
GET /api/orders/501
```

The identifier `501` is not inherently vulnerable. The vulnerability exists if a user can access an order they are not permitted to view.

### BOLA

**Broken Object Level Authorization (BOLA)** is the API security term for missing or incorrect authorization checks on specific objects. It often overlaps with IDOR.

### Prevention

- Check permissions on the server for every sensitive operation.
    
- Verify ownership or other applicable access rules.
    
- Deny access by default.
    
- Use least privilege.
    
- Test with separate authorized accounts.
    

**Remember:** Hiding a button or changing a URL does not replace server-side authorization.

---

## 4. SQL Injection (SQLi)

SQL Injection occurs when untrusted input changes the intended structure or logic of an SQL query.

### Common locations

- Login forms
    
- Search boxes
    
- Product filters
    
- URL parameters
    
- API request bodies
    

### Why it happens

Unsafe query construction can mix user input with executable SQL syntax.

### Common categories

- Error-based SQL Injection
    
- UNION-based SQL Injection
    
- Boolean-based blind SQL Injection
    
- Time-based blind SQL Injection
    
- Second-order SQL Injection
    

### Potential impact

Depending on the vulnerability and database permissions, SQL Injection can expose data, alter records, or compromise application functionality.

### Prevention

- Use parameterized queries or prepared statements.
    
- Avoid constructing SQL through raw string concatenation.
    
- Apply least privilege to database accounts.
    
- Handle database errors safely.
    
- Validate input as an additional safeguard.
    

### Testing clue

Unexpected database errors or consistent response differences may justify further investigation, but they do not prove SQL Injection by themselves.

---

## 5. Cross-Site Scripting (XSS)

XSS occurs when attacker-controlled content is interpreted as executable script in a user's browser.

### Types

|Type|Description|
|---|---|
|Reflected XSS|Input is reflected in a response and handled unsafely|
|Stored XSS|Unsafe content is stored and later displayed|
|DOM-based XSS|Client-side JavaScript processes untrusted data unsafely|

### Common causes

- Inserting untrusted input through `innerHTML`.
    
- Rendering user-generated HTML without safe handling.
    
- Failing to encode output for its context.
    
- Using unsafe execution mechanisms.
    

### Potential impact

XSS may allow page manipulation, access to information available to the page, or actions in the victim's browser context.

The exact impact depends on the application and its protections.

### Prevention

- Prefer safe DOM APIs such as `textContent` when inserting text.
    
- Use context-appropriate output encoding.
    
- Sanitize HTML when HTML input must be supported.
    
- Use a suitable Content Security Policy as an additional defence.
    
- Avoid unsafe JavaScript evaluation.
    

### Testing clue

Trace untrusted input from its source to the point where the application renders or executes it.

---

## 6. Cross-Site Request Forgery (CSRF)

CSRF occurs when a victim's browser is induced to send an unwanted request to an application where the victim is authenticated.

It often takes advantage of automatically attached credentials, such as session cookies.

### Example

A user is logged into a website. Another page causes the browser to attempt a state-changing request. If the application lacks adequate CSRF protections, the unwanted action might succeed.

### Potential impact

Depending on the application, an attacker might trigger an unintended account or settings change.

### Prevention

- Use appropriate CSRF tokens.
    
- Validate the `Origin` header where applicable.
    
- Use suitable `SameSite` cookie settings.
    
- Require confirmation or reauthentication for sensitive actions where appropriate.
    
- Avoid state-changing GET requests.
    

### CSRF vs XSS

- **CSRF:** Abuses the victim's authenticated browser to send a request.
    
- **XSS:** Executes attacker-controlled script in the target site's browser context.
    

These are distinct vulnerability classes, although they can interact.

---

## 7. Authentication Vulnerabilities

Authentication verifies a user's identity or credentials.

Common weaknesses include:

- Weak or poorly protected passwords
    
- Credential stuffing
    
- Brute-force exposure
    
- Username enumeration
    
- Weak account recovery
    
- Incorrect MFA implementation
    
- Authentication bypass
    
- Insecure token validation
    

### Example

An account recovery process may allow a password reset without adequately verifying that the requester owns the account.

### Prevention

- Use secure password hashing.
    
- Apply appropriate rate limiting.
    
- Implement MFA where suitable.
    
- Protect account recovery workflows.
    
- Validate tokens correctly.
    
- Avoid leaking sensitive authentication information.
    
- Monitor suspicious login activity.
    

**Important:** Authentication and authorization are different. Successfully logging in does not grant permission to every resource.

---

## 8. Session Management Vulnerabilities

A session allows an application to maintain authenticated state across multiple HTTP requests.

Common weaknesses include:

- Session fixation
    
- Session hijacking
    
- Weak session expiration
    
- Failure to invalidate sessions after logout or sensitive account changes
    
- Session identifiers exposed through unsafe locations
    
- Insecure cookie configuration
    

### Prevention

- Use unpredictable session identifiers.
    
- Regenerate session identifiers after authentication or privilege changes.
    
- Set suitable `Secure`, `HttpOnly`, and `SameSite` cookie attributes.
    
- Enforce expiration and server-side invalidation.
    
- Protect sessions using HTTPS.
    

A secure cookie configuration is helpful, but the server must also validate and manage the session correctly.

---

## 9. Server-Side Request Forgery (SSRF)

**SSRF** occurs when an application makes server-side requests based on input that an attacker can influence, without adequate restrictions.

Example scenario:

A website fetches a user-supplied image URL to create a thumbnail. If the backend can be tricked into requesting an internal resource, the application may expose information that should not be accessible externally.

### Potential impact

- Access to internal services
    
- Exposure of sensitive server-side responses
    
- Abuse of trusted network access
    
- Cloud metadata exposure in some environments
    

Impact depends on network access, permissions, and application behavior.

### Prevention

- Prefer allowlists of permitted destinations.
    
- Validate URLs and resolved IP addresses.
    
- Block access to restricted internal and metadata addresses.
    
- Revalidate redirects and DNS resolution as appropriate.
    
- Apply outbound network restrictions.
    
- Avoid returning sensitive server-side fetch results directly to users.
    

### Testing clue

Review features that fetch URLs, import remote resources, preview links, or retrieve external images. Test only in authorized environments.

---

## 10. File Upload Vulnerabilities

File upload features allow users to send files to an application.

Weak validation or unsafe storage can introduce vulnerabilities.

### Common mistakes

- Trusting the filename extension alone.
    
- Trusting a client-supplied MIME type.
    
- Allowing dangerous file content.
    
- Storing uploads in executable locations.
    
- Failing to limit file size.
    
- Using predictable paths that expose other users' files.
    

### Potential impact

Depending on the environment, risks include data exposure, stored XSS, denial of service, or server-side code execution.

### Prevention

- Allow only required file types.
    
- Verify file content, not just the extension or MIME type.
    
- Generate server-side filenames.
    
- Apply file-size and resource limits.
    
- Store uploads outside executable web directories where possible.
    
- Restrict permissions.
    
- Scan files where appropriate.
    
- Require authorization for downloading private files.
    

**Remember:** Renaming a file or changing its extension does not make its content safe.

---

## 11. Path Traversal

Path traversal occurs when input allows an application to access files outside the intended directory.

A vulnerable feature might construct a filesystem path from a user-supplied filename without enforcing the permitted directory boundary.

### Common locations

- File download endpoints
    
- Document viewers
    
- File import features
    
- Image or template retrieval
    

### Potential impact

An attacker may access files that the application should not expose.

### Prevention

- Avoid using raw user input as a filesystem path.
    
- Map user-facing identifiers to known files.
    
- Canonicalize and validate paths.
    
- Enforce directory boundaries after path resolution.
    
- Apply least-privilege filesystem permissions.
    

Testing should use only files and environments explicitly included in the authorized scope.

---

## 12. Security Misconfiguration

Security misconfiguration occurs when an application, server, framework, or cloud service is configured insecurely.

Examples include:

- Debug mode enabled in production
    
- Default credentials left unchanged
    
- Directory listing enabled unnecessarily
    
- Sensitive files publicly accessible
    
- Excessive CORS permissions
    
- Missing security controls
    
- Unnecessary services exposed
    
- Verbose error pages revealing internal details
    

### Prevention

- Apply secure defaults.
    
- Disable unnecessary services and features.
    
- Remove default accounts and credentials.
    
- Separate development and production configurations.
    
- Keep software updated.
    
- Review access permissions.
    
- Monitor and audit configuration changes.
    

A missing security header can be a useful observation, but its significance depends on the application and the risk it creates.

---

## 13. Business Logic Vulnerabilities

Business logic vulnerabilities occur when an application correctly processes requests technically but allows an unintended business outcome.

Examples:

- Applying a discount multiple times when it should be used once.
    
- Completing a purchase without satisfying payment requirements.
    
- Redeeming the same benefit repeatedly.
    
- Skipping a required workflow step.
    
- Changing an order after the business process should have locked it.
    

These flaws can be difficult to detect because the application may return normal HTTP status codes.

### Prevention

- Define business rules explicitly.
    
- Enforce important rules on the server.
    
- Validate state transitions.
    
- Make sensitive operations atomic where needed.
    
- Verify payment and order state independently.
    
- Test unusual but realistic workflows.
    

### Testing clue

Understand the intended business process first. Then compare actual behavior with the stated rules using test accounts and data.

---

## 14. Race Conditions

A race condition occurs when the outcome of an operation depends on the timing or order of concurrent actions.

Example:

A promotion is intended to be redeemed only once, but simultaneous requests may cause the application to process the redemption more than once.

### Potential impact

- Duplicate transactions
    
- Repeated rewards
    
- Incorrect account balances
    
- Inconsistent application state
    

### Prevention

- Use database transactions.
    
- Apply appropriate locking or atomic operations.
    
- Enforce uniqueness constraints.
    
- Make sensitive operations idempotent where appropriate.
    
- Verify business rules at the point of state change.
    

This topic can be studied after you understand normal request/response behavior and business logic.

---

## 15. Security Vulnerabilities Compared

|Vulnerability|Main weakness|
|---|---|
|Broken access control|Missing or incorrect permission checks|
|IDOR/BOLA|Improper access control for a specific object|
|SQL Injection|Untrusted input changes SQL query logic|
|XSS|Untrusted content executes as script in a browser|
|CSRF|Victim's authenticated browser sends an unwanted request|
|Authentication flaw|Identity or credentials are verified incorrectly|
|Session flaw|Authenticated state is handled insecurely|
|SSRF|Server makes unsafe requests influenced by input|
|File upload flaw|Uploaded content is handled unsafely|
|Path traversal|File access escapes intended boundaries|
|Misconfiguration|Security settings are incorrect or inadequate|
|Business logic flaw|Application permits an unintended business outcome|
|Race condition|Concurrent operations produce an unsafe result|

---

## 16. A Structured Web Security Testing Workflow

Use this process only for applications you own or have explicit authorization to test.

### Step 1: Understand the application

Identify its main features, roles, authentication process, APIs, and important data.

### Step 2: Map requests

Use browser Developer Tools and Burp Suite to observe requests, parameters, headers, cookies, and responses.

### Step 3: Identify trust boundaries

Ask which values come from the client, which operations happen on the server, and which resources contain sensitive data.

### Step 4: Form a security hypothesis

Examples:

- Does the server verify document ownership?
    
- Does the application safely handle user-controlled text?
    
- Does an upload endpoint validate content?
    
- Can a user skip a required workflow step?
    

### Step 5: Test safely

Use controlled inputs and authorized test accounts. Compare expected and actual behavior.

### Step 6: Verify impact

Determine whether the observed behavior is genuinely a security weakness rather than a normal application response.

### Step 7: Document the finding

Include:

- Title
    
- Affected endpoint or feature
    
- Preconditions
    
- Reproduction steps
    
- Expected behavior
    
- Actual behavior
    
- Impact
    
- Recommended remediation
    

### Step 8: Retest

After a fix, verify that the original behavior is no longer possible and that normal functionality still works.

---

## 17. Common Mistakes

- Assuming every unusual response is a vulnerability.
    
- Confusing authentication with authorization.
    
- Treating IDOR as the same thing as SQL Injection.
    
- Assuming HTTPS prevents application vulnerabilities.
    
- Assuming client-side validation is sufficient.
    
- Reporting missing headers without evaluating their impact.
    
- Testing systems without permission.
    
- Ignoring business logic because the application returns normal responses.
    
- Reporting a theoretical issue without reproducible evidence.
    

---

## 18. Quick Revision

Before moving forward, make sure you can explain these concepts in your own words:

1. Broken access control and IDOR/BOLA
    
2. SQL Injection and parameterized queries
    
3. Reflected, stored, and DOM-based XSS
    
4. CSRF and cookie protections
    
5. Authentication and session weaknesses
    
6. SSRF
    
7. File upload vulnerabilities
    
8. Path traversal
    
9. Security misconfiguration
    
10. Business logic flaws
    
11. Race conditions
    

You do not need to master every advanced exploitation technique at this stage. Focus on understanding the underlying cause, impact, detection clues, and prevention.

---

## 19. Completion Checklist

- I can explain the major web vulnerability classes.
    
- I understand the difference between authentication and authorization.
    
- I can explain IDOR/BOLA and SQL Injection.
    
- I understand the major XSS types and safe DOM handling.
    
- I can explain CSRF and session security.
    
- I understand SSRF, file upload, and path traversal risks.
    
- I can identify security misconfiguration and business logic flaws.
    
- I understand why race conditions occur.
    
- I can inspect HTTP traffic in Developer Tools or Burp Suite.
    
- I have practised at least one beginner lab in an authorized environment.
    
- I can document a finding with evidence and a remediation.
    

---

## 20. What Comes Next?

**Next topic: Burp Suite for Web Pentesting — Complete Practical Notes.**

You will learn:

- Proxy and browser configuration
    
- HTTP history and request inspection
    
- Repeater for controlled manual testing
    
- Intruder for authorized input testing
    
- Decoder and Comparer
    
- Scope management
    
- Request and response analysis
    
- A safe workflow for PortSwigger labs
    
- How to record evidence and write findings
    

**Final principle:** Web penetration testing is not about blindly trying payloads. It is about understanding how an application should behave, identifying where its security assumptions fail, verifying the issue safely, and explaining how to fix it.