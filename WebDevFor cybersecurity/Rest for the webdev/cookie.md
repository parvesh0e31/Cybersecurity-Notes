# Cookies & Sessions for Cybersecurity — Complete Notes

## 1. Learning Objectives

After completing these notes, you should be able to:

- Explain cookies and sessions in simple terms.
    
- Understand how websites remember logged-in users.
    
- Distinguish cookies, session IDs, and authentication tokens.
    
- Understand `Secure`, `HttpOnly`, and `SameSite`.
    
- Inspect cookies using browser DevTools.
    
- Recognize common session-management weaknesses during authorized testing.
    

---

## 2. Why Do Websites Need Cookies and Sessions?

HTTP is fundamentally **stateless**. Each HTTP request is processed as a separate request; HTTP itself does not automatically remember the previous request.

Consider this example:

1. You open a website.
    
2. You log in with your credentials.
    
3. You open your profile.
    
4. You open your dashboard.
    

How does the server know that these requests belong to the same logged-in user?

Web applications commonly use **sessions, cookies, or tokens** to maintain this state.

### Simple analogy

Imagine a library:

- You show your identity at the entrance.
    
- The staff gives you a temporary membership slip.
    
- You show the slip when accessing permitted services.
    
- The staff checks what the slip allows you to do.
    

In a typical session-based web application, the cookie carries a session identifier, while the server maintains the associated session data.

---

## 3. What Is a Cookie?

A **cookie** is a small piece of data that a website can ask the browser to store and send with applicable future requests.

Example response:

```
HTTP/1.1 200 OK
Set-Cookie: theme=dark; Path=/; Secure; SameSite=Lax
```

The server sends a `Set-Cookie` header to ask the browser to store the cookie.

On a later applicable request, the browser may send:

```
GET /dashboard HTTP/1.1
Host: example.com
Cookie: theme=dark
```

### Important headers

|Header|Direction|Purpose|
|---|---|---|
|`Set-Cookie`|Server → Browser|Requests that the browser store or update a cookie|
|`Cookie`|Browser → Server|Sends applicable stored cookies|

**Remember:** The browser does not automatically send every cookie to every website. Domain, path, expiry, security attributes, and browser policies affect when cookies are sent.

### Common uses of cookies

- Session identification
    
- User preferences, such as theme or language
    
- Shopping-cart state
    
- Certain authentication workflows
    
- Analytics and tracking
    

Cookies are not inherently secure or insecure. Their security depends on their contents, attributes, and how the application uses them.

---

## 4. What Is a Session?

A **session** is a mechanism used by an application to associate multiple requests with a particular interaction or user state.

In a common server-side session design:

- The server creates a session.
    
- The server stores session information.
    
- The browser receives a session identifier, often in a cookie.
    
- The browser sends the identifier with later requests.
    
- The server looks up the session and determines the associated state.
    

Example cookie:

```
Set-Cookie: sessionid=REDACTED; Path=/; Secure; HttpOnly; SameSite=Lax
```

The `sessionid` value is an example of a session identifier. The actual format depends on the application.

### Session flow

```
User submits login
        ↓
Server verifies credentials
        ↓
Server creates a session
        ↓
Server sends a session cookie
        ↓
Browser stores the cookie
        ↓
Browser sends cookie with later requests
        ↓
Server identifies the session
        ↓
Server checks access permissions
```

### Important distinction

A session identifier is not necessarily the user's password or the user's identity itself. It is often a reference that allows the server to retrieve the associated session.

Anyone who obtains a valid session identifier may be able to impersonate the session holder if the application does not have additional effective protections.

Treat session identifiers as **secrets**.

---

## 5. Cookie vs Session vs Session ID

These terms are related but different.

|Term|Meaning|
|---|---|
|Cookie|Data stored and sent by the browser under applicable rules|
|Session|Application mechanism for maintaining state across requests|
|Session ID|Identifier used to associate a request with a session|
|Session cookie|Cookie commonly used to carry a session ID|
|Authentication token|Credential or token used to establish or represent authenticated access|

A session ID is often stored in a cookie, but cookies can store other things too.

A token may be stored in a cookie, sent in an `Authorization` header, or handled through another mechanism.

**Do not assume that every cookie is an authentication cookie.**

---

## 6. Types of Cookies

### A. Session cookies

These are generally intended to last for the current browser session and usually do not have an explicit `Expires` or `Max-Age` attribute.

However, browser session restoration can affect how long session cookies remain available. Therefore, a session cookie is not a guarantee that its data disappears immediately when the browser closes.

### B. Persistent cookies

These have an expiration time or lifetime.

Example:

```
Set-Cookie: language=en; Max-Age=3600; Path=/
```

`Max-Age=3600` requests a lifetime of 3,600 seconds.

### C. Authentication or session cookies

These may contain session identifiers or other credentials used in authentication workflows.

Example:

```
Set-Cookie: sessionid=REDACTED; Secure; HttpOnly
```

The value should be protected like a credential if possession of it grants access.

### D. Preference cookies

These store preferences such as language or theme.

Example:

```
Set-Cookie: theme=dark; Max-Age=86400; Path=/
```

The security impact depends on how the application uses the value.

---

## 7. Important Cookie Security Attributes

Cookie attributes control important aspects of browser behavior.

### A. Secure

Example:

```
Set-Cookie: sessionid=REDACTED; Secure
```

The browser restricts transmission of this cookie to secure connections, subject to browser rules and special cases.

**Why it matters:** It helps prevent the cookie from being sent over ordinary unencrypted HTTP connections.

It does not protect against every attack or make an application secure by itself.

### B. HttpOnly

Example:

```
Set-Cookie: sessionid=REDACTED; HttpOnly
```

Ordinary JavaScript APIs such as `document.cookie` cannot read an `HttpOnly` cookie.

**Why it matters:** It reduces the risk of session-cookie theft through certain JavaScript-based attacks, including many XSS scenarios.

However, `HttpOnly` does not prevent XSS itself. Malicious script executing in a user's browser may still perform actions through that browser, depending on the application's protections.

### C. SameSite

Example:

```
Set-Cookie: sessionid=REDACTED; SameSite=Lax
```

`SameSite` influences whether browsers send a cookie in cross-site contexts.

Common values:

|Value|General behavior|
|---|---|
|`Strict`|Restricts sending in cross-site contexts more strongly|
|`Lax`|Allows certain cross-site top-level navigations, while restricting many other cross-site requests|
|`None`|Allows cross-site cookie use when permitted by browser rules; generally requires `Secure`|

**Why it matters:** SameSite can help reduce some Cross-Site Request Forgery (CSRF) risks.

It is not a universal CSRF solution. Its effectiveness depends on the application, browser behavior, and request context.

### D. Path

Example:

```
Set-Cookie: theme=dark; Path=/dashboard
```

The browser uses the path when deciding which requests receive the cookie.

`Path` is not a strong security boundary between applications sharing a host.

### E. Domain

Example:

```
Set-Cookie: theme=dark; Domain=example.com
```

The domain attribute controls which hosts can receive the cookie, subject to browser rules.

Cookies without a `Domain` attribute are generally host-only cookies. Avoid unnecessarily broad domain scope, particularly for authentication cookies.

### F. Expires and Max-Age

Example:

```
Set-Cookie: preference=dark; Max-Age=3600
```

These attributes control the cookie's requested lifetime.

Cookie expiration does not necessarily mean the associated server-side session is immediately invalidated. The server must enforce session expiration separately where appropriate.

### Quick revision

|Attribute|Main purpose|
|---|---|
|`Secure`|Restricts cookie transmission to secure connections|
|`HttpOnly`|Prevents ordinary JavaScript access to the cookie|
|`SameSite`|Controls cookie sending in cross-site contexts|
|`Path`|Restricts which paths receive the cookie|
|`Domain`|Controls eligible hosts|
|`Expires`|Sets an expiration date|
|`Max-Age`|Sets a lifetime in seconds|

---

## 8. Cookies vs Local Storage vs Session Storage

JavaScript applications can store information in several browser storage mechanisms.

|Feature|Cookies|Local Storage|Session Storage|
|---|---|---|---|
|Typical purpose|Sessions, preferences|Client-side application data|Tab/session-scoped application data|
|Automatically sent with matching HTTP requests|Yes, when applicable|No|No|
|Readable by ordinary JavaScript|Usually, unless `HttpOnly`|Yes|Yes|
|Lifetime|Session or persistent|Usually persistent until cleared|Usually tied to the page's tab session|
|Built-in cookie security attributes|Yes|No equivalent cookie attributes|No equivalent cookie attributes|

### Example: Local Storage

```
localStorage.setItem("theme", "dark");

const theme = localStorage.getItem("theme");
console.log(theme);
```

### Example: Session Storage

```
sessionStorage.setItem("currentTab", "profile");

const tab = sessionStorage.getItem("currentTab");
console.log(tab);
```

### Example: Reading accessible cookies

```
console.log(document.cookie);
```

This normally returns cookies available to JavaScript for the current document. It does not reveal `HttpOnly` cookies.

### Security rule

Any sensitive credential stored where page JavaScript can read it may be exposed if malicious JavaScript executes in the page.

Avoid storing secrets in browser storage without carefully evaluating the risks. The appropriate authentication design depends on the application's architecture and threat model.

---

## 9. Authentication vs Session Management vs Authorization

These concepts must not be confused.

### Authentication

Answers:

**Who are you?**

Example: The server verifies a username and password or another authentication factor.

### Session management

Answers:

**How does the application maintain your state across requests?**

Example: The server associates a session cookie with an authenticated session.

### Authorization

Answers:

**What are you allowed to do?**

Example: The server checks whether the current user can access a particular account or perform an administrative action.

### Complete flow

```
Authentication
Verify the user's identity
        ↓
Session management
Maintain the authenticated state
        ↓
Authorization
Check permissions for each protected action
        ↓
Return the permitted result
```

A valid session does not mean the user is authorized to access every resource.

---

## 10. Session Lifecycle

A session usually follows a lifecycle.

### Step 1: Creation

The application creates a session after an appropriate event, commonly successful login.

### Step 2: Use

The browser sends the session identifier with applicable requests.

### Step 3: Validation

The server checks whether the session exists, is valid, and is still active.

### Step 4: Expiration

The session expires after a configured time or another invalidation event.

### Step 5: Logout or invalidation

The application should invalidate the session on the server when the user logs out, according to its design.

### Important distinction: deleting a cookie vs invalidating a session

Clearing a cookie in the browser removes the browser's copy. It does not necessarily invalidate a server-side session that still exists.

Likewise, a server-side session can be invalidated even if a stale cookie remains in the browser.

**Security lesson:** Proper logout requires server-side invalidation when using server-managed sessions, not merely hiding the logged-in interface.

---

## 11. Session Security Concepts

### A. Session fixation

Session fixation occurs when an attacker can cause a victim to use a session identifier known to the attacker, and the application fails to replace or otherwise protect that identifier when the victim authenticates.

A key defense is to rotate the session identifier after authentication or another relevant privilege change.

### B. Session hijacking

Session hijacking occurs when an attacker obtains control of another user's active session, for example by obtaining a valid session credential.

Possible contributing weaknesses include:

- Exposure of session identifiers.
    
- Missing transport protections.
    
- Cross-site scripting that enables harmful actions or credential access.
    
- Weak session lifecycle controls.
    
- Insecure application or device handling.
    

Defenses include secure cookie configuration, HTTPS, XSS prevention, careful token handling, and appropriate session invalidation.

### C. Weak session expiration

If sessions remain valid longer than intended, the risk of misuse may increase when a device or credential is compromised.

Applications should define suitable idle and absolute timeouts based on their risk.

### D. Insecure logout

If logout does not invalidate the server-side session, a copied session credential might remain usable.

Verify logout behavior in a test application rather than assuming it works correctly.

### E. Session ID in a URL

Example:

```
https://example.com/dashboard?sessionid=REDACTED
```

Placing session credentials in URLs can expose them through browser history, server logs, analytics, screenshots, or referrer information.

Use safer session-handling designs that avoid placing session secrets in URLs.

---

## 12. Session Security Best Practices

For developers and security reviewers:

- Use HTTPS throughout authenticated workflows.
    
- Set `Secure` on authentication cookies.
    
- Set `HttpOnly` where client-side access to a cookie is unnecessary.
    
- Choose an appropriate `SameSite` policy.
    
- Use unpredictable session identifiers.
    
- Rotate session identifiers after login and relevant privilege changes.
    
- Invalidate sessions server-side at logout.
    
- Apply appropriate idle and absolute expiration.
    
- Enforce authorization on the server for protected resources.
    
- Protect against XSS and CSRF using defenses appropriate to the application.
    
- Avoid exposing session identifiers in URLs, logs, or public screenshots.
    
- Never trust a client-side variable such as `isAdmin` as proof of authorization.
    

---

## 13. Practical Lab: Inspect Cookies in DevTools

Use a local test application or a website you own or are authorized to inspect.

### Step 1: Open DevTools

1. Open the website.
    
2. Open browser DevTools.
    
3. Select **Application** in Chrome or Chromium-based browsers.
    
4. Find **Storage → Cookies**.
    
5. Select the relevant site.
    

The exact interface may differ between browsers.

### Step 2: Examine cookie fields

Look for:

- Name
    
- Value
    
- Domain
    
- Path
    
- Expires or Max-Age
    
- Secure
    
- HttpOnly
    
- SameSite
    

Do not copy real session values into your notes.

### Step 3: Inspect the Network tab

1. Select **Network**.
    
2. Reload the page.
    
3. Select a request.
    
4. Inspect its request headers.
    
5. Look for the `Cookie` header when applicable.
    
6. Inspect response headers for `Set-Cookie` when present.
    

Note that browser tooling may hide or redact sensitive values.

### Step 4: Answer these questions

```
1. Which cookies does the application set?
2. Which cookies appear related to authentication?
3. Is Secure enabled on the authentication cookie?
4. Is HttpOnly enabled?
5. What SameSite policy is configured?
6. Does the cookie have an explicit lifetime?
7. Does the browser send it with later requests?
8. What happens after logout?
```

A missing attribute may be worth investigating, but do not label it a vulnerability without considering the application's design and context.

### Step 5: Record your findings

```
Application:
Cookie name (not value):
Likely purpose:
Domain:
Path:
Lifetime:
Secure:
HttpOnly:
SameSite:
Observed behavior:
Potential concern:
Evidence:
Conclusion:
```

---

## 14. Mini Practice Questions

Try answering these without looking at the notes.

**Q1.** What is the difference between a cookie and a session?

**Q2.** Which header is used by a server to ask a browser to store a cookie?

**Q3.** What does `HttpOnly` prevent?

**Q4.** Does `Secure` prevent XSS?

**Q5.** Does `SameSite` completely eliminate CSRF?

**Q6.** Why is storing a session token in a URL risky?

**Q7.** Why is deleting a browser cookie not always sufficient for logout?

**Q8.** Does a valid session automatically authorize a user to access every account?

### Answers

1. A cookie is browser-stored data; a session is an application mechanism for maintaining state.
    
2. `Set-Cookie`.
    
3. It prevents ordinary JavaScript APIs from reading that cookie.
    
4. No. It restricts cookie transmission to secure connections under applicable browser rules.
    
5. No. It helps mitigate some CSRF risks but is not a universal solution.
    
6. URLs can appear in logs, history, analytics, and referrer information.
    
7. The server may still consider the associated session valid.
    
8. No. The server must separately enforce authorization.
    

---

## 15. Completion Checklist

- I can explain why HTTP applications need state management.
    
- I understand cookies, sessions, and session identifiers.
    
- I know the difference between `Set-Cookie` and `Cookie`.
    
- I can explain `Secure`, `HttpOnly`, and `SameSite`.
    
- I understand cookie expiration and server-side session expiration.
    
- I can distinguish cookies from local storage and session storage.
    
- I understand session fixation and session hijacking at a conceptual level.
    
- I can inspect cookies and HTTP headers in DevTools.
    
- I understand the difference between authentication, session management, and authorization.
    

## 16. What Comes Next?

**Next topic: Authentication for Cybersecurity**

You will study:

1. Authentication fundamentals.
    
2. Password-based login and password storage.
    
3. Multi-factor authentication (MFA).
    
4. Authentication tokens and bearer tokens.
    
5. Login, registration, logout, and password-reset flows.
    
6. Common authentication weaknesses.
    
7. How to inspect authentication behavior using DevTools and Burp Suite in authorized labs.
    

**Final mental model:**

Cookies carry data. Sessions maintain application state. Authentication verifies identity. Authorization decides what an authenticated user is allowed to access.