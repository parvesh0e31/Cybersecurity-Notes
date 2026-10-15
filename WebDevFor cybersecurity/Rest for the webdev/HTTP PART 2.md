# HTTP & HTTPS for Cybersecurity — Part 2: Request/Response Analysis

## 1. Goal of This Note

After completing this note, you should be able to:

- Read HTTP requests and responses.
    
- Understand URLs, parameters, headers, and request bodies.
    
- Interpret status codes and redirects.
    
- Inspect web traffic using browser DevTools.
    
- Recognize information that may be relevant during web penetration testing.
    

---

## 2. The Basic Communication Flow

When you open a website, the browser communicates with a web server using HTTP or HTTPS.

```
User opens a website
        ↓
Browser prepares an HTTP request
        ↓
Request travels to the server
        ↓
Server processes the request
        ↓
Server returns an HTTP response
        ↓
Browser displays the result
```

Example:

```
GET /products?id=10 HTTP/1.1
Host: example.com
Accept: text/html
```

The server might respond:

```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 120

<html>
  <body>
    <h1>Product 10</h1>
  </body>
</html>
```

**Security perspective:** The request shows what the client asks for. The response shows what the server returns. Both can provide useful evidence during testing.

---

## 3. Anatomy of an HTTP Request

An HTTP request commonly contains four parts:

1. Request line
    
2. Request headers
    
3. Blank line
    
4. Optional request body
    

Example:

```
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Accept: text/html

username=student&password=example123
```

### Request line

```
POST /login HTTP/1.1
```

|Part|Meaning|
|---|---|
|`POST`|HTTP method|
|`/login`|Request path|
|`HTTP/1.1`|HTTP version|

### Request headers

```
Host: example.com
Content-Type: application/x-www-form-urlencoded
Accept: text/html
```

These provide additional information about the request, such as its destination and the expected data format.

### Blank line

Separates the headers from the body.

### Request body

```
username=student&password=example123
```

This example contains form data. The body format depends on the application and its `Content-Type` header.

**Important:** Real requests may contain cookies, tokens, personal information, or other secrets. Do not share raw requests publicly without removing sensitive data.

---

## 4. Anatomy of an HTTP Response

An HTTP response commonly contains:

1. Status line
    
2. Response headers
    
3. Blank line
    
4. Optional response body
    

Example:

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "message": "Login successful"
}
```

### Status line

```
HTTP/1.1 200 OK
```

- `HTTP/1.1`: protocol version
    
- `200`: status code
    
- `OK`: reason phrase
    

### Response headers

```
Content-Type: application/json
Cache-Control: no-store
```

These describe the response and may influence how the browser processes or caches it.

### Response body

```
{
  "message": "Login successful"
}
```

The body contains the actual returned data. It may be HTML, JSON, an image, a file, or another format.

**Pentester's question:** Does the response contain only the information the current user is authorized to receive?

---

## 5. URL Components

Consider this URL:

```
https://example.com:443/products/10?category=books&sort=price#details
```

|Component|Value|Purpose|
|---|---|---|
|Scheme|`https`|Communication scheme|
|Host|`example.com`|Server hostname|
|Port|`443`|Network port|
|Path|`/products/10`|Identifies a resource or route|
|Query string|`category=books&sort=price`|Additional parameters|
|Fragment|`details`|Identifies a location within a resource|

### Important distinction: fragment

The fragment begins with `#`.

```
/products/10#details
```

The browser generally does not send the fragment to the server as part of the HTTP request target.

However, JavaScript running in the browser can read it using:

```
window.location.hash
```

This matters when investigating client-side JavaScript and potential DOM-based vulnerabilities.

---

## 6. Parameters: Where Application Data Appears

A parameter is a value supplied to an application. Parameters can appear in different locations.

### A. Query parameters

```
GET /products?id=10 HTTP/1.1
Host: example.com
```

Here, `id=10` is a query parameter.

Another example:

```
/search?q=python&page=2
```

Parameters:

- `q` = `python`
    
- `page` = `2`
    

### B. Path parameters

```
GET /users/42 HTTP/1.1
Host: example.com
```

The value `42` appears in the path and may identify a user resource.

Applications sometimes use routes such as:

```
/users/42
/orders/105
/documents/900
```

**Security relevance:** Check whether the server verifies that the current user is authorized to access the requested resource. Changing an identifier is not automatically a vulnerability; the server's authorization behavior determines whether access is improperly granted.

### C. Form body parameters

```
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=alex&password=example123
```

The values are sent in the request body instead of the URL query string.

### D. JSON body parameters

```
POST /api/profile HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "displayName": "Alex",
  "city": "Jaipur"
}
```

Here, the request body is JSON.

### E. File upload parameters

A browser may use `multipart/form-data` to send a file and related fields.

```
POST /upload HTTP/1.1
Host: example.com
Content-Type: multipart/form-data; boundary=exampleBoundary
```

The body contains multipart sections separated by boundary markers.

### Comparison

|Parameter location|Typical use|
|---|---|
|Query string|Search, filters, pagination|
|URL path|Resource identifiers and routes|
|URL-encoded body|Traditional HTML forms|
|JSON body|API requests|
|Multipart body|File uploads and form fields|

**Remember:** Sensitive information should not be placed in URLs unnecessarily. URLs may be stored in browser history, logs, analytics, and referrer information.

---

## 7. Important Request Headers

A header consists of a name and a value.

```
Accept: application/json
```

The header name is `Accept`; its value is `application/json`.

|Header|Meaning|
|---|---|
|`Host`|Identifies the target host in HTTP/1.1|
|`User-Agent`|Describes the client software|
|`Accept`|Indicates acceptable response formats|
|`Content-Type`|Describes the request body's media type|
|`Authorization`|Carries authentication credentials or tokens|
|`Cookie`|Sends applicable stored cookies|
|`Origin`|Indicates the origin associated with a request|
|`Referer`|May identify the page that initiated a request|
|`Accept-Language`|Indicates preferred response languages|
|`Cache-Control`|Expresses caching directives|

### Content-Type vs Accept

These are easy to confuse.

```
Content-Type: application/json
Accept: text/html
```

- `Content-Type`: The format of the data being sent in the body.
    
- `Accept`: The response formats the client can accept.
    

The exact behavior depends on the request and application.

### Authorization

Example:

```
Authorization: Bearer REDACTED_TOKEN
```

A bearer token can grant access to resources. Anyone who obtains a usable token may be able to act as its holder, depending on the system.

Security checks:

- Are tokens exposed in URLs or logs?
    
- Does the server validate the token?
    
- Are permissions checked for each protected resource?
    
- Are tokens handled and stored safely?
    

Never publish a real token in notes or screenshots.

### Cookie

Example:

```
Cookie: session=REDACTED_VALUE
```

A cookie may contain a session identifier or other application data.

A cookie's presence does not prove that authentication or authorization is implemented correctly. We will study cookies and sessions in the next topic.

### Origin and Referer

These headers can help a server understand the context of a request. They are relevant to CORS and some CSRF defenses.

**Important:** `Origin` and `Referer` should not be treated as substitutes for proper authentication and authorization.

---

## 8. Important Response Headers

Response headers provide information about returned content and browser behavior.

|Header|Purpose|
|---|---|
|`Content-Type`|Describes the response body's format|
|`Content-Length`|Indicates the body length when provided|
|`Location`|Specifies a redirect destination or another location|
|`Set-Cookie`|Asks the browser to store or update a cookie|
|`Cache-Control`|Defines caching directives|
|`Content-Security-Policy`|Restricts certain browser resource-loading and execution behaviors|
|`Strict-Transport-Security`|Instructs supporting browsers to use HTTPS for the host for a specified period|
|`X-Content-Type-Options`|Commonly set to `nosniff` to prevent MIME-type sniffing in supported contexts|
|`Referrer-Policy`|Controls referrer information sent by the browser|
|`X-Frame-Options`|Provides framing restrictions in supporting browsers|
|`Access-Control-Allow-Origin`|Indicates which origin may access a response through CORS|

Not every response contains every header.

### Example: Set-Cookie

```
Set-Cookie: session=REDACTED; Secure; HttpOnly; SameSite=Lax
```

This asks the browser to store a cookie with attributes.

- `Secure`: Restricts cookie transmission to secure connections.
    
- `HttpOnly`: Prevents ordinary JavaScript access through `document.cookie`.
    
- `SameSite=Lax`: Restricts some cross-site cookie sending contexts.
    

These attributes have different purposes. `HttpOnly`, for example, does not prevent every kind of XSS or make a session immune to misuse.

We will examine these concepts in the Cookies & Sessions notes.

### Example: Content-Security-Policy

```
Content-Security-Policy: default-src 'self'
```

A Content Security Policy (CSP) can restrict where certain resources load from and which scripts can execute.

CSP is a useful defense-in-depth mechanism, but it does not replace safe application coding.

### Example: Cache-Control

```
Cache-Control: no-store
```

This instructs caches not to store the response under the directive's rules. It is useful for certain sensitive responses, though the full caching behavior depends on the context.

---

## 9. HTTP Status Codes

Status codes indicate the general result of a request.

### 2xx — Success

|Code|Meaning|
|---|---|
|`200 OK`|Request succeeded|
|`201 Created`|A resource was created|
|`204 No Content`|Request succeeded without response content|

### 3xx — Redirection

|Code|Meaning|
|---|---|
|`301`|Permanent redirect|
|`302`|Temporary redirect|
|`303`|Redirect that generally leads to retrieval using GET|
|`304`|Cached representation may be reused|
|`307`|Temporary redirect that preserves the method|
|`308`|Permanent redirect that preserves the method|

### 4xx — Client-side request problem

|Code|Meaning|
|---|---|
|`400`|Bad Request|
|`401`|Authentication is required or has failed|
|`403`|Request is understood but refused|
|`404`|Resource not found, or the server chooses not to reveal it|
|`405`|Method not allowed for the resource|
|`429`|Too many requests or rate limit reached|

A `401` does not always mean the user simply forgot to log in. Read the response and application behavior.

A `403` does not automatically prove that a resource is properly protected. Additional authorized testing may be needed.

### 5xx — Server-side failure

|Code|Meaning|
|---|---|
|`500`|Internal Server Error|
|`502`|Bad Gateway|
|`503`|Service Unavailable|
|`504`|Gateway Timeout|

A `500` response may reveal useful debugging information, but it does not automatically indicate a security vulnerability.

**Pentesting rule:** A status code is evidence, not a complete security conclusion. Examine the response body and the application's behavior as well.

---

## 10. Redirects and the Location Header

Example response:

```
HTTP/1.1 302 Found
Location: /login
```

The browser may navigate to `/login` after receiving this response.

### Why redirects matter

During authorized testing, redirects can help you understand:

- Login flows
    
- Logout behavior
    
- Resource navigation
    
- Canonical URLs
    
- Authentication-required pages
    

### Method behavior

- `303` generally directs the client to retrieve the destination using GET.
    
- `307` and `308` preserve the original method and body.
    
- `301` and `302` have historical browser behavior where POST requests may be changed to GET.
    

Do not assume every redirect behaves identically. Inspect the actual sequence in DevTools.

### Practice

Open a website that redirects from one URL to another.

Inspect:

1. The original request.
    
2. Its status code.
    
3. The `Location` response header.
    
4. The subsequent request.
    
5. The final response.
    

---

## 11. HTTP vs HTTPS During Inspection

HTTP describes application-level communication. HTTPS protects HTTP communication using TLS.

With HTTPS, network observers generally cannot read the encrypted HTTP headers and body merely by passively capturing traffic. However, the browser, server, and authorized inspection tools operating at the endpoints may be able to access that information.

### What HTTPS does not guarantee

HTTPS alone does not guarantee:

- Correct authorization.
    
- Safe handling of user input.
    
- Protection against SQL injection.
    
- Protection against XSS.
    
- Correct session management.
    
- That a website is trustworthy.
    

### Important concept

```
Encryption protects communication in transit.
Application security protects how the application handles data and actions.
```

Both matter.

---

## 12. HTTP Versions — Recognition Only

You do not need to master protocol internals yet.

|Version|Basic idea|
|---|---|
|HTTP/1.1|Text-based message format commonly seen in tutorials and examples|
|HTTP/2|Adds binary framing and supports multiplexed streams|
|HTTP/3|Uses QUIC, which runs over UDP, instead of TCP|

The examples in these notes use HTTP/1.1 because they are easy to read.

Modern browsers may use HTTP/2 or HTTP/3 even though DevTools presents a familiar request-and-response view.

For now, focus on methods, paths, headers, bodies, status codes, and application behavior.

---

## 13. Practical Lab: Inspect HTTP Traffic in Browser DevTools

Use a website you own, a local practice application, or a site you are authorized to inspect.

### Step 1: Open DevTools

In Chrome or Chromium-based browsers:

1. Open the website.
    
2. Right-click and choose **Inspect**.
    
3. Select the **Network** tab.
    
4. Reload the page.
    

### Step 2: Understand the Network table

Look for these columns:

- **Name:** Resource or request name.
    
- **Status:** HTTP status code.
    
- **Type:** Document, script, stylesheet, fetch, XHR, image, and so on.
    
- **Initiator:** What caused the request.
    
- **Time:** How long the request took.
    

### Step 3: Select a request

Inspect the available sections:

- **Headers:** Request URL, method, status, request headers, response headers.
    
- **Payload:** Query parameters and request body, when applicable.
    
- **Preview:** A formatted view of the response.
    
- **Response:** The returned response content.
    
- **Initiator:** The code or resource that initiated the request.
    
- **Timing:** Breakdown of request timing.
    

The exact labels and layout can vary by browser.

### Step 4: Compare two requests

Compare a normal page navigation with a JavaScript `fetch` or XHR request.

Ask yourself:

1. Which HTTP method is used?
    
2. What is the path?
    
3. Are there query parameters?
    
4. Is there a request body?
    
5. What is the Content-Type?
    
6. What status code was returned?
    
7. What response format was used?
    
8. Was there a redirect?
    
9. Which request headers are relevant?
    
10. What information did the server return?
    

### Step 5: Create an example for your notes

Use this template:

```
Request:
Method:
Path:
Query parameters:
Request Content-Type:
Request body format:
Relevant request headers:

Response:
Status code:
Response Content-Type:
Relevant response headers:
Response body summary:

Observations:
Questions:
```

Do not record real passwords, session cookies, API keys, or bearer tokens in your notes.

---

## 14. Security Analyst's Mental Model

Whenever you inspect a request, think through this sequence:

```
1. What resource is being requested?
              ↓
2. Which parameters control the request?
              ↓
3. What data does the client send?
              ↓
4. How does the server respond?
              ↓
5. Is the returned data appropriate?
              ↓
6. Is access controlled by the server?
              ↓
7. What evidence supports my conclusion?
```

For example, suppose a request returns account information:

```
GET /api/users/42 HTTP/1.1
Host: example.com
```

Do not conclude that changing `42` will expose another user's data just because the identifier appears in the URL.

Instead, in an authorized lab, determine whether the server checks the authenticated user's permission to access that resource. If it does not, the issue may be an authorization vulnerability such as IDOR.

---

## 15. Common Mistakes

- Thinking that every `200 OK` response is safe.
    
- Thinking that a `403` proves authorization is correct.
    
- Confusing query parameters with request-body parameters.
    
- Confusing `Content-Type` with `Accept`.
    
- Assuming HTTPS hides data from the browser itself.
    
- Assuming that a parameter appearing in a request automatically creates a vulnerability.
    
- Treating `Origin` or `Referer` as reliable authentication.
    
- Assuming every redirect changes POST to GET.
    
- Publishing raw requests that contain secrets.
    
- Confusing evidence of suspicious behavior with proof of an exploitable vulnerability.
    

---

## 16. Quick Revision

|Term|Remember|
|---|---|
|Request|Message sent by the client|
|Response|Message returned by the server|
|Header|Metadata describing the request or response|
|Body|Optional message content|
|Query parameter|Value in the URL query string|
|Path parameter|Value embedded in the URL path|
|JSON|Common structured data format|
|`Content-Type`|Format of the message body|
|`Accept`|Preferred response formats|
|`Location`|Redirect or resource-location information|
|`Set-Cookie`|Server instruction to store or update a cookie|
|`401`|Authentication-related response|
|`403`|Access refused|
|`404`|Resource not found or not disclosed|
|HTTPS|HTTP protected by TLS in transit|

---

## 17. Completion Checklist

- I can read the request line and identify its method and path.
    
- I can distinguish request headers from response headers.
    
- I understand query, path, and body parameters.
    
- I can recognize URL-encoded, JSON, and multipart request bodies.
    
- I understand common status codes and redirects.
    
- I can explain `Content-Type` versus `Accept`.
    
- I can inspect requests and responses in DevTools.
    
- I understand what HTTPS protects and what it does not.
    
- I can explain why a request or status code alone does not prove a vulnerability.
    

## 18. What Comes Next?

**Next topic: Cookies & Sessions for Cybersecurity**

You will learn:

1. What cookies are and how browsers store them.
    
2. How sessions work.
    
3. The difference between cookies, session IDs, and authentication tokens.
    
4. Cookie attributes: `Secure`, `HttpOnly`, and `SameSite`.
    
5. How login sessions are maintained.
    
6. Session expiration and logout behavior.
    
7. Session security mistakes and how to recognize them in authorized labs.
    

**Final mental model:** HTTP tells you how the browser and server communicate. Reading the requests and responses helps you understand the application's behavior before you investigate its security.