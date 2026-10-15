# SQL & Database Fundamentals for Web Security — Complete Notes

## 1. Learning Objectives

After completing these notes, you should understand:

- What databases and SQL are.
    
- How web applications communicate with databases.
    
- Basic SQL commands and queries.
    
- How applications handle user input.
    
- What SQL Injection (SQLi) is and why it occurs.
    
- How developers prevent SQL Injection.
    
- How to investigate database-related behavior in authorized security labs.
    

---

## 2. What Is a Database?

A **database** is an organized collection of data that can be stored, retrieved, updated, and deleted.

For example, a college application might store students, marks, attendance, and login information in a database.

A **DBMS (Database Management System)** is software used to manage databases.

Examples:

- MySQL
    
- PostgreSQL
    
- SQLite
    
- Microsoft SQL Server
    
- Oracle Database
    

### Relational databases

A relational database organizes data into tables.

Example: `students` table

|student_id|name|course|
|---|---|---|
|101|Rahul|IT|
|102|Aman|CSE|
|103|Priya|IT|

Important terms:

- **Table:** A collection of related data.
    
- **Row:** One record.
    
- **Column:** One property of a record.
    
- **Primary key:** Uniquely identifies a row.
    
- **Foreign key:** Links a record to another table.
    
- **Schema:** The structure of the database.
    

### Primary key example

In the `students` table, `student_id` can be the primary key because each student has a unique ID.

A name alone is usually a poor primary key because multiple students can have the same name.

---

## 3. How a Web Application Uses a Database

Consider a website where users log in and view their profiles.

The basic flow is:

```
User
  |
  v
Browser / Frontend
  |
  | HTTP Request
  v
Backend / Server
  |
  | SQL Query
  v
Database
  |
  | Query Result
  v
Backend / Server
  |
  | HTTP Response
  v
Browser
```

Example:

1. A user enters a username.
    
2. The browser sends a request to the backend.
    
3. The backend validates the request and queries the database.
    
4. The database returns matching records.
    
5. The backend checks permissions and creates a response.
    
6. The browser displays the result.
    

**Security principle:** The browser should not connect directly to a private application database. Database credentials and sensitive queries should remain on the server.

As a penetration tester, you usually interact with the application through HTTP requests rather than directly accessing its database.

---

## 4. What Is SQL?

**SQL (Structured Query Language)** is used to communicate with relational databases.

SQL allows applications to create, read, update, and delete data.

The four common operations are called CRUD:

|Operation|Meaning|SQL command|
|---|---|---|
|Create|Add a record|`INSERT`|
|Read|Retrieve records|`SELECT`|
|Update|Modify records|`UPDATE`|
|Delete|Remove records|`DELETE`|

Note: CRUD's Create operation often means inserting a record. SQL's `CREATE TABLE` command instead creates a database structure.

### 4.1 SELECT — Read data

```
SELECT * FROM students;
```

Returns all columns from the `students` table.

```
SELECT name, course
FROM students;
```

Returns only the `name` and `course` columns.

### 4.2 WHERE — Filter records

```
SELECT *
FROM students
WHERE student_id = 101;
```

Returns the record matching student ID `101`.

### 4.3 AND and OR

```
SELECT *
FROM students
WHERE course = 'IT' AND student_id = 101;
```

Both conditions must be true.

```
SELECT *
FROM students
WHERE course = 'IT' OR course = 'CSE';
```

Either condition may be true.

### 4.4 ORDER BY and LIMIT

```
SELECT *
FROM students
ORDER BY name ASC;
```

Sorts records by name in ascending order.

```
SELECT *
FROM students
LIMIT 5;
```

Returns at most five records in databases that support this syntax.

### 4.5 INSERT — Add data

```
INSERT INTO students (student_id, name, course)
VALUES (104, 'Neha', 'IT');
```

Adds a new record.

### 4.6 UPDATE — Modify data

```
UPDATE students
SET course = 'CSE'
WHERE student_id = 104;
```

Updates the course for student `104`.

**Important:** Without the `WHERE` condition, this query could update every row.

### 4.7 DELETE — Remove data

```
DELETE FROM students
WHERE student_id = 104;
```

Deletes the matching record.

**Important:** Without a `WHERE` condition, this may delete all records in the table.

Practise these commands only in a local practice database.

---

## 5. Relationships Between Tables

Applications often store related information in separate tables.

Example:

**users**

|user_id|username|
|---|---|
|1|rahul|
|2|priya|

**orders**

|order_id|user_id|amount|
|---|---|---|
|501|1|500|
|502|2|900|
|503|1|300|

Here, `orders.user_id` references `users.user_id`.

### JOIN

A JOIN combines related records from multiple tables.

```
SELECT users.username, orders.amount
FROM users
JOIN orders
ON users.user_id = orders.user_id;
```

Conceptually, the result connects each order to the relevant username.

### Why this matters in cybersecurity

Many applications use relationships between users and their:

- Orders
    
- Messages
    
- Files
    
- Payments
    
- Documents
    
- Profiles
    

A security flaw may allow one user to access another user's records.

This can become an **authorization vulnerability**, such as IDOR or Broken Object Level Authorization (BOLA). It is not necessarily SQL Injection; the database query can work correctly while the application's permission checks are wrong.

---

## 6. SQL and User Input

Web applications commonly accept input through:

- Login forms
    
- Search boxes
    
- Product filters
    
- Profile forms
    
- URL parameters
    
- API request bodies
    

Example URL:

```
https://example.test/products?id=25
```

The backend may receive the value `25` and use it to find a product.

A simplified query might be:

```
SELECT *
FROM products
WHERE id = 25;
```

The important security question is:

**How does the application put user input into its database query?**

Unsafe construction can allow input to change the meaning of the SQL statement.

---

## 7. What Is SQL Injection (SQLi)?

**SQL Injection is a vulnerability in which untrusted input changes the intended structure or logic of an SQL query.**

It commonly occurs when an application builds SQL statements by concatenating raw user input into query strings.

### Vulnerable example

Imagine a login application creates its query like this:

```
query = (
    "SELECT * FROM users WHERE username = '"
    + username
    + "'"
)
```

The application directly joins user input into the SQL statement.

The problem is not simply that the user supplied unusual text. The problem is that the application treats the input as part of the SQL program rather than strictly as data.

### What can SQL Injection affect?

Depending on the database, application permissions, and vulnerability, SQL Injection can potentially cause:

- Unauthorized data access
    
- Authentication bypass
    
- Data modification or deletion
    
- Exposure of sensitive records
    
- Further compromise of the application
    

The actual impact depends on the specific circumstances. SQL Injection does not automatically mean an attacker can access the entire database or operating system.

---

## 8. How SQL Injection Happens

The vulnerable flow is:

```
User Input
    |
    v
Application Concatenates Input
    |
    v
SQL Query Structure Changes
    |
    v
Database Executes the Query
    |
    v
Unexpected Behavior
```

The underlying issue is **unsafe query construction**.

### Common places to investigate

- Login and registration forms
    
- Search functionality
    
- Product or category filters
    
- Numeric ID parameters
    
- Sorting and filtering options
    
- API endpoints that retrieve database records
    

A parameter being present does not prove that SQL Injection exists. The backend might use parameterized queries or other safe mechanisms.

---

## 9. Types of SQL Injection

### 9.1 Error-based SQL Injection

The application exposes database errors that reveal information about query processing.

Possible clues include:

- Database syntax errors
    
- SQL-related error messages
    
- Unexpected server errors triggered by input
    

**Security note:** A server error alone does not prove SQL Injection. It needs to be investigated and reproduced safely.

### 9.2 UNION-based SQL Injection

In some vulnerable queries, SQL's `UNION` operator can combine the results of compatible `SELECT` statements.

A vulnerability may allow an attacker to influence the query and retrieve data that the application did not intend to expose.

### 9.3 Blind SQL Injection

The application does not directly display useful database results or errors. Instead, an investigator looks for reliable differences in application behavior.

Common categories:

- **Boolean-based:** Different logical conditions produce distinguishable responses.
    
- **Time-based:** A database operation causes a measurable delay under a controlled test condition.
    

Response differences and delays can also have unrelated causes. Reliable testing requires careful comparison.

### 9.4 Second-order SQL Injection

Input is stored first and processed later in another database query.

This means an input that appears harmless during submission may cause unexpected behavior when another application feature later uses it unsafely.

**For now:** Learn the concepts and practise in intentionally vulnerable labs. Advanced exploitation is not required to understand SQL fundamentals.

---

## 10. How to Prevent SQL Injection

The primary defence is to keep SQL query structure separate from user-supplied data.

### 10.1 Parameterized queries

A parameterized query uses placeholders for data rather than concatenating raw input into SQL.

Example using Python's SQLite library:

```
import sqlite3

connection = sqlite3.connect("college.db")
cursor = connection.cursor()

student_id = 101

cursor.execute(
    "SELECT * FROM students WHERE student_id = ?",
    (student_id,)
)

rows = cursor.fetchall()

for row in rows:
    print(row)

connection.close()
```

The `?` is a placeholder. SQLite treats the supplied value as data rather than allowing it to redefine the query structure.

Placeholder syntax varies by database driver. Follow the documentation for the specific library being used.

### Unsafe versus safe

**Unsafe approach:**

```
query = "SELECT * FROM students WHERE student_id = " + user_input
cursor.execute(query)
```

**Safe approach:**

```
cursor.execute(
    "SELECT * FROM students WHERE student_id = ?",
    (user_input,)
)
```

Use parameterized queries for user-supplied values.

### 10.2 Additional defences

- Use a database account with only the permissions it needs.
    
- Avoid exposing detailed database errors to end users.
    
- Validate input according to the expected type and format.
    
- Use safe database APIs and frameworks correctly.
    
- Keep database software and libraries updated.
    
- Log suspicious failures securely.
    
- Test applications using authorized security testing methods.
    

**Important:** Input validation is useful, but it is not a replacement for parameterized queries.

Escaping special characters manually is also more error-prone than using a properly supported parameterized-query interface.

### What about table names and column names?

Database parameters generally represent values, not SQL identifiers.

For dynamic sorting or table/column selection, use a strict allowlist of permitted identifiers rather than inserting arbitrary user input into the query.

---

## 11. SQL Injection vs Authentication and Authorization

These concepts are related but different.

|Concept|Main question|
|---|---|
|Authentication|Who are you?|
|Authorization|What are you allowed to access?|
|SQL Injection|Can input alter the intended SQL query?|
|Session management|How does the application maintain a user's authenticated state?|

For example:

- A vulnerable login query might allow authentication to be bypassed through SQL Injection.
    
- A profile API might expose another user's information because authorization is missing.
    
- A session cookie might be stolen or mishandled even if every database query is safe.
    

Do not assume that every login failure or unauthorized response is caused by SQL Injection.

---

## 12. SQL Injection Testing in an Authorized Lab

Use a local application you own or an intentionally vulnerable training environment, such as PortSwigger Web Security Academy.

### Practical workflow

1. Identify an application feature that sends input to the backend.
    
2. Open browser Developer Tools and select the Network tab.
    
3. Submit a normal request and record its URL, parameters, body, and response.
    
4. Repeat with controlled, harmless variations in the input.
    
5. Compare response content, status codes, errors, and timing.
    
6. Look for consistent evidence rather than relying on one unusual response.
    
7. Document the affected feature, observed behavior, impact, and recommended fix.
    
8. Stop if the testing is outside the authorized scope.
    

### What Burp Suite helps you inspect

Burp Suite can help you view and modify HTTP requests in a permitted lab.

You can examine:

- Query parameters
    
- Form fields
    
- JSON request bodies
    
- API endpoints
    
- Status codes and response content
    
- Differences between requests
    

Burp does **not** automatically show you the SQL query running on the server. You infer possible backend behavior from the evidence available to you.

Never test random public websites, college portals, banking applications, or other systems without explicit authorization.

---

## 13. SQL Injection Practice Resources

- **PortSwigger Web Security Academy:** Study the SQL Injection topic and its beginner labs.
    
- **Local SQLite project:** Build a small student-record application and practise safe queries.
    
- **OWASP Web Security Testing Guide:** Use it to understand structured web application testing methodology.
    

Start with the basics before attempting advanced blind SQL Injection or database-specific techniques.

---

## 14. Mini Project: Student Record Search

Build a small Python application backed by SQLite.

### Features

- Add a student
    
- Search by student ID
    
- Display student records
    
- Update a student's course
    
- Delete a student record
    
- Validate expected input
    
- Use parameterized SQL queries
    
- Handle invalid input and database errors safely
    

### Suggested structure

```
student_app/
├── main.py
├── database.py
├── student_operations.py
└── college.db
```

### Security requirements

- Never build SQL queries by concatenating untrusted input.
    
- Do not expose database credentials or sensitive error details.
    
- Use least-privilege database access where supported.
    
- Check authorization in the backend when users have different permissions.
    
- Keep test data fictional.
    

This project helps connect SQL fundamentals to secure application development.

---

## 15. Common Mistakes

- Thinking SQL and a database are the same thing.
    
- Assuming all database systems use identical SQL syntax.
    
- Confusing SQL Injection with IDOR.
    
- Assuming every input field is vulnerable to SQL Injection.
    
- Treating client-side validation as sufficient protection.
    
- Believing that hiding database errors fixes SQL Injection.
    
- Assuming parameterized queries automatically solve authorization problems.
    
- Testing systems without permission.
    
- Assuming Burp reveals the actual backend SQL query.
    

---

## 16. Quick Revision

|Term|Meaning|
|---|---|
|SQL|Language used to query relational databases|
|DBMS|Software that manages databases|
|Table|Data organized into rows and columns|
|Primary key|Unique identifier for a row|
|Foreign key|Reference linking related records|
|SELECT|Read data|
|INSERT|Add a record|
|UPDATE|Modify records|
|DELETE|Remove records|
|JOIN|Combine related records across tables|
|SQL Injection|Untrusted input changes SQL query logic|
|Parameterized query|Keeps query structure separate from supplied values|
|Least privilege|Give each database account only necessary permissions|
|IDOR/BOLA|Object-level access-control weaknesses|

---

## 17. Practice Questions

**Q1. What is the difference between a database and SQL?**

A database stores information. SQL is a language used to query and manage relational database information.

**Q2. What is the purpose of a primary key?**

It uniquely identifies a record in a table.

**Q3. Why can string concatenation cause SQL Injection?**

Because untrusted input can alter the intended SQL query structure.

**Q4. What is the main defence against SQL Injection?**

Use correctly implemented parameterized queries or prepared statements.

**Q5. Does input validation alone prevent SQL Injection?**

No. Parameterized queries are the primary defence; validation is an additional safeguard.

**Q6. Is IDOR the same as SQL Injection?**

No. IDOR is an object-level authorization problem. SQL Injection is a query-construction vulnerability.

**Q7. Can Burp Suite show the database's actual SQL query?**

Usually not. It primarily exposes HTTP traffic between the client and application.

**Q8. Can an application have safe SQL queries but still have a security vulnerability?**

Yes. For example, it may fail to check whether a user is allowed to access a particular record.

---

## 18. Completion Checklist

- I understand tables, rows, columns, primary keys, and foreign keys.
    
- I understand how a backend communicates with a database.
    
- I can read basic `SELECT`, `INSERT`, `UPDATE`, and `DELETE` queries.
    
- I understand basic `WHERE`, `ORDER BY`, `LIMIT`, and `JOIN` usage.
    
- I can explain SQL Injection in simple words.
    
- I understand the difference between unsafe query construction and parameterized queries.
    
- I know the main SQL Injection categories.
    
- I understand the difference between SQL Injection and IDOR/BOLA.
    
- I can inspect an HTTP request in browser Developer Tools or Burp Suite.
    
- I can write a simple SQLite query safely.
    
- I have completed at least one authorized beginner SQL Injection lab.
    

---

## 19. What Comes Next?

**Next topic: APIs & Web Application Architecture for Cybersecurity.**

You will learn:

- What APIs are and how endpoints work
    
- REST APIs and HTTP methods
    
- Path parameters, query parameters, headers, and JSON bodies
    
- API authentication and authorization
    
- How applications exchange data
    
- How to inspect API requests in Burp Suite
    
- How API weaknesses connect to IDOR/BOLA and other web vulnerabilities
    

After that, continue with browser security and common web vulnerabilities, then build practical skills through Burp Suite and PortSwigger labs.

**Final principle:** Secure database access requires safe query construction, but a secure web application also needs correct authentication, authorization, session management, and server-side validation.