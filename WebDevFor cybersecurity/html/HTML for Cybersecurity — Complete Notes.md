
WEB SECURITY
│
├── 1. HTML
├── 2. CSS
├── 3. JavaScript
├── 4. HTTP / HTTPS
├── 5. Requests & Responses
├── 6. Cookies & Sessions
├── 7. APIs
├── 8. Authentication & Authorization
├── 9. SQL & Databases
├── 10. Web Application Architecture
├── 11. Browser & DOM
├── 12. Web Security Concepts
├── 13. Common Vulnerabilities
├── 14. Burp Suite
├── 15. PortSwigger Labs
├── 16. CTF / Practice
└── 17. Web Pentesting Methodology













# HTML for Cybersecurity

> [!info] Goal
> Learn enough HTML to understand how web applications are structured, how user input enters a webpage, how forms send data, and how HTML connects with HTTP, JavaScript, browsers, and web vulnerabilities.

---

# 1. What is HTML?

**HTML = HyperText Markup Language**

HTML is a **markup language** used to define the structure of a webpage.

HTML is **not a programming language**.

It tells the browser things such as:

- This is a heading.
- This is a paragraph.
- This is a link.
- This is an image.
- This is a form.
- This is an input field.
- This is a button.

### HTML, CSS and JavaScript

Think of a webpage as:

**HTML → Structure**

**CSS → Appearance**

**JavaScript → Behaviour**

Example:

```html
<h1>Login</h1>
```

HTML creates the heading.

```css
h1 {
    color: blue;
}
```

CSS changes its appearance.

```javascript
alert("Hello");
```

JavaScript adds behaviour.

> [!tip] Cybersecurity connection
> A security tester needs to understand all three, but HTML is the starting point because it shows the structure and input points of a web application.

---

# 2. How a Browser Uses HTML

A simplified process:

```text
User
  ↓
Browser
  ↓
HTTP Request
  ↓
Web Server
  ↓
HTTP Response
  ↓
HTML
  ↓
Browser parses HTML
  ↓
DOM
  ↓
Webpage
```

The browser receives HTML and converts it into a structure called the **DOM (Document Object Model)**.

The DOM allows JavaScript and the browser to interact with webpage elements.

---

# 3. HTML Tags

An HTML tag usually looks like:

```html
<tag>
```

Examples:

```html
<h1>
<p>
<div>
<form>
<input>
<button>
```

Some elements have opening and closing tags:

```html
<h1>Cybersecurity</h1>
```

Here:

```text
<h1>       → opening tag
Cybersecurity → content
</h1>      → closing tag
```

---

# 4. HTML Elements

An HTML element is generally the complete structure:

```html
<h1>Cybersecurity</h1>
```

Here:

```text
<h1>               → opening tag
Cybersecurity      → content
</h1>              → closing tag
```

Together they form an **HTML element**.

### Tag vs Element

```text
Tag:
<h1>

Element:
<h1>Cybersecurity</h1>
```

---

# 5. Void Elements

Some HTML elements do not normally have a closing tag.

Examples:

```html
<input>
<img>
<br>
<hr>
<meta>
<link>
```

These are commonly called **void elements**.

Example:

```html
<input type="text">
```

Do not write:

```html
<input type="text"></input>
```

---

# 6. HTML Attributes

Attributes provide additional information about an HTML element.

General structure:

```html
<tag attribute="value">
```

Example:

```html
<input type="text">
```

Here:

```text
tag       → input
attribute → type
value     → text
```

Another example:

```html
<a href="https://example.com">Website</a>
```

Here:

```text
attribute → href
value     → https://example.com
```

---

# 7. Multiple Attributes

An element can have multiple attributes.

Example:

```html
<input
    type="text"
    id="username"
    name="username"
    placeholder="Enter username"
>
```

This input has:

```text
type
id
name
placeholder
```

### Important attributes for cybersecurity

Pay particular attention to:

```text
id
class
name
value
type
action
method
href
src
target
rel
placeholder
required
disabled
readonly
autocomplete
```

---

# 8. The `id` Attribute

`id` gives an element a unique identifier within a document.

Example:

```html
<input type="text" id="username">
```

The ID is:

```text
username
```

JavaScript can use the ID to find the element:

```javascript
document.getElementById("username")
```

CSS can also use the ID:

```css
#username {
    border: 1px solid black;
}
```

### Cybersecurity relevance

When inspecting a webpage, IDs help you understand:

- Which element is being referenced.
- How JavaScript may interact with the element.
- How CSS identifies the element.
- How the page is structured.

> [!warning]
> `id` does not automatically mean that the value is sent to the server.

For form submission, the `name` attribute is particularly important.

---

# 9. The `class` Attribute

`class` groups elements that share a style or behaviour.

Example:

```html
<input class="form-input">
<input class="form-input">
<button class="form-button">Login</button>
```

CSS can target the class:

```css
.form-input {
    padding: 10px;
}
```

JavaScript can also find elements by class.

```javascript
document.querySelector(".form-input")
```

### `id` vs `class`

```text
id
→ identifies a particular element

class
→ groups multiple elements
```

Example:

```html
<input id="username" class="form-input">
<input id="email" class="form-input">
```

Both inputs have the same class but different IDs.

---

# 10. The `name` Attribute ⭐

The `name` attribute is extremely important for forms.

Example:

```html
<input type="text" name="username">
```

If the user enters:

```text
admin
```

the submitted form data can contain:

```text
username=admin
```

Another example:

```html
<input type="password" name="password">
```

The submitted data can contain:

```text
password=123456
```

### Important distinction

```text
id
→ identifies the HTML element

name
→ identifies the form field when form data is submitted
```

This becomes very important when studying:

- HTTP requests
- Burp Suite
- Parameter manipulation
- SQL injection
- Authentication testing
- XSS
- CSRF

---

# 11. The `value` Attribute

`value` represents a value associated with an element.

Example:

```html
<input type="text" name="username" value="admin">
```

The input can initially contain:

```text
admin
```

Another example:

```html
<input type="hidden" name="role" value="user">
```

This is important for security testing because developers sometimes incorrectly assume that hidden values cannot be modified.

> [!warning] Important
> `type="hidden"` means the element is not normally visible on the page. It does **not** mean the value is secret or trusted.

A client can inspect and modify HTML.

---

# 12. The `placeholder` Attribute

Example:

```html
<input
    type="text"
    placeholder="Enter username"
>
```

The placeholder gives the user a hint.

It is **not the same as the value**.

```text
placeholder
→ instruction/hint

value
→ actual input value
```

---

# 13. The `type` Attribute

The `type` attribute changes the behaviour/type of an input.

Examples:

```html
<input type="text">
<input type="password">
<input type="email">
<input type="number">
<input type="checkbox">
<input type="radio">
<input type="file">
<input type="hidden">
<input type="submit">
```

For cybersecurity, especially understand:

```text
text
password
email
hidden
file
submit
```

---

# 14. HTML Comments

Comments are written as:

```html
<!-- This is a comment -->
```

The comment is normally not displayed as webpage content.

Example:

```html
<!-- Login form -->
<form>
    ...
</form>
```

### Cybersecurity relevance

Comments can accidentally reveal:

```text
Internal endpoints
Developer notes
Debug information
Test accounts
Temporary functionality
Technology information
```

Example:

```html
<!-- TODO: remove /admin/test -->
```

A security tester should inspect source code and look for accidental information disclosure.

> [!warning]
> Sensitive information such as passwords, API keys, tokens, or secrets should never be placed in HTML comments.

---

# 15. HTML Document Structure

A basic HTML document:

```html
<!DOCTYPE html>

<html>

<head>
    <title>My Website</title>
</head>

<body>

    <h1>Hello</h1>
    <p>Welcome.</p>

</body>

</html>
```

Structure:

```text
html
├── head
│   └── title
│
└── body
    ├── h1
    └── p
```

---

# 16. `<!DOCTYPE html>`

```html
<!DOCTYPE html>
```

This tells the browser that the document uses modern HTML.

It is a **document type declaration**, not a normal HTML element.

---

# 17. `<html>`

The `<html>` element is the root element of the document.

```html
<html>
    ...
</html>
```

Everything else normally exists inside it.

---

# 18. `<head>`

The `<head>` contains information about the webpage.

Example:

```html
<head>

    <title>Cybersecurity Lab</title>

    <meta charset="UTF-8">

    <link rel="stylesheet" href="style.css">

</head>
```

Common things inside `<head>`:

```text
title
meta
link
style
script
```

---

# 19. `<body>`

The `<body>` contains the main webpage content.

Example:

```html
<body>

    <h1>Cybersecurity Lab</h1>

    <p>Learning Web Security</p>

</body>
```

---

# 20. `<title>`

Example:

```html
<title>Login Page</title>
```

The title generally appears in the browser tab.

---

# 21. `<meta>`

`meta` provides metadata about the document.

Example:

```html
<meta charset="UTF-8">
```

Another example:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

You don't need to memorize every meta tag.

For cybersecurity, understand that `<meta>` can contain document/browser-related information and may be relevant when inspecting source.

---

# 22. Headings

HTML has six heading levels:

```html
<h1>Main Heading</h1>
<h2>Section</h2>
<h3>Subsection</h3>
<h4>Heading</h4>
<h5>Heading</h5>
<h6>Heading</h6>
```

Usually:

```text
h1
 ↓
h2
 ↓
h3
 ↓
h4
 ↓
h5
 ↓
h6
```

---

# 23. Paragraph

```html
<p>This is a paragraph.</p>
```

---

# 24. Links

Links are created using `<a>`.

```html
<a href="https://example.com">
    Visit Website
</a>
```

Important attribute:

```text
href
```

`href` specifies the destination.

### Relative URL

```html
<a href="/login">Login</a>
```

### Absolute URL

```html
<a href="https://example.com/login">
    Login
</a>
```

### Cybersecurity relevance

Links can help identify:

- Endpoints
- Parameters
- External domains
- Internal paths
- Application functionality

Example:

```html
<a href="/profile?id=123">Profile</a>
```

This tells you that the application may have:

```text
/profile
```

and a parameter:

```text
id=123
```

---

# 25. Images

```html
<img src="image.jpg" alt="Profile picture">
```

Important attributes:

```text
src
alt
```

`src` specifies the image source.

Example:

```html
<img src="/images/profile.jpg">
```

### Cybersecurity relevance

`src` can reveal paths and external resources.

---

# 26. `<div>`

`div` is a generic container.

Example:

```html
<div>
    <h1>Login</h1>
    <p>Enter your credentials.</p>
</div>
```

It is heavily used in modern web applications.

You will frequently see:

```html
<div>
    ...
</div>
```

when inspecting websites.

---

# 27. `<span>`

`span` is another generic container, commonly used for smaller inline content.

Example:

```html
<p>
    Username:
    <span>admin</span>
</p>
```

You don't need to focus heavily on the difference between `div` and `span` for cybersecurity.

Just be able to recognize them.

---

# 28. Nesting

HTML elements can exist inside other elements.

Example:

```html
<div>

    <h1>Login</h1>

    <form>

        <input type="text">

        <button>Login</button>

    </form>

</div>
```

Structure:

```text
div
└── h1
└── form
    ├── input
    └── button
```

This hierarchy becomes the DOM.

---

# 29. Parent and Child Elements

Consider:

```html
<form>
    <input type="text">
    <button>Login</button>
</form>
```

Here:

```text
form
├── input
└── button
```

The `<form>` is the **parent**.

The `<input>` and `<button>` are **children**.

---

# 30. Semantic HTML

Semantic elements describe their purpose.

Examples:

```html
<header>
<nav>
<main>
<section>
<article>
<aside>
<footer>
```

Example:

```html
<header>
    <h1>Security Blog</h1>
</header>

<main>
    <article>
        <h2>XSS</h2>
        <p>...</p>
    </article>
</main>

<footer>
    Copyright
</footer>
```

For cybersecurity, you don't need deep frontend knowledge here.

Just understand that semantic HTML gives meaning to page structure.

---

# 31. Forms ⭐⭐⭐⭐⭐

Forms are one of the most important HTML topics for web security.

Basic form:

```html
<form>

    <input type="text">

    <button type="submit">
        Submit
    </button>

</form>
```

A form collects user input.

---

# 32. The `<form>` Element

Example:

```html
<form action="/login" method="POST">
    ...
</form>
```

Two extremely important attributes:

```text
action
method
```

---

# 33. `action`

Example:

```html
<form action="/login">
```

`action` specifies where the form data is submitted.

Conceptually:

```text
Browser
   ↓
Form data
   ↓
/login
```

---

# 34. `method`

Common methods:

```text
GET
POST
```

Example:

```html
<form action="/search" method="GET">
```

Another:

```html
<form action="/login" method="POST">
```

This connects directly to HTTP.

---

# 35. GET Form

Example:

```html
<form action="/search" method="GET">

    <input type="text" name="q">

    <button type="submit">
        Search
    </button>

</form>
```

If the user searches for:

```text
admin
```

the request may conceptually become:

```text
/search?q=admin
```

The parameter is:

```text
q
```

The value is:

```text
admin
```

---

# 36. POST Form

Example:

```html
<form action="/login" method="POST">

    <input type="text" name="username">

    <input type="password" name="password">

    <button type="submit">
        Login
    </button>

</form>
```

The data is normally sent in the request body rather than being placed in the URL query string.

Conceptually:

```text
username=admin
password=example
```

> [!important]
> POST does **not** automatically mean secure. HTTPS, proper authentication, authorization, validation, and secure server-side handling are still required.

---

# 37. `<input>`

The `<input>` element is used to accept user input.

Examples:

```html
<input type="text">
<input type="password">
<input type="email">
<input type="number">
<input type="checkbox">
<input type="radio">
<input type="file">
<input type="hidden">
```

---

# 38. Text Input

```html
<input type="text" name="username">
```

Used for general text.

---

# 39. Password Input

```html
<input type="password" name="password">
```

The browser normally hides the characters visually.

> [!warning]
> `type="password"` only controls how the input is displayed. It does not itself encrypt the password.

Secure transmission requires HTTPS and secure server-side handling.

---

# 40. Email Input

```html
<input type="email" name="email">
```

The browser may perform basic client-side validation.

> [!important]
> Client-side validation should never be treated as the only security control. An attacker can send requests directly without using the webpage's interface.

---

# 41. Number Input

```html
<input type="number" name="age">
```

It is designed for numeric input.

Again, server-side validation is still required.

---

# 42. Checkbox

```html
<input type="checkbox" name="remember">
```

A checkbox can represent an option selected by the user.

---

# 43. Radio Button

Example:

```html
<input type="radio" name="role" value="user">
<input type="radio" name="role" value="admin">
```

The user normally chooses one option from the group.

> [!warning] Security relevance
> Never assume that a client-controlled value such as `role=admin` is trustworthy. Authorization must be enforced on the server.

---

# 44. Hidden Input ⭐⭐⭐⭐⭐

Example:

```html
<input type="hidden" name="user_id" value="123">
```

The user normally doesn't see it in the page.

But it is still present in the HTML.

A user can inspect the page and potentially modify it.

Therefore:

```text
Hidden ≠ Secret
```

and:

```text
Hidden ≠ Trusted
```

### Security principle

Anything controlled by the client should be treated as **untrusted input**.

---

# 45. File Input

```html
<input type="file" name="file">
```

Allows the user to select a file.

This becomes important when studying:

```text
File upload vulnerabilities
File type validation
Extension validation
Content validation
Path handling
Server-side file processing
```

---

# 46. `<button>`

Example:

```html
<button>Login</button>
```

More explicit:

```html
<button type="submit">
    Login
</button>
```

Common types:

```text
submit
button
reset
```

---

# 47. `<textarea>`

Used for larger text input.

```html
<textarea name="comment"></textarea>
```

This becomes relevant when studying:

```text
Comments
User-generated content
Stored XSS
Input validation
Output encoding
```

---

# 48. `<select>` and `<option>`

Example:

```html
<select name="country">

    <option value="india">
        India
    </option>

    <option value="usa">
        USA
    </option>

</select>
```

The submitted value may be:

```text
country=india
```

### Security relevance

Client-controlled selections must still be validated server-side.

A user can modify the request regardless of what options the webpage displays.

---

# 49. The `required` Attribute

Example:

```html
<input type="text" name="username" required>
```

This tells the browser that the field should not normally be empty when submitting the form.

> [!warning]
> `required` is client-side validation. It is not a replacement for server-side validation.

---

# 50. `disabled`

Example:

```html
<input
    type="text"
    name="username"
    disabled
>
```

The element is disabled in the browser.

Again, client-side restrictions should not be considered a security boundary.

---

# 51. `readonly`

Example:

```html
<input
    type="text"
    name="username"
    value="admin"
    readonly
>
```

The browser prevents normal editing through the UI.

But this does not mean the server can trust the value.

---

# 52. `autocomplete`

Example:

```html
<input
    type="text"
    name="username"
    autocomplete="username"
>
```

This controls browser autocomplete behaviour.

You don't need to deeply study it yet.

---

# 53. Complete Login Form

A basic login form:

```html
<form action="/login" method="POST">

    <label for="username">
        Username
    </label>

    <input
        type="text"
        id="username"
        name="username"
        placeholder="Enter username"
        required
    >

    <label for="password">
        Password
    </label>

    <input
        type="password"
        id="password"
        name="password"
        placeholder="Enter password"
        required
    >

    <button type="submit">
        Login
    </button>

</form>
```

As a cybersecurity student, identify:

```text
Form:
<form>

Endpoint:
action="/login"

Method:
POST

Username parameter:
name="username"

Password parameter:
name="password"

Submit:
<button type="submit">
```

---

# 54. `<label>`

Example:

```html
<label for="username">
    Username
</label>

<input
    type="text"
    id="username"
>
```

The `for` attribute connects the label with the input's `id`.

```text
label for="username"
        ↓
input id="username"
```

---

# 55. HTML Entities

Some characters have special meaning in HTML.

Examples:

```text
<  → &lt;
>  → &gt;
&  → &amp;
"  → &quot;
'  → &#39;
```

Example:

```html
&lt;script&gt;
```

can be displayed as:

```text
<script>
```

### Cybersecurity relevance

HTML encoding becomes important when studying:

- XSS
- Output encoding
- HTML injection
- Context-sensitive escaping

---

# 56. URL Basics in HTML

A link may contain:

```html
<a href="/search?q=admin">
    Search
</a>
```

Break it down:

```text
/search
   ↓
path

?
   ↓
query begins

q=admin
   ↓
parameter=value
```

This is important when you start studying HTTP.

---

# 57. Relative vs Absolute URLs

### Relative

```html
<a href="/login">
    Login
</a>
```

### Absolute

```html
<a href="https://example.com/login">
    Login
</a>
```

Relative URLs are very common in web applications.

---

# 58. `<iframe>`

An iframe embeds another webpage/document.

Example:

```html
<iframe src="/page.html"></iframe>
```

It can be used to embed content from another location.

### Security relevance

Understand the concept because it connects with:

```text
Clickjacking
Frame restrictions
Content Security Policy
Same-Origin Policy
X-Frame-Options
```

You will study these later.

---

# 59. `<script>`

JavaScript can be included using:

```html
<script>
    alert("Hello");
</script>
```

Or an external JavaScript file:

```html
<script src="script.js"></script>
```

### Cybersecurity relevance

This is extremely important because JavaScript is involved in:

```text
DOM manipulation
Client-side logic
Authentication flows
API calls
Browser storage
XSS
DOM XSS
```

---

# 60. `<link>`

Used to link external resources.

Example:

```html
<link rel="stylesheet" href="style.css">
```

You will commonly see it when inspecting webpages.

---

# 61. `<style>`

CSS can also be written directly inside HTML:

```html
<style>

    body {
        font-family: Arial;
    }

</style>
```

You don't need advanced CSS for your cybersecurity goal.

---

# 62. HTML Source Code

A webpage has source HTML that can be inspected.

You can use:

```text
Right click → View Page Source
```

or browser Developer Tools.

Look for:

```text
Forms
Inputs
Links
Comments
JavaScript
Endpoints
Hidden fields
IDs
Names
External resources
```

---

# 63. Browser Developer Tools

Open Developer Tools using:

```text
F12
```

or:

```text
Ctrl + Shift + I
```

Important tabs:

```text
Elements
Console
Network
Application
Sources
```

For now focus on:

```text
Elements
Network
```

Later:

```text
Console
Application
Sources
```

---

# 64. Elements Tab

The Elements tab shows the current DOM.

For example:

```html
<form action="/login" method="POST">

    <input
        type="text"
        name="username"
    >

</form>
```

You can inspect:

```text
Elements
Attributes
Values
Classes
IDs
Forms
Inputs
```

---

# 65. Source vs DOM

An important concept:

```text
Page Source
     ↓
Original HTML received/loaded

DOM
     ↓
Current document structure after browser processing and JavaScript changes
```

They are not always exactly the same.

JavaScript can dynamically modify the DOM.

This becomes important in DOM-based security testing.

---

# 66. Client-Side vs Server-Side

One of the most important security concepts:

```text
Client
↓
Browser
↓
HTML
↓
JavaScript
```

versus:

```text
Server
↓
Backend
↓
Database
```

Anything in the client is potentially visible and controllable by the user.

Therefore:

```text
Client-side controls
≠
Security boundary
```

---

# 67. Never Trust Client-Side HTML

Suppose a page contains:

```html
<input
    type="hidden"
    name="role"
    value="user"
>
```

The developer may intend:

```text
role = user
```

But the browser belongs to the user.

The user can inspect the HTML.

Therefore the server must **not** trust the value simply because it came from a hidden field.

The server must enforce:

```text
Authentication
Authorization
Validation
Business rules
```

---

# 68. HTML and HTTP Connection

Consider:

```html
<form action="/login" method="POST">

    <input
        type="text"
        name="username"
    >

    <input
        type="password"
        name="password"
    >

    <button type="submit">
        Login
    </button>

</form>
```

The conceptual flow is:

```text
User enters data
       ↓
HTML form
       ↓
Browser creates HTTP request
       ↓
POST /login
       ↓
Form data
       ↓
Server
       ↓
Application
```

This is the bridge from **HTML to HTTP**.

---

# 69. HTML and Parameters

Example:

```html
<input type="text" name="username">
```

The important parameter is:

```text
username
```

Example URL:

```text
/search?q=admin
```

Parameter:

```text
q
```

Example API request:

```text
/api/user?id=10
```

Parameter:

```text
id
```

A security tester should learn to identify parameters because parameters often carry user-controlled data.

---

# 70. HTML and Input

User input can come from:

```text
Text fields
Password fields
Search fields
Comments
File uploads
Select fields
Checkboxes
URL parameters
Form fields
```

Security testing asks:

```text
Where does the input go?
How is it processed?
Is it validated?
Is it stored?
Is it reflected?
Is it executed?
```

---

# 71. HTML and XSS

HTML is closely connected with Cross-Site Scripting.

Conceptually:

```text
Attacker-controlled input
          ↓
Web application
          ↓
HTML response
          ↓
Browser
          ↓
Browser interprets the content
```

If an application incorrectly handles untrusted input, it can potentially lead to XSS.

You will study this separately.

Do not memorize payloads at this stage.

First understand:

```text
Input
 ↓
Processing
 ↓
Output
 ↓
Browser interpretation
```

---

# 72. HTML Injection

HTML injection occurs when untrusted input is inserted into HTML in an unsafe way.

Conceptual example:

```text
User input
   ↓
Application
   ↓
HTML page
   ↓
Browser
```

This is related to XSS, but they are not identical concepts.

We will study the distinction later.

---

# 73. HTML and File Uploads

HTML:

```html
<input type="file" name="file">
```

can allow users to upload files.

Security testing eventually considers:

```text
File extension validation
Content validation
MIME type handling
File size restrictions
Filename handling
Storage location
Execution possibilities
Access control
```

Do not assume that a browser's file picker provides security.

---

# 74. HTML Security Principles

Remember these principles:

### Principle 1

```text
Client-controlled input is untrusted.
```

### Principle 2

```text
Hidden does not mean secret.
```

### Principle 3

```text
Client-side validation is not sufficient security.
```

### Principle 4

```text
HTML does not enforce authorization.
```

### Principle 5

```text
The server must validate and enforce security controls.
```

### Principle 6

```text
HTTPS protects data in transit but does not make an application logically secure.
```

---

# 75. HTML Elements You Should Know

## Must Know

```text
html
head
body
title
h1-h6
p
a
img
div
span
form
input
button
label
textarea
select
option
script
iframe
meta
link
```

## Recognize but don't deeply study yet

```text
header
nav
main
section
article
aside
footer
table
ul
ol
li
```

---

# 76. Attributes You Should Know

## Very Important

```text
id
class
name
value
type
action
method
href
src
```

## Important

```text
placeholder
required
disabled
readonly
autocomplete
target
rel
for
```

## Recognize

```text
alt
title
width
height
```

---

# 77. Cybersecurity-Focused HTML Checklist

You should eventually be able to look at HTML and identify:

```text
[ ] Forms
[ ] Form action
[ ] Form method
[ ] Input fields
[ ] Input types
[ ] Input names
[ ] Input values
[ ] Hidden fields
[ ] IDs
[ ] Classes
[ ] Links
[ ] URL parameters
[ ] Comments
[ ] JavaScript files
[ ] External resources
[ ] Iframes
[ ] File upload fields
[ ] Client-side validation
```

---

# 78. What You Do NOT Need to Master

For cybersecurity, you do NOT need to spend significant time on:

```text
❌ Advanced CSS
❌ UI/UX design
❌ Animations
❌ Pixel-perfect webpages
❌ Advanced responsive design
❌ Bootstrap
❌ Tailwind
❌ React
❌ Angular
❌ Vue
❌ Frontend architecture
```

You should eventually be able to recognize these technologies, but they are not the goal of your HTML learning.

---

# 79. What You Should Be Able to Do After HTML

Before moving to the next stage, you should be able to:

### Read HTML

Given:

```html
<form action="/login" method="POST">

    <input
        type="text"
        name="username"
    >

    <input
        type="password"
        name="password"
    >

    <button type="submit">
        Login
    </button>

</form>
```

You should immediately identify:

```text
Form endpoint → /login
Method → POST
Username parameter → username
Password parameter → password
Submit button → Login
```

---

### Inspect HTML

You should be able to use Developer Tools and find:

```text
Forms
Inputs
Names
Values
IDs
Classes
Links
Comments
Scripts
Hidden fields
```

---

### Understand the security perspective

You should think:

```text
Where does user input enter?
        ↓
What parameter represents it?
        ↓
Where is it sent?
        ↓
What happens on the server?
        ↓
Is it reflected?
        ↓
Is it stored?
        ↓
Does JavaScript process it?
```

---

# 80. HTML → Next Topics

Your web-security learning path now becomes:

```text
HTML
  ↓
CSS basics
  ↓
JavaScript
  ↓
HTTP
  ↓
Requests & Responses
  ↓
Cookies & Sessions
  ↓
APIs
  ↓
Authentication
  ↓
Authorization
  ↓
SQL
  ↓
Browser Security
  ↓
Web Vulnerabilities
  ↓
Burp Suite
  ↓
PortSwigger Labs
  ↓
Web Pentesting
```

---

# 81. HTML Practice Projects

Don't only read the notes.

Build these small pages:

## Project 1 — Login Page

```text
Username
Password
Login
```

Focus on:

```text
form
input
name
id
action
method
```

---

## Project 2 — Registration Page

Include:

```text
Username
Email
Password
Confirm Password
Gender
Country
Terms checkbox
Register button
```

---

## Project 3 — Search Page

Create:

```text
Search box
Search button
```

Example:

```html
<form action="/search" method="GET">

    <input
        type="text"
        name="q"
        placeholder="Search"
    >

    <button type="submit">
        Search
    </button>

</form>
```

Understand:

```text
/search?q=...
```

---

## Project 4 — Comment Page

Create:

```html
<form>
    <textarea name="comment"></textarea>

    <button type="submit">
        Submit Comment
    </button>
</form>
```

This will later help you understand **stored XSS**.

---

## Project 5 — File Upload Page

Create:

```html
<form
    action="/upload"
    method="POST"
    enctype="multipart/form-data"
>

    <input
        type="file"
        name="file"
    >

    <button type="submit">
        Upload
    </button>

</form>
```

This will later help you understand **file-upload security**.

---

# 82. HTML Notes You Must Remember

If you don't remember every HTML tag, that's okay.

These are the important concepts:

```text
HTML
 ↓
Elements
 ↓
Attributes
 ↓
Forms
 ↓
Inputs
 ↓
Parameters
 ↓
HTTP
 ↓
Server
```

Especially remember:

```text
id
name
value
action
method
type
href
src
```

And these security principles:

```text
Client input is untrusted.

Hidden does not mean secret.

Client-side validation is not security.

The server must enforce authorization.

HTML is only one part of a web application.
```

---

# 83. Quick Revision

### What is HTML?

A markup language used to structure webpages.

### What is a tag?

Example:

```html
<h1>
```

### What is an element?

Example:

```html
<h1>Hello</h1>
```

### What is an attribute?

Additional information:

```html
<input type="text">
```

### What is `id`?

Identifies an HTML element.

### What is `class`?

Groups elements.

### What is `name`?

Important for identifying form fields during submission.

### What is `value`?

Represents a value associated with an element.

### What is `action`?

Specifies where a form submits data.

### What is `method`?

Specifies how the form submits data, commonly GET or POST.

### What is a hidden input?

An input that isn't normally displayed, but is still part of the page and can be manipulated by the client.

### Is hidden data secure?

No.

### Is client-side validation enough?

No.

### Is HTML a programming language?

No.

---

# 84. Final Cybersecurity Mental Model

Whenever you inspect HTML, don't just think:

> "What does this webpage look like?"

Think:

```text
What functionality does this page provide?
             ↓
Where does user input enter?
             ↓
What are the parameter names?
             ↓
Where is the input sent?
             ↓
GET or POST?
             ↓
What endpoint receives it?
             ↓
Does the server trust the input?
             ↓
Is the input stored?
             ↓
Is the input reflected?
             ↓
Does JavaScript process it?
             ↓
What HTTP request is generated?
             ↓
What security controls exist?
```

That is the beginning of the **web-pentester mindset**.

---

# HTML Completion Checklist

Before moving on, you should be comfortable with:

- [ ] What HTML is
- [ ] Tags
- [ ] Elements
- [ ] Attributes
- [ ] Nesting
- [ ] `id`
- [ ] `class`
- [ ] `name`
- [ ] `value`
- [ ] `type`
- [ ] `href`
- [ ] `src`
- [ ] HTML comments
- [ ] `html`
- [ ] `head`
- [ ] `body`
- [ ] `meta`
- [ ] Headings
- [ ] Paragraphs
- [ ] Links
- [ ] Images
- [ ] `div`
- [ ] `span`
- [ ] Forms
- [ ] `action`
- [ ] `method`
- [ ] GET forms
- [ ] POST forms
- [ ] Text inputs
- [ ] Password inputs
- [ ] Hidden inputs
- [ ] File inputs
- [ ] Checkbox
- [ ] Radio
- [ ] `textarea`
- [ ] `select`
- [ ] `option`
- [ ] Buttons
- [ ] Labels
- [ ] `required`
- [ ] `disabled`
- [ ] `readonly`
- [ ] Basic URLs
- [ ] Query parameters
- [ ] Developer Tools
- [ ] Elements tab
- [ ] Page source
- [ ] DOM concept
- [ ] Client-side vs server-side
- [ ] Why hidden fields aren't secure
- [ ] Why client-side validation isn't security
- [ ] How HTML connects to HTTP
- [ ] How forms create user input/parameters
- [ ] Basic relationship between HTML and XSS
- [ ] Basic relationship between HTML and file-upload security

> [!success] You're done with HTML when...
> You can open an unfamiliar webpage, inspect its HTML, identify its forms and inputs, understand what the important attributes do, recognize user-controlled values, and explain how those values could eventually become part of an HTTP request.

# Next

**HTML → CSS Basics → JavaScript**

The next major security-focused topic after the HTML foundation should be **JavaScript**, because JavaScript + DOM + browser behaviour are essential for understanding XSS and modern web applications.