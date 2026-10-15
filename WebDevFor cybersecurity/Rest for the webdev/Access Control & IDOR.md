# Access Control & IDOR — Beginner Practical Guide

## 1. Learning Objectives

By the end of this note, you should be able to:

- Explain authentication vs authorization.
    
- Understand IDOR and BOLA.
    
- Recognize horizontal and vertical privilege escalation.
    
- Identify where access-control checks are required.
    
- Test access control using Burp Suite in authorized labs.
    
- Document findings and recommend appropriate fixes.
    

## 2. What Is Access Control?

**Access control determines which actions and resources a user is allowed to access.**

For example, a banking application may allow a customer to view their own account balance but prevent them from viewing another customer's balance.

Access control must be enforced by the server, not merely by hiding interface elements.

### Authentication vs authorization

|Concept|Question answered|Example|
|---|---|---|
|Authentication|Who are you?|Logging in|
|Authorization|What are you allowed to do?|Accessing your own account|
|Session management|How is your logged-in state maintained?|Session cookie|

A user can be successfully authenticated while still being unauthorized to access a particular resource.

## 3. How Access Control Should Work

```
User Sends Request
        |
        v
Server Identifies User
        |
        v
Server Checks Permission
        |
        v
Is Access Allowed?
    /          \
  Yes           No
   |             |
   v             v
Return Data    Deny Request
```

The server should check the permission for the requested action and resource before returning data or performing the operation.

For sensitive operations, the check must apply to every relevant request, including direct API requests.

---

## 4. What Is IDOR?

**IDOR (Insecure Direct Object Reference)** is a type of access-control vulnerability where an application exposes a reference to an object but fails to verify whether the current user is allowed to access it.

An object might be:

- A user profile
    
- An invoice
    
- A document
    
- An order
    
- A support ticket
    
- A private message
    

### Illustrative example

A fictional application provides this endpoint:

```
GET /api/invoices/501 HTTP/1.1
Host: lab.example.test
Cookie: session=REDACTED
```

The identifier `501` refers to an invoice.

The security question is not whether the identifier is predictable. The question is whether the server verifies that the authenticated user is allowed to access that invoice.

**Important:** Numeric IDs are not automatically insecure. Random or hard-to-guess IDs also do not replace authorization checks.

---

## 5. What Is BOLA?

**BOLA (Broken Object Level Authorization)** is the term commonly used in API security for failures to enforce authorization on individual objects.

For example, an API might allow a user to retrieve an order by its ID but fail to verify ownership of that order.

IDOR and BOLA are closely related concepts. IDOR is a widely used name for a direct object reference access-control weakness; BOLA emphasizes the missing object-level authorization check in an API.

### Example

Suppose two authorized test accounts exist:

- Account A owns invoice `501`.
    
- Account B owns invoice `802`.
    

The intended rule is that each account can access only its own invoice.

If Account A can retrieve invoice `802` simply by requesting it, and the server does not authorize that access, the application may have a BOLA/IDOR vulnerability.

This is an illustrative scenario, not a claim about a real application.

---

## 6. Horizontal vs Vertical Privilege Escalation

### Horizontal privilege escalation

A user accesses another user's resources at a similar permission level.

Example:

- User A reads User B's private invoice.
    

Both users may be ordinary customers, but User A accesses an object belonging to User B.

### Vertical privilege escalation

A user gains access to functionality intended for a higher-privileged role.

Example:

- An ordinary customer performs an action reserved for an administrator.
    

### Comparison

|Type|What changes?|Example|
|---|---|---|
|Horizontal|Resource ownership|Customer A reads Customer B's order|
|Vertical|Permission level|Customer performs an admin-only action|

An application can suffer from both types at the same time.

---

## 7. Where Should You Look for Access-Control Weaknesses?

Investigate features that access resources or perform privileged actions.

|Feature|Security question|
|---|---|
|User profile|Can users access only permitted profiles?|
|Orders|Is ownership checked for each order?|
|Documents|Is permission checked before downloading?|
|Support tickets|Can one customer read another customer's ticket?|
|Admin endpoints|Are administrative permissions enforced server-side?|
|API update operations|Can users modify only permitted records?|
|Account settings|Is the user authorized to change the requested account?|

Pay attention to object identifiers in URL paths, query parameters, request bodies, and API responses.

But do not assume every identifier is vulnerable. Verify how the application enforces permissions.

---

## 8. Practical Testing Methodology

Only perform these tests in an application you own or an explicitly authorized lab.

### Step 1 — Establish a baseline

Log in using a test account and access a resource that belongs to it.

Record the request and expected response.

### Step 2 — Understand the intended rule

Determine which user or role should have access to the resource.

For example:

- Account A may access invoice A.
    
- Account B may access invoice B.
    
- Neither account should access the other's private invoice.
    

### Step 3 — Use a second test account

Where the lab permits it, create or use a second controlled account with a separate resource.

### Step 4 — Inspect the request

Use Burp Suite's HTTP history to identify the request that retrieves the resource.

### Step 5 — Test the authorization boundary

Follow the lab instructions to determine whether one test account can access a resource assigned to the other.

### Step 6 — Verify the result

Examine the response and confirm whether protected data was actually returned or an unauthorized action was actually performed.

A changed status code alone may not prove the issue.

### Step 7 — Document the finding

Record the affected endpoint, required account role, demonstrated impact, and recommended fix.

---

## 9. Using Burp Suite

A simple workflow:

```
Log In with Test Account A
          |
          v
Access Account A's Resource
          |
          v
Find Request in HTTP History
          |
          v
Send Request to Repeater
          |
          v
Establish Baseline Response
          |
          v
Follow Lab Instructions to Test Permissions
          |
          v
Compare and Document Evidence
```

Useful Burp tools:

- **Proxy → HTTP history:** Find requests made by the browser.
    
- **Repeater:** Resend a request and inspect the response.
    
- **Inspector:** Examine request parameters, headers, and body.
    
- **Target → Scope:** Keep the assessment organized around authorized targets.
    

Do not test other users' real records or alter production data without explicit authorization.

---

## 10. Why Hiding a Button Is Not Authorization

Imagine an application hides its administrative button when a normal user logs in.

That is a user-interface restriction, not a security boundary.

A user may still be able to send a request directly. Therefore, the backend must independently verify whether the user can perform the requested operation.

Example of the wrong approach:

```
if (user.role === "admin") {
    showAdminButton();
}
```

This can improve the interface, but it cannot be the only access-control mechanism.

The server must enforce the administrator permission before performing any administrative action.

---

## 11. How Developers Prevent IDOR and BOLA

### A. Enforce object-level authorization

Before returning or modifying a resource, the server should verify that the current user has permission to access it.

### B. Use the authenticated identity

Determine the user identity from trusted authentication state rather than trusting a user ID supplied by the client.

### C. Deny by default

If permission has not been established, do not grant access.

### D. Check every relevant operation

Apply access checks to reads, updates, downloads, deletions, and other sensitive actions.

### E. Test using different roles and owners

Automated tests should confirm that users cannot access resources or perform actions outside their permissions.

### F. Do not rely on obscure identifiers

UUIDs and random IDs may make guessing more difficult, but they are not substitutes for authorization.

---

## 12. Common Mistakes

- Confusing login success with permission to access every resource.
    
- Assuming predictable IDs alone prove a vulnerability.
    
- Treating `403 Forbidden` as a failure of the application.
    
- Assuming an unpredictable ID prevents unauthorized access.
    
- Testing only with an administrator account.
    
- Forgetting to verify whether protected data was actually returned.
    
- Reporting impact that has not been demonstrated.
    
- Testing real users' records without permission.
    

---

## 13. PortSwigger Practice

Start here:

[PortSwigger Web Security Academy — Access Control](https://portswigger.net/web-security/access-control)

Recommended approach:

1. Read the access-control overview.
    
2. Study the introductory examples.
    
3. Attempt a beginner lab on user-controlled access to resources.
    
4. Inspect the relevant request in Burp Suite.
    
5. Write down the intended permission rule.
    
6. Verify what the lab demonstrates.
    
7. Review the remediation and retry the lab if necessary.
    

After that, study horizontal privilege escalation, vertical privilege escalation, and other access-control failures.

---

## 14. Lab Notes Template

# Access Control Lab — [Lab Name]

## Objective

What authorization weakness does the lab teach?

## Intended Permission Rule

Which users should be allowed to access the resource?

## Endpoint

Which request accesses or modifies the resource?

## Test Accounts

Which authorized lab accounts and roles were used?

## Baseline

What happens when the resource owner makes the request?

## Observation

What happens when access is tested across the intended permission boundary?

## Evidence

What response or behavior demonstrates the issue?

## Root Cause

Which authorization check is missing or incorrect?

## Impact

What protected resource or action is exposed?

## Remediation

How should the server enforce ownership or permissions?

## Retest

Does the restriction work after the proposed fix?

---

## 15. Quick Revision

- Authentication identifies the user; authorization determines what the user may do.
    
- IDOR involves improper access to referenced objects.
    
- BOLA describes broken object-level authorization in APIs.
    
- Horizontal escalation crosses users at a similar privilege level.
    
- Vertical escalation crosses privilege levels.
    
- Server-side permission checks are essential.
    
- Random identifiers do not replace authorization.
    
- Verify impact with controlled accounts and authorized test data.
    

---

## 16. Completion Checklist

- I can explain authentication vs authorization.
    
- I can explain IDOR and BOLA.
    
- I understand horizontal and vertical privilege escalation.
    
- I can identify object identifiers in HTTP requests.
    
- I can inspect a request using Burp Suite.
    
- I can explain why UI restrictions are insufficient.
    
- I have attempted an authorized access-control lab.
    
- I can document evidence and recommend a fix.
    

## What Comes Next?

**Authentication Vulnerabilities — Beginner Practical Guide.**

You will examine login logic, password-reset flows, session behavior, and common authentication weaknesses using authorized PortSwigger labs.