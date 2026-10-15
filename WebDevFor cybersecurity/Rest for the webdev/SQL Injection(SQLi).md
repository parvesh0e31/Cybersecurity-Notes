# SQL Injection (SQLi) — Beginner Practical Guide

## 1. Learning Objectives

By the end of this note, you should be able to:

- Explain how SQL Injection occurs.
    
- Understand the difference between safe and unsafe SQL queries.
    
- Recognize common SQL Injection categories.
    
- Investigate SQL-related behavior in an authorized lab.
    
- Understand how developers prevent SQL Injection.
    

## 2. What Is SQL Injection?

**SQL Injection is a vulnerability in which untrusted input changes the intended meaning of a SQL query.**

It commonly occurs when an application builds SQL statements by concatenating user-controlled input instead of using parameterized queries.

### Normal application flow

```
User Input
    |
    v
Application Backend
    |
    v
SQL Query
    |
    v
Database
    |
    v
Application Response
```

The vulnerability occurs when the application allows input to alter the query's logic.

## 3. Understand the Root Cause

Imagine an application that looks up a product by its ID.

Unsafe Python example:

```
product_id = input("Enter product ID: ")

query = "SELECT * FROM products WHERE id = " + product_id
```

The application directly combines user input with SQL code.

This is unsafe because the input is treated as part of the query's syntax rather than strictly as a data value.

The core lesson is not that particular characters are inherently dangerous. The problem is **mixing untrusted data with executable SQL syntax**.

## 4. Safe vs Unsafe SQL

### Unsafe approach

```
query = "SELECT * FROM users WHERE username = '" + username + "'"
cursor.execute(query)
```

The query is assembled using string concatenation.

### Safe approach

```
query = "SELECT * FROM users WHERE username = ?"
cursor.execute(query, (username,))
```

In Python's SQLite interface, `?` is a parameter placeholder.

The database driver supplies the username as a value rather than interpreting it as SQL syntax.

**Remember:** Use parameterized queries wherever values are supplied dynamically. Placeholder syntax differs between database drivers.

## 5. Common Types of SQL Injection

|Type|Basic idea|
|---|---|
|Error-based|Database errors reveal information about query processing or the database|
|UNION-based|A query's results are combined with results from another query|
|Boolean-based blind|Different logical conditions produce distinguishable application behavior|
|Time-based blind|Response timing provides evidence about a database condition|
|Second-order|Previously stored input causes unsafe SQL behavior when used later|

These are categories of vulnerability, not separate root causes. Unsafe query construction is a common underlying cause.

## 6. Where Might SQL Injection Occur?

Investigate application features that use database-backed input, such as:

- Search forms
    
- Product filters
    
- Login forms
    
- Record lookup pages
    
- Sort and filter options
    
- API parameters
    
- Report generation
    
- Administrative search tools
    

A parameter is not vulnerable merely because it reaches a database. The important question is how the application uses it.

## 7. Your First PortSwigger SQL Injection Lab

Open the official learning page:

<Link url="[https://portswigger.net/web-security/sql-injection](https://portswigger.net/web-security/sql-injection)" title="PortSwigger Web Security Academy — SQL Injection" />

Start with the introductory material and choose a beginner lab that explains how SQL Injection changes a query's logic.

### Lab workflow

1. Read the lab description.
    
2. Open the lab using its provided link.
    
3. Observe the application's normal behavior.
    
4. Identify the feature and request involved.
    
5. Inspect the request using browser Developer Tools or Burp Suite.
    
6. Form a hypothesis about how the application uses the input.
    
7. Follow the lab's instructions to test that hypothesis.
    
8. Compare the result with normal behavior.
    
9. Read the explanation after attempting the lab.
    
10. Record the root cause and prevention method.
    

Keep all testing within the designated lab.

## 8. Using Burp Suite to Investigate

Use the following workflow:

```
Open Authorized Lab
        |
        v
Perform Normal Action
        |
        v
Find Request in HTTP History
        |
        v
Send Request to Repeater
        |
        v
Inspect Parameters and Response
        |
        v
Compare Results
        |
        v
Record Verified Observations
```

When comparing requests, change only one relevant input at a time. This makes it easier to understand which change caused a different result.

Do not treat a server error alone as proof of SQL Injection. Confirm that the observed behavior supports your hypothesis.

## 9. What Is the Impact of SQL Injection?

Depending on the application's design and database permissions, SQL Injection can potentially allow an attacker to:

- Read information they should not access.
    
- Bypass application-level checks implemented unsafely in SQL.
    
- Modify or delete database records.
    
- Access other users' information.
    
- Cause serious damage to application data.
    

The actual impact depends on the query, database configuration, application permissions, and other security controls. Do not assume every SQL Injection flaw permits every outcome.

## 10. How Developers Prevent SQL Injection

### A. Parameterized queries

Separate SQL instructions from input values.

```
cursor.execute(
    "SELECT id, username FROM users WHERE username = ?",
    (username,)
)
```

### B. Least privilege

The application's database account should have only the permissions it needs.

### C. Safe error handling

Do not expose detailed database errors to ordinary users. Log useful diagnostic information securely on the server.

### D. Avoid unsafe query construction

Do not concatenate untrusted input into SQL statements. If dynamic table names, column names, or sort directions are necessary, use strict allowlists because SQL identifiers generally cannot be handled like ordinary value parameters.

### E. Test and review

Use code review, automated testing, and authorized security assessments to identify unsafe query construction.

Input validation is useful for business rules, but it is not a substitute for parameterized queries.

## 11. Mini Project — Secure Product Search

Build a small Python application using SQLite.

### Features

- Create a `products` table.
    
- Insert sample products.
    
- Search by product name.
    
- Display matching records.
    
- Use parameterized queries.
    
- Handle empty input and database errors appropriately.
    

### Suggested structure

```
secure-product-search/
├── main.py
├── database.py
├── schema.sql
└── README.md
```

The project should demonstrate secure database interaction rather than provide a real-world exploitation tool.

## 12. Lab Notes Template

Use this format in Obsidian after completing a lab.

# SQL Injection Lab — [Lab Name]

## Objective

What behavior did the lab teach?

## Normal Behavior

What happened before testing?

## Relevant Request

Which endpoint and parameter were involved? Redact secrets.

## Hypothesis

How might the input affect the database query?

## Observation

What changed during the authorized test?

## Root Cause

Why was the query vulnerable?

## Impact

What did the lab demonstrate?

## Remediation

How would parameterized queries address the root cause?

## Key Lesson

What can I explain without referring to the solution?

## Retest

Can I reproduce the reasoning independently?

## 13. Quick Revision

- SQL Injection occurs when untrusted input changes the intended meaning of SQL.
    
- Unsafe string concatenation can cause this vulnerability.
    
- Parameterized queries separate SQL code from data.
    
- A database error is a clue, not conclusive proof.
    
- Impact depends on the application's implementation and database permissions.
    
- Always test within an authorized scope.
    

## 14. Completion Checklist

- I understand the root cause of SQL Injection.
    
- I can explain safe and unsafe query construction.
    
- I know the main SQL Injection categories.
    
- I have inspected a request in an authorized lab.
    
- I have attempted one beginner PortSwigger lab.
    
- I can explain how parameterized queries prevent SQL Injection.
    
- I have written a lab note describing the root cause and remediation.
    

## What Comes Next?

**Cross-Site Scripting (XSS) — Beginner Practical Guide.**

You will learn how untrusted input can become executable browser content, the difference between reflected, stored, and DOM-based XSS, and how to investigate the issue safely in PortSwigger labs.