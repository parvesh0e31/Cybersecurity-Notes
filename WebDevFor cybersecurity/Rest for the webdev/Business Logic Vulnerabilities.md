# Business Logic Vulnerabilities — Beginner Practical Guide

## 1. Learning Objectives

After studying this topic, you should be able to:

- Explain business logic vulnerabilities.
    
- Understand how application workflows can be abused.
    
- Identify trust and validation mistakes.
    
- Test application rules using Burp Suite.
    
- Recommend practical defenses.
    

## 2. What Is a Business Logic Vulnerability?

A business logic vulnerability occurs when an application implements its rules incorrectly or allows users to perform actions in ways the developers did not intend.

Examples:

- Applying a discount more than once.
    
- Purchasing an item without paying the required amount.
    
- Redeeming the same coupon repeatedly.
    
- Skipping a required approval step.
    
- Withdrawing more money than an account is permitted to spend.
    

**Core idea:** The application may function exactly as programmed, but its rules are incomplete or incorrect.

## 3. A Simple Example

Imagine an online store with this workflow:

```
Select product
     |
     v
Apply discount
     |
     v
Pay for order
     |
     v
Receive confirmation
```

Suppose the store trusts the discount amount submitted by the browser rather than calculating it on the server.

A user might manipulate the submitted amount.

The root cause is not necessarily SQL injection or a broken login system. It is a **failure to enforce the pricing rules on the server**.

A secure design calculates prices and discounts using trusted server-side data.

## 4. Common Types of Business Logic Vulnerabilities

### A. Workflow Bypass

The application expects users to complete steps in a specific order, but the server does not enforce that order.

Example: An application allows an order to be finalized before the required payment step has been completed.

**Defense:** Enforce workflow state transitions on the server.

### B. Price or Quantity Manipulation

An application trusts prices, quantities, or totals submitted by the client.

Example request:

```
POST /checkout HTTP/1.1
Content-Type: application/json

{
  "product_id": 101,
  "quantity": 2,
  "price": 1
}
```

The example illustrates a design risk: the client should not decide the authoritative product price.

**Defense:** Retrieve prices from trusted server-side records and validate quantities, discounts, taxes, and totals.

### C. Coupon or Discount Abuse

A discount is intended to be used once, but the application fails to enforce the usage limit.

**Defense:** Enforce eligibility, expiration, usage limits, and redemption rules on the server.

### D. Race Conditions

Two or more requests execute close together and interact in an unexpected order.

Example: Two simultaneous requests attempt to redeem the same single-use voucher.

If the application checks eligibility and performs the redemption as separate, non-atomic operations, both requests might succeed.

**Defense:** Use atomic database transactions, appropriate locking, and unique constraints where suitable.

### E. Account Limit Violations

An application fails to enforce a spending limit, withdrawal limit, or resource quota consistently.

**Defense:** Calculate balances and enforce limits using authoritative server-side state.

### F. Trusting Client-Controlled State

The application relies on hidden fields, cookies, local storage, or request parameters for security-sensitive decisions.

**Defense:** Treat client-controlled values as untrusted. Verify sensitive decisions on the server.

### G. Missing Ownership or Eligibility Checks

The application permits an action without checking whether the user owns the resource or meets the necessary conditions.

**Defense:** Enforce authorization and business rules for every sensitive operation.

## 5. Business Logic vs. Other Vulnerabilities

|Vulnerability|Main cause|
|---|---|
|SQL injection|Unsafe construction of database queries|
|XSS|Untrusted content handled unsafely by the browser|
|IDOR|Missing or incorrect object-level authorization|
|CSRF|Missing or ineffective protection against unwanted authenticated requests|
|Business logic|Incorrect or incomplete application rules|

These categories can overlap. For example, an order endpoint could have both an IDOR vulnerability and a business logic flaw.

## 6. How to Test Business Logic

**Use only your own application, a designated lab, or a system you are explicitly authorized to test.**

### Step 1: Understand the Normal Workflow

Choose a feature such as:

- Shopping checkout
    
- Coupon redemption
    
- Subscription upgrades
    
- Password recovery
    
- Account transfers
    
- File approval
    

Complete the normal process and record the expected behavior.

### Step 2: Map the Rules

Ask questions such as:

- What must happen before this action?
    
- Who is allowed to perform it?
    
- How many times may it happen?
    
- Are there limits on quantities, balances, or discounts?
    
- What happens if a request is repeated?
    
- Which values are calculated by the server?
    

### Step 3: Inspect Requests with Burp Suite

1. Open **Proxy → HTTP history**.
    
2. Perform the normal action in your test account.
    
3. Identify the relevant request.
    
4. Inspect the method, parameters, cookies, and response.
    
5. Send it to **Repeater** if needed.
    

### Step 4: Form a Test Hypothesis

Example:

> The discount should only be applied once per eligible order.

Now determine how the application is supposed to enforce that rule.

### Step 5: Change One Variable at a Time

In the authorized environment, test relevant edge cases:

- Minimum and maximum permitted quantities.
    
- Repeated submissions.
    
- Missing workflow steps.
    
- Expired or already-used coupons.
    
- Invalid state transitions.
    
- Values outside the documented limits.
    

Avoid uncontrolled requests against production systems.

### Step 6: Verify the Result

Compare the actual outcome with the application's intended rules.

Record the observable impact. A suspicious response or unusual UI display does not automatically establish a vulnerability.

## 7. The Developer's Perspective

A secure application should enforce its rules on the server.

For a purchase, the server should generally:

1. Authenticate the user.
    
2. Verify the user's authorization.
    
3. Retrieve the product price from trusted data.
    
4. Validate quantity and discount eligibility.
    
5. Calculate the final amount.
    
6. Process payment through the appropriate payment workflow.
    
7. Confirm payment status using a trusted result.
    
8. Finalize the order consistently.
    
9. Record the transaction for auditing.
    

The exact workflow depends on the application, but security-sensitive decisions must not rely solely on client-provided values.

## 8. Practical Mini-Project

Build a small Python shopping checkout application.

### Features

- Product catalog
    
- Server-side product prices
    
- Quantity validation
    
- Coupon validation
    
- Discount limits
    
- Order-total calculation
    
- Order confirmation
    
- Basic transaction records
    

### Security requirements

- Reject invalid quantities.
    
- Do not accept client-supplied prices as authoritative.
    
- Enforce coupon eligibility and usage limits.
    
- Prevent duplicate order processing where necessary.
    
- Verify that the user owns the order.
    
- Keep payment confirmation separate from a simple client success message.
    

### Test cases

|Test|Expected behavior|
|---|---|
|Valid purchase|Order total calculated correctly|
|Negative quantity|Rejected|
|Excessive quantity|Rejected or limited by policy|
|Invalid coupon|Discount rejected|
|Reused single-use coupon|Rejected|
|Modified client price|Ignored; trusted price used|
|Unauthorized order access|Denied|
|Duplicate submission|Handled according to the application's idempotency rules|

## 9. Lab Notebook Template

```
# Business Logic Lab

## Objective
Which application rule am I testing?

## Environment
Local application / authorized lab

## Feature
Checkout / coupon / account / other

## Expected Rule
What should happen?

## Normal Behavior
What happens during the legitimate workflow?

## Test Hypothesis
Which rule might be enforced incorrectly?

## Test Performed
What did I change?

## Observation
What did the application actually do?

## Impact
What is the practical consequence?

## Root Cause
Which rule or server-side check is missing?

## Remediation
How should the application enforce the rule?

## Lesson Learned
What will I test next time?
```

## 10. PortSwigger Practice

Business logic vulnerabilities:

[https://portswigger.net/web-security/logic-flaws](https://portswigger.net/web-security/logic-flaws)

Recommended workflow:

1. Read the introduction.
    
2. Start with an apprentice-level lab.
    
3. Understand the intended workflow.
    
4. Identify the rule being tested.
    
5. Use Burp Suite to inspect the relevant requests.
    
6. Explain the root cause and remediation in your notes.
    

## 11. Quick Revision Checklist

- I can define a business logic vulnerability.
    
- I understand workflow bypass.
    
- I know why prices and discounts must be calculated on the server.
    
- I understand coupon abuse and race conditions.
    
- I can identify client-controlled security decisions.
    
- I can map a normal application workflow.
    
- I can form a test hypothesis and verify the result.
    
- I have attempted an authorized practice lab.
    
- I can explain the vulnerability and its remediation.
    

## What Comes Next?

**Race Conditions — Beginner Practical Guide**

You will learn how concurrent requests can create unexpected results, why check-then-act logic is risky, and how to test and prevent race conditions in authorized labs.