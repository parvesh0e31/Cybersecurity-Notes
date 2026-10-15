
# APIs & Web Application Architecture for Cybersecurity — Complete Notes

## 1. Learning Objectives

After completing these notes, you should understand:

- What an API is and why web applications use APIs.
    
- How a browser communicates with a backend.
    
- What REST APIs and endpoints are.
    
- How HTTP methods, headers, parameters, and JSON work together.
    
- How API authentication and authorization work.
    
- How to inspect API traffic using Developer Tools and Burp Suite.
    
- How API weaknesses can lead to IDOR/BOLA and other security vulnerabilities.
    

---

## 2. What Is an API?

**API (Application Programming Interface)** is a defined way for one software component to communicate with another.

Example: A weather application requests weather information from a server through an API.

```
Weather App
    |
    | API Request
    v
Weather Server
    |
    | API Response
    v
Weather App
```

The app sends a request, and the server returns a response.

### Real-world examples

- A shopping app retrieves product information.
    
- A banking app retrieves account balances.
    
- A college portal retrieves attendance records.
    
- A social media app retrieves posts and comments.
    
- A food delivery app retrieves restaurant menus.
    

APIs are not limited to websites. Mobile applications, desktop software, and other servers also use them.

### Why APIs matter in cybersecurity

An API may expose sensitive functionality or data even when the frontend does not display it.

As a security tester, you investigate what the server accepts, what it returns, and whether access is correctly controlled.

---

## 3. What Is Web Application Architecture?

A typical web application has several components.

```
Browser / Frontend
        |
        | HTTP / HTTPS
        v
Backend / Application Server
        |
        | Database Queries
        v
Database
```

### Frontend

The frontend runs in the user's browser.

Common technologies:

- HTML
    
- CSS
    
- JavaScript
    
- React and other frontend frameworks
    

It displays the interface and sends requests.

### Backend

The backend processes requests, applies business rules, checks permissions, and communicates with databases or other services.

Common technologies include Python, Java, JavaScript/Node.js, PHP, and C#.

### Database

The database stores information such as user records, products, orders, and other application data.

### Important security principle

**The frontend is controlled by the user; the backend must enforce security rules.**

Hiding an admin button in JavaScript does not prevent an unauthorized user from attempting the corresponding API request.

---

## 4. What Is an API Endpoint?

An **endpoint** is a particular URL or route through which an API provides a function or resource.

Example:

```
GET /api/products
GET /api/products/25
GET /api/users/me
POST /api/login
```

These are illustrative routes, not necessarily real endpoints.

|Endpoint|Possible purpose|
|---|---|
|`/api/products`|Retrieve products|
|`/api/products/25`|Retrieve product 25|
|`/api/users/me`|Retrieve the current user's profile|
|`/api/login`|Submit login credentials|
|`/api/orders`|Work with order resources|

The same path can behave differently depending on the HTTP method.

For example, `GET /api/orders` might retrieve orders, while `POST /api/orders` might create an order, depending on the API design.

**A route's name does not prove what it does or whether it is secure.** Verify its actual behavior.

---

## 5. What Is a REST API?

REST is an architectural style commonly used to design web APIs.

REST-style APIs often use HTTP methods to operate on resources.

|Method|Common purpose|
|---|---|
|`GET`|Retrieve data|
|`POST`|Submit data or create a resource|
|`PUT`|Replace a resource|
|`PATCH`|Partially update a resource|
|`DELETE`|Delete a resource|

Example:

```
GET /api/products/25 HTTP/1.1
Host: example.test
Accept: application/json
```

This request asks the server for product 25.

A possible response:

```
HTTP/1.1 200 OK
Content-Type: application/json
```

```
{
  "id": 25,
  "name": "Keyboard",
  "price": 1200
}
```

The exact status codes and response format depend on the API.

### Important distinction

REST is not the same as JSON.

- **REST:** An architectural style.
    
- **JSON:** A data format.
    
- **HTTP:** A protocol commonly used to communicate with web APIs.
    

An API can use JSON without following REST principles.

---

## 6. How an API Request Works

Consider a user opening their profile.

1. The browser or frontend creates an HTTP request.
    
2. The request includes a method, URL, headers, and sometimes a body.
    
3. The backend receives the request.
    
4. The backend identifies the user, if authentication is required.
    
5. It checks whether the user is allowed to perform the requested action.
    
6. It processes the request and may query a database.
    
7. The backend returns an HTTP response.
    
8. The frontend processes the response and updates the interface.
    

```
Request
   |
   v
Routing
   |
   v
Authentication
   |
   v
Authorization
   |
   v
Business Logic / Database
   |
   v
Response
```

Actual implementations can arrange these components differently, but authentication and authorization must be enforced wherever the operation requires them.

---

## 7. Anatomy of an API Request

Example:

```
GET /api/products?category=books&page=2 HTTP/1.1
Host: example.test
Accept: application/json
Authorization: Bearer <TOKEN>
```

Parts of this request:

|Component|Example|Purpose|
|---|---|---|
|Method|`GET`|Requested operation|
|Path|`/api/products`|Resource or route|
|Query parameters|`category=books&page=2`|Additional input|
|Host|`example.test`|Target hostname|
|Accept|`application/json`|Preferred response format|
|Authorization|`Bearer <TOKEN>`|Supplies an authentication credential|

The token shown is a placeholder, not a real credential.

### Request body

Some requests also contain a body.

Example:

```
POST /api/orders HTTP/1.1
Host: example.test
Content-Type: application/json
```

```
{
  "product_id": 25,
  "quantity": 2
}
```

The backend should validate the supplied values and determine which actions the user is authorized to perform.

Never assume that a field supplied by the client is trustworthy merely because it appears in a JSON body.

---

## 8. Path Parameters, Query Parameters, and Body Parameters

### 8.1 Path parameter

```
/api/users/42
```

Here, `42` identifies a user resource.

### 8.2 Query parameter

```
/api/products?category=books&page=2
```

Here:

- `category=books`
    
- `page=2`
    

Query parameters commonly control filtering, sorting, searching, and pagination.

### 8.3 Body parameter

A JSON request body might contain:

```
{
  "name": "Rahul",
  "course": "IT"
}
```

These are examples of input locations that a backend may process.

### Security relevance

When testing an authorized application, examine how the server handles input from all three locations.

For example, changing a resource ID may reveal an access-control problem if the server fails to verify ownership. The ID being predictable is not, by itself, proof of a vulnerability.

---

## 9. JSON Fundamentals

**JSON (JavaScript Object Notation)** is a lightweight data format used to exchange information.

Example:

```
{
  "username": "rahul",
  "active": true,
  "age": 20,
  "roles": ["student"],
  "profile": {
    "course": "IT"
  }
}
```

Common JSON data types:

- String: `"rahul"`
    
- Number: `20`
    
- Boolean: `true` or `false`
    
- Array: `["student", "admin"]`
    
- Object: `{"course": "IT"}`
    
- Null: `null`
    

### Security considerations

Suppose a frontend sends:

```
{
  "username": "rahul",
  "role": "admin"
}
```

The backend must not automatically grant administrator privileges because the request contains `"role": "admin"`.

It must independently determine which role and permissions the authenticated user actually has.

**Client-supplied role fields are data, not proof of authority.**

---

## 10. API Authentication

Authentication answers:

**Who is making this request?**

Common mechanisms include:

- Session cookies
    
- Bearer tokens
    
- Access tokens issued through an authentication system
    
- API keys for appropriate service-to-service use cases
    

Example:

```
GET /api/users/me HTTP/1.1
Host: example.test
Authorization: Bearer <ACCESS_TOKEN>
```

The backend validates the credential before deciding whether the request is authenticated.

### Important points

- Tokens should be treated as secrets.
    
- HTTPS should protect credentials in transit.
    
- Tokens should have appropriate expiration and revocation behavior.
    
- A token's presence does not automatically mean it is valid.
    
- API keys are not a substitute for user-level authorization where that authorization is required.
    

---

## 11. API Authorization

Authorization answers:

**What is this authenticated user allowed to do?**

Imagine a document application with two users:

- User A owns document 101.
    
- User B owns document 202.
    

Both users may be authenticated, but User A should not automatically have access to User B's private document.

A secure server checks access to the requested resource on every relevant operation.

### Common API access-control vulnerabilities

**BOLA — Broken Object Level Authorization**

A user can access an object belonging to another user because the API does not correctly enforce object-level permissions.

**BFLA — Broken Function Level Authorization**

A user can access a function or operation they are not authorized to use.

**Mass assignment**

The backend automatically accepts client-supplied fields that should not be user-controlled, potentially including sensitive properties.

**Excessive data exposure**

The API returns more information than the client needs or the user is authorized to see.

These weaknesses are not necessarily caused by SQL Injection.

---

## 12. HTTP Status Codes in APIs

|Status|Meaning|Common interpretation|
|---|---|---|
|`200 OK`|Request succeeded|Data returned successfully|
|`201 Created`|Resource created|Creation succeeded|
|`204 No Content`|Request succeeded without a response body|Often used for updates or deletion|
|`400 Bad Request`|Invalid request|Input or request format problem|
|`401 Unauthorized`|Authentication required or failed|Credential may be missing or invalid|
|`403 Forbidden`|Access denied|The operation is not permitted|
|`404 Not Found`|Resource not found or intentionally concealed|Interpret with other evidence|
|`405 Method Not Allowed`|Method unsupported for this route|Different method may be required|
|`429 Too Many Requests`|Request rate limited|Too many requests under the applicable policy|
|`500 Internal Server Error`|Server encountered an error|Requires further investigation|

A status code alone does not prove a vulnerability.

For example, an API may intentionally return `404` instead of `403` to avoid revealing whether a private resource exists.

---

## 13. CORS and APIs

**CORS (Cross-Origin Resource Sharing)** is a browser mechanism that controls when JavaScript from one origin may read responses from another origin.

An origin consists of the scheme, hostname, and port.

For example:

```
https://app.example.test
https://api.example.test
```

These are different origins because their hostnames differ.

A server may send a response header such as:

```
Access-Control-Allow-Origin: https://app.example.test
```

This indicates which origin is allowed to read the response under the browser's CORS rules.

### Important security distinction

CORS is not a replacement for authentication or authorization.

- CORS primarily controls browser-based cross-origin access to responses.
    
- Authentication verifies credentials.
    
- Authorization checks permission.
    
- A server must not rely on CORS alone to protect sensitive data from unauthorized requests.
    

A permissive CORS configuration can create risks in some circumstances, especially when credentials and sensitive responses are involved.

---

## 14. Finding API Endpoints

In an authorized lab or application you own, start with normal application behavior.

### Browser Developer Tools

1. Open Developer Tools.
    
2. Select **Network**.
    
3. Filter requests by **Fetch/XHR**, if available.
    
4. Perform an action, such as opening a profile or searching for products.
    
5. Inspect the request URL and HTTP method.
    
6. Inspect query parameters, headers, and the request body.
    
7. Examine the response and status code.
    

This helps you learn which requests support each feature.

### Search JavaScript files

When reviewing application code you are authorized to inspect, useful search terms include:

```
fetch(
axios
/api/
Authorization
Bearer
Content-Type
localStorage
sessionStorage
```

These are clues for investigation, not proof of a vulnerability.

### Burp Suite

Burp Suite can help you:

- Inspect requests and responses.
    
- Review API endpoints.
    
- Understand where parameters are supplied.
    
- Compare behavior between authorized test accounts.
    
- Examine authentication and authorization behavior in a lab.
    

Do not replay or modify requests against systems unless you have permission to test them.

---

## 15. A Safe API Testing Workflow

Use this workflow for your own applications or authorized training labs.

### Step 1: Understand normal behavior

Record the feature, endpoint, method, parameters, and expected response.

### Step 2: Identify the security requirement

Ask:

- Does this request require authentication?
    
- Should every user be allowed to access this object?
    
- Is the operation restricted to a particular role?
    
- Which fields may the user modify?
    

### Step 3: Use controlled test accounts

If the lab provides two accounts, compare what each account is permitted to access.

Use only test records that are within the authorized scope.

### Step 4: Compare expected and actual behavior

Look for access-control failures, excessive data, unexpected state changes, or improper handling of invalid input.

### Step 5: Document evidence

Record:

- Endpoint and method
    
- Required account or role
    
- Expected behavior
    
- Actual behavior
    
- Security impact
    
- Recommended remediation
    

Avoid including real credentials, tokens, or unnecessary personal information in your report.

---

## 16. Secure API Development Checklist

A secure API should:

- Authenticate requests where required.
    
- Enforce authorization on the server.
    
- Check object-level access for sensitive resources.
    
- Validate request formats and expected data types.
    
- Use parameterized database queries.
    
- Avoid exposing secrets and unnecessary sensitive fields.
    
- Handle errors without revealing internal details.
    
- Use HTTPS.
    
- Apply appropriate rate limits.
    
- Protect tokens and session credentials.
    
- Restrict CORS to intended origins when cross-origin access is needed.
    
- Avoid trusting client-supplied role or permission fields.
    
- Log relevant security events without unnecessarily logging secrets.
    

No single control makes an API secure. Security depends on multiple layers working correctly.

---

## 17. Practical Exercises

### Exercise 1: Inspect an API request

Open a website you own or a training application.

- Open Developer Tools → Network.
    
- Trigger a search request.
    
- Identify its method, path, parameters, and response format.
    
- Write down what each component does.
    

### Exercise 2: Build a small API

Create a simple Python API with endpoints to:

- Retrieve a list of students.
    
- Retrieve one student by ID.
    
- Add a student.
    
- Update a student's course.
    

Use fictional data and parameterized database queries.

### Exercise 3: Add authorization

Create two test users.

Make sure each user can access only the records they are permitted to access. Enforce these checks on the server.

### Exercise 4: Test in a training lab

Use PortSwigger Web Security Academy's API testing or access-control material.

Observe how the server responds when the lab's documented test conditions change. Record the expected behavior, actual behavior, and security lesson.

---

## 18. Common Mistakes

- Confusing APIs with databases.
    
- Assuming all APIs are REST APIs.
    
- Assuming JSON is a security mechanism.
    
- Trusting a client-supplied `role` or `user_id`.
    
- Assuming an authenticated user can access every resource.
    
- Treating CORS as a substitute for authorization.
    
- Assuming a `200` response proves an operation was secure.
    
- Assuming a hidden frontend feature cannot be requested directly.
    
- Believing that Burp automatically reveals backend source code or database queries.
    
- Testing APIs without authorization.
    

---

## 19. Quick Revision

|Term|Meaning|
|---|---|
|API|Defined interface for software communication|
|Endpoint|A route or URL through which functionality is accessed|
|REST|Architectural style commonly used for web APIs|
|JSON|Data exchange format|
|Request body|Data sent with a request|
|Query parameter|Input supplied in the URL query string|
|Authentication|Verifies identity or credentials|
|Authorization|Determines permitted actions|
|BOLA|Broken object-level access control|
|BFLA|Broken function-level access control|
|CORS|Browser mechanism for cross-origin response access|
|Burp Suite|Tool for inspecting and testing web traffic|

---

## 20. Completion Checklist

- I can explain an API in simple words.
    
- I understand frontend, backend, and database roles.
    
- I can identify an endpoint and HTTP method.
    
- I understand path parameters, query parameters, and request bodies.
    
- I can read basic JSON.
    
- I understand API authentication and authorization.
    
- I can distinguish BOLA from BFLA.
    
- I understand what CORS does and does not protect.
    
- I can inspect API requests in Developer Tools.
    
- I understand how Burp Suite helps with authorized API testing.
    
- I have practised inspecting an API or completing an introductory lab.
    

---

## 21. What Comes Next?

**Next topic: Browser Security for Cybersecurity.**

You will study:

- Same-Origin Policy (SOP)
    
- CORS in greater depth
    
- Cross-Site Scripting (XSS)
    
- Content Security Policy (CSP)
    
- Clickjacking and framing protections
    
- CSRF and cookie-related protections
    
- Browser security boundaries
    

These concepts will help you understand why web vulnerabilities occur and how to investigate them using Burp Suite and browser Developer Tools.

**Final principle:** An API is secure only when the server correctly validates requests, protects data, authenticates users, and enforces authorization on every relevant operation.