# JavaScript for Cybersecurity — Part 5: Events, Forms & Client-Side Validation

> [!info] Goal
> Learn how JavaScript reacts to user actions, handles forms and input, performs client-side validation, and moves data from the browser into JavaScript.
>
> The cybersecurity goal is to understand:
>
> ```text
> User Input
>      ↓
> HTML Form
>      ↓
> JavaScript Event
>      ↓
> JavaScript Processing
>      ↓
> DOM / HTTP Request
> ```
>
> This is important for understanding authentication, input handling, DOM-based vulnerabilities, XSS, API requests, and client-side security controls.

---

# 1. What Is an Event?

An **event** is something that happens in the browser.

Examples:

```text
User clicks a button
User types something
User submits a form
User changes a value
User presses a keyboard key
Page finishes loading
Mouse moves over an element
```

JavaScript can detect these events and execute code.

Example:

```html
<button id="loginBtn">
    Login
</button>
```

```javascript
const button = document.getElementById("loginBtn");

button.addEventListener("click", function () {
    console.log("Login button clicked");
});
```

Flow:

```text
User clicks button
       ↓
click event occurs
       ↓
JavaScript detects event
       ↓
Function runs
```

---

# 2. Why Events Matter in Cybersecurity

Modern web applications are heavily event-driven.

For example:

```text
User enters username
        ↓
input event
        ↓
JavaScript processes username
        ↓
Validation
        ↓
API request
        ↓
Server
```

A security tester should understand:

```text
What event triggers the code?
What input is being processed?
Where does that input go?
Does JavaScript modify it?
Does JavaScript send it somewhere?
Does it reach a dangerous DOM sink?
```

---

# 3. `addEventListener()`

The preferred way to attach an event handler is:

```javascript
element.addEventListener("event", function () {
    // code
});
```

Example:

```javascript
const button = document.getElementById("btn");

button.addEventListener("click", function () {
    console.log("Clicked");
});
```

Structure:

```text
element
   ↓
addEventListener()
   ↓
event type
   ↓
function
```

---

# 4. Common Events

You should recognize these:

| Event | Meaning |
|---|---|
| `click` | User clicks |
| `input` | Input value changes while typing |
| `change` | Value changes and the change is committed |
| `submit` | Form is submitted |
| `keydown` | Keyboard key is pressed |
| `keyup` | Keyboard key is released |
| `mouseover` | Mouse moves over element |
| `focus` | Element receives focus |
| `blur` | Element loses focus |
| `load` | Resource/page finishes loading |
| `DOMContentLoaded` | HTML document has been parsed |

For cybersecurity, focus especially on:

```text
click
input
change
submit
keydown
DOMContentLoaded
```

---

# 5. Click Event

HTML:

```html
<button id="btn">
    Click Me
</button>
```

JavaScript:

```javascript
const button = document.getElementById("btn");

button.addEventListener("click", function () {
    console.log("Button clicked");
});
```

The code inside the function runs when the button is clicked.

---

# 6. Input Event ⭐⭐⭐⭐⭐

The `input` event happens when the value of an input changes.

HTML:

```html
<input id="username">
```

JavaScript:

```javascript
const username = document.getElementById("username");

username.addEventListener("input", function () {
    console.log(username.value);
});
```

If the user types:

```text
admin
```

JavaScript can observe the value as it changes.

Conceptually:

```text
User types
   ↓
input event
   ↓
JavaScript reads .value
```

### Cybersecurity relevance

This is important because sensitive or user-controlled data may flow through JavaScript.

For example:

```text
Search input
     ↓
input event
     ↓
JavaScript
     ↓
DOM
```

or:

```text
Username
     ↓
input event
     ↓
JavaScript
     ↓
API request
```

---

# 7. Reading Input Values

HTML:

```html
<input id="username">
```

JavaScript:

```javascript
const username =
    document.getElementById("username");

console.log(username.value);
```

The `.value` property gives the current value.

Example:

```text
User enters:
admin

username.value:
"admin"
```

---

# 8. Input Value Is User-Controlled

This is a very important security concept.

If:

```javascript
const input = document.getElementById("username");

const value = input.value;
```

then:

```text
value
```

is controlled by the user.

Therefore:

```text
input.value
    ↓
UNTRUSTED DATA
```

It does not matter that JavaScript reads it.

JavaScript running in the browser is also running in an environment controlled by the user.

---

# 9. `change` Event

Example:

```html
<select id="country">

    <option value="india">India</option>
    <option value="usa">USA</option>

</select>
```

JavaScript:

```javascript
const country =
    document.getElementById("country");

country.addEventListener("change", function () {
    console.log(country.value);
});
```

When the user changes the selection, the event runs.

---

# 10. `submit` Event ⭐⭐⭐⭐⭐

Forms have a special event:

```text
submit
```

HTML:

```html
<form id="loginForm">

    <input
        id="username"
        name="username"
    >

    <input
        id="password"
        name="password"
        type="password"
    >

    <button type="submit">
        Login
    </button>

</form>
```

JavaScript:

```javascript
const form =
    document.getElementById("loginForm");

form.addEventListener("submit", function () {
    console.log("Form submitted");
});
```

The event occurs when the form is submitted.

---

# 11. Why Use the Form's `submit` Event?

You may see code like:

```javascript
button.addEventListener("click", ...)
```

But for forms, it is usually better to understand:

```javascript
form.addEventListener("submit", ...)
```

because a form can be submitted in different ways.

For example:

```text
Click submit button
        OR
Press Enter
        ↓
Form submission
```

The `submit` event represents the actual form submission.

---

# 12. `preventDefault()`

Normally, submitting a form may cause the browser to perform its default action.

JavaScript can stop that default behaviour:

```javascript
form.addEventListener("submit", function (event) {

    event.preventDefault();

});
```

`preventDefault()` means:

> Stop the browser's normal/default action for this event.

---

# 13. Why `preventDefault()` Is Important

Example:

```javascript
form.addEventListener("submit", function (event) {

    event.preventDefault();

    console.log("Form submission stopped");

});
```

The form does not proceed with its normal submission.

This allows JavaScript to:

```text
Read input
      ↓
Validate input
      ↓
Process input
      ↓
Possibly send an API request
```

This pattern is extremely common in modern web applications.

---

# 14. Important Security Lesson

Suppose a login form contains:

```javascript
form.addEventListener("submit", function (event) {

    event.preventDefault();

    // validation
});
```

A beginner may think:

> "The JavaScript prevents invalid logins."

Not necessarily.

The JavaScript only controls what happens through **that browser interface**.

An attacker can potentially interact with the server through:

```text
Burp Suite
HTTP client
Browser DevTools
Custom script
Direct HTTP requests
```

Therefore:

```text
JavaScript validation
        ≠
Server-side security
```

---

# 15. Event Object

Event handlers can receive an event object.

Example:

```javascript
button.addEventListener("click", function (event) {

    console.log(event);

});
```

The event object contains information about the event.

You should recognize:

```text
event.target
event.currentTarget
event.type
event.preventDefault()
```

---

# 16. `event.target`

`event.target` refers to the element that triggered the event.

Example:

```javascript
button.addEventListener("click", function (event) {

    console.log(event.target);

});
```

If the button was clicked:

```text
event.target
      ↓
<button>
```

---

# 17. `event.currentTarget`

`event.currentTarget` refers to the element whose event listener is currently running.

Example:

```javascript
button.addEventListener("click", function (event) {

    console.log(event.currentTarget);

});
```

For a simple listener attached directly to the button:

```text
target
   ↓
button

currentTarget
   ↓
button
```

They become more interesting when event bubbling is involved.

---

# 18. Event Bubbling

Events can travel through the DOM hierarchy.

Example:

```html
<div id="parent">

    <button id="child">
        Click
    </button>

</div>
```

Conceptually:

```text
button
  ↓
parent div
  ↓
body
  ↓
document
```

This upward movement is called **event bubbling**.

You do not need to master event propagation yet.

Just understand that an event can move through parent elements.

---

# 19. Event Capturing

Events can also travel from parent toward the target during the capturing phase.

Simplified:

```text
Capturing:

document
   ↓
parent
   ↓
button
```

Then:

```text
Target
```

Then bubbling can occur:

```text
button
   ↓
parent
   ↓
document
```

For cybersecurity, recognition is enough at this stage.

---

# 20. Event Delegation

Instead of attaching listeners to many individual elements, JavaScript can sometimes attach one listener to a parent.

Example:

```html
<div id="container">

    <button>One</button>
    <button>Two</button>
    <button>Three</button>

</div>
```

JavaScript:

```javascript
const container =
    document.getElementById("container");

container.addEventListener("click", function (event) {

    console.log(event.target);

});
```

The parent can observe clicks from its children.

This is called **event delegation**.

You mainly need to recognize it when reading application JavaScript.

---

# 21. Keyboard Events

Important events:

```text
keydown
keyup
```

Example:

```javascript
document.addEventListener("keydown", function (event) {

    console.log(event.key);

});
```

If the user presses:

```text
A
```

the event may provide:

```text
event.key → "a"
```

---

# 22. Why Keyboard Events Matter

Keyboard events can be used for:

```text
Search boxes
Shortcuts
Form controls
Interactive applications
Client-side input processing
```

From a security perspective, you may encounter JavaScript that processes user input based on keyboard events.

Again:

```text
User input
    ↓
Event
    ↓
JavaScript
    ↓
Processing
```

---

# 23. `DOMContentLoaded`

JavaScript may need to wait until the HTML has been parsed.

Example:

```javascript
document.addEventListener(
    "DOMContentLoaded",
    function () {

        console.log("DOM is ready");

    }
);
```

This means:

> Run this code after the HTML document has been parsed.

---

# 24. Why `DOMContentLoaded` Matters

Consider:

```html
<button id="btn">
    Click
</button>
```

JavaScript may try:

```javascript
const button =
    document.getElementById("btn");
```

If the JavaScript executes before the element exists, the result may not be what the developer expects.

Therefore applications may use:

```javascript
DOMContentLoaded
```

to wait until the DOM is ready.

---

# 25. Forms and JavaScript

A typical modern form can look like:

```text
HTML Form
    ↓
User enters input
    ↓
JavaScript listens for submit
    ↓
JavaScript reads values
    ↓
JavaScript validates
    ↓
JavaScript modifies data
    ↓
API request
    ↓
Server
```

This is one of the most important flows for web security.

---

# 26. Getting Form Elements

HTML:

```html
<form id="loginForm">

    <input
        id="username"
        name="username"
    >

    <input
        id="password"
        name="password"
        type="password"
    >

</form>
```

JavaScript:

```javascript
const form =
    document.getElementById("loginForm");

const username =
    document.getElementById("username");

const password =
    document.getElementById("password");
```

Now JavaScript can access the form and its fields.

---

# 27. Reading Form Values

```javascript
console.log(username.value);
console.log(password.value);
```

If the user enters:

```text
Username:
admin

Password:
example123
```

JavaScript can read:

```text
username.value
→ "admin"

password.value
→ "example123"
```

> [!warning]
> Password values are sensitive data. Do not log real passwords to the console or store them unnecessarily.

---

# 28. Client-Side Validation

Client-side validation means checking user input in the browser before sending or processing it.

Example:

```javascript
if (username.value === "") {

    console.log("Username required");

}
```

Another:

```javascript
if (password.value.length < 8) {

    console.log("Password too short");

}
```

---

# 29. Why Client-Side Validation Exists

It can improve:

```text
User experience
Error messages
Form usability
Immediate feedback
```

Example:

```text
User enters invalid email
        ↓
Browser immediately shows:
"Enter a valid email"
```

This is convenient.

But it is **not a security boundary**.

---

# 30. Client-Side Validation Can Be Bypassed ⭐⭐⭐⭐⭐

Suppose JavaScript contains:

```javascript
if (age < 18) {
    alert("Not allowed");
    return;
}
```

A developer might think:

```text
Users under 18 cannot access the feature.
```

But the check happens in the browser.

The user controls the browser.

They may be able to:

```text
Modify JavaScript
Disable JavaScript
Change DOM values
Change requests
Send requests directly
Use Burp Suite
```

Therefore:

```text
Client-side validation
        ↓
Useful for UX
        ↓
NOT sufficient for security
```

---

# 31. Example: Minimum Password Length

JavaScript:

```javascript
if (password.value.length < 8) {

    alert("Password must be at least 8 characters");

    return;
}
```

This can improve user experience.

But the server must also check:

```text
Is the password acceptable?
Are the authentication rules satisfied?
Is the account allowed to perform this action?
```

---

# 32. HTML Validation vs JavaScript Validation

HTML itself provides some validation:

```html
<input
    type="email"
    required
    minlength="8"
>
```

JavaScript can also validate:

```javascript
if (email.value === "") {
    // error
}
```

Both are client-side controls.

The server must still validate the submitted data.

---

# 33. Common HTML Validation Attributes

Recognize these:

```text
required
minlength
maxlength
min
max
pattern
type
```

Example:

```html
<input
    type="text"
    minlength="3"
    maxlength="20"
    required
>
```

---

# 34. `pattern`

Example:

```html
<input
    type="text"
    pattern="[A-Za-z]+"
>
```

This tells the browser that the input should match a pattern.

But remember:

```text
pattern validation
        ↓
browser-side
        ↓
not a security boundary
```

The server must validate the input independently.

---

# 35. Email Validation

HTML:

```html
<input
    type="email"
    name="email"
    required
>
```

The browser may perform basic email-format validation.

But:

```text
type="email"
```

does not prove:

```text
The email exists.
The user owns the email.
The account belongs to that user.
```

Those are application/server-side concerns.

---

# 36. FormData ⭐⭐⭐⭐⭐

JavaScript provides the `FormData` object for collecting form data.

Example:

```javascript
const form =
    document.getElementById("loginForm");

const data = new FormData(form);
```

Conceptually:

```text
HTML form
    ↓
FormData
    ↓
Collection of form fields
```

---

# 37. Reading FormData

Example:

```javascript
const data = new FormData(form);

console.log(data.get("username"));
```

If:

```text
username = admin
```

then:

```javascript
data.get("username")
```

returns:

```text
admin
```

---

# 38. Why `name` Matters for FormData

Consider:

```html
<input
    id="username"
    name="username"
>
```

The `name` is important when collecting form data.

For example:

```javascript
const data = new FormData(form);

data.get("username");
```

The important connection is:

```text
HTML name
     ↓
FormData key
     ↓
Submitted parameter
```

---

# 39. FormData Mental Model

Example:

```html
<input name="username">
<input name="email">
```

Conceptually:

```text
FormData

username → value
email    → value
```

This is useful when reading JavaScript that constructs requests.

---

# 40. FormData and File Uploads

`FormData` can also represent file inputs.

HTML:

```html
<input
    type="file"
    name="file"
>
```

JavaScript:

```javascript
const data = new FormData(form);
```

The form data can contain:

```text
text fields
+
file data
```

This becomes important later when studying file-upload security.

---

# 41. GET vs POST from JavaScript

A JavaScript application may send data using:

```text
GET
POST
PUT
PATCH
DELETE
```

You will study HTTP methods deeply later.

For now remember:

```text
HTML form
    ↓
GET / POST

JavaScript application
    ↓
Can send many HTTP methods
```

---

# 42. Form Submission vs API Request

Traditional form:

```text
Submit form
    ↓
Browser navigates/submits
    ↓
Server
```

Modern web application:

```text
Submit form
    ↓
JavaScript intercepts submit
    ↓
preventDefault()
    ↓
JavaScript creates request
    ↓
API
    ↓
Server
```

This is extremely common in modern applications.

---

# 43. Example Modern Login Flow

HTML:

```html
<form id="loginForm">

    <input
        id="username"
        name="username"
    >

    <input
        id="password"
        name="password"
        type="password"
    >

    <button type="submit">
        Login
    </button>

</form>
```

JavaScript:

```javascript
const form =
    document.getElementById("loginForm");

form.addEventListener("submit", function (event) {

    event.preventDefault();

    const username =
        document.getElementById("username").value;

    const password =
        document.getElementById("password").value;

    console.log(username);
});
```

Flow:

```text
User enters credentials
        ↓
Submit
        ↓
submit event
        ↓
preventDefault()
        ↓
JavaScript reads values
        ↓
JavaScript processes data
        ↓
Potential API request
```

---

# 44. Security Analysis of This Flow

When looking at JavaScript like this, ask:

```text
Where does input come from?
```

Answer:

```text
HTML input
```

Then:

```text
How is it read?
```

Answer:

```javascript
.value
```

Then:

```text
What happens next?
```

Possibilities:

```text
Validation
DOM modification
Storage
API request
Logging
Encoding
Decoding
```

This is the beginning of **data-flow analysis**.

---

# 45. User Input → JavaScript

Think of:

```javascript
const value = input.value;
```

as:

```text
SOURCE
```

because data originates from user input.

For example:

```text
<input>
   ↓
.value
   ↓
JavaScript variable
```

The value should be treated as untrusted.

---

# 46. User Input → DOM

Example:

```javascript
const value = input.value;

element.textContent = value;
```

Flow:

```text
User input
    ↓
input.value
    ↓
value
    ↓
textContent
    ↓
DOM
```

Because `textContent` treats the value as text, this is generally safer than inserting the value as HTML.

---

# 47. User Input → `innerHTML`

Example:

```javascript
const value = input.value;

element.innerHTML = value;
```

Flow:

```text
User input
    ↓
input.value
    ↓
value
    ↓
innerHTML
    ↓
HTML parsing
```

This is security-sensitive.

If untrusted data reaches an HTML-parsing sink, you need to investigate how the application handles it.

This is a major concept for **DOM-based XSS**.

---

# 48. Validation Does Not Make Data Trusted

Consider:

```javascript
if (username.value.length > 0) {

    element.innerHTML = username.value;

}
```

The developer validated:

```text
length > 0
```

But that does not mean the value is safe HTML.

Important:

```text
Validation
    ≠
Sanitization
    ≠
Encoding
    ≠
Authorization
```

These are different security concepts.

---

# 49. Client-Side Restrictions

You may encounter:

```html
<input disabled>
```

or:

```html
<input readonly>
```

or:

```javascript
button.disabled = true;
```

These control the browser interface.

They do not automatically prevent a user from constructing a different request.

Therefore:

```text
UI restriction
      ≠
Server-side authorization
```

---

# 50. Fake Admin Example

Suppose a page contains:

```html
<button id="adminButton" disabled>
    Admin Panel
</button>
```

A beginner may think:

```text
The user cannot access the admin panel.
```

But the disabled button only affects the interface.

The real security question is:

```text
Does the server check whether the user is authorized?
```

Correct security model:

```text
Browser
   ↓
Request
   ↓
Server
   ↓
Authorization check
   ↓
Allow / Deny
```

---

# 51. Client-Side Role Checks

You may see JavaScript like:

```javascript
if (userRole === "admin") {
    showAdminPanel();
}
```

This may control what the user sees.

But it should not be the actual authorization mechanism.

The server should independently verify:

```text
Is this user authenticated?
        ↓
Is this user authorized?
        ↓
Is this requested action allowed?
```

---

# 52. Important Security Principle

Always remember:

> **The browser is controlled by the user.**

Therefore assume the user can potentially modify:

```text
HTML
CSS
JavaScript
DOM
Form values
Hidden fields
Disabled fields
Readonly fields
Client-side validation
Requests
```

This is one of the foundations of web security.

---

# 53. `return` in Validation

You may see:

```javascript
if (username.value === "") {

    alert("Username required");

    return;
}
```

`return` exits the current function.

Example:

```javascript
form.addEventListener("submit", function (event) {

    if (username.value === "") {

        alert("Username required");

        return;
    }

    console.log("Continue");
});
```

If the condition is true:

```text
alert
 ↓
return
 ↓
function stops
```

---

# 54. Multiple Validation Checks

Example:

```javascript
if (username.value === "") {
    alert("Username required");
    return;
}

if (password.value.length < 8) {
    alert("Password too short");
    return;
}

console.log("Validation passed");
```

Flow:

```text
Check username
      ↓
Valid?
  No → Stop
  Yes
      ↓
Check password
      ↓
Valid?
  No → Stop
  Yes
      ↓
Continue
```

Again, this is browser-side validation.

---

# 55. Validation Example

A simple practice form:

```html
<form id="signupForm">

    <input
        id="username"
        name="username"
        type="text"
        required
    >

    <input
        id="email"
        name="email"
        type="email"
        required
    >

    <input
        id="password"
        name="password"
        type="password"
        required
    >

    <button type="submit">
        Register
    </button>

</form>
```

JavaScript:

```javascript
const form =
    document.getElementById("signupForm");

form.addEventListener("submit", function (event) {

    event.preventDefault();

    const username =
        document.getElementById("username").value;

    const email =
        document.getElementById("email").value;

    const password =
        document.getElementById("password").value;

    if (username === "") {
        console.log("Username required");
        return;
    }

    if (email === "") {
        console.log("Email required");
        return;
    }

    if (password.length < 8) {
        console.log("Password too short");
        return;
    }

    console.log("Client-side validation passed");
});
```

---

# 56. What This Code Does NOT Prove

Even if the console says:

```text
Client-side validation passed
```

it does not prove:

```text
The server will accept the data.
The account can be created.
The password is secure.
The user is authorized.
The input is safe.
```

It only means:

```text
Browser-side checks passed.
```

---

# 57. Security Testing Mindset

When you see client-side validation, ask:

```text
What is being validated?
        ↓
Where is it validated?
        ↓
Is the validation only in JavaScript?
        ↓
Does the server validate it too?
        ↓
What happens if the request is sent without using the UI?
```

This is the correct mindset.

Only perform such testing on applications you own or are explicitly authorized to test.

---

# 58. `target` vs `currentTarget`

Quick revision:

```text
event.target
    ↓
Element that triggered the event

event.currentTarget
    ↓
Element whose listener is currently running
```

Example:

```javascript
container.addEventListener("click", function (event) {

    console.log(event.target);
    console.log(event.currentTarget);

});
```

If a button inside the container is clicked:

```text
target
→ button

currentTarget
→ container
```

This is useful when analyzing event delegation.

---

# 59. Event Flow Mental Model

Remember:

```text
User action
    ↓
Browser event
    ↓
Event listener
    ↓
JavaScript function
    ↓
Read / modify data
    ↓
DOM / storage / API request
```

Security analysis:

```text
Where does data enter?
        ↓
What event handles it?
        ↓
What function processes it?
        ↓
Where does it go?
        ↓
Does it reach a dangerous sink?
```

---

# 60. Important DOM Event Sources

Recognize these as possible places where user-controlled data enters JavaScript:

```text
input.value
textarea.value
select.value
event.target.value
FormData
URL parameters
location.search
location.hash
```

You will connect these with HTTP and DOM security later.

---

# 61. Common DOM Event Sinks

After data enters JavaScript, look for places where it is used.

Examples:

```javascript
element.textContent = value;
```

Generally safer for displaying text.

Potentially security-sensitive:

```javascript
element.innerHTML = value;
```

Other sinks to recognize:

```javascript
element.outerHTML = value;
```

```javascript
element.insertAdjacentHTML(...);
```

```javascript
document.write(value);
```

The presence of a sink alone does not automatically prove a vulnerability.

You need to trace:

```text
Source
 ↓
Processing
 ↓
Sink
```

---

# 62. Source → Processing → Sink

This is one of the most important models for web security.

### Source

Where data comes from:

```text
input.value
URL
location.hash
FormData
API response
```

### Processing

What JavaScript does with it:

```text
Validation
Filtering
Encoding
Decoding
String manipulation
Concatenation
```

### Sink

Where the data ends up:

```text
textContent
innerHTML
outerHTML
insertAdjacentHTML
DOM attributes
API request
```

Mental model:

```text
SOURCE
   ↓
PROCESSING
   ↓
SINK
```

This model will become very important when studying DOM XSS.

---

# 63. Example Data Flow

Consider:

```javascript
const value =
    document.getElementById("search").value;

if (value.length > 0) {

    document.getElementById("result")
        .innerHTML = value;
}
```

Trace it:

```text
SOURCE
search.value
    ↓
PROCESSING
length check
    ↓
SINK
innerHTML
```

The important question is not:

> "Is there a validation check?"

The important question is:

> "Does the processing actually make the data safe for the sink being used?"

---

# 64. Safe Text Display

If you want to display user input as text:

```javascript
element.textContent = value;
```

This treats the value as text rather than HTML.

Example:

```javascript
element.textContent = "<b>Hello</b>";
```

The browser displays the text:

```text
<b>Hello</b>
```

rather than interpreting it as an HTML element.

---

# 65. Security Rule: Prefer Text When You Need Text

If the goal is:

```text
Display user-provided text
```

then generally prefer:

```javascript
textContent
```

rather than:

```javascript
innerHTML
```

when HTML rendering is not required.

This reduces unnecessary HTML interpretation.

---

# 66. Forms and Passwords

A password field:

```html
<input
    type="password"
    id="password"
>
```

only hides the characters visually.

JavaScript can still read:

```javascript
password.value
```

The value is sensitive.

Avoid:

```javascript
console.log(password.value);
```

in real applications.

Also remember:

```text
type="password"
    ≠
encryption
```

---

# 67. Never Trust the Browser

A critical security principle:

```text
Browser
   ↓
Controlled by user
```

Therefore:

```text
HTML
JavaScript
DOM
Forms
Validation
UI restrictions
```

must not be treated as the final security authority.

The server must enforce important security decisions.

---

# 68. Client-Side vs Server-Side Validation

### Client-side

```text
Browser
 ↓
JavaScript
 ↓
Validation
```

Advantages:

```text
Fast feedback
Better UX
Less unnecessary requests
```

Limitations:

```text
Can be modified
Can be bypassed
Runs in user's environment
```

### Server-side

```text
Browser
 ↓
HTTP request
 ↓
Server
 ↓
Validation
 ↓
Application logic
```

The server must perform security-critical validation.

---

# 69. Example: Price Manipulation Concept

Suppose a shopping page has:

```javascript
const price = 100;
```

and the browser calculates:

```javascript
total = price * quantity;
```

The client-side value should not be blindly trusted for payment or authorization decisions.

Secure applications calculate or verify critical values on the server.

General principle:

```text
Client calculates
       ↓
Server verifies
```

---

# 70. Example: Role Manipulation Concept

Suppose JavaScript contains:

```javascript
const role = "user";
```

Changing this value in the browser should not give someone administrator privileges.

The server must determine:

```text
Who is the user?
What permissions do they have?
Can they perform this action?
```

---

# 71. Browser DevTools Practice

Open:

```text
F12
```

Go to:

```text
Elements
Console
Network
```

Create a simple page containing:

```text
Input
Button
Form
```

Then inspect:

```text
HTML
DOM
Events
Input values
Console output
Network requests
```

---

# 72. Practice 1 — Click Event

Create:

```html
<button id="btn">
    Click Me
</button>
```

JavaScript:

```javascript
const btn =
    document.getElementById("btn");

btn.addEventListener("click", function () {

    console.log("Clicked");

});
```

Open the Console and click the button.

Observe:

```text
click
 ↓
JavaScript
 ↓
console.log()
```

---

# 73. Practice 2 — Input Event

HTML:

```html
<input id="search">
```

JavaScript:

```javascript
const search =
    document.getElementById("search");

search.addEventListener("input", function () {

    console.log(search.value);

});
```

Type:

```text
hello
```

Observe the console.

---

# 74. Practice 3 — Form Submission

HTML:

```html
<form id="form">

    <input
        id="username"
        name="username"
    >

    <button type="submit">
        Submit
    </button>

</form>
```

JavaScript:

```javascript
const form =
    document.getElementById("form");

form.addEventListener("submit", function (event) {

    event.preventDefault();

    console.log("Submitted");

});
```

Observe that the normal form submission is stopped.

---

# 75. Practice 4 — Read Form Input

```javascript
form.addEventListener("submit", function (event) {

    event.preventDefault();

    const username =
        document.getElementById("username").value;

    console.log(username);

});
```

Now identify:

```text
Source:
username.value

Processing:
JavaScript variable

Output:
console.log()
```

---

# 76. Practice 5 — Safe DOM Update

HTML:

```html
<input id="input">

<p id="output"></p>
```

JavaScript:

```javascript
const input =
    document.getElementById("input");

const output =
    document.getElementById("output");

input.addEventListener("input", function () {

    output.textContent = input.value;

});
```

Flow:

```text
User input
   ↓
input.value
   ↓
textContent
   ↓
DOM
```

---

# 77. Practice 6 — Compare `textContent` and `innerHTML`

Use:

```javascript
output.textContent = input.value;
```

Then compare with:

```javascript
output.innerHTML = input.value;
```

Observe how the browser treats the value differently.

Do this only in your own local practice page.

The goal is to understand:

```text
Text insertion
vs
HTML interpretation
```

---

# 78. Practice 7 — FormData

HTML:

```html
<form id="form">

    <input
        name="username"
    >

    <input
        name="email"
    >

    <button type="submit">
        Submit
    </button>

</form>
```

JavaScript:

```javascript
const form =
    document.getElementById("form");

form.addEventListener("submit", function (event) {

    event.preventDefault();

    const data = new FormData(form);

    console.log(data.get("username"));
    console.log(data.get("email"));

});
```

Understand:

```text
name="username"
        ↓
FormData.get("username")
```

---

# 79. Practice 8 — Find Client-Side Validation

Visit an authorized practice application.

Use DevTools:

```text
Sources
```

Search JavaScript for terms such as:

```text
validate
validation
submit
addEventListener
preventDefault
.value
FormData
```

Your goal is not to exploit anything.

Your goal is to understand:

```text
Input
 ↓
Event
 ↓
Validation
 ↓
Processing
 ↓
Request
```

---

# 80. Security Questions to Ask

Whenever you see a form or input, ask:

```text
1. Where does the input enter?

2. Which event handles it?

3. How does JavaScript read it?

4. Is client-side validation performed?

5. Can the value be modified in the browser?

6. Where does the value go?

7. Is it inserted into the DOM?

8. Is it sent to an API?

9. Is it stored?

10. Does the server independently validate it?
```

These questions develop your web-pentesting mindset.

---

# 81. Important Things to Recognize in JavaScript

When reading real application JavaScript, recognize:

```javascript
addEventListener()
```

```javascript
event.preventDefault()
```

```javascript
event.target
```

```javascript
event.currentTarget
```

```javascript
input.value
```

```javascript
FormData()
```

```javascript
form.submit
```

```javascript
element.textContent
```

```javascript
element.innerHTML
```

These are much more important for you than learning hundreds of JavaScript methods.

---

# 82. Cybersecurity Priority

| Topic | Priority |
|---|---:|
| Events | ⭐⭐⭐⭐⭐ |
| `addEventListener()` | ⭐⭐⭐⭐⭐ |
| `submit` event | ⭐⭐⭐⭐⭐ |
| `input` event | ⭐⭐⭐⭐⭐ |
| `.value` | ⭐⭐⭐⭐⭐ |
| `preventDefault()` | ⭐⭐⭐⭐⭐ |
| Client-side validation | ⭐⭐⭐⭐⭐ |
| FormData | ⭐⭐⭐⭐⭐ |
| `event.target` | ⭐⭐⭐⭐ |
| `event.currentTarget` | ⭐⭐⭐⭐ |
| Event bubbling | ⭐⭐⭐ |
| Event capturing | ⭐⭐ |
| Event delegation | ⭐⭐⭐ |
| Keyboard events | ⭐⭐⭐ |
| Advanced event internals | ⭐ |

---

# 83. What You Don't Need to Master Yet

For cybersecurity, don't spend too much time on:

```text
❌ Complex UI event systems
❌ Advanced animation events
❌ Drag-and-drop applications
❌ Game development events
❌ Advanced frontend frameworks
❌ Complex event architecture
```

You mainly need to understand how:

```text
User action
   ↓
Event
   ↓
JavaScript
   ↓
Data processing
```

works.

---

# 84. Part 5 Completion Checklist

You should now understand:

- [ ] What an event is
- [ ] `addEventListener()`
- [ ] `click`
- [ ] `input`
- [ ] `change`
- [ ] `submit`
- [ ] `keydown`
- [ ] `keyup`
- [ ] `DOMContentLoaded`
- [ ] Event object
- [ ] `event.target`
- [ ] `event.currentTarget`
- [ ] Event bubbling
- [ ] Event capturing concept
- [ ] Event delegation concept
- [ ] `.value`
- [ ] Form submission
- [ ] `preventDefault()`
- [ ] Client-side validation
- [ ] HTML validation
- [ ] `required`
- [ ] `minlength`
- [ ] `maxlength`
- [ ] `pattern`
- [ ] FormData
- [ ] Form field `name`
- [ ] Client-side vs server-side validation
- [ ] Why client-side validation can be bypassed
- [ ] Why browser-side controls are not security boundaries
- [ ] User input as untrusted data
- [ ] Source → Processing → Sink
- [ ] `textContent`
- [ ] `innerHTML`
- [ ] Basic form data flow
- [ ] Basic API/form relationship

---

# 85. Final Mental Model

This is the most important thing to remember from Part 5:

```text
USER
  ↓
Input field
  ↓
Event
  ↓
JavaScript
  ↓
Read value
  ↓
Validation / Processing
  ↓
 ┌───────────────┐
 ↓               ↓
DOM            HTTP Request
 ↓               ↓
Browser         Server
                  ↓
             Validation
                  ↓
             Authorization
                  ↓
               Database
```

From a cybersecurity perspective:

```text
The browser is controlled by the user.
```

Therefore:

```text
Client-side validation
        ≠
Security

Disabled field
        ≠
Security

Hidden field
        ≠
Security

JavaScript check
        ≠
Authorization
```

The **server** must enforce security-critical decisions.

---

# 86. What You Should Be Able to Do Now

Given JavaScript like:

```javascript
const form = document.getElementById("login");

form.addEventListener("submit", function (event) {

    event.preventDefault();

    const username =
        document.getElementById("username").value;

    if (username === "") {
        return;
    }

    document.getElementById("result")
        .textContent = username;

});
```

You should be able to explain:

```text
1. Find the form
       ↓
2. Listen for submit
       ↓
3. Stop normal submission
       ↓
4. Read username
       ↓
5. Validate it
       ↓
6. Put it into the DOM
```

And from a security perspective:

```text
Source:
username.value

Processing:
empty-value check

Sink:
textContent
```

That is exactly the type of JavaScript understanding you need before moving deeper into web security.

---

# Next

The next part is:

**Part 6 — Fetch, APIs, JSON & Asynchronous JavaScript**

You will learn how JavaScript communicates with servers:

```text
JavaScript
    ↓
fetch()
    ↓
HTTP Request
    ↓
API
    ↓
Server
    ↓
HTTP Response
    ↓
JSON
    ↓
JavaScript
    ↓
DOM
```

This is a major step toward understanding **Burp Suite, APIs, authentication, API security, and modern web applications**.