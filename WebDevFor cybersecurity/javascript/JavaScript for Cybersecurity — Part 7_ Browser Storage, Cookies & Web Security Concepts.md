# JavaScript for Cybersecurity — Part 7

> [!info] Goal
> Understand how browsers store data, how cookies and sessions work, how authentication state is maintained, and how browser security mechanisms such as the Same-Origin Policy, CORS, and CSRF relate to web security.

---

# 1. What We Are Learning in Part 7

In Part 6, you learned:

```text
JavaScript
   ↓
fetch()
   ↓
HTTP request
   ↓
API
   ↓
HTTP response
   ↓
JSON
   ↓
JavaScript
   ↓
DOM
```

Now we need to understand:

```text
Where does the browser store information?
How does a website remember that you are logged in?
Where are session identifiers stored?
Can JavaScript access them?
What prevents one website from accessing another website's data?
How do cookies affect authentication?
What are localStorage and sessionStorage?
What are tokens and JWTs?
```

These concepts are extremely important for:

```text
Authentication
Sessions
XSS
CSRF
CORS
Session security
Token security
Web pentesting
Burp Suite
```

---

# 2. Browser Storage

A browser can store different types of data.

Important mechanisms:

```text
Cookies
localStorage
sessionStorage
IndexedDB
Cache
```

For now, focus mainly on:

```text
Cookies
localStorage
sessionStorage
```

---

# 3. Why Browser Storage Matters in Cybersecurity

Suppose you log into:

```text
https://example.com
```

The website needs some way to remember:

> "This browser has already authenticated."

One common approach is:

```text
Login
  ↓
Server authenticates user
  ↓
Server creates session
  ↓
Browser receives session identifier
  ↓
Browser sends it with future requests
  ↓
Server recognizes the session
```

This is where cookies and tokens become important.

---

# 4. Cookies

A cookie is a small piece of data associated with a website.

Example conceptually:

```text
session_id=abc123
```

The browser stores it and can automatically send it with requests that match the cookie's scope.

Cookies are commonly used for:

```text
Session management
Authentication
Preferences
Tracking
Application state
```

---

# 5. Simple Cookie Flow

Imagine a login request:

```text
Browser
   ↓
POST /login
   ↓
Server
   ↓
Authentication successful
   ↓
Set-Cookie: session=abc123
   ↓
Browser stores cookie
```

Later:

```text
Browser
   ↓
GET /profile
Cookie: session=abc123
   ↓
Server
   ↓
Identifies session
   ↓
Returns profile
```

Mental model:

```text
Cookie
   ↓
Carries information associated with the browser
   ↓
Server uses it to maintain state
```

---

# 6. Cookies Are Not Automatically Secure

A cookie can contain sensitive information.

For example:

```text
session_id=abc123
```

If an attacker obtains a valid authentication cookie, it may potentially allow them to act as that user, depending on the application's session design.

Therefore cookie security is extremely important.

---

# 7. Important Cookie Attributes ⭐⭐⭐⭐⭐

When studying cookies, pay attention to:

```text
Secure
HttpOnly
SameSite
Domain
Path
Expires
Max-Age
```

These attributes control how and where cookies are used.

---

# 8. `Secure`

Example:

```text
Set-Cookie: session=abc123; Secure
```

The `Secure` attribute tells the browser to send the cookie only over secure HTTPS connections.

Mental model:

```text
Secure
   ↓
Cookie should travel only over HTTPS
```

> [!important]
> `Secure` does not mean the cookie is encrypted while sitting inside the browser. It controls transmission over the network.

---

# 9. `HttpOnly`

Example:

```text
Set-Cookie: session=abc123; HttpOnly
```

`HttpOnly` prevents normal JavaScript access to that cookie through:

```javascript
document.cookie
```

Mental model:

```text
HttpOnly
   ↓
JavaScript cannot normally read the cookie
```

This is particularly important for reducing some forms of client-side cookie theft through JavaScript.

> [!warning]
> `HttpOnly` does not make an application immune to XSS. XSS can still potentially perform actions as the logged-in user because the browser may automatically send the cookie with requests.

---

# 10. `SameSite`

Example:

```text
SameSite=Strict
```

or:

```text
SameSite=Lax
```

or:

```text
SameSite=None; Secure
```

`SameSite` controls when cookies are sent in cross-site situations.

This is particularly relevant to:

```text
CSRF
Cross-site requests
Authentication cookies
```

---

# 11. SameSite Values

## Strict

```text
SameSite=Strict
```

Provides stronger restrictions on cross-site cookie sending.

Conceptually:

```text
Cross-site request
      ↓
Cookie usually not sent
```

---

## Lax

```text
SameSite=Lax
```

Provides a less restrictive policy than Strict.

It is commonly used as a practical default in modern applications.

---

## None

```text
SameSite=None; Secure
```

Allows the cookie to be used in cross-site contexts, subject to browser rules.

`Secure` is required when using `SameSite=None`.

---

# 12. `Domain`

Example:

```text
Domain=example.com
```

This controls which domain can receive the cookie.

Domain scope matters because cookies can potentially be available to multiple hosts depending on their configuration.

---

# 13. `Path`

Example:

```text
Path=/admin
```

This limits the paths for which the cookie is sent.

Example:

```text
Path=/admin
```

The cookie is intended for requests under:

```text
/admin
```

---

# 14. `Expires`

Example:

```text
Expires=Wed, 21 Oct 2026 07:28:00 GMT
```

This specifies when the cookie should expire.

---

# 15. `Max-Age`

Example:

```text
Max-Age=3600
```

This specifies how long the cookie should remain valid, measured in seconds.

---

# 16. Session Cookies vs Persistent Cookies

### Session cookie

Usually exists for the browser session and does not have a persistent expiration time.

### Persistent cookie

Has an expiration time.

Conceptually:

```text
Session cookie
→ temporary

Persistent cookie
→ stored until expiration/removal
```

---

# 17. `document.cookie`

JavaScript can read cookies that are accessible to JavaScript.

Example:

```javascript
console.log(document.cookie);
```

You may see something like:

```text
theme=dark; language=en
```

But an `HttpOnly` cookie will not normally appear here.

---

# 18. Why `document.cookie` Matters

As a cybersecurity student, you should recognize:

```javascript
document.cookie
```

because it can appear in:

```text
JavaScript code
XSS research
Client-side applications
Tracking code
Authentication-related logic
```

If a sensitive cookie is accessible to JavaScript, the consequences of XSS can potentially be more serious.

---

# 19. localStorage

`localStorage` allows websites to store data in the browser.

Example:

```javascript
localStorage.setItem("theme", "dark");
```

Read it:

```javascript
localStorage.getItem("theme");
```

Remove it:

```javascript
localStorage.removeItem("theme");
```

Clear it:

```javascript
localStorage.clear();
```

---

# 20. Example localStorage

```javascript
localStorage.setItem("username", "admin");
```

Then:

```javascript
console.log(
    localStorage.getItem("username")
);
```

Output:

```text
admin
```

---

# 21. sessionStorage

`sessionStorage` works similarly.

Example:

```javascript
sessionStorage.setItem("username", "admin");
```

Read:

```javascript
sessionStorage.getItem("username");
```

Remove:

```javascript
sessionStorage.removeItem("username");
```

---

# 22. localStorage vs sessionStorage

The main difference:

```text
localStorage
→ persists across browser sessions

sessionStorage
→ associated with a browser tab/session
```

Simplified:

```text
localStorage
      ↓
Longer-lived browser storage

sessionStorage
      ↓
More temporary storage
```

---

# 23. Cookies vs localStorage vs sessionStorage

| Feature | Cookies | localStorage | sessionStorage |
|---|---|---|---|
| Automatically sent with matching HTTP requests | Yes | No | No |
| Accessible by JavaScript | Sometimes | Yes | Yes |
| Can be HttpOnly | Yes | No | No |
| Persistent | Can be | Yes | Usually temporary |
| Common authentication use | Yes | Sometimes | Sometimes |
| CSRF relevance | High | Different model | Different model |
| XSS relevance | High | High | High |

The most important difference:

```text
Cookie
→ browser can automatically send it

localStorage
→ JavaScript must read it and send it

sessionStorage
→ JavaScript must read it and send it
```

---

# 24. Security Comparison

Consider storing an authentication token.

### Cookie

```text
Cookie
   ↓
Browser automatically sends it
```

If configured properly:

```text
Secure
HttpOnly
SameSite
```

can provide useful security properties.

### localStorage

```text
localStorage
   ↓
JavaScript can access it
   ↓
JavaScript sends token
```

Therefore JavaScript-accessible authentication data can become especially important when studying XSS.

> [!important]
> There is no universal rule that "cookies are always secure" or "localStorage is always insecure." Security depends on the complete application architecture and controls.

---

# 25. Never Store Secrets Casually

Avoid treating browser storage as a secure vault.

Do not assume:

```text
localStorage = private
sessionStorage = private
hidden HTML = private
JavaScript variable = private
```

The browser is controlled by the user.

Mental model:

```text
Browser
   ↓
User-controlled environment
```

Therefore:

```text
Anything delivered to the client may potentially be inspected.
```

---

# 26. Authentication

Authentication answers:

> **Who are you?**

Examples:

```text
Username + password
Passkey
Multi-factor authentication
OAuth login
Certificate
```

---

# 27. Authorization

Authorization answers:

> **What are you allowed to do?**

Example:

```text
User A
→ Can view own profile

Admin
→ Can manage users
```

These are different concepts.

```text
Authentication
→ Identity

Authorization
→ Permissions
```

---

# 28. Important Security Example

Suppose:

```text
User logs in
   ↓
Authentication successful
```

That does NOT automatically mean:

```text
User can access /admin
```

The server must separately enforce authorization.

---

# 29. Sessions

A session allows the server to maintain state about a user.

Conceptually:

```text
Login
  ↓
Server creates session
  ↓
Session ID
  ↓
Browser stores session ID
  ↓
Browser sends session ID
  ↓
Server finds session
  ↓
User remains authenticated
```

---

# 30. Session ID

Example:

```text
session_id=abc123xyz
```

The value acts as a reference to a server-side session.

Conceptually:

```text
Browser
   ↓
session_id
   ↓
Server
   ↓
Session record
   ↓
User identity + session state
```

A secure application should generate unpredictable session identifiers.

---

# 31. Why Session IDs Are Sensitive

Imagine:

```text
session_id = VALID_SESSION
```

If someone obtains a valid session identifier, they may potentially be able to use it to access the associated account.

This is why session security matters.

Important concepts later include:

```text
Session fixation
Session hijacking
Session expiration
Session invalidation
Session rotation
Secure cookie configuration
```

---

# 32. Tokens

Modern applications may use tokens instead of traditional server-side session identifiers.

Conceptually:

```text
Login
  ↓
Server authenticates user
  ↓
Token issued
  ↓
Client stores token
  ↓
Client sends token with API requests
```

Example header:

```text
Authorization: Bearer <token>
```

---

# 33. JWT

You should recognize the term:

**JWT = JSON Web Token**

A JWT commonly has three parts:

```text
HEADER.PAYLOAD.SIGNATURE
```

Example structure:

```text
xxxxx.yyyyy.zzzzz
```

The three parts are:

```text
Header
Payload
Signature
```

---

# 34. JWT Header

Conceptually:

```json
{
    "alg": "RS256",
    "typ": "JWT"
}
```

The header describes information about the token, such as the signing algorithm.

---

# 35. JWT Payload

Conceptually:

```json
{
    "sub": "123",
    "role": "user"
}
```

The payload can contain claims.

Examples:

```text
sub
iss
aud
exp
iat
role
```

> [!warning]
> JWT payload data is commonly encoded, not automatically encrypted. Do not put sensitive secrets in a JWT payload assuming that encoding hides them.

---

# 36. JWT Signature

The signature helps the server verify that the token has not been modified and that it was produced by a trusted signing process.

Conceptually:

```text
Header
+
Payload
+
Secret/private key
      ↓
Signature
```

You do not need to learn JWT cryptography deeply at this stage.

For now, recognize:

```text
JWT
→ structured token
→ header + payload + signature
```

---

# 37. Authentication Flow

A simplified token-based flow:

```text
Browser
   ↓
POST /login
   ↓
Server
   ↓
Verify credentials
   ↓
Generate token
   ↓
Return token
   ↓
Browser stores token
   ↓
Browser sends token
   ↓
API
   ↓
Server verifies token
   ↓
Response
```

---

# 38. Cookie-Based vs Token-Based Authentication

### Cookie-based session

```text
Browser
   ↓
Cookie
   ↓
Server
   ↓
Session
```

### Token-based

```text
Browser
   ↓
Authorization header
   ↓
Token
   ↓
Server
```

Both architectures can be secure or insecure depending on implementation.

---

# 39. Browser Security

Now we need to understand an important browser security mechanism:

**Same-Origin Policy**

---

# 40. What Is an Origin?

An origin is based on:

```text
Scheme
Host
Port
```

Example:

```text
https://example.com:443
```

contains:

```text
Scheme → https
Host   → example.com
Port   → 443
```

---

# 41. Same-Origin Example

These are the same origin:

```text
https://example.com/page1
https://example.com/page2
```

because the:

```text
scheme
host
port
```

are the same.

---

# 42. Different Origin

These are different origins:

```text
https://example.com
https://api.example.com
```

because the hosts are different.

Also:

```text
http://example.com
https://example.com
```

are different origins because the schemes differ.

And:

```text
https://example.com:443
https://example.com:8443
```

have different ports.

---

# 43. Same-Origin Policy ⭐⭐⭐⭐⭐

The Same-Origin Policy is a major browser security mechanism.

It restricts how scripts from one origin can interact with resources from another origin.

Mental model:

```text
Website A
   ↓
Browser security boundary
   ↓
Website B
```

This helps prevent one malicious website from freely reading sensitive information belonging to another website.

---

# 44. Why Same-Origin Policy Matters

Imagine you are logged into:

```text
https://bank.example
```

Then you visit:

```text
https://evil.example
```

You do not want the second website to freely read private data from your banking website.

The browser therefore applies origin-based restrictions.

---

# 45. Same-Origin Policy Is Not "No Cross-Origin Requests"

This is important.

Browsers can make some cross-origin requests.

The important question is:

```text
Can the requesting page READ the response?
```

Browser security mechanisms determine what cross-origin access is allowed.

This leads directly to:

**CORS**

---

# 46. CORS

CORS stands for:

**Cross-Origin Resource Sharing**

It allows a server to tell the browser which cross-origin requests may access its responses.

Example response header:

```text
Access-Control-Allow-Origin: https://example.com
```

Conceptually:

```text
Website A
   ↓
Cross-origin request
   ↓
Server
   ↓
CORS policy
   ↓
Browser decides whether the response can be exposed
```

---

# 47. CORS Is a Browser Mechanism

A common beginner mistake is:

> "CORS is an authentication mechanism."

It is not.

CORS controls browser access to cross-origin resources.

It does not replace:

```text
Authentication
Authorization
Input validation
Access control
```

---

# 48. CORS and Credentials

Cookies and credentials can make cross-origin requests more sensitive.

For example, JavaScript may use:

```javascript
fetch("https://api.example.com/user", {
    credentials: "include"
});
```

This tells the browser to include credentials according to the browser's cookie and credential rules.

The server must have an appropriate CORS configuration for the response to be exposed to the requesting page.

---

# 49. CORS Security Mistakes

When studying CORS, recognize dangerous configurations such as:

```text
Overly broad allowed origins
Incorrect credential handling
Trusting arbitrary origins
Improper server-side validation of Origin
```

You do not need to memorize exploitation payloads yet.

Focus on understanding:

```text
Origin
   ↓
Request
   ↓
Server CORS headers
   ↓
Browser decision
```

---

# 50. CSRF

CSRF stands for:

**Cross-Site Request Forgery**

It occurs when an attacker causes a victim's browser to make an unwanted request to a website where the victim is authenticated.

Simplified:

```text
Victim logs into website
        ↓
Authentication cookie exists
        ↓
Victim visits another website
        ↓
Attacker-controlled page causes a request
        ↓
Browser may attach authentication credentials
        ↓
Target website receives request
```

The core problem is:

```text
The server receives a request that the victim's browser authenticated.
```

---

# 51. CSRF vs XSS

These are different vulnerabilities.

### XSS

```text
Attacker-controlled script
        ↓
Runs in victim's browser
```

### CSRF

```text
Attacker causes victim's browser
to send an unwanted authenticated request
```

Simple distinction:

```text
XSS
→ code execution in browser context

CSRF
→ unwanted authenticated action
```

They can also interact with each other in real applications.

---

# 52. Why Cookies Matter for CSRF

Cookies are often automatically attached to matching requests.

Therefore:

```text
Cookie-based authentication
        ↓
Browser automatically sends cookie
        ↓
CSRF becomes an important consideration
```

This is one reason `SameSite` cookie settings matter.

---

# 53. CSRF Tokens

One common defense is a CSRF token.

Conceptually:

```text
Server generates unpredictable token
        ↓
User receives form/page
        ↓
Request includes token
        ↓
Server verifies token
        ↓
Request accepted
```

The attacker should not be able to obtain the correct token from another origin.

---

# 54. SameSite and CSRF

Modern cookie protections can also help reduce CSRF risk.

Conceptually:

```text
SameSite cookie policy
        ↓
Controls cross-site cookie sending
        ↓
Can reduce some CSRF scenarios
```

But do not think:

```text
SameSite = complete CSRF solution
```

Security depends on the application's complete design.

---

# 55. XSS and Authentication Data

Consider:

```text
Authentication token
        ↓
localStorage
        ↓
JavaScript can access it
```

If an XSS vulnerability exists:

```text
XSS
 ↓
JavaScript execution
 ↓
Access to JavaScript-readable data
```

This is why browser storage becomes important when studying XSS.

---

# 56. HttpOnly and XSS

Suppose authentication uses:

```text
HttpOnly cookie
```

JavaScript cannot normally read the cookie using:

```javascript
document.cookie
```

This can reduce direct cookie theft through JavaScript.

However:

```text
XSS
 ↓
JavaScript executes as the website
 ↓
Can potentially make authenticated requests
```

Therefore:

> [!important]
> HttpOnly reduces one consequence of XSS; it does not eliminate the XSS vulnerability.

---

# 57. Sensitive Data Exposure in Browser Storage

Always inspect browser storage for:

```text
Passwords
Session IDs
Access tokens
Refresh tokens
Personal information
API keys
Internal IDs
Sensitive application data
```

You should ask:

```text
Why is this data stored here?
Can JavaScript access it?
How long does it remain?
Is it necessary?
Could XSS access it?
Is it transmitted securely?
```

---

# 58. DevTools Application Tab

Open Developer Tools:

```text
F12
```

Then look for:

```text
Application
```

Depending on your browser, you may find:

```text
Cookies
Local Storage
Session Storage
IndexedDB
Cache Storage
Service Workers
```

This is extremely useful for web security learning.

---

# 59. Inspecting Cookies

In DevTools:

```text
Application
   ↓
Storage
   ↓
Cookies
```

Look at attributes such as:

```text
Name
Value
Domain
Path
Expires
Secure
HttpOnly
SameSite
```

Do not modify real accounts or systems without authorization.

---

# 60. Inspecting localStorage

Go to:

```text
Application
   ↓
Local Storage
   ↓
Origin
```

You may see:

```text
Key
Value
```

Example:

```text
theme = dark
username = admin
```

---

# 61. Inspecting sessionStorage

Similarly:

```text
Application
   ↓
Session Storage
   ↓
Origin
```

You can inspect data associated with the current browser session.

---

# 62. Browser Storage Security Questions

When you find something in storage, ask:

```text
1. What is this data?

2. Why is it stored?

3. Is it sensitive?

4. Can JavaScript access it?

5. Is it authentication-related?

6. How long does it remain?

7. Is it sent to the server?

8. Could XSS access it?

9. Could another origin access it?

10. Is the server actually enforcing security?
```

This is a much better mindset than simply looking for "passwords."

---

# 63. JavaScript Access to Storage

### localStorage

```javascript
localStorage.getItem("token");
```

### sessionStorage

```javascript
sessionStorage.getItem("token");
```

### Cookies

```javascript
document.cookie;
```

Remember:

```text
document.cookie
```

does not expose `HttpOnly` cookies to JavaScript.

---

# 64. Storage and DevTools Network Tab

Storage and Network should be studied together.

For example:

```text
Application
   ↓
Find token/cookie
   ↓
Network
   ↓
Find request
   ↓
Inspect request headers
   ↓
See how authentication is sent
```

This connects directly to Burp Suite.

---

# 65. Authentication Request Example

Conceptually:

```text
GET /profile HTTP/1.1
Host: example.com
Cookie: session=abc123
```

Or token-based:

```text
GET /api/profile HTTP/1.1
Host: example.com
Authorization: Bearer TOKEN
```

Your goal is to understand:

```text
Where is authentication information?
How is it sent?
What does the server use?
```

---

# 66. Authentication vs Authorization in Burp

When inspecting an authorized application, ask:

### Authentication

```text
How does the server know who I am?
```

### Authorization

```text
How does the server decide what I can access?
```

This distinction becomes extremely important when you later study:

```text
IDOR
Broken Access Control
Privilege Escalation
```

---

# 67. Client-Side Authorization Is Not Enough

Imagine JavaScript contains:

```javascript
if (user.role === "admin") {
    showAdminPanel();
}
```

This only controls what the browser displays.

It does not prove that the user is actually authorized.

Correct security architecture:

```text
Browser
   ↓
Request
   ↓
Server
   ↓
Authentication
   ↓
Authorization
   ↓
Business logic
   ↓
Response
```

The server must enforce permissions.

---

# 68. Hidden UI Is Not Authorization

Suppose:

```javascript
adminPanel.style.display = "none";
```

This does not secure the admin functionality.

Similarly:

```html
<button disabled>
    Delete User
</button>
```

does not enforce authorization.

Remember:

```text
Hidden UI
≠
Protected functionality
```

---

# 69. Important Browser Security Concepts

At this stage, recognize these terms:

```text
Cookies
Sessions
Tokens
JWT
localStorage
sessionStorage
Same-Origin Policy
CORS
CSRF
XSS
HttpOnly
Secure
SameSite
Authentication
Authorization
```

You do not need to master every advanced detail yet.

---

# 70. Practical Exercise 1 — Storage Inspection

Create a local HTML page:

```html
<!DOCTYPE html>

<html>

<body>

    <h1>Storage Practice</h1>

    <script>

        localStorage.setItem("username", "student");

        sessionStorage.setItem("role", "user");

        console.log(
            localStorage.getItem("username")
        );

        console.log(
            sessionStorage.getItem("role")
        );

    </script>

</body>

</html>
```

Open DevTools:

```text
Application
   ↓
Local Storage
   ↓
Session Storage
```

Find:

```text
username
role
```

---

# 71. Practical Exercise 2 — Cookie Practice

You can create a basic cookie locally:

```javascript
document.cookie = "theme=dark";
```

Then:

```javascript
console.log(document.cookie);
```

Observe the cookie in:

```text
DevTools
   ↓
Application
   ↓
Cookies
```

Experiment with cookie attributes in a local/authorized environment.

---

# 72. Practical Exercise 3 — Compare Storage

Create:

```javascript
localStorage.setItem(
    "localData",
    "hello"
);

sessionStorage.setItem(
    "sessionData",
    "hello"
);

document.cookie =
    "cookieData=hello";
```

Then inspect:

```text
Application
   ↓
Cookies
Local Storage
Session Storage
```

Understand where each value appears.

---

# 73. Practical Exercise 4 — Find Authentication Data

Use a deliberately vulnerable or educational application that you are authorized to test.

Open:

```text
DevTools
   ↓
Application
   ↓
Cookies / Local Storage / Session Storage
```

Ask:

```text
Is authentication state stored here?
Is it a session cookie?
Is it a token?
Is the cookie HttpOnly?
Is Secure enabled?
What is SameSite?
```

Do not test these concepts against accounts or applications you do not own or have permission to assess.

---

# 74. Practical Exercise 5 — Trace Authentication

Use an authorized lab.

Open:

```text
DevTools
   ↓
Network
```

Log in.

Find the login request.

Then inspect:

```text
Request URL
Method
Request headers
Request body
Response
Set-Cookie
Authorization
```

Then inspect:

```text
Application
```

Find where the browser stores the resulting authentication state.

This connects:

```text
Part 6
Fetch + APIs
        ↓
Part 7
Cookies + Storage + Authentication
```

---

# 75. Data Flow Exercise

For any web application, practice tracing:

```text
User
 ↓
HTML form
 ↓
JavaScript
 ↓
fetch()
 ↓
HTTP request
 ↓
Authentication data
 ↓
Server
 ↓
Response
 ↓
Storage
 ↓
DOM
```

Ask at every stage:

```text
What data is present?
Who controls it?
Can it be modified?
Is it sensitive?
Is it trusted?
```

---

# 76. Security Mental Model

One of the most important rules in web security:

```text
The browser is not a trusted security boundary.
```

The browser belongs to the user.

Therefore:

```text
HTML
JavaScript
Cookies
localStorage
sessionStorage
DOM
Hidden fields
Disabled buttons
Client-side validation
```

must not be treated as replacements for server-side security controls.

---

# 77. Server-Side Enforcement

A secure application should enforce:

```text
Authentication
Authorization
Input validation
Session management
Business rules
Access control
```

on the server.

The client can improve:

```text
User experience
Interface
Validation feedback
```

but the server must make the final security decision.

---

# 78. Cybersecurity Priority Table

| Topic | Priority | Why |
|---|---:|---|
| Cookies | ⭐⭐⭐⭐⭐ | Authentication/session security |
| Sessions | ⭐⭐⭐⭐⭐ | Core web security concept |
| Authentication | ⭐⭐⭐⭐⭐ | Essential for web pentesting |
| Authorization | ⭐⭐⭐⭐⭐ | Critical for access-control testing |
| localStorage | ⭐⭐⭐⭐⭐ | Important for token/XSS analysis |
| sessionStorage | ⭐⭐⭐⭐ | Browser storage/security |
| HttpOnly | ⭐⭐⭐⭐⭐ | Cookie/XSS relationship |
| Secure | ⭐⭐⭐⭐⭐ | Secure cookie transmission |
| SameSite | ⭐⭐⭐⭐⭐ | CSRF/browser security |
| Same-Origin Policy | ⭐⭐⭐⭐⭐ | Fundamental browser security |
| CORS | ⭐⭐⭐⭐⭐ | Common web-security topic |
| CSRF | ⭐⭐⭐⭐⭐ | Important web vulnerability |
| JWT | ⭐⭐⭐⭐ | Common authentication technology |
| DevTools Application | ⭐⭐⭐⭐⭐ | Practical testing skill |
| DevTools Network | ⭐⭐⭐⭐⭐ | Request/authentication analysis |

---

# 79. Common Beginner Mistakes

## Mistake 1

> "localStorage is encrypted."

Not necessarily.

It is browser storage, not automatically encrypted application storage.

---

## Mistake 2

> "HttpOnly prevents XSS."

No.

It mainly prevents JavaScript from directly reading that cookie.

---

## Mistake 3

> "CORS protects the API."

CORS primarily controls browser cross-origin access to responses.

It is not a replacement for authentication or authorization.

---

## Mistake 4

> "JWT is encrypted."

Not necessarily.

JWTs are commonly signed and encoded; a normal JWT payload should not be assumed to be secret.

---

## Mistake 5

> "Hidden fields are secure."

No.

The client can inspect and modify them.

---

## Mistake 6

> "The UI hides the admin button, so the user cannot access admin functionality."

No.

The server must enforce authorization.

---

## Mistake 7

> "POST requests are secure."

No.

POST is an HTTP method, not a security mechanism.

---

# 80. What You Should Be Able to Explain

After Part 7, you should be able to explain:

### Cookies

```text
What is a cookie?
Why are cookies used?
What is Secure?
What is HttpOnly?
What is SameSite?
```

### Storage

```text
What is localStorage?
What is sessionStorage?
How are they different from cookies?
```

### Sessions

```text
What is a session?
What is a session ID?
Why is a session ID sensitive?
```

### Authentication

```text
What is authentication?
What is authorization?
How are they different?
```

### Tokens

```text
What is a token?
What is JWT?
What are header, payload and signature?
```

### Browser security

```text
What is an origin?
What is Same-Origin Policy?
What is CORS?
```

### Web vulnerabilities

```text
What is CSRF?
How is CSRF different from XSS?
Why does cookie authentication matter for CSRF?
```

---

# 81. Part 7 Completion Checklist

Before moving forward, you should be comfortable with:

- [ ] What cookies are
- [ ] How cookies are used for sessions
- [ ] Session IDs
- [ ] Session cookies
- [ ] Persistent cookies
- [ ] `Secure`
- [ ] `HttpOnly`
- [ ] `SameSite`
- [ ] `Domain`
- [ ] `Path`
- [ ] `Expires`
- [ ] `Max-Age`
- [ ] `document.cookie`
- [ ] localStorage
- [ ] sessionStorage
- [ ] Cookie vs localStorage
- [ ] Cookie vs sessionStorage
- [ ] Browser storage risks
- [ ] Authentication
- [ ] Authorization
- [ ] Sessions
- [ ] Tokens
- [ ] JWT basics
- [ ] JWT header
- [ ] JWT payload
- [ ] JWT signature
- [ ] Origin
- [ ] Same-Origin Policy
- [ ] CORS
- [ ] CSRF
- [ ] CSRF tokens
- [ ] SameSite and CSRF
- [ ] XSS and browser storage
- [ ] HttpOnly and XSS
- [ ] DevTools Application tab
- [ ] DevTools Network tab
- [ ] Authentication request analysis
- [ ] Why client-side authorization is not security
- [ ] Why the browser is not a trusted security boundary

---

# 82. What Matters Most for Cybersecurity

You don't need to memorize every browser API.

Your priority should be:

```text
1. Cookies
2. Sessions
3. Authentication
4. Authorization
5. localStorage
6. HttpOnly
7. Secure
8. SameSite
9. Same-Origin Policy
10. CORS
11. CSRF
12. JWT basics
13. DevTools Application
14. DevTools Network
```

---

# 83. Final Mental Model

Think of a logged-in web application like this:

```text
                 USER
                   ↓
                BROWSER
                   ↓
          ┌────────┴────────┐
          ↓                 ↓
        HTML             JavaScript
          ↓                 ↓
         DOM             fetch/API
                            ↓
                         HTTP
                            ↓
                         SERVER
                            ↓
                Authentication
                            ↓
                 Authorization
                            ↓
                      Application
                            ↓
                         Database
                            ↓
                       Response
                            ↓
                    Browser Storage
                            ↓
                     Cookies/Tokens
                            ↓
                         Browser
```

Now add browser security:

```text
Same-Origin Policy
        ↓
Controls cross-origin script access

CORS
        ↓
Allows servers to define certain
cross-origin browser access

SameSite
        ↓
Controls cross-site cookie behavior

HttpOnly
        ↓
Prevents JavaScript from reading
the cookie directly

Secure
        ↓
Restricts cookie transmission to HTTPS
```

And remember the most important principle:

```text
Browser = untrusted client
Server = security enforcement point
```

---

# 84. The Web-Pentester Mindset

When you inspect an application, don't just ask:

> "Where is the password?"

Ask:

```text
How is authentication implemented?
        ↓
Where is the authentication state stored?
        ↓
Cookie or token?
        ↓
Can JavaScript access it?
        ↓
What cookie attributes are present?
        ↓
How is the token sent?
        ↓
How does the server identify the user?
        ↓
How does the server enforce authorization?
        ↓
Are cross-origin requests allowed?
        ↓
Could CSRF be relevant?
        ↓
Could XSS interact with authentication state?
```

This is the mindset you will use later with:

```text
Burp Suite
PortSwigger Web Security Academy
CTFs
Web penetration testing
Bug bounty
Application security
```

---

# 85. Connection With Previous Parts

Your JavaScript learning is now forming a complete chain:

```text
Part 1
JavaScript Fundamentals
        ↓
Part 2
Functions + Scope + Errors
        ↓
Part 3
Arrays + Objects + Methods
        ↓
Part 4
DOM + Browser Interaction
        ↓
Part 5
Events + Forms + Validation
        ↓
Part 6
Fetch + APIs + JSON + Async
        ↓
Part 7
Cookies + Storage + Sessions
        ↓
Part 8
JavaScript for Web Pentesting
        ↓
XSS + DOM Security
```

---

# 86. What Comes Next — Part 8

The final JavaScript security-focused part will connect everything together.

You will study:

```text
JavaScript
     ↓
Browser
     ↓
DOM
     ↓
User Input
     ↓
Sources
     ↓
Processing
     ↓
Sinks
     ↓
Security Impact
```

Important topics will include:

```text
DOM-based XSS
Reflected XSS connection
Stored XSS connection
JavaScript sources
JavaScript sinks
Dangerous DOM APIs
Safe DOM APIs
URL-based input
location.search
location.hash
innerHTML
document.write()
insertAdjacentHTML()
eval() recognition
JavaScript analysis
Finding security-relevant code
DevTools
Burp Suite
PortSwigger XSS labs
```

> [!success] Part 7 complete
> You now have the foundation needed to understand how modern web applications maintain authentication state, store browser data, and enforce browser-level security boundaries.
>
> The next step is to connect this knowledge directly to **web-pentesting and XSS analysis**.