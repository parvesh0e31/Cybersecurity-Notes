# Race Conditions — Beginner Practical Guide

## 1. Learning Objectives

After studying this topic, you should be able to:

- Explain race conditions in web applications.
    
- Understand check-then-act logic.
    
- Recognize race conditions in coupons, balances, and orders.
    
- Inspect requests using Burp Suite.
    
- Understand how atomic operations and database transactions prevent race conditions.
    

## 2. What Is a Race Condition?

A race condition occurs when the result of an operation depends on the timing or ordering of multiple operations.

In web security, a race condition can happen when two requests access or modify the same data before the application has safely completed the first operation.

**Core idea:** Two requests may each pass a check that should only succeed once.

### Simple example

Imagine a website offers a voucher that can be redeemed only once.

The application performs two steps:

1. Check whether the voucher has already been used.
    
2. Mark the voucher as used.
    

If two requests run at nearly the same time, both might check the voucher before either request marks it as used.

Both requests may then succeed.

## 3. How a Race Condition Happens

<text color="secondary" size="sm">Conceptual timeline</text>

<box border radius="lg" padding={3} gap={3}> <row align="start" gap={3}> <box background="surface-secondary" radius="md" padding={2} align="center" justify="center" minWidth="64px"> **T1** </box> <box flex="1" gap={1}> **Request A** <text>Checks that the voucher is unused.</text> </box> </row> <divider color="subtle" /> <row align="start" gap={3}> <box background="surface-secondary" radius="md" padding={2} align="center" justify="center" minWidth="64px"> **T2** </box> <box flex="1" gap={1}> **Request B** <text>Also checks that the voucher is unused.</text> </box> </row> <divider color="subtle" /> <row align="start" gap={3}> <box background="surface-secondary" radius="md" padding={2} align="center" justify="center" minWidth="64px"> **T3** </box> <box flex="1" gap={1}> **Request A** <text>Marks the voucher as used and succeeds.</text> </box> </row> <divider color="subtle" /> <row align="start" gap={3}> <box background="surface" radius="md" padding={2} align="center" justify="center" minWidth="64px"> **T4** </box> <box flex="1" gap={1}> **Request B** <text>May also succeed because its earlier check already passed.</text> </box> </row> </box>

The problem is that the check and the state change are not enforced as one safe operation.

## 4. Common Types of Race Conditions

### A. Coupon or Voucher Reuse

A single-use coupon is redeemed by multiple concurrent requests.

**Potential impact:** An unintended discount or repeated redemption.

### B. Balance or Withdrawal Race

Two transactions check the same account balance before either transaction updates it.

**Potential impact:** The application may allow spending beyond the intended limit if the balance check and update are not coordinated safely.

### C. Inventory Race

Two customers attempt to purchase the final available item.

**Potential impact:** The application may oversell inventory.

### D. Duplicate Order Processing

A request is processed more than once because repeated submissions are not handled safely.

**Potential impact:** Duplicate orders, charges, or other unintended operations.

### E. Account or Permission State Changes

Concurrent requests interact with account settings or permissions in an unexpected order.

**Potential impact:** Incorrect or inconsistent application state, depending on the operation.

## 5. Race Conditions vs. Ordinary Business Logic Bugs

|Business logic flaw|Race condition|
|---|---|
|An application rule is incorrect or incomplete|Concurrent operations interact unsafely|
|May happen with one request|Often depends on overlapping operations|
|Example: trusting a client-supplied price|Example: two requests redeeming one coupon|
|Fix the rule and its enforcement|Make the critical operation concurrency-safe|

A race condition is often a special case of a broader business logic or state-management problem.

## 6. How to Recognize a Potential Race Condition

Look for operations that involve:

- A one-time action.
    
- A limited resource.
    
- A balance or quota.
    
- A check followed by an update.
    
- Multiple requests modifying the same record.
    
- A request that may be retried.
    
- A workflow in which duplicate processing would be harmful.
    

Ask yourself:

1. What state is being checked?
    
2. What state changes afterward?
    
3. Can two requests check the same old state?
    
4. Does the database guarantee that only one request can succeed?
    
5. What happens if a request is repeated or delayed?
    

These questions help you form a testable hypothesis.

## 7. Practical Testing with Burp Suite

**Test only on PortSwigger labs, your own application, or systems where you have explicit authorization.**

### Step 1: Find a Relevant Operation

Examples include:

- Redeeming a coupon.
    
- Claiming a one-time reward.
    
- Purchasing limited inventory.
    
- Submitting an order.
    
- Updating a quota-limited resource.
    

### Step 2: Capture the Normal Request

In Burp Suite:

1. Open **Proxy → HTTP history**.
    
2. Perform the normal operation in your test account.
    
3. Identify the relevant request.
    
4. Inspect the parameters, cookies, and response.
    
5. Record the expected result.
    

### Step 3: Understand the State

Determine what should happen during a legitimate request.

For example:

> A voucher should be accepted once, and subsequent redemption attempts should be rejected.

### Step 4: Follow the Authorized Lab Instructions

Send the request to **Repeater** and use the concurrency features provided by your Burp version if the lab requires them.

Observe whether overlapping requests produce a different result from sequential requests.

Change one variable at a time and keep the test volume low.

### Step 5: Verify the Impact

Record:

- How many requests were sent.
    
- How many succeeded.
    
- Whether the server state changed unexpectedly.
    
- Whether the result is repeatable.
    
- Whether a concurrency issue, rather than another flaw, explains the behavior.
    

Do not perform high-volume concurrent requests against production systems.

## 8. How Developers Prevent Race Conditions

### A. Use Database Transactions

Transactions help group related operations so that partial updates do not leave inconsistent state.

However, simply using a transaction does not automatically prevent every race condition. The transaction isolation level and the actual database operations matter.

### B. Use Atomic Updates

For a limited inventory item, the application can use a conditional update that succeeds only when inventory remains available.

Illustrative SQL:

```
UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 101
  AND quantity > 0;
```

The application must check how many rows were updated. A zero-row result means the condition was not satisfied.

### C. Enforce Unique Constraints

A database uniqueness constraint can prevent duplicate records for operations that must occur only once.

For example, a redemption table might enforce uniqueness on a combination of user ID and coupon ID.

### D. Use Appropriate Locking

Database row locks or other concurrency-control mechanisms can protect critical sections when used correctly.

Avoid broad locking that unnecessarily slows the application.

### E. Use Idempotency Keys

For operations such as payment requests, an idempotency key can help ensure that retries do not create duplicate effects.

The server must store and enforce the key correctly. Merely adding a request identifier is not enough.

### F. Keep the Authoritative Check on the Server

Do not rely on the browser to decide whether a coupon has been used, an item is available, or an account has sufficient balance.

## 9. Local Practice Exercise

Build a simple Python application with a single-use coupon.

### Version 1: Understand the Problem

- Store a coupon's redemption status.
    
- Implement a check followed by a separate update.
    
- Understand why concurrent requests could both pass the check.
    

### Version 2: Fix the Problem

- Use a database transaction and suitable concurrency control.
    
- Add a unique constraint where appropriate.
    
- Verify that only one redemption succeeds.
    
- Test both sequential and concurrent requests.
    

Use a local database and dummy data.

## 10. Lab Notebook Template

```
# Race Condition Lab

## Objective
Which operation should only succeed under certain conditions?

## Environment
PortSwigger lab / local application

## Endpoint
Method:
Path:

## Expected Rule
What should happen for a legitimate request?

## Normal Behavior
What happens with one request?

## Concurrent Test
How were overlapping requests examined?

## Observation
How many operations succeeded?

## Impact
What state changed unexpectedly?

## Root Cause
Which check or update was not concurrency-safe?

## Remediation
Transaction / atomic update / unique constraint / locking

## Lesson Learned
What will I check next time?
```

## 11. PortSwigger Practice

Official learning material:

[https://portswigger.net/web-security/race-conditions](https://portswigger.net/web-security/race-conditions)

Recommended workflow:

1. Read the race conditions introduction.
    
2. Start with an apprentice-level lab.
    
3. Identify the critical operation and its expected rule.
    
4. Capture the normal request in Burp Suite.
    
5. Follow the lab's instructions to investigate concurrency.
    
6. Explain the root cause and the fix in your own words.
    

## 12. Quick Revision Checklist

- I can define a race condition.
    
- I understand check-then-act logic.
    
- I can explain a single-use coupon race.
    
- I understand inventory and balance race conditions.
    
- I know the difference between sequential and concurrent requests.
    
- I understand atomic updates and database constraints.
    
- I know why transactions need suitable isolation and logic.
    
- I have attempted an authorized lab.
    
- I can explain how to prevent the issue.
    

## What Comes Next?

**Security Misconfiguration — Beginner Practical Guide**

You will learn how insecure defaults, exposed debug pages, excessive permissions, unnecessary services, and incorrect security headers can weaken a web application.