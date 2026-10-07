# JavaScript for Cybersecurity — Part 6: Fetch, APIs, JSON & Asynchronous JavaScript

> [!info] Goal
> Understand how JavaScript communicates with servers using HTTP requests, APIs, JSON, and `fetch()`.
>
> The main cybersecurity goal is to understand:
>
> ```text
> JavaScript
>     ↓
> fetch()
>     ↓
> HTTP Request
>     ↓
> Server / API
>     ↓
> HTTP Response
>     ↓
> JSON
>     ↓
> JavaScript
>     ↓
> DOM
> ```
>
> This is essential before learning API security, authentication testing, authorization testing, and using Burp Suite effectively.

---

# 1. What Is an API?

API stands for:

**Application Programming Interface**

In web applications, an API is commonly a way for the frontend and backend to communicate.

Example:

```text
Browser
   ↓
GET /api/user
   ↓
Server
   ↓
User information
   ↓
Browser
```

The frontend does not necessarily need to receive a complete new webpage.

It can request data from an API.

---

# 2. Traditional Website vs Modern Web Application

### Traditional website

```text
Browser
   ↓
Request webpage
   ↓
Server
   ↓
HTML
   ↓
Browser
```

### Modern web application

```text
Browser
   ↓
JavaScript
   ↓
API request
   ↓
Server
   ↓
JSON
   ↓
JavaScript
   ↓
DOM update
```

Modern applications use this pattern heavily.

---

# 3. Why APIs Matter in Cybersecurity

APIs are extremely important targets during authorized web security testing.

A tester may need to understand:

```text
Endpoints
HTTP methods
Parameters
Headers
Cookies
Authentication
Authorization
JSON
Status codes
Request bodies
Responses
```

For example:

```text
GET /api/profile
POST /api/login
GET /api/orders
PUT /api/profile
DELETE /api/item
```

You will study these more deeply when you learn HTTP and API security.

---

# 4. What Is `fetch()`?

`fetch()` is a JavaScript function used to make network requests.

Simple example:

```javascript
fetch("/api/user");
```

Conceptually:

```text
JavaScript
    ↓
fetch()
    ↓
HTTP request
    ↓
Server
```

The browser sends a request to the specified URL.

---

# 5. Basic `fetch()`

Example:

```javascript
fetch("/api/user")
    .then(response => {
        console.log(response);
    });
```

The server sends a response.

The response object contains information about that HTTP response.

---

# 6. `fetch()` Returns a Promise

This is important.

`fetch()` does not immediately give you the final server data.

It returns a:

```text
Promise
```

Think of a Promise as:

> "The result will be available later."

Conceptually:

```text
fetch()
   ↓
Promise
   ↓
Wait for response
   ↓
Response available
```

This is part of **asynchronous JavaScript**.

---

# 7. Why Is JavaScript Asynchronous?

Imagine a browser sends a request:

```text
Browser
   ↓
Server
```

The server may take:

```text
100 ms
500 ms
2 seconds
```

If JavaScript completely stopped the browser while waiting for every network operation, the page would become difficult to use.

Instead:

```text
JavaScript
   ↓
Start request
   ↓
Continue other work
   ↓
Response arrives later
   ↓
Handle response
```

This is asynchronous programming.

---

# 8. Promise States

A Promise can generally be:

```text
Pending
   ↓
Fulfilled
```

or:

```text
Pending
   ↓
Rejected
```

Conceptually:

```text
Request started
      ↓
   Pending
    /   \
   ↓     ↓
Success  Error
```

You don't need advanced Promise internals yet.

Just understand:

```text
Network request
      ↓
Result arrives later
```

---

# 9. `.then()`

A Promise can use `.then()`.

Example:

```javascript
fetch("/api/user")
    .then(response => {
        console.log(response);
    });
```

The function inside `.then()` runs when the Promise is fulfilled.

---

# 10. `.catch()`

Errors can be handled with `.catch()`.

```javascript
fetch("/api/user")
    .then(response => {
        console.log(response);
    })
    .catch(error => {
        console.log(error);
    });
```

Conceptually:

```text
fetch()
   ↓
Success → then()
   ↓
Failure → catch()
```

---

# 11. `async` and `await`

Modern JavaScript often uses:

```text
async
await
```

Example:

```javascript
async function getUser() {

    const response =
        await fetch("/api/user");

    console.log(response);

}
```

`await` means:

> Wait for the Promise result inside this asynchronous function.

---

# 12. Basic `async/await` Flow

```javascript
async function getUser() {

    const response =
        await fetch("/api/user");

    console.log(response);

}
```

Flow:

```text
getUser()
   ↓
fetch()
   ↓
Request sent
   ↓
await
   ↓
Response arrives
   ↓
response variable
```

This style is very common in modern web applications.

---

# 13. Why `async/await` Matters for Cybersecurity

When reading real JavaScript, you will frequently encounter:

```javascript
await fetch(...)
```

If you don't understand it, API communication code can look confusing.

For cybersecurity, you mainly need to identify:

```text
Where is the request made?
What URL is requested?
Which HTTP method is used?
What data is sent?
Which headers are added?
What response is received?
How is the response processed?
```

---

# 14. HTTP Method in `fetch()`

By default:

```javascript
fetch("/api/user");
```

normally makes a:

```text
GET
```

request.

You can specify another method:

```javascript
fetch("/api/user", {
    method: "POST"
});
```

Now the request uses:

```text
POST
```

---

# 15. GET Request

Example:

```javascript
fetch("/api/products");
```

Conceptually:

```http
GET /api/products
```

The server may respond with product information.

---

# 16. POST Request

Example:

```javascript
fetch("/api/login", {
    method: "POST"
});
```

Conceptually:

```http
POST /api/login
```

A POST request commonly contains data in its request body.

For example:

```text
username
password
```

The exact behavior depends on the application.

---

# 17. Sending JSON

A very common API pattern is:

```javascript
fetch("/api/login", {

    method: "POST",

    headers: {
        "Content-Type": "application/json"
    },

    body: JSON.stringify({
        username: "alice",
        password: "example"
    })

});
```

Understand the structure:

```text
URL
 ↓
HTTP method
 ↓
Headers
 ↓
Request body
```

This structure is extremely important for web security.

> [!warning]
> Never use real passwords in practice code or log them unnecessarily.

---

# 18. What Is JSON?

JSON means:

**JavaScript Object Notation**

It is a common format for exchanging structured data.

Example:

```json
{
    "username": "alice",
    "role": "user"
}
```

It looks similar to a JavaScript object.

---

# 19. JSON Object Structure

Example:

```json
{
    "name": "Alice",
    "age": 20,
    "active": true
}
```

It contains:

```text
key → value
```

For example:

```text
name → Alice
age → 20
active → true
```

---

# 20. Common JSON Data Types

JSON supports:

```text
String
Number
Boolean
Object
Array
null
```

Example:

```json
{
    "name": "Alice",
    "age": 20,
    "active": true,
    "skills": ["HTML", "JavaScript"],
    "address": {
        "city": "Jaipur"
    },
    "phone": null
}
```

---

# 21. JSON vs JavaScript Object

JavaScript object:

```javascript
const user = {
    name: "Alice",
    age: 20
};
```

JSON:

```json
{
    "name": "Alice",
    "age": 20
}
```

They look similar, but they are not exactly the same thing.

JSON is a **data interchange format**.

---

# 22. `JSON.stringify()`

`JSON.stringify()` converts a JavaScript value into a JSON string.

Example:

```javascript
const user = {
    name: "Alice",
    age: 20
};

const json =
    JSON.stringify(user);

console.log(json);
```

Result:

```text
{"name":"Alice","age":20}
```

Conceptually:

```text
JavaScript object
       ↓
JSON.stringify()
       ↓
JSON string
```

---

# 23. Why `JSON.stringify()` Is Used in Requests

Consider:

```javascript
const data = {
    username: "alice",
    role: "user"
};
```

The request body may need a JSON representation.

So:

```javascript
body: JSON.stringify(data)
```

converts it into a string suitable for the request body.

---

# 24. `JSON.parse()`

The opposite operation is:

```javascript
JSON.parse()
```

It converts JSON text into a JavaScript value.

Example:

```javascript
const text =
    '{"name":"Alice","age":20}';

const user =
    JSON.parse(text);

console.log(user.name);
```

Flow:

```text
JSON string
    ↓
JSON.parse()
    ↓
JavaScript object
```

---

# 25. JSON Data Flow

A very common web application flow is:

```text
JavaScript object
      ↓
JSON.stringify()
      ↓
HTTP request
      ↓
Server
      ↓
JSON response
      ↓
response.json()
      ↓
JavaScript object
```

Remember this flow.

---

# 26. Reading JSON Response

Suppose:

```javascript
const response =
    await fetch("/api/user");
```

The response itself is not automatically the JavaScript object you want.

You can use:

```javascript
const data =
    await response.json();
```

Now:

```text
HTTP response
      ↓
response.json()
      ↓
JavaScript object
```

---

# 27. Complete GET Example

```javascript
async function getUser() {

    const response =
        await fetch("/api/user");

    const data =
        await response.json();

    console.log(data);
}
```

Flow:

```text
getUser()
   ↓
fetch()
   ↓
GET /api/user
   ↓
Server
   ↓
JSON response
   ↓
response.json()
   ↓
data
```

---

# 28. Accessing JSON Properties

Suppose the response is:

```json
{
    "username": "alice",
    "role": "user"
}
```

Then:

```javascript
console.log(data.username);
```

returns:

```text
alice
```

And:

```javascript
console.log(data.role);
```

returns:

```text
user
```

---

# 29. API Response to DOM

Suppose:

```javascript
const data = await response.json();
```

You could display:

```javascript
document.getElementById("username")
    .textContent = data.username;
```

Flow:

```text
Server
   ↓
JSON
   ↓
response.json()
   ↓
JavaScript
   ↓
DOM
```

This is a very common modern web application pattern.

---

# 30. Security Importance of API → DOM

Consider:

```javascript
element.innerHTML = data.username;
```

Now the flow is:

```text
Server response
      ↓
JSON
      ↓
data.username
      ↓
innerHTML
      ↓
DOM
```

A security tester should understand where that data came from and how it is handled.

Again:

> A source-to-sink path is something to investigate, not automatic proof of a vulnerability.

---

# 31. Checking HTTP Status

A response has a status.

Example:

```javascript
const response =
    await fetch("/api/user");

console.log(response.status);
```

Possible values include:

```text
200
201
400
401
403
404
500
```

You will study HTTP status codes deeply later.

For now remember:

```text
200 → successful response
400 → bad request
401 → authentication required/failed
403 → forbidden
404 → not found
500 → server error
```

The exact meaning depends on the application and HTTP semantics.

---

# 32. `response.ok`

You may see:

```javascript
if (response.ok) {
    console.log("Request succeeded");
}
```

`response.ok` indicates whether the response has an HTTP status in the successful range.

Important:

```text
response.ok
    ≠
application-level success in every case
```

An application can return HTTP 200 with an error message in the response body.

---

# 33. Example

Suppose:

```json
{
    "success": false,
    "message": "Invalid credentials"
}
```

The HTTP status might still be:

```text
200
```

Therefore security testing requires looking at:

```text
HTTP status
+
response headers
+
response body
+
application behavior
```

Not just one field.

---

# 34. Request Headers

Example:

```javascript
fetch("/api/user", {

    headers: {
        "Accept": "application/json"
    }

});
```

Headers provide additional information about a request.

Common headers you should recognize:

```text
Content-Type
Accept
Authorization
Cookie
Origin
Referer
User-Agent
```

You will study them in detail with HTTP and Burp Suite.

---

# 35. `Content-Type`

Suppose you send JSON:

```javascript
fetch("/api/user", {

    method: "POST",

    headers: {
        "Content-Type": "application/json"
    },

    body: JSON.stringify({
        name: "Alice"
    })

});
```

The header tells the server what format the request body uses.

Conceptually:

```text
Content-Type
      ↓
"application/json"
      ↓
Request body contains JSON
```

---

# 36. Request Body

Example:

```javascript
body: JSON.stringify({
    username: "alice"
})
```

The request body contains the data being sent.

Conceptually:

```http
POST /api/user

{
    "username": "alice"
}
```

The exact raw HTTP representation is something you will inspect with Burp Suite later.

---

# 37. Why Request Bodies Matter in Pentesting

When testing an authorized API, you may need to understand:

```text
What parameters are sent?
Which parameters are trusted?
What happens if a value changes?
Does the server validate it?
Does authorization depend on it?
```

For example, an API might receive:

```json
{
    "userId": 123
}
```

The security question is not:

> "Can JavaScript send userId 123?"

The important question is:

> "Does the server verify that the authenticated user is allowed to access user 123?"

That is an authorization question.

---

# 38. JavaScript Does Not Enforce Server Authorization

Suppose frontend code contains:

```javascript
fetch("/api/account/123");
```

Changing the frontend code or request may be possible.

Security depends on the server checking:

```text
Who is making the request?
        ↓
Which account are they requesting?
        ↓
Are they authorized?
```

This connects directly to **IDOR/BOLA** concepts that you will study later.

---

# 39. `fetch()` With POST

A basic example:

```javascript
async function sendData() {

    const response =
        await fetch("/api/user", {

            method: "POST",

            headers: {
                "Content-Type": "application/json"
            },

            body: JSON.stringify({
                name: "Alice"
            })
        });

    const data =
        await response.json();

    console.log(data);
}
```

Understand the structure rather than memorizing every character.

---

# 40. `fetch()` With FormData

Instead of JSON, JavaScript can send `FormData`.

Example:

```javascript
const form =
    document.getElementById("form");

const data =
    new FormData(form);

fetch("/upload", {
    method: "POST",
    body: data
});
```

This can be used for:

```text
Form fields
File uploads
Multipart requests
```

You will study file-upload security later.

---

# 41. Important Difference: JSON vs FormData

### JSON

```text
Content-Type:
application/json
```

Body:

```json
{
    "name": "Alice"
}
```

### FormData

Often uses a multipart request format automatically.

Conceptually:

```text
Form
 ↓
FormData
 ↓
HTTP request
```

For now, focus on recognizing both.

---

# 42. API Endpoint

An API endpoint is a specific URL through which an application provides or receives functionality/data.

Examples:

```text
/api/users
/api/profile
/api/login
/api/orders
/api/products
```

You may see:

```javascript
fetch("/api/profile");
```

The endpoint is:

```text
/api/profile
```

---

# 43. Finding Endpoints in JavaScript

When reviewing application JavaScript, search for:

```text
fetch(
axios
XMLHttpRequest
/api/
http://
https://
```

For example:

```javascript
fetch("/api/profile");
```

You can identify:

```text
Endpoint:
 /api/profile
```

This is useful during authorized reconnaissance and application analysis.

---

# 44. `fetch()` With a Variable URL

Example:

```javascript
const userId = 123;

fetch("/api/users/" + userId);
```

The final request may target:

```text
/api/users/123
```

This tells you that the application constructs the endpoint dynamically.

---

# 45. Template Literals With URLs

You may also see:

```javascript
const userId = 123;

fetch(`/api/users/${userId}`);
```

This uses a template literal.

Understand:

```text
${userId}
```

means:

> Insert the value of `userId` here.

So:

```text
/api/users/${userId}
```

can become:

```text
/api/users/123
```

---

# 46. URL Parameters

You may encounter:

```javascript
fetch(`/api/search?q=${query}`);
```

If:

```text
query = laptop
```

the resulting URL may be:

```text
/api/search?q=laptop
```

The value:

```text
laptop
```

is user-controlled if `query` comes from user input.

Security mindset:

```text
User input
    ↓
URL parameter
    ↓
HTTP request
    ↓
Server
```

---

# 47. Query Parameters With `URLSearchParams`

JavaScript provides:

```javascript
const params =
    new URLSearchParams({
        q: "laptop",
        page: "1"
    });
```

Then:

```javascript
fetch(`/api/search?${params}`);
```

This can create:

```text
/api/search?q=laptop&page=1
```

This is useful for understanding how frontend code constructs requests.

---

# 48. URL Path Parameters

Example:

```javascript
fetch(`/api/users/${userId}`);
```

Here:

```text
/api/users/
```

is the path and:

```text
${userId}
```

is dynamically inserted.

Conceptually:

```text
/api/users/123
           ↑
        user ID
```

Path parameters are common in APIs.

---

# 49. Query Parameter vs Path Parameter

### Query parameter

```text
/api/users?id=123
```

### Path parameter

```text
/api/users/123
```

Both can identify resources.

Security testing later involves checking whether the server properly enforces authorization for such identifiers.

---

# 50. Cookies and `fetch()`

Browsers may send cookies with requests.

You may encounter:

```javascript
fetch("/api/profile", {
    credentials: "include"
});
```

This relates to browser credential handling.

Do not memorize every option yet.

Just recognize:

```text
credentials
    ↓
cookies / authentication-related browser behavior
```

You will study cookies and authentication in a dedicated section.

---

# 51. Authorization Header

You may encounter code like:

```javascript
fetch("/api/profile", {

    headers: {
        "Authorization": "Bearer TOKEN"
    }

});
```

The Authorization header can carry authentication-related credentials.

Conceptually:

```text
Browser
   ↓
Authorization header
   ↓
Server
   ↓
Authentication / authorization processing
```

> [!warning]
> Never expose or share real authentication tokens.

---

# 52. API Response Headers

You can inspect response headers:

```javascript
const response =
    await fetch("/api/user");

console.log(response.headers);
```

You may encounter headers related to:

```text
Content-Type
Set-Cookie
Cache-Control
Content-Security-Policy
CORS
```

You will study important security headers later.

---

# 53. CORS Recognition

CORS stands for:

**Cross-Origin Resource Sharing**

You may see errors involving:

```text
CORS
Access-Control-Allow-Origin
Access-Control-Allow-Credentials
```

For now, understand the basic idea:

```text
Browser
   ↓
Request to another origin
   ↓
Browser security rules
   ↓
CORS policy
```

Do not try to memorize all CORS rules yet.

---

# 54. Same-Origin Concept

An **origin** is based on:

```text
scheme
host
port
```

For example:

```text
https://example.com
```

is an origin.

Changing the:

```text
scheme
host
port
```

can result in a different origin.

This becomes important when studying:

```text
Same-Origin Policy
CORS
CSRF
XSS
Web security
```

---

# 55. Error Handling

A basic pattern:

```javascript
async function getUser() {

    try {

        const response =
            await fetch("/api/user");

        const data =
            await response.json();

        console.log(data);

    } catch (error) {

        console.log("Request failed");

    }
}
```

The `try/catch` structure handles errors.

---

# 56. Important `fetch()` Detail

A common beginner misunderstanding is:

> "`fetch()` automatically throws an error for every HTTP error such as 404 or 500."

Not exactly.

A response with an HTTP error status can still produce a fulfilled Promise.

Therefore developers often explicitly check:

```javascript
if (!response.ok) {
    throw new Error("Request failed");
}
```

Example:

```javascript
async function getUser() {

    try {

        const response =
            await fetch("/api/user");

        if (!response.ok) {
            throw new Error("HTTP error");
        }

        const data =
            await response.json();

        console.log(data);

    } catch (error) {

        console.log(error);

    }
}
```

This is useful to recognize in real applications.

---

# 57. Complete API Flow

A common modern application may work like this:

```text
USER
 ↓
HTML Form
 ↓
JavaScript Event
 ↓
Read Input
 ↓
Validation
 ↓
fetch()
 ↓
HTTP Request
 ↓
API Endpoint
 ↓
Server
 ↓
Authentication
 ↓
Authorization
 ↓
Business Logic
 ↓
Database
 ↓
HTTP Response
 ↓
JSON
 ↓
response.json()
 ↓
JavaScript
 ↓
DOM
 ↓
USER
```

This is one of the most important mental models in web security.

---

# 58. Where Burp Suite Fits

You have been learning Burp Suite.

Now connect it to JavaScript:

```text
JavaScript
    ↓
fetch()
    ↓
HTTP Request
    ↓
Burp Suite
    ↓
Server
```

Burp can allow you to inspect authorized traffic between the browser and application.

You can observe things such as:

```text
Method
URL
Headers
Cookies
Parameters
Request body
Response status
Response headers
Response body
```

This is why understanding JavaScript makes Burp Suite much easier.

---

# 59. Example: Reading a Request

Suppose JavaScript contains:

```javascript
fetch("/api/profile", {

    method: "POST",

    headers: {
        "Content-Type": "application/json"
    },

    body: JSON.stringify({
        userId: 123
    })

});
```

Think:

```text
Endpoint:
 /api/profile

Method:
 POST

Header:
 Content-Type: application/json

Body:
 {
     "userId": 123
 }
```

This is exactly the type of information you will see in Burp Suite.

---

# 60. Security Questions for an API Request

When you find a request, ask:

```text
1. What endpoint is being called?

2. Which HTTP method is used?

3. What parameters are sent?

4. Are parameters in the URL?

5. Are parameters in the body?

6. What headers are present?

7. Are cookies sent?

8. Is an Authorization header used?

9. What does the server return?

10. Does the server enforce authorization?

11. Does the response contain sensitive information?

12. Does user input eventually reach the DOM?
```

These questions are much more valuable than simply memorizing JavaScript syntax.

---

# 61. Sensitive Data in API Responses

Suppose an API returns:

```json
{
    "username": "alice",
    "email": "alice@example.com",
    "role": "user"
}
```

You should understand that the browser receives all of this data.

If the frontend does not display something, that does not necessarily mean the data was never sent.

For example:

```text
Server response
      ↓
JSON
      ↓
JavaScript
      ↓
Some fields not displayed
```

A security tester can inspect the response during authorized testing.

This is why API responses matter.

---

# 62. Hidden Data vs Secure Data

Suppose:

```javascript
const data = await response.json();

console.log(data.internalId);
```

The value may not appear visibly on the page.

But it still exists in the browser's JavaScript environment.

Remember:

```text
Not visible in UI
        ≠
Secret
```

If sensitive information does not need to be sent to the client, the server should generally avoid unnecessarily exposing it.

---

# 63. Client-Side Authorization Logic

You may see:

```javascript
if (data.role === "admin") {
    showAdminPanel();
}
```

This controls the UI.

But the server must still enforce authorization for every sensitive operation.

Correct model:

```text
Frontend:
Show/hide features

Backend:
Actually enforce permissions
```

---

# 64. API + Authentication

A typical application:

```text
Login
 ↓
Authentication
 ↓
Session/token
 ↓
API requests
 ↓
Server
```

For example:

```text
POST /api/login
```

might return some authentication state.

Later:

```text
GET /api/profile
```

may require that authentication state.

You will study this properly in:

**Part 7 — Browser Storage, Cookies & Web Security Concepts**

---

# 65. API + Authorization

Authentication answers:

> Who are you?

Authorization answers:

> What are you allowed to do?

Example:

```text
Authenticated user:
Alice

Requested resource:
Bob's account

Server:
Is Alice allowed to access Bob's account?
```

This is a server-side security decision.

JavaScript cannot be trusted to enforce it.

---

# 66. Important JavaScript Network Functions

When reading application code, recognize:

```text
fetch()
```

```text
XMLHttpRequest
```

```text
axios
```

These can all be used to make HTTP requests.

You don't need to learn Axios deeply right now.

Just recognize that it is another HTTP client commonly used in JavaScript applications.

---

# 67. `XMLHttpRequest`

Older JavaScript applications may use:

```javascript
const xhr =
    new XMLHttpRequest();
```

You may encounter:

```javascript
xhr.open("GET", "/api/user");
xhr.send();
```

Conceptually:

```text
XMLHttpRequest
      ↓
HTTP request
      ↓
Server
```

You mainly need recognition because older or legacy applications may use it.

---

# 68. Search JavaScript for API Calls

When analyzing an authorized application, useful search terms include:

```text
fetch(
axios
XMLHttpRequest
/api/
Authorization
Bearer
Cookie
POST
PUT
PATCH
DELETE
FormData
JSON.stringify
response.json
```

This can help you understand the application's communication structure.

---

# 69. Practical Exercise — Simple API

Create a small page:

```html
<button id="loadUser">
    Load User
</button>

<p id="output"></p>
```

JavaScript:

```javascript
const button =
    document.getElementById("loadUser");

const output =
    document.getElementById("output");

button.addEventListener("click", async function () {

    const response =
        await fetch("/api/user");

    const data =
        await response.json();

    output.textContent = data.username;

});
```

If you do not have a backend, you can first study the code without actually making the request.

The goal is to understand the flow.

---

# 70. Practical Exercise — Understand a Request

Use a local or intentionally vulnerable practice application.

Open:

```text
DevTools
   ↓
Network
```

Perform an action such as:

```text
Login
Search
Load profile
Submit form
```

Look for the resulting request.

Identify:

```text
URL
Method
Status
Request headers
Request body
Response headers
Response body
```

This is excellent preparation for Burp Suite.

Only inspect applications you own or are authorized to test.

---

# 71. Practical Exercise — Find `fetch()`

Take a small JavaScript application.

Search its source code for:

```text
fetch(
```

For every request you find, write:

```text
Endpoint:
Method:
Headers:
Body:
Response format:
Where response is used:
```

Example:

```text
Endpoint: /api/profile
Method: GET
Headers: Authorization
Body: None
Response: JSON
Used by: DOM
```

This is a useful cybersecurity note-taking habit.

---

# 72. Practical Exercise — Trace Data

Suppose you find:

```javascript
const query =
    document.getElementById("search").value;

const response =
    await fetch(`/api/search?q=${query}`);

const data =
    await response.json();

document.getElementById("results")
    .textContent = data.results;
```

Trace:

```text
SOURCE
search.value
    ↓
PROCESSING
URL construction
    ↓
NETWORK
fetch()
    ↓
SERVER
/api/search
    ↓
RESPONSE
JSON
    ↓
DOM
textContent
```

This is exactly the kind of data-flow thinking you want to develop.

---

# 73. Important Security Concepts Introduced Here

Part 6 introduces or reinforces:

```text
HTTP
APIs
Endpoints
GET
POST
Request headers
Request body
JSON
HTTP response
Status codes
Authentication
Authorization
Cookies
Authorization headers
CORS
Same-Origin Policy
Client-side data exposure
DOM data flow
```

You do not need to master all of these yet.

Several will be covered in dedicated topics later.

---

# 74. What You Don't Need to Master Yet

Do not spend excessive time on:

```text
❌ Advanced Promise internals
❌ Promise combinators
❌ Complex asynchronous architecture
❌ WebSockets
❌ Service workers
❌ Advanced frontend frameworks
❌ GraphQL internals
❌ Advanced Axios configuration
```

You should first become comfortable with:

```text
fetch()
async
await
JSON
GET
POST
headers
body
response
response.json()
status
API endpoints
```

---

# 75. Cybersecurity Priority

| Topic | Priority |
|---|---:|
| `fetch()` | ⭐⭐⭐⭐⭐ |
| HTTP requests | ⭐⭐⭐⭐⭐ |
| API endpoints | ⭐⭐⭐⭐⭐ |
| GET / POST | ⭐⭐⭐⭐⭐ |
| Request body | ⭐⭐⭐⭐⭐ |
| Headers | ⭐⭐⭐⭐⭐ |
| JSON | ⭐⭐⭐⭐⭐ |
| `response.json()` | ⭐⭐⭐⭐⭐ |
| `async/await` | ⭐⭐⭐⭐⭐ |
| HTTP status codes | ⭐⭐⭐⭐⭐ |
| URL parameters | ⭐⭐⭐⭐⭐ |
| FormData | ⭐⭐⭐⭐ |
| Authorization header | ⭐⭐⭐⭐⭐ |
| Cookies recognition | ⭐⭐⭐⭐⭐ |
| CORS recognition | ⭐⭐⭐⭐ |
| Same-Origin Policy | ⭐⭐⭐⭐ |
| XMLHttpRequest | ⭐⭐⭐ |
| Advanced Promises | ⭐⭐ |
| Axios internals | ⭐⭐ |

---

# 76. Part 6 Completion Checklist

You should now understand:

- [ ] What an API is
- [ ] What an API endpoint is
- [ ] What `fetch()` does
- [ ] Why `fetch()` is asynchronous
- [ ] Promise concept
- [ ] `.then()`
- [ ] `.catch()`
- [ ] `async`
- [ ] `await`
- [ ] GET requests
- [ ] POST requests
- [ ] Request headers
- [ ] Request body
- [ ] `Content-Type`
- [ ] JSON
- [ ] `JSON.stringify()`
- [ ] `JSON.parse()`
- [ ] `response.json()`
- [ ] `response.status`
- [ ] `response.ok`
- [ ] URL parameters
- [ ] Path parameters
- [ ] `URLSearchParams`
- [ ] FormData
- [ ] Authorization header
- [ ] Cookies recognition
- [ ] CORS recognition
- [ ] Same-Origin Policy concept
- [ ] API response handling
- [ ] API response → DOM flow
- [ ] JavaScript → HTTP → API flow
- [ ] How Burp Suite fits into this flow
- [ ] Why frontend authorization is not enough
- [ ] Why client-side data is not automatically secret

---

# 77. Final Mental Model

This is the most important model from Part 6:

```text
                    BROWSER
                       │
                       │
                  JavaScript
                       │
                       ▼
                    fetch()
                       │
                       ▼
                HTTP REQUEST
              ┌──────────────┐
              │ Method       │
              │ URL          │
              │ Headers      │
              │ Cookies      │
              │ Body         │
              └──────────────┘
                       │
                       ▼
                     SERVER
                       │
              ┌────────┴────────┐
              │                 │
       Authentication      Authorization
              │                 │
              └────────┬────────┘
                       ▼
                 Application
                       │
                       ▼
                    Database
                       │
                       ▼
                HTTP RESPONSE
              ┌──────────────┐
              │ Status       │
              │ Headers      │
              │ JSON / Data  │
              └──────────────┘
                       │
                       ▼
                response.json()
                       │
                       ▼
                 JavaScript
                       │
                       ▼
                     DOM
                       │
                       ▼
                     USER
```

And for cybersecurity:

```text
USER INPUT
    ↓
JavaScript
    ↓
fetch()
    ↓
HTTP REQUEST
    ↓
SERVER
    ↓
AUTHENTICATION
    ↓
AUTHORIZATION
    ↓
BUSINESS LOGIC
    ↓
DATABASE
    ↓
HTTP RESPONSE
    ↓
JavaScript
    ↓
DOM
```

This is the bridge between **learning JavaScript** and **actually understanding web application security**.

---

# 78. What You Should Be Able to Read Now

If you see:

```javascript
const username =
    document.getElementById("username").value;

const response =
    await fetch("/api/login", {

        method: "POST",

        headers: {
            "Content-Type": "application/json"
        },

        body: JSON.stringify({
            username: username
        })
    });

const data =
    await response.json();
```

You should be able to explain:

```text
1. Read user input
        ↓
2. Create HTTP request
        ↓
3. Endpoint = /api/login
        ↓
4. Method = POST
        ↓
5. Content-Type = JSON
        ↓
6. Create JSON request body
        ↓
7. Send request
        ↓
8. Wait for response
        ↓
9. Convert response to JavaScript data
```

And you should immediately recognize:

```text
JavaScript
   ↓
HTTP
   ↓
API
   ↓
Server
```

That is the foundation you need before going deeper into **Burp Suite and API/web pentesting**.

---

# Next Part

**Part 7 — Browser Storage, Cookies & Web Security Concepts**

You will connect JavaScript with:

```text
Cookies
Sessions
localStorage
sessionStorage
Authentication
Tokens
JWT recognition
Same-Origin Policy
CORS
CSRF concepts
Client-side storage
Sensitive data exposure
```

This will be another **high-priority cybersecurity part** because authentication and session handling are central to web application security.