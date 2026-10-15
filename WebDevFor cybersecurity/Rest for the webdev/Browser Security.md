# Browser Security for Cybersecurity — Complete Notes

## 1. Learning Objectives

After completing these notes, you should understand:

- How browsers isolate websites from one another.
    
- Same-Origin Policy (SOP) and CORS.
    
- Cross-Site Scripting (XSS).
    
- Content Security Policy (CSP).
    
- Clickjacking and iframe security.
    
- Cross-Site Request Forgery (CSRF).
    
- Cookies and browser security boundaries.
    
- How to investigate browser security using Developer Tools and Burp Suite.
    

---

## 2. How Browser Security Works

A browser does more than display HTML, CSS, and JavaScript. It also enforces security rules that help protect users and websites.

When you open a website, the browser processes its content, executes JavaScript, manages cookies, and sends HTTP requests.

For example:

```
Website A
   |
   v
Browser Security Controls
   |
   +---- Same-Origin Policy
   +---- CORS
   +---- Cookie Rules
   +---- CSP
   +---- Frame Restrictions
   |
   v
Website Resources and Responses
```

These controls reduce the risk of one website accessing another website's data or performing unintended actions.

**Important:** Browser security controls do not replace server-side authentication and authorization.

---

## 3. What Is an Origin?

An **origin** consists of three components:

1. Scheme (protocol)
    
2. Hostname
    
3. Port
    

Example:

```
https://shop.example.test:443/products
```

- Scheme: `https`
    
- Hostname: `shop.example.test`
    
- Port: `443`
    
- Path: `/products`
    

The path is not part of the origin.

### Same origin or different origin?

|URL A|URL B|Same origin?|
|---|---|---|
|`https://example.test/a`|`https://example.test/b`|Yes|
|`http://example.test`|`https://example.test`|No|
|`https://example.test`|`https://api.example.test`|No|
|`https://example.test:443`|`https://example.test:8443`|No|

Different paths can still have the same origin. Different schemes, hostnames, or ports produce different origins.

---

## 4. Same-Origin Policy (SOP)

The **Same-Origin Policy** is a browser security mechanism that restricts how a document or script from one origin can interact with resources from another origin.

Imagine that you are logged into a banking website and open an unrelated website in another tab.

Without browser security restrictions, the unrelated website might be able to read sensitive information from the banking website.

SOP helps prevent this kind of cross-origin data access.

### Example

```
https://bank.example.test
             |
             | Attempts to read private page data
             v
https://attacker.example.test
```

The browser generally prevents JavaScript on the second origin from reading protected content from the first origin.

### What SOP does not mean

SOP does not block every cross-origin request.

Browsers allow certain cross-origin activities, such as loading images or submitting forms, subject to applicable browser rules and security policies.

The ability to send a request does not automatically grant permission to read its response.

### Security relevance

SOP helps limit cross-origin access, but it does not prevent every attack. CSRF, clickjacking, and other vulnerabilities can still occur if an application is improperly designed.

---

## 5. What Is CORS?

**CORS (Cross-Origin Resource Sharing)** is a browser mechanism that allows a server to specify which origins may read its cross-origin responses.

Suppose a frontend at:

```
https://app.example.test
```

needs data from:

```
https://api.example.test
```

These are different origins.

The API can return a header such as:

```
Access-Control-Allow-Origin: https://app.example.test
```

This permits the specified origin to read the response, subject to the browser's CORS checks.

### Common CORS headers

|Header|Purpose|
|---|---|
|`Access-Control-Allow-Origin`|Specifies allowed origin or origins|
|`Access-Control-Allow-Methods`|Specifies allowed cross-origin methods|
|`Access-Control-Allow-Headers`|Specifies allowed request headers|
|`Access-Control-Allow-Credentials`|Indicates whether credentialed cross-origin access is permitted|
|`Origin`|Identifies the requesting origin in applicable requests|

### Preflight requests

For certain cross-origin requests, the browser sends an `OPTIONS` request before the actual request. This is called a **preflight request**.

The browser checks whether the server permits the intended request.

Not every cross-origin request requires preflight.

### CORS security mistakes

Misconfigurations may expose sensitive responses to untrusted websites.

Pay particular attention when:

- The server trusts arbitrary origins.
    
- The server reflects an origin without validating it.
    
- Credentialed cross-origin access is allowed too broadly.
    
- Sensitive data is accessible to origins that should not receive it.
    

**Important:** CORS is not authentication. Non-browser clients are not restricted by browser CORS enforcement in the same way, so the server must still enforce access control.

---

## 6. What Is Cross-Site Scripting (XSS)?

**Cross-Site Scripting (XSS)** occurs when an application allows attacker-controlled content to be interpreted as executable script in a user's browser.

XSS can expose information accessible to the affected page, manipulate the page, or perform actions using the victim's browser context.

### Three common types

**1. Reflected XSS**

Untrusted input is included in a response and interpreted unsafely, usually during the same request.

**2. Stored XSS**

Untrusted content is stored by the application and later displayed unsafely to users.

**3. DOM-based XSS**

Client-side JavaScript processes untrusted data and sends it to an unsafe DOM operation, causing script execution.

### Common causes

- Inserting untrusted input into HTML without proper handling.
    
- Using unsafe DOM sinks such as `innerHTML`.
    
- Rendering user-generated content as executable markup.
    
- Failing to apply appropriate output encoding for the context.
    

### Example: unsafe DOM operation

```
const params = new URLSearchParams(location.search);
const name = params.get("name");

document.querySelector("#output").innerHTML = name;
```

This is potentially dangerous because `name` is controlled through the URL, and `innerHTML` interprets its input as HTML.

A safer alternative when only text is needed:

```
const params = new URLSearchParams(location.search);
const name = params.get("name");

document.querySelector("#output").textContent = name ?? "";
```

`textContent` inserts text rather than interpreting the supplied value as HTML.

### XSS prevention

- Prefer safe DOM APIs such as `textContent`.
    
- Apply context-appropriate output encoding.
    
- Sanitize HTML with a well-maintained sanitizer when HTML must be allowed.
    
- Use a strong Content Security Policy as an additional defence.
    
- Avoid unsafe JavaScript evaluation.
    
- Test all user-controlled data flows.
    

**Remember:** Input validation is useful, but it does not replace context-appropriate output handling.

---

## 7. Content Security Policy (CSP)

**CSP** is a browser security policy delivered through an HTTP response header. It restricts which sources of content the browser is allowed to load or execute.

Example:

```
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'self'
```

This is an illustrative policy; a production policy must be designed around the application's actual requirements.

### Common directives

|Directive|Controls|
|---|---|
|`default-src`|Default source policy for several resource types|
|`script-src`|JavaScript sources and permitted execution mechanisms|
|`style-src`|CSS sources|
|`img-src`|Image sources|
|`connect-src`|Destinations for fetch, XHR, and other script connections|
|`frame-src`|Sources that may be embedded in frames|
|`frame-ancestors`|Origins allowed to embed the current page|
|`object-src`|Sources for plugins or object content|
|`base-uri`|Permitted URLs for the document's base element|

### Why CSP matters

A properly designed CSP can reduce the impact of certain injection vulnerabilities, including some XSS attacks.

However, CSP is a defence-in-depth control. It does not fix unsafe code or replace output encoding and safe DOM operations.

### What to inspect

In an authorized test environment:

1. Open Developer Tools.
    
2. Select the Network tab.
    
3. Load the page.
    
4. Inspect the main document's response headers.
    
5. Look for `Content-Security-Policy`.
    
6. Check whether the policy matches the application's intended resource sources.
    

A missing CSP is not automatically proof of an exploitable vulnerability.

---

## 8. Clickjacking and Iframes

### What is an iframe?

An iframe embeds one document inside another HTML document.

Example:

```
<iframe src="https://example.test"></iframe>
```

The embedded page can be subject to browser restrictions and server-provided framing policies.

### What is clickjacking?

**Clickjacking** is an attack in which a victim is tricked into interacting with a page element they did not intend to activate.

For example, an attacker may attempt to place a sensitive action behind a misleading visible interface.

### Common defences

**X-Frame-Options**

```
X-Frame-Options: DENY
```

This instructs supporting browsers not to display the page in a frame.

Another historical value is `SAMEORIGIN`, which restricts framing to the same origin.

**CSP frame-ancestors**

```
Content-Security-Policy: frame-ancestors 'self'
```

This restricts which origins can embed the page.

`frame-ancestors` is generally the more flexible modern framing control. It cannot be delivered through a normal HTML meta element; it must be supplied through an HTTP response header.

### Security testing

Inspect the application's response headers and determine whether sensitive pages are protected against unwanted framing.

Do not conclude that clickjacking is exploitable from the absence of a single header alone; assess the application and its sensitive actions.

---

## 9. Cross-Site Request Forgery (CSRF)

**CSRF** occurs when a victim's browser is tricked into sending an unwanted request to an application where the victim is authenticated.

The risk often arises because browsers automatically attach certain credentials, such as applicable session cookies, to requests.

### Example scenario

1. A user logs into a website.
    
2. The browser stores a session cookie.
    
3. The user visits a malicious or compromised website.
    
4. That website causes the browser to attempt a request to the first application.
    
5. If the application does not adequately defend against CSRF, an unintended action might succeed.
    

The exact outcome depends on cookie rules, request type, browser behavior, and the application's protections.

### CSRF is not the same as XSS

|XSS|CSRF|
|---|---|
|Attacker-controlled script executes in the target site's browser context|Victim's browser is induced to send an unwanted request|
|Often involves unsafe content rendering|Often involves automatic inclusion of authentication credentials|
|Can sometimes read page data or perform actions|Primarily abuses the victim's authenticated request context|

An application can be vulnerable to one without being vulnerable to the other, though they can also interact.

### CSRF defences

- Use unpredictable CSRF tokens where appropriate.
    
- Validate `Origin` or, where appropriate, `Referer` on sensitive requests.
    
- Use suitable `SameSite` cookie settings.
    
- Require appropriate reauthentication or confirmation for especially sensitive actions.
    
- Avoid state-changing operations through `GET` requests.
    

`SameSite` is useful but should not be treated as the only defence for every application.

---

## 10. Cookies and Browser Security

Cookies can store session identifiers and other small pieces of application state.

Important cookie attributes include:

|Attribute|Purpose|
|---|---|
|`Secure`|Sends the cookie over HTTPS connections|
|`HttpOnly`|Prevents JavaScript from reading the cookie through ordinary cookie APIs|
|`SameSite`|Controls cookie sending in cross-site contexts|
|`Path`|Restricts the URL paths to which the cookie applies|
|`Domain`|Controls the domain scope of the cookie|

Example:

```
Set-Cookie: session=EXAMPLE_VALUE; Secure; HttpOnly; SameSite=Lax; Path=/
```

The value is illustrative, not a real session token.

### Why HttpOnly matters

`HttpOnly` reduces the ability of JavaScript to directly read a session cookie.

However, it does not prevent XSS from performing actions that the user's page is permitted to perform. It also does not fix the underlying XSS vulnerability.

### Why SameSite matters

`SameSite` helps control when cookies are sent with cross-site requests and can reduce some CSRF risks.

The values `Strict`, `Lax`, and `None` have different behaviors. `SameSite=None` generally requires `Secure`.

### Important distinction

Cookie protections reduce specific risks. They do not replace server-side session validation, authorization, or XSS prevention.

---

## 11. Other Browser Security Concepts

### Mixed content

Mixed content occurs when an HTTPS page loads certain resources over insecure HTTP.

This can weaken page security, particularly when active content is involved.

### Referrer-Policy

Controls how much referrer information the browser includes in requests.

Example:

```
Referrer-Policy: strict-origin-when-cross-origin
```

This is a commonly used policy that limits referrer detail in cross-origin requests.

### X-Content-Type-Options

Example:

```
X-Content-Type-Options: nosniff
```

This helps prevent browsers from interpreting some responses as a different content type from the one declared.

### Secure Contexts

Modern browser features often require a secure context, commonly HTTPS, to help protect sensitive capabilities.

These headers and browser rules support defence in depth; none makes an otherwise vulnerable application automatically secure.

---

## 12. Browser Security Testing Workflow

Use this workflow on your own application or an authorized lab.

### Step 1: Inspect response headers

In Developer Tools → Network, inspect the main document's response and look for:

- `Content-Security-Policy`
    
- `Strict-Transport-Security`
    
- `X-Frame-Options`
    
- `X-Content-Type-Options`
    
- `Referrer-Policy`
    
- `Set-Cookie`
    

### Step 2: Understand origins

Identify the frontend and API origins. Determine whether they differ by scheme, hostname, or port.

### Step 3: Inspect CORS behavior

Review relevant CORS headers and confirm that only intended origins can read sensitive responses.

### Step 4: Review DOM operations

In source code you are authorized to inspect, search for:

```
innerHTML
outerHTML
document.write
eval
location.search
location.hash
postMessage
```

These are review clues, not proof of vulnerabilities.

### Step 5: Review authentication and CSRF controls

Understand how the application authenticates users, attaches credentials, and protects sensitive state-changing operations.

### Step 6: Document findings

Record the affected feature, evidence, security impact, and recommended remediation.

Never test real user accounts or systems outside your authorized scope.

---

## 13. Common Mistakes

- Assuming SOP blocks every cross-origin request.
    
- Assuming CORS protects an API from all unauthorized clients.
    
- Confusing XSS with CSRF.
    
- Assuming `HttpOnly` completely prevents the impact of XSS.
    
- Assuming CSP fixes insecure JavaScript.
    
- Assuming every missing security header is automatically exploitable.
    
- Treating `SameSite` as a complete CSRF defence.
    
- Assuming an iframe is always unsafe.
    
- Testing without permission.
    

---

## 14. Quick Revision

|Concept|Main purpose|
|---|---|
|Origin|Scheme + hostname + port|
|SOP|Restricts cross-origin data access|
|CORS|Allows servers to grant specific cross-origin response access|
|XSS|Attacker-controlled script executes in a victim's browser context|
|CSP|Restricts permitted resource sources and execution behavior|
|Clickjacking|Tricks users into unintended interactions|
|CSRF|Abuses a victim's authenticated browser to send unwanted requests|
|`HttpOnly`|Prevents ordinary JavaScript access to a cookie|
|`Secure`|Restricts cookie transmission to secure connections|
|`SameSite`|Controls cookie sending in cross-site contexts|
|`frame-ancestors`|Controls which origins may frame a page|
|`nosniff`|Restricts certain MIME-type sniffing behavior|

---

## 15. Practice Questions

**Q1. What makes two URLs the same origin?**

They must have the same scheme, hostname, and port.

**Q2. Does CORS replace authentication?**

No. CORS controls browser-based cross-origin response access; authentication verifies credentials.

**Q3. What is the difference between XSS and CSRF?**

XSS involves script execution in the target site's browser context. CSRF tricks an authenticated browser into making an unwanted request.

**Q4. Does HttpOnly prevent XSS?**

No. It restricts direct JavaScript access to cookies but does not remove the XSS vulnerability.

**Q5. What is CSP used for?**

It restricts permitted content sources and certain execution behaviors, helping reduce the impact of some injection attacks.

**Q6. What is clickjacking?**

It tricks a user into interacting with a page element they did not intend to activate.

**Q7. Why should sensitive state changes not use GET requests?**

GET is intended for retrieving resources, and requests may be triggered by ordinary navigation or embedded content. State-changing GET operations can create avoidable security risks.

---

## 16. Completion Checklist

- I understand the browser's origin model.
    
- I can explain SOP and CORS.
    
- I understand reflected, stored, and DOM-based XSS.
    
- I know why safe DOM operations and output encoding matter.
    
- I understand CSP and its limitations.
    
- I can explain clickjacking and framing protections.
    
- I understand CSRF and common defences.
    
- I understand Secure, HttpOnly, and SameSite cookies.
    
- I can inspect security headers in Developer Tools.
    
- I have reviewed browser security in an authorized lab.
    

---

## 17. What Comes Next?

**Next topic: Common Web Vulnerabilities — Complete Overview.**

You will connect your knowledge of HTML, JavaScript, HTTP, sessions, authentication, authorization, SQL, APIs, and browser security to major vulnerability classes:

- Broken access control and IDOR/BOLA
    
- SQL Injection
    
- Cross-Site Scripting
    
- CSRF
    
- Server-Side Request Forgery (SSRF)
    
- File upload vulnerabilities
    
- Path traversal
    
- Security misconfiguration
    
- Authentication and session weaknesses
    
- Business logic vulnerabilities
    

After that, move toward a structured Burp Suite workflow and PortSwigger Web Security Academy labs.

**Final principle:** Browser protections are important, but the application must still handle untrusted input safely and enforce authentication and authorization on the server.