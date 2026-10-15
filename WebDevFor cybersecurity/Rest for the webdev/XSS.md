# Cross-Site Scripting (XSS) — Beginner Practical Guide

## 1. Learning Objectives

By the end of this note, you should be able to:

- Explain what XSS is and why it happens.
    
- Distinguish reflected, stored, and DOM-based XSS.
    
- Understand sources, processing, and sinks.
    
- Inspect browser behavior using Developer Tools and Burp Suite.
    
- Recognize safe output handling and common prevention methods.
    
- Practice XSS concepts in authorized PortSwigger labs.
    

---

## 2. What Is XSS?

**Cross-Site Scripting (XSS)** is a web vulnerability that allows attacker-controlled content to execute as code in another user's browser under the vulnerable website's origin.

It can occur when an application places untrusted data into a page without handling it safely for the context in which it is used.

For example, a website might display user-submitted text in a comment. If the application treats that text as executable HTML or JavaScript instead of plain text, it may create an XSS vulnerability.

### Why does XSS matter?

Depending on the application and the victim's permissions, XSS can potentially allow an attacker to:

- Perform actions through the victim's browser.
    
- Read sensitive page content accessible to the injected script.
    
- Modify what the victim sees.
    
- Abuse an authenticated application session.
    
- Mislead users with deceptive page content.
    

The actual impact depends on the application, browser protections, and the privileges available to the victim.

---

## 3. How XSS Happens

A useful mental model is:

```
Untrusted Input
      |
      v
Application Processing
      |
      v
Unsafe Rendering in Browser
      |
      v
Unexpected HTML or JavaScript Execution
```

Three terms are important:

- **Source:** Where potentially untrusted data comes from.
    
- **Processing:** How the application transforms or handles that data.
    
- **Sink:** Where the data is used in a way that may interpret it as code or markup.
    

A source and a sink do not automatically prove a vulnerability. You must understand the data flow and whether the application handles the data safely.

---

## 4. The Three Main Types of XSS

### A. Reflected XSS

The application receives input in a request and immediately includes it in the response unsafely.

Example flow:

```
Request Parameter
       |
       v
Server Processes Input
       |
       v
Response Includes Input Unsafely
       |
       v
Browser Interprets It
```

Possible locations include search pages, error messages, and query parameters.

**Key idea:** The input is reflected in the response rather than necessarily being stored for later users.

### B. Stored XSS

The application stores attacker-controlled content and later displays it unsafely to users.

Example flow:

```
User Submits Content
        |
        v
Application Stores Content
        |
        v
Another User Opens Page
        |
        v
Stored Content Is Rendered Unsafely
```

Possible locations include comments, profile descriptions, forum posts, and support tickets.

**Key idea:** The content persists and may affect multiple users.

### C. DOM-Based XSS

Client-side JavaScript processes untrusted data and places it into an unsafe browser DOM operation.

Example flow:

```
URL or Other Browser Input
          |
          v
JavaScript Reads the Value
          |
          v
Unsafe DOM Operation
          |
          v
Browser Interprets the Data
```

Potential sources include:

- `location.search`
    
- `location.hash`
    
- `location.href`
    
- `document.referrer`
    
- User-controlled form fields
    

Potentially dangerous sinks include:

- `innerHTML`
    
- `outerHTML`
    
- `document.write()`
    
- `insertAdjacentHTML()`
    
- Certain uses of `eval()`
    

**Key idea:** DOM-based XSS may occur entirely in client-side JavaScript without the server returning the malicious input in the response.

---

## 5. Understand Safe and Unsafe DOM Operations

Consider a page that displays a user's search term.

### Safer approach: `textContent`

```
const output = document.querySelector("#result");
const searchTerm = new URLSearchParams(location.search).get("q") ?? "";

output.textContent = searchTerm;
```

`textContent` treats the value as text. It does not interpret the supplied string as HTML markup.

### Potentially unsafe approach: `innerHTML`

```
const output = document.querySelector("#result");
const searchTerm = new URLSearchParams(location.search).get("q") ?? "";

output.innerHTML = searchTerm;
```

Here, the value is passed to an HTML-parsing sink. If untrusted input contains active markup, it may be interpreted as HTML and potentially lead to script execution.

Whether a specific value is exploitable depends on its content, context, browser behavior, and other controls.

**Rule:** Use `textContent` when you intend to display plain text. If rich HTML is genuinely required, use a well-maintained HTML sanitizer configured for the intended context.

---

## 6. HTML Encoding and Context

Encoding helps prevent data from being interpreted as syntax in the context where it is inserted.

Different contexts require different handling:

- HTML text
    
- HTML attributes
    
- JavaScript strings
    
- CSS values
    
- URL components
    

There is no single encoding operation that is correct for every context.

For example, escaping a value for HTML text does not necessarily make it safe to insert into a JavaScript string.

Prefer safe DOM APIs and context-appropriate framework output handling over manually constructing executable strings.

### Important distinction

- **Encoding:** Represents characters so they are treated as data in a particular context.
    
- **Sanitization:** Removes or restricts content that is not permitted.
    
- **Validation:** Checks whether input meets defined requirements.
    
- **CSP:** Adds a browser-enforced policy restricting permitted script and other resource behavior.
    

These controls serve different purposes. Content Security Policy is an additional defense, not a substitute for safe output handling.

---

## 7. XSS and Cookies

A common misconception is that every XSS vulnerability automatically reveals a session cookie.

The reality is more nuanced:

- `HttpOnly` prevents JavaScript from reading the associated cookie through browser APIs such as `document.cookie`.
    
- `Secure` restricts the cookie to secure transport.
    
- `SameSite` controls certain cross-site cookie-sending behavior.
    
- XSS may still allow malicious scripts to perform actions within the vulnerable site's browser context, even when an `HttpOnly` cookie cannot be read.
    

These cookie attributes help with particular risks but do not, by themselves, eliminate XSS.

Never use real account credentials or live session tokens in security exercises.

---

## 8. XSS vs Other Vulnerabilities

|Vulnerability|Core problem|
|---|---|
|XSS|Untrusted content is interpreted as executable browser content|
|SQL Injection|Untrusted input changes SQL query logic|
|CSRF|A victim's browser can be induced to submit an unintended authenticated request|
|IDOR/BOLA|The server fails to enforce access to a particular object|
|Broken authentication|Authentication mechanisms can be bypassed or abused|

One application may contain more than one vulnerability, but each needs its own evidence and root-cause analysis.

---

## 9. Your First PortSwigger XSS Labs

Official learning page:

[https://portswigger.net/web-security/cross-site-scripting](https://portswigger.net/web-security/cross-site-scripting)

Start with the introductory material, then choose beginner reflected-XSS labs before moving to stored and DOM-based XSS.

### Recommended sequence

1. Read the XSS overview.
    
2. Study reflected XSS and its basic execution context.
    
3. Attempt one beginner reflected-XSS lab.
    
4. Study stored XSS and complete an introductory lab.
    
5. Review DOM-based XSS and trace sources to sinks.
    
6. Complete a beginner DOM-XSS lab.
    
7. Read the solution explanation only after a genuine attempt.
    
8. Record the root cause, evidence, and remediation.
    

Use only the lab's provided environment and instructions.

---

## 10. Investigating XSS with Browser Developer Tools

In an authorized lab:

1. Open the application.
    
2. Use a feature such as search or a comment form.
    
3. Open Developer Tools.
    
4. Inspect the **Elements** panel to see the resulting DOM.
    
5. Inspect the **Network** panel to determine whether the value appears in the request or response.
    
6. Use the **Sources** panel to inspect relevant JavaScript when appropriate.
    
7. Compare the displayed result with the original input.
    
8. Determine whether the value is handled as text or interpreted as markup.
    

For DOM-based behavior, inspect the JavaScript that reads the value and the operation that renders it.

Do not conclude that a page is vulnerable merely because your input appears in the DOM.

---

## 11. Investigating XSS with Burp Suite

Use Burp Suite Community Edition in a designated authorized lab.

### Workflow

1. Perform the normal application action.
    
2. Find the request in **Proxy → HTTP history**.
    
3. Identify the relevant parameter or request body field.
    
4. Inspect the corresponding response.
    
5. Send the request to Repeater if repeated comparison is useful.
    
6. Follow the lab's instructions to test how the input is handled.
    
7. Compare the behavior with the original request.
    
8. Record the verified result.
    

For reflected XSS, examine how input appears in the response and its surrounding context.

For stored XSS, determine where the content is submitted and where it is later displayed.

For DOM-based XSS, inspect the client-side data flow from source to sink.

---

## 12. How Developers Prevent XSS

### A. Prefer safe DOM APIs

For plain text, use:

```
element.textContent = untrustedValue;
```

Avoid passing untrusted strings to HTML-parsing sinks unless proper sanitization is performed.

### B. Use framework protections correctly

Modern frameworks often escape text by default. Avoid bypassing those protections or inserting raw HTML without a strong, reviewed reason.

### C. Apply context-appropriate encoding

Ensure output is handled correctly for its destination, such as HTML text, attributes, JavaScript, or URLs.

### D. Sanitize permitted rich HTML

If users are allowed to submit formatted HTML, use a maintained sanitizer and a restrictive configuration.

### E. Apply a suitable Content Security Policy

CSP can reduce the impact of some script-injection vulnerabilities. It should be tested carefully and deployed as an additional defense.

### F. Test data flows

Review how untrusted values travel through application code and where they are ultimately rendered.

Input validation can enforce business rules, but validation alone does not reliably prevent XSS.

---

## 13. Lab Notes Template

# XSS Lab — [Lab Name]

## Objective

What type of XSS does the lab demonstrate?

## Feature

Which page, form, or browser behavior is involved?

## Source

Where does the untrusted input originate?

## Processing

How does the application handle the input?

## Sink

Where is the value rendered or interpreted?

## Evidence

What verified behavior demonstrates the vulnerability?

## Root Cause

Why was the input handled unsafely?

## Impact

What could happen in the demonstrated context?

## Remediation

Which safe rendering or encoding method addresses the problem?

## Key Lesson

Can I explain the issue without referring to the solution?

## Retest

Can I reproduce the reasoning in the authorized lab?

---

## 14. Quick Revision

- XSS allows attacker-controlled content to execute in a victim's browser under a vulnerable site's origin.
    
- Reflected XSS involves input returned unsafely in a response.
    
- Stored XSS involves content saved and later rendered unsafely.
    
- DOM-based XSS involves unsafe client-side data flow.
    
- `textContent` is preferable for displaying plain text.
    
- `innerHTML` interprets strings as HTML and requires careful handling.
    
- `HttpOnly` prevents JavaScript from reading the associated cookie, but does not eliminate the effects of XSS.
    
- CSP is an additional defense, not a complete fix.
    
- Verify the vulnerability and its impact in an authorized environment.
    

---

## 15. Completion Checklist

- I can explain XSS in simple terms.
    
- I can distinguish reflected, stored, and DOM-based XSS.
    
- I understand the source–processing–sink model.
    
- I can explain why `innerHTML` requires care.
    
- I understand the difference between encoding, sanitization, and validation.
    
- I have attempted at least one beginner PortSwigger XSS lab.
    
- I can document the root cause and remediation.
    
- I can explain how to display untrusted text safely.
    

## What Comes Next?

**Access Control & IDOR — Beginner Practical Guide.**

You will learn how to assess whether the server properly checks who can access a particular user's records or perform a privileged action, using two controlled test accounts in an authorized lab.