# PortSwigger Web Security Academy — Essential Skills & HTTP Basics

## 1. Learning Objectives

By the end of this note, you should be able to:

- Understand how a web application communicates over HTTP.
    
- Read basic HTTP requests and responses.
    
- Identify methods, headers, parameters, cookies, and status codes.
    
- Use browser Developer Tools and Burp Suite to inspect traffic.
    
- Recognize how HTTP behavior connects to web security testing.
    

## 2. What Is PortSwigger Web Security Academy?

PortSwigger Web Security Academy is a free online platform for learning web application security through explanations and interactive labs.

Official website: [https://portswigger.net/web-security](https://portswigger.net/web-security)

Use the labs as your authorized practice environment. Follow each lab's instructions and stay within its scope.

## 3. Understand the Request–Response Cycle

When you open a page, the browser sends requests to a server. The server processes them and returns responses.

```
Browser
   |
   | HTTP Request
   v
Web Server / Application
   |
   | Process request
   | Check authentication and permissions
   | Read or update data if needed
   v
HTTP Response
   |
   v
Browser displays the result
```

A web application may also call APIs, access a database, or communicate with other services.

**Security principle:** The server must validate untrusted input and enforce access permissions. Hiding a button in the browser does not prevent a user from sending a request directly.

## 4. Read an HTTP Request

Example:

```
GET /products?id=12 HTTP/1.1
Host: example.test
Accept: text/html
User-Agent: ExampleBrowser/1.0
Cookie: session=REDACTED
```

|Component|Meaning|
|---|---|
|`GET`|HTTP method|
|`/products?id=12`|Request target|
|`HTTP/1.1`|HTTP version|
|`Host`|Target host|
|`Accept`|Response formats the client can accept|
|`User-Agent`|Client identification string|
|`Cookie`|Cookies sent with the request|

The example uses a placeholder host and a redacted cookie.

### Important HTTP methods

|Method|Typical purpose|
|---|---|
|`GET`|Retrieve information|
|`POST`|Submit data or trigger an operation|
|`PUT`|Replace a resource|
|`PATCH`|Partially update a resource|
|`DELETE`|Request deletion of a resource|
|`OPTIONS`|Discover supported communication options|

The method alone does not guarantee what an application actually does. Inspect the behavior.

## 5. Understand Parameters

Parameters carry information used by the application.

### Query parameters

```
GET /products?id=12&category=books HTTP/1.1
Host: example.test
```

Here, `id` and `category` are query parameters.

### Path parameters

```
GET /users/42 HTTP/1.1
Host: example.test
```

The value `42` is part of the path and might identify a user resource.

### Body parameters

A form submission might contain:

```
POST /login HTTP/1.1
Host: example.test
Content-Type: application/x-www-form-urlencoded

username=alice&password=REDACTED
```

The request body carries form data.

**Security connection:** Parameters are places to investigate input validation and authorization. Changing an identifier is not automatically a vulnerability; the server must be checked to determine whether access is properly enforced.

## 6. Read an HTTP Response

Example:

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"message":"Request completed"}
```

|Component|Meaning|
|---|---|
|`200 OK`|Status code|
|`Content-Type`|Format of the response body|
|`Cache-Control`|Caching instructions|
|JSON body|Data returned by the server|

### Status code families

|Range|Meaning|
|---|---|
|`1xx`|Informational|
|`2xx`|Successful|
|`3xx`|Redirection|
|`4xx`|Client-side request or access problem|
|`5xx`|Server-side error|

Common codes include:

- `200 OK` — request succeeded.
    
- `201 Created` — resource created.
    
- `302 Found` — redirect.
    
- `400 Bad Request` — request rejected as invalid.
    
- `401 Unauthorized` — authentication is required or has failed.
    
- `403 Forbidden` — request is not permitted.
    
- `404 Not Found` — resource not found or intentionally concealed.
    
- `500 Internal Server Error` — unexpected server-side error.
    

Do not infer a vulnerability from a status code alone. Consider the response body, application state, and expected behavior.

## 7. Headers Worth Recognizing

|Header|Why it matters|
|---|---|
|`Authorization`|May carry authentication credentials or a token|
|`Cookie`|Sends applicable cookies to the server|
|`Set-Cookie`|Server instructs the browser to set a cookie|
|`Content-Type`|Describes the body format|
|`Location`|Often specifies a redirect destination|
|`Cache-Control`|Controls caching behavior|
|`Content-Security-Policy`|Helps restrict browser resource behavior|
|`Strict-Transport-Security`|Instructs browsers to use HTTPS for future requests|
|`Access-Control-Allow-Origin`|Participates in CORS policy|
|`X-Content-Type-Options`|Can prevent MIME-type sniffing when set to `nosniff`|

Headers provide clues about the application's security configuration, but their presence or absence must be evaluated in context.

## 8. HTTPS vs HTTP

- **HTTP** carries application messages without transport encryption by itself.
    
- **HTTPS** protects the connection using TLS, providing confidentiality and integrity and authenticating the server when certificate validation succeeds.
    

HTTPS does not automatically prevent SQL Injection, XSS, broken access control, or insecure business logic.

Never share live session cookies or access tokens. Treat them like credentials.

## 9. Practical Exercise — Browser Developer Tools

Use a site or application you own, or an authorized training lab.

1. Open the page in your browser.
    
2. Open Developer Tools.
    
3. Select the **Network** tab.
    
4. Reload the page.
    
5. Select one request.
    
6. Inspect its method, URL, request headers, status, response headers, and response body.
    
7. Identify whether it loads HTML, JavaScript, CSS, an image, or JSON.
    
8. Record one observation in your notes.
    

### Questions to answer

- Which request loads the main HTML page?
    
- Which request loads a JavaScript file?
    
- Can you identify an API response?
    
- Which requests send cookies?
    
- What status code does each request return?
    

## 10. Practical Exercise — Burp Suite

In an authorized lab:

1. Start Burp Suite.
    
2. Configure your dedicated testing browser according to the official setup instructions.
    
3. Open the lab.
    
4. Visit a page or perform a normal action.
    
5. Find the request in **Proxy → HTTP history**.
    
6. Inspect its method, path, parameters, and response.
    
7. Send a suitable request to **Repeater**.
    
8. Resend the original request unchanged and confirm you understand the baseline response.
    

Official setup guide: [https://portswigger.net/burp/documentation/desktop/getting-started](https://portswigger.net/burp/documentation/desktop/getting-started)

At this stage, focus on reading traffic. Do not worry about complex payloads yet.

## 11. Common Mistakes

- Assuming every `4xx` or `5xx` response is a vulnerability.
    
- Treating Base64 encoding as encryption.
    
- Assuming HTTPS makes an application secure.
    
- Confusing authentication with authorization.
    
- Forgetting that request parameters are often controlled by the client.
    
- Changing several request fields at once and losing track of what caused the result.
    
- Sharing session cookies, tokens, or credentials in screenshots.
    

## 12. Completion Checklist

- I can explain the request–response cycle.
    
- I can identify the method, path, headers, and body.
    
- I can distinguish query, path, and body parameters.
    
- I can recognize common HTTP status codes.
    
- I can inspect a response in browser Developer Tools.
    
- I can locate a request in Burp HTTP history.
    
- I can resend a request using Repeater.
    
- I understand that HTTPS protects transport but does not fix application vulnerabilities.
    

## What Comes Next?

**Next topic: SQL Injection — Beginner PortSwigger Labs.**

You already have SQL and database fundamentals notes. The next step is to apply that knowledge in controlled labs, understand how unsafe query construction creates SQL Injection, and learn how parameterized queries prevent it.