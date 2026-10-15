# Information Disclosure — Beginner Practical Guide

## 1. Learning Objectives

After studying this topic, you should be able to:

- Explain information disclosure vulnerabilities.
    
- Identify sensitive information exposed by web applications.
    
- Recognize information leaks in HTTP responses, APIs, errors, and files.
    
- Inspect responses using browser DevTools and Burp Suite.
    
- Understand how to prevent unnecessary information exposure.
    

## 2. What Is Information Disclosure?

Information disclosure occurs when an application reveals information to someone who should not have access to it, or exposes unnecessary details that could help an attacker.

Examples include:

- Passwords or API keys exposed in responses.
    
- Private user data returned by an API.
    
- Detailed stack traces.
    
- Backup files containing source code.
    
- Internal system paths.
    
- Sensitive data stored in public JavaScript files.
    

**Core idea:** Information that is unnecessary for a user or should be confidential must not be exposed through the application.

Not every piece of technical information is sensitive. The security impact depends on what is disclosed, who can access it, and how it can be used.

## 3. Common Types of Information Disclosure

### A. Detailed Error Messages

An application may reveal internal details when something goes wrong.

Example:

```
Database connection failed:
Unable to connect to internal-db-01.
```

This may reveal internal infrastructure information.

A more appropriate user-facing response might be:

```
Something went wrong. Please try again later.
```

Detailed diagnostic information should be recorded in protected server logs.

### B. Stack Traces

A stack trace describes the sequence of program calls involved in an error.

It may reveal:

- Source-code paths.
    
- Framework names and versions.
    
- Function names.
    
- Internal architecture.
    
- Query details or other sensitive data.
    

**Defense:** Disable detailed error pages in production and log diagnostic details securely.

### C. Sensitive API Responses

An API may return more information than the current user needs.

For example, a profile endpoint might return:

```
{
  "username": "student123",
  "display_name": "Student",
  "internal_notes": "Example internal record",
  "account_recovery_code": "example-value"
}
```

This is an illustrative insecure design. Sensitive fields should not be returned to unauthorized clients.

**Defense:** Return only the fields required for the intended operation, and enforce authorization on the server.

### D. Exposed Backup Files

Developers may accidentally publish:

- Old configuration files.
    
- Database backups.
    
- Source archives.
    
- Temporary files.
    
- Logs containing sensitive information.
    

**Defense:** Keep backups outside public directories and control access to stored files.

### E. Secrets in Frontend Code

JavaScript, HTML, and other client-side assets are generally accessible to users.

If a developer places private API keys, passwords, or other secrets in frontend code, users may be able to retrieve them.

**Defense:** Keep confidential credentials on the server and use appropriately restricted public keys only when designed for client-side exposure.

### F. Verbose HTTP Headers

Response headers may reveal framework details, server software, or version information.

Such details can help an attacker identify potential weaknesses, but revealing a product name alone is not necessarily a vulnerability.

**Defense:** Remove unnecessary diagnostic headers and keep software patched.

### G. User Enumeration

An application may reveal whether a particular username or email address exists.

For example, different messages for existing and nonexistent accounts can enable account enumeration.

**Defense:** Use consistent responses where appropriate and apply rate limiting. Some workflows may legitimately need different responses, so assess the overall design.

### H. Publicly Accessible Private Files

An application may expose invoices, documents, reports, or profile information without checking the requesting user's permissions.

**Defense:** Store private files securely and verify authorization on every access.

## 4. Where Can Information Leaks Occur?

|Location|What to inspect|
|---|---|
|HTTP response body|Sensitive fields and error details|
|HTTP headers|Unnecessary technical information|
|API responses|Excessive or unauthorized data|
|JavaScript files|Hardcoded secrets or sensitive internal data|
|HTML source|Hidden values and exposed configuration|
|Error pages|Stack traces and internal paths|
|Download endpoints|Private documents and backups|
|Logs|Credentials, tokens, or personal data exposed to unauthorized viewers|

Remember: a value being hidden in HTML or JavaScript does not make it confidential.

## 5. How to Investigate with Burp Suite

**Use your own application, an authorized lab, or a system where you have explicit permission to test.**

### Step 1: Map the Application

Browse the application and identify:

- Login and registration pages.
    
- Profile pages.
    
- API endpoints.
    
- Search functions.
    
- File downloads.
    
- Error-producing features.
    

### Step 2: Capture Requests and Responses

In Burp Suite:

1. Open **Proxy → HTTP history**.
    
2. Select a relevant request.
    
3. Inspect the response headers and body.
    
4. Search for unnecessary data or detailed errors.
    
5. Compare responses from authorized test accounts where the lab permits it.
    

### Step 3: Inspect APIs

For each API response, ask:

- Does the client need every returned field?
    
- Is any sensitive data exposed?
    
- Does the server enforce access control?
    
- Does the response differ appropriately between user roles?
    

### Step 4: Examine Error Handling

In an authorized test environment, observe how the application responds to invalid or incomplete inputs.

Look for:

- Stack traces.
    
- Database errors.
    
- Internal filesystem paths.
    
- Secrets or session tokens.
    
- Excessive technical details.
    

### Step 5: Confirm the Impact

Document the exact information disclosed, who can access it, and why that information matters.

Do not assume that every exposed header, framework name, or internal path is automatically a high-severity vulnerability.

## 6. Information Disclosure vs. Broken Access Control

These concepts overlap, but they focus on different aspects.

|Information disclosure|Broken access control|
|---|---|
|Focuses on information being exposed|Focuses on missing or incorrect permission enforcement|
|Example: an error page reveals a database password|Example: one user retrieves another user's private invoice|
|Fix includes minimizing exposed data and protecting errors|Fix includes enforcing authorization on every protected operation|

A single finding can involve both problems.

## 7. How Developers Prevent Information Disclosure

### A. Minimize Returned Data

Only return fields required by the operation.

Do not depend on the frontend to hide sensitive response fields.

### B. Protect Sensitive Information

- Never store passwords in plaintext.
    
- Do not expose authentication tokens unnecessarily.
    
- Keep secrets out of source code and public assets.
    
- Restrict access to logs and backups.
    

### C. Implement Safe Error Handling

Show generic errors to users while retaining useful diagnostic details in protected logs.

### D. Enforce Authorization

Check permissions on the server before returning private records or files.

### E. Use Safe Logging Practices

Avoid logging passwords, session tokens, API keys, or unnecessary personal data. Restrict access to logs and apply suitable retention policies.

### F. Review Deployment Artifacts

Before deployment, check for:

- Backup files.
    
- Debug files.
    
- Test accounts.
    
- Sample configurations.
    
- Unnecessary metadata.
    
- Development-only endpoints.
    

### G. Monitor and Test

Use code reviews, automated scanning, and security testing to detect accidental disclosures.

## 8. Local Practice Exercise

Build a small Flask application with a profile endpoint.

### Version 1: Identify the problem

Create a test response containing public profile information and an unnecessary internal field.

Inspect the response using browser DevTools or Burp Suite.

### Version 2: Fix the problem

- Return only the fields required by the client.
    
- Require authentication where necessary.
    
- Add object-level authorization.
    
- Replace detailed public errors with generic messages.
    
- Keep diagnostic details in protected logs.
    

### Verification

Confirm that:

1. Public information is returned correctly.
    
2. Private information is not returned to unauthorized users.
    
3. Error responses do not reveal secrets.
    
4. Authorized users can still perform legitimate operations.
    

Use dummy records and credentials.

## 9. Lab Notebook Template

```
# Information Disclosure Lab

## Objective
What information am I investigating?

## Environment
PortSwigger lab / local application

## Endpoint
Method:
Path:

## Expected Behavior
What should the user be allowed to see?

## Observation
What information was actually returned?

## Evidence
Response body / headers / error page / file

## Impact
Who could access the information, and why does it matter?

## Root Cause
Why was the information exposed?

## Remediation
How should the application be changed?

## Verification
How did I confirm the fix?
```

## 10. PortSwigger Practice

Official learning material:

[https://portswigger.net/web-security/information-disclosure](https://portswigger.net/web-security/information-disclosure)

Recommended workflow:

1. Read the introduction.
    
2. Attempt an apprentice-level lab.
    
3. Capture the relevant response in Burp Suite.
    
4. Identify the information being disclosed.
    
5. Explain the potential impact.
    
6. Record the root cause and remediation.
    

## 11. Quick Revision Checklist

- I can define information disclosure.
    
- I understand stack traces and verbose errors.
    
- I can identify excessive API response fields.
    
- I understand the risks of exposed backups and frontend secrets.
    
- I know why hidden frontend data is not confidential.
    
- I can inspect HTTP responses with Burp Suite.
    
- I can distinguish information disclosure from broken access control.
    
- I have attempted an authorized lab.
    
- I can explain how to fix a disclosure.
    

## What Comes Next?

**Cryptographic Failures — Beginner Practical Guide**

You will learn how weak encryption choices, exposed secrets, insecure password storage, and incorrect HTTPS usage can compromise web application data.