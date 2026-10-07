# JavaScript for Cybersecurity — Part 4: DOM & Browser Interaction

# 1. What is the DOM?

DOM stands for:

**Document Object Model**

When a browser loads an HTML page, it converts the HTML into a structure that JavaScript can interact with.

Example HTML:

```html
<html>
    <body>
        <h1>Hello</h1>
        <p>Welcome</p>
    </body>
</html>
```

The browser represents it conceptually like:

```text
Document
│
└── html
    │
    └── body
        ├── h1
        │   └── "Hello"
        │
        └── p
            └── "Welcome"
```

This structure is called the **DOM tree**.

JavaScript can use the DOM to:

- Find HTML elements
- Read their values
- Change their content
- Change attributes
- Change styles
- Create elements
- Remove elements
- Respond to user actions
- Read user input
- Modify the page

---

# 2. HTML vs DOM

These are related but not exactly the same thing.

### HTML

The source code:

```html
<h1>Hello</h1>
```

### DOM

The browser's in-memory representation of that HTML.

```text
Document
   ↓
HTML element
   ↓
h1
   ↓
"Hello"
```

JavaScript interacts with the **DOM**.

---

# 3. Why DOM Matters in Cybersecurity

DOM manipulation is extremely important for web security.

Suppose:

```text
User Input
    ↓
JavaScript
    ↓
DOM
    ↓
Webpage
```

If user-controlled data reaches a dangerous DOM operation without proper handling, it can potentially create a **DOM-based XSS vulnerability**.

You will study the actual vulnerability in Part 8.

For now, understand:

> JavaScript can take data and put it into the webpage.

That is the foundation.

---

# 4. The `document` Object

JavaScript provides a special object:

```javascript
document
```

It represents the current webpage/document.

Example:

```javascript
console.log(document);
```

The browser console will show the current document.

You can also use:

```javascript
console.log(document.title);
```

to read the page title.

---

# 5. Selecting an Element by ID

Suppose HTML contains:

```html
<h1 id="title">Hello</h1>
```

JavaScript:

```javascript
let title = document.getElementById("title");
```

Now:

```text
title
 ↓
<h1 id="title">Hello</h1>
```

You can inspect it:

```javascript
console.log(title);
```

---

# 6. `getElementById()`

Syntax:

```javascript
document.getElementById("id");
```

Example:

```html
<p id="message">Welcome</p>
```

JavaScript:

```javascript
let message = document.getElementById("message");

console.log(message);
```

This finds the element whose `id` is:

```text
message
```

---

# 7. Changing Text Content

Suppose:

```html
<h1 id="title">Hello</h1>
```

JavaScript:

```javascript
let title = document.getElementById("title");

title.textContent = "Welcome";
```

The webpage changes from:

```text
Hello
```

to:

```text
Welcome
```

---

# 8. `textContent`

`textContent` reads or changes the text inside an element.

Read:

```javascript
let title = document.getElementById("title");

console.log(title.textContent);
```

Change:

```javascript
title.textContent = "New Text";
```

Think:

```text
textContent
     ↓
Plain text
```

---

# 9. `innerHTML`

Another property is:

```javascript
innerHTML
```

Example:

```html
<div id="message"></div>
```

JavaScript:

```javascript
let message = document.getElementById("message");

message.innerHTML = "<b>Hello</b>";
```

The browser interprets the HTML.

The result appears as:

**Hello**

because `<b>` is an HTML element.

---

# 10. `textContent` vs `innerHTML`

This difference is extremely important for cybersecurity.

### `textContent`

```javascript
element.textContent = userInput;
```

The value is treated as text.

### `innerHTML`

```javascript
element.innerHTML = userInput;
```

The browser interprets the value as HTML.

Conceptually:

```text
textContent
    ↓
Text

innerHTML
    ↓
HTML parsing
```

This is one reason `innerHTML` is important when studying XSS.

---

# 11. Security Example

Suppose:

```javascript
let username = userInput;

element.textContent = username;
```

The browser treats the value as text.

But:

```javascript
element.innerHTML = username;
```

causes the browser to parse the value as HTML.

Therefore:

> Never assume that putting user-controlled data into `innerHTML` is safe.

You will study the exact attack scenarios later.

---

# 12. `querySelector()`

Another extremely important DOM method is:

```javascript
document.querySelector()
```

Example:

```html
<p class="message">Hello</p>
```

JavaScript:

```javascript
let message = document.querySelector(".message");
```

It returns the first element matching the CSS selector.

---

# 13. `querySelector()` With an ID

HTML:

```html
<h1 id="title">Hello</h1>
```

JavaScript:

```javascript
let title = document.querySelector("#title");
```

Remember:

```text
# → ID
. → class
```

So:

```javascript
document.querySelector("#title");
```

means:

> Find the element with ID `title`.

---

# 14. `querySelector()` With a Class

HTML:

```html
<p class="message">Hello</p>
```

JavaScript:

```javascript
let message = document.querySelector(".message");
```

The `.` indicates a class.

---

# 15. `querySelector()` With an Element

HTML:

```html
<h1>Hello</h1>
```

JavaScript:

```javascript
let heading = document.querySelector("h1");
```

This selects the first `<h1>` element.

---

# 16. `querySelectorAll()`

If you want all matching elements:

```javascript
document.querySelectorAll()
```

Example:

```html
<p class="message">One</p>
<p class="message">Two</p>
<p class="message">Three</p>
```

JavaScript:

```javascript
let messages = document.querySelectorAll(".message");
```

This gives you a collection of matching elements.

---

# 17. `getElementsByClassName()`

Another method you may encounter:

```javascript
document.getElementsByClassName("message");
```

Example:

```html
<p class="message">Hello</p>
<p class="message">World</p>
```

JavaScript:

```javascript
let messages =
    document.getElementsByClassName("message");
```

You mainly need to recognize it.

---

# 18. `getElementsByTagName()`

You may also see:

```javascript
document.getElementsByTagName("p");
```

This finds `<p>` elements.

Again, your main goal is to recognize DOM selection methods.

---

# 19. DOM Selection Summary

Important methods:

```text
document.getElementById()
document.querySelector()
document.querySelectorAll()
document.getElementsByClassName()
document.getElementsByTagName()
```

Priority:

```text
getElementById()     ⭐⭐⭐⭐⭐
querySelector()      ⭐⭐⭐⭐⭐
querySelectorAll()   ⭐⭐⭐⭐⭐
```

The others are mainly useful for recognition.

---

# 20. Changing CSS With JavaScript

JavaScript can modify styles.

HTML:

```html
<p id="message">Hello</p>
```

JavaScript:

```javascript
let message = document.getElementById("message");

message.style.color = "red";
```

The text becomes red.

Another example:

```javascript
message.style.backgroundColor = "black";
```

---

# 21. Why You Don't Need to Master Styling

As a cybersecurity student, you don't need to memorize every CSS property.

You mainly need to understand:

```javascript
element.style.property
```

because you may encounter JavaScript that changes the appearance or visibility of elements.

---

# 22. Changing Classes

Suppose:

```html
<div id="box" class="hidden">
    Secret content
</div>
```

JavaScript can access its classes through:

```javascript
let box = document.getElementById("box");

console.log(box.classList);
```

---

# 23. `classList`

Important methods:

```text
add()
remove()
toggle()
contains()
```

Example:

```javascript
box.classList.add("active");
```

Remove:

```javascript
box.classList.remove("hidden");
```

Toggle:

```javascript
box.classList.toggle("active");
```

Check:

```javascript
box.classList.contains("active");
```

---

# 24. Security Relevance of Hidden Elements

Suppose:

```html
<div id="adminPanel" style="display:none;">
    Admin information
</div>
```

A beginner may think:

> "Users cannot access it because it is hidden."

This is incorrect.

The browser already received the content.

The user can inspect the DOM.

Therefore:

```text
display:none
    ≠
security
```

Similarly:

```text
visibility:hidden
opacity:0
hidden attribute
CSS classes
```

are not authorization mechanisms.

---

# 25. Reading Attributes

JavaScript can read HTML attributes.

HTML:

```html
<a id="link" href="/admin">Admin</a>
```

JavaScript:

```javascript
let link = document.getElementById("link");

console.log(link.getAttribute("href"));
```

Result:

```text
/admin
```

---

# 26. `getAttribute()`

Syntax:

```javascript
element.getAttribute("attribute");
```

Example:

```javascript
let image = document.querySelector("img");

console.log(image.getAttribute("src"));
```

This reads the `src` attribute.

---

# 27. `setAttribute()`

JavaScript can modify attributes.

Example:

```javascript
link.setAttribute("href", "/profile");
```

Now the link points to:

```text
/profile
```

---

# 28. `removeAttribute()`

You can remove an attribute:

```javascript
element.removeAttribute("disabled");
```

Example:

```html
<button id="submit" disabled>
    Submit
</button>
```

JavaScript:

```javascript
let button = document.getElementById("submit");

button.removeAttribute("disabled");
```

The button becomes enabled.

---

# 29. Security Lesson — Disabled Is Not Security

Suppose:

```html
<button disabled>
    Delete Account
</button>
```

A beginner may think:

> "The user cannot perform the action."

But `disabled` is a client-side restriction.

The server must still verify whether the user is authorized to delete the account.

Remember:

```text
disabled
readonly
hidden
display:none
```

are not security boundaries.

---

# 30. Reading Input Values

This is extremely important.

HTML:

```html
<input id="username" type="text">
```

JavaScript:

```javascript
let username =
    document.getElementById("username").value;
```

Now:

```text
username
   ↓
contains the current input value
```

---

# 31. Password Input

HTML:

```html
<input id="password" type="password">
```

JavaScript:

```javascript
let password =
    document.getElementById("password").value;
```

Important:

```text
type="password"
```

only changes how the browser displays the input.

It does **not** encrypt the value.

---

# 32. Client-Side Validation

Example:

```javascript
let username =
    document.getElementById("username").value;

if (username.length < 3) {
    console.log("Username is too short");
}
```

This is client-side validation.

The browser checks the input before sending it.

---

# 33. Security Rule

Never assume client-side validation is enough.

For example:

```javascript
if (username.length < 3) {
    return;
}
```

An attacker may interact with the application without following that JavaScript logic.

Therefore:

```text
Client-side validation
        ↓
Useful for user experience
        ↓
NOT a security boundary
```

The server must validate important input independently.

---

# 34. Creating Elements

JavaScript can create new HTML elements.

Example:

```javascript
let paragraph =
    document.createElement("p");
```

Now JavaScript has created a `<p>` element in memory.

---

# 35. Adding Text to a New Element

```javascript
let paragraph =
    document.createElement("p");

paragraph.textContent = "Hello";
```

Now the element contains:

```html
<p>Hello</p>
```

But it isn't necessarily visible on the page yet.

---

# 36. Adding an Element to the Page

Use:

```javascript
appendChild()
```

Example:

```javascript
document.body.appendChild(paragraph);
```

Flow:

```text
createElement()
      ↓
create <p>
      ↓
textContent
      ↓
add text
      ↓
appendChild()
      ↓
page
```

---

# 37. `append()`

Modern JavaScript can also use:

```javascript
document.body.append(paragraph);
```

You may encounter both:

```text
appendChild()
append()
```

Know what they do conceptually:

> Add content/elements to the DOM.

---

# 38. Removing an Element

You may encounter:

```javascript
element.remove();
```

Example:

```javascript
let message =
    document.getElementById("message");

message.remove();
```

The element is removed from the DOM.

---

# 39. Parent and Child Relationships

Remember the DOM tree.

Example:

```html
<div id="container">
    <p>Hello</p>
</div>
```

Conceptually:

```text
div
└── p
    └── "Hello"
```

The `<div>` is the parent.

The `<p>` is the child.

---

# 40. `parentElement`

You can access the parent:

```javascript
let paragraph =
    document.querySelector("p");

console.log(paragraph.parentElement);
```

This returns the parent element.

---

# 41. `children`

You can inspect child elements:

```javascript
let container =
    document.getElementById("container");

console.log(container.children);
```

This is useful when analyzing DOM structure.

---

# 42. `innerText`

You may encounter:

```javascript
element.innerText
```

It reads or changes visible text.

Example:

```javascript
element.innerText = "Hello";
```

For your current learning:

```text
textContent → important
innerHTML   → very important for security
innerText   → recognize it
```

---

# 43. DOM Events

Web pages need to react to user actions.

Examples:

```text
Click
Typing
Submit
Mouse movement
Keyboard input
Page loading
```

JavaScript uses **events** for this.

---

# 44. `onclick`

Example:

```html
<button onclick="sayHello()">
    Click Me
</button>
```

JavaScript:

```javascript
function sayHello() {
    console.log("Hello");
}
```

When the user clicks the button:

```text
Click
 ↓
onclick
 ↓
sayHello()
```

You should recognize this pattern.

---

# 45. `addEventListener()`

Modern JavaScript commonly uses:

```javascript
addEventListener()
```

Example:

```javascript
let button =
    document.getElementById("button");

button.addEventListener("click", function() {
    console.log("Button clicked");
});
```

This attaches an event handler.

---

# 46. Arrow Function With Events

You may also see:

```javascript
button.addEventListener("click", () => {
    console.log("Button clicked");
});
```

Same basic idea.

---

# 47. Common Events

You should recognize:

```text
click
input
change
submit
keydown
keyup
mouseover
load
DOMContentLoaded
```

Especially important for web security:

```text
input
change
submit
click
keydown
DOMContentLoaded
```

---

# 48. Input Event

Example:

```javascript
let username =
    document.getElementById("username");

username.addEventListener("input", () => {
    console.log(username.value);
});
```

Every time the user changes the input, JavaScript can read it.

Flow:

```text
User types
    ↓
input event
    ↓
JavaScript
    ↓
username.value
```

This is very important for understanding how user input enters JavaScript.

---

# 49. Submit Event

HTML:

```html
<form id="loginForm">
    <input id="username">
    <input id="password">
    <button type="submit">Login</button>
</form>
```

JavaScript:

```javascript
let form =
    document.getElementById("loginForm");

form.addEventListener("submit", (event) => {
    console.log("Form submitted");
});
```

The `submit` event occurs when the form is submitted.

---

# 50. `preventDefault()`

Sometimes JavaScript prevents the browser's default behavior.

Example:

```javascript
form.addEventListener("submit", (event) => {

    event.preventDefault();

    console.log("Submission stopped");
});
```

`preventDefault()` tells the browser:

> Don't perform the normal default action for this event.

---

# 51. Why `preventDefault()` Matters

You may see:

```javascript
event.preventDefault();
```

while analyzing:

- Login forms
- Search forms
- Registration forms
- AJAX applications
- API-based forms

It often means:

```text
Form submission
     ↓
JavaScript intercepts it
     ↓
Custom processing
     ↓
Possibly API request
```

This will become much more important when you learn `fetch()`.

---

# 52. Event Object

Event handlers often receive an object:

```javascript
button.addEventListener("click", (event) => {
    console.log(event);
});
```

The event object contains information about the event.

You don't need to memorize all event properties yet.

Just understand:

```text
User action
   ↓
Event object
   ↓
JavaScript handler
```

---

# 53. `DOMContentLoaded`

Sometimes JavaScript needs to wait until the HTML has been loaded.

You may see:

```javascript
document.addEventListener("DOMContentLoaded", () => {
    console.log("Page loaded");
});
```

This means:

> Run this code when the HTML document has been loaded and parsed.

This is common in web applications.

---

# 54. URL and DOM

JavaScript can access information about the current page URL.

You may encounter:

```javascript
window.location
```

For example:

```javascript
console.log(window.location.href);
```

This returns the current URL.

---

# 55. `window.location.href`

Example URL:

```text
https://example.com/search?q=admin
```

Then:

```javascript
window.location.href
```

contains the current URL.

This becomes important for security because URL data can sometimes become a source of user-controlled input.

---

# 56. URL Search Parameters

JavaScript provides:

```javascript
URLSearchParams
```

Example:

```javascript
let params =
    new URLSearchParams(window.location.search);
```

If the URL is:

```text
/search?q=admin
```

you can read:

```javascript
params.get("q");
```

Result:

```text
admin
```

Conceptual flow:

```text
URL
 ↓
query parameter
 ↓
JavaScript
 ↓
value
```

This is extremely important later for understanding DOM-based vulnerabilities.

---

# 57. `window.location.hash`

Consider a URL:

```text
https://example.com/page#hello
```

JavaScript can access the fragment using:

```javascript
window.location.hash
```

Result:

```text
#hello
```

The hash/fragment is especially important in some DOM-based security scenarios.

---

# 58. Source → Processing → Sink

This is one of the most important security concepts in this part.

Think of JavaScript data flow as:

```text
SOURCE
  ↓
PROCESSING
  ↓
SINK
```

### Source

Where data comes from.

Examples:

```text
URL
Query parameter
Hash
Form input
Cookie
Storage
API response
```

### Processing

JavaScript reads or modifies the data.

### Sink

Where the data is used.

Examples:

```text
DOM
innerHTML
document.write()
JavaScript execution
HTML attribute
```

You will study this deeply in the XSS section.

---

# 59. Example of a Source

Suppose:

```javascript
let value = window.location.hash;
```

The source is:

```text
window.location.hash
```

because data comes from the URL fragment.

---

# 60. Example of a Sink

Suppose:

```javascript
element.innerHTML = value;
```

Here:

```text
element.innerHTML
```

is the destination where the data is inserted.

For security analysis:

```text
URL hash
   ↓
JavaScript variable
   ↓
innerHTML
```

This is a pattern that deserves investigation.

Do not automatically conclude that it is vulnerable.

You need to understand how the data is processed and whether dangerous interpretation occurs.

---

# 61. `document.write()`

You may encounter:

```javascript
document.write("Hello");
```

This writes content into the document.

It is an older API and generally not preferred in modern development.

From a security-learning perspective, recognize it as a potentially important DOM sink when user-controlled data reaches it.

---

# 62. Important DOM Sinks to Recognize

At this stage, recognize:

```text
innerHTML
outerHTML
document.write()
insertAdjacentHTML()
```

You don't need to study exploitation yet.

Just understand:

> These APIs can cause strings to be interpreted as HTML in certain contexts.

This becomes important in XSS analysis.

---

# 63. `outerHTML`

Example:

```javascript
element.outerHTML
```

Unlike `innerHTML`, which represents the content inside an element, `outerHTML` includes the element itself.

Conceptually:

```text
innerHTML
    ↓
content inside element

outerHTML
    ↓
element + its content
```

Recognize it because it can appear in DOM-related code.

---

# 64. `insertAdjacentHTML()`

You may encounter:

```javascript
element.insertAdjacentHTML(
    "beforeend",
    html
);
```

This inserts HTML into the DOM.

Again, the important security idea is:

```text
Untrusted data
     ↓
HTML interpretation
     ↓
Potential security concern
```

Don't memorize exploitation techniques yet.

---

# 65. DOM-Based XSS — Basic Idea

You will study this properly later.

For now, understand the pattern:

```text
Attacker-controlled data
        ↓
JavaScript
        ↓
DOM operation
        ↓
Browser interprets it
```

For example, conceptually:

```javascript
let data = window.location.hash;

element.innerHTML = data;
```

This deserves security investigation because data from the URL reaches an HTML-interpreting sink.

Again:

> A source + sink pattern is something to investigate, not automatic proof of a vulnerability.

---

# 66. Safe vs Dangerous DOM Handling

Consider:

```javascript
element.textContent = data;
```

versus:

```javascript
element.innerHTML = data;
```

Conceptually:

```text
textContent
    ↓
Treat as text

innerHTML
    ↓
Parse as HTML
```

For displaying untrusted text, treating it as text is generally safer than directly interpreting it as HTML.

---

# 67. DOM Clobbering — Recognition Only

You may eventually hear the term:

**DOM Clobbering**

It involves unexpected interactions between HTML elements and JavaScript properties/names.

You do **not** need to learn it now.

For now, remember:

```text
HTML
 ↓
DOM
 ↓
JavaScript references
```

The DOM can influence how JavaScript accesses certain named elements.

We can study DOM Clobbering later as an advanced web-security topic.

---

# 68. Browser Developer Tools

For DOM learning, Developer Tools are essential.

Open:

```text
F12
```

or:

```text
Right Click → Inspect
```

Important tabs:

```text
Elements
Console
Network
Application
Sources
```

For this part, focus mainly on:

```text
Elements
Console
```

---

# 69. Elements Tab

The **Elements** panel lets you inspect the DOM.

You can:

- View HTML
- Expand elements
- See attributes
- Modify attributes
- Modify text
- Inspect classes
- Inspect IDs
- See styles

Remember:

> The Elements panel shows the browser's current DOM, which may differ from the original page source.

---

# 70. Console Tab

The Console allows you to execute JavaScript in the page's context.

For example:

```javascript
document.title
```

You might get:

```text
Example Website
```

Try:

```javascript
document.body
```

or:

```javascript
document.querySelector("h1")
```

This is extremely useful for learning DOM interaction.

Only test this on websites where you are authorized to experiment.

---

# 71. Simple DOM Practice

Create:

```html
<!DOCTYPE html>
<html>

<head>
    <title>DOM Practice</title>
</head>

<body>

    <h1 id="title">Hello</h1>

    <input id="username" type="text">

    <button id="button">Click Me</button>

    <script src="script.js"></script>

</body>

</html>
```

JavaScript:

```javascript
let title =
    document.getElementById("title");

let username =
    document.getElementById("username");

let button =
    document.getElementById("button");

console.log(title);
console.log(username);
console.log(button);
```

Open the browser console and inspect the results.

---

# 72. Practice — Change the Heading

Add:

```javascript
title.textContent = "DOM Practice";
```

The heading changes.

This teaches:

```text
JavaScript
 ↓
DOM element
 ↓
textContent
 ↓
HTML page changes
```

---

# 73. Practice — Read User Input

Add:

```javascript
username.addEventListener("input", () => {

    console.log(username.value);

});
```

Now type into the input.

The Console will display what you type.

Flow:

```text
User types
    ↓
input event
    ↓
username.value
    ↓
console
```

This is an important data-flow exercise.

---

# 74. Practice — Button Event

```javascript
button.addEventListener("click", () => {

    title.textContent = "Button clicked";

});
```

Click the button.

The heading changes.

Flow:

```text
Click
 ↓
Event listener
 ↓
Function
 ↓
DOM modification
 ↓
Page changes
```

---

# 75. Practice — URL Source

Create:

```html
<!DOCTYPE html>
<html>

<body>

    <h1 id="message">Hello</h1>

    <script>

        let value = window.location.hash;

        console.log(value);

    </script>

</body>

</html>
```

Open the page with a URL containing a fragment such as:

```text
#hello
```

Then inspect:

```javascript
window.location.hash
```

The Console should show the fragment.

This is a safe way to understand URL → JavaScript data flow.

---

# 76. Security Exercise — Trace the Data

Consider:

```javascript
let value = window.location.hash;

console.log(value);
```

Identify:

```text
Source:
window.location.hash

Processing:
value

Sink:
console.log()
```

Now consider:

```javascript
let value = window.location.hash;

document.getElementById("message").textContent = value;
```

Identify:

```text
Source:
window.location.hash

Processing:
value

Sink:
textContent
```

Now understand this conceptually:

```text
Source
  ↓
Variable
  ↓
Sink
```

This is the beginning of **taint/data-flow thinking**.

---

# 77. Important Security Principle

### The DOM is client-side.

Anything happening in the browser should generally be considered under the user's control.

A user can:

- Modify HTML
- Modify JavaScript behavior
- Change DOM elements
- Change client-side variables
- Disable client-side validation
- Inspect JavaScript
- Inspect requests
- Modify client-side state

Therefore:

> **Never rely on client-side DOM or JavaScript controls for server-side security decisions.**

---

# 78. Example — Fake Admin Button

Suppose:

```html
<button id="adminButton">
    Delete User
</button>
```

and JavaScript:

```javascript
document.getElementById("adminButton")
    .addEventListener("click", () => {
        deleteUser();
    });
```

Hiding the button:

```javascript
document.getElementById("adminButton")
    .style.display = "none";
```

does not secure the delete functionality.

Real security must happen on the server.

Conceptually:

```text
UI restriction
      ≠
Authorization
```

---

# 79. HTML → JavaScript → DOM

You should now understand this relationship:

```text
HTML
 ↓
Browser
 ↓
DOM
 ↓
JavaScript
 ↓
DOM manipulation
 ↓
Page changes
```

Example:

```text
<input>
   ↓
user types
   ↓
JavaScript reads .value
   ↓
function processes input
   ↓
DOM is changed
```

---

# 80. Part 4 — Cybersecurity Priority

| Topic | Priority |
|---|---|
| DOM concept | ⭐⭐⭐⭐⭐ |
| `document` | ⭐⭐⭐⭐⭐ |
| `getElementById()` | ⭐⭐⭐⭐⭐ |
| `querySelector()` | ⭐⭐⭐⭐⭐ |
| `querySelectorAll()` | ⭐⭐⭐⭐⭐ |
| `textContent` | ⭐⭐⭐⭐⭐ |
| `innerHTML` | ⭐⭐⭐⭐⭐ |
| Attributes | ⭐⭐⭐⭐⭐ |
| `getAttribute()` | ⭐⭐⭐⭐⭐ |
| `setAttribute()` | ⭐⭐⭐⭐⭐ |
| `removeAttribute()` | ⭐⭐⭐⭐ |
| `classList` | ⭐⭐⭐⭐ |
| `.value` | ⭐⭐⭐⭐⭐ |
| Creating elements | ⭐⭐⭐⭐ |
| `appendChild()` | ⭐⭐⭐⭐ |
| `remove()` | ⭐⭐⭐⭐ |
| Parent/child DOM | ⭐⭐⭐⭐ |
| Events | ⭐⭐⭐⭐⭐ |
| `addEventListener()` | ⭐⭐⭐⭐⭐ |
| `input` event | ⭐⭐⭐⭐⭐ |
| `submit` event | ⭐⭐⭐⭐⭐ |
| `click` event | ⭐⭐⭐⭐ |
| `preventDefault()` | ⭐⭐⭐⭐⭐ |
| `DOMContentLoaded` | ⭐⭐⭐⭐ |
| `window.location` | ⭐⭐⭐⭐⭐ |
| `location.search` | ⭐⭐⭐⭐⭐ |
| `location.hash` | ⭐⭐⭐⭐⭐ |
| `URLSearchParams` | ⭐⭐⭐⭐⭐ |
| Sources and sinks | ⭐⭐⭐⭐⭐ |
| DOM-based XSS concept | ⭐⭐⭐⭐⭐ |
| `innerHTML` security | ⭐⭐⭐⭐⭐ |
| `document.write()` | ⭐⭐⭐⭐ |
| `insertAdjacentHTML()` | ⭐⭐⭐⭐ |
| DOM Clobbering | ⭐⭐ — later |

---

# 81. Part 4 Completion Checklist

You should be able to explain:

- [ ] What the DOM is
- [ ] HTML vs DOM
- [ ] DOM tree
- [ ] `document`
- [ ] `getElementById()`
- [ ] `querySelector()`
- [ ] `querySelectorAll()`
- [ ] `getElementsByClassName()`
- [ ] `getElementsByTagName()`
- [ ] `textContent`
- [ ] `innerHTML`
- [ ] Difference between `textContent` and `innerHTML`
- [ ] Changing styles
- [ ] `classList`
- [ ] `getAttribute()`
- [ ] `setAttribute()`
- [ ] `removeAttribute()`
- [ ] Reading `.value`
- [ ] Creating elements
- [ ] `appendChild()`
- [ ] `append()`
- [ ] Removing elements
- [ ] Parent/child relationships
- [ ] DOM events
- [ ] `addEventListener()`
- [ ] `click`
- [ ] `input`
- [ ] `submit`
- [ ] `change`
- [ ] `keydown`
- [ ] `preventDefault()`
- [ ] `DOMContentLoaded`
- [ ] `window.location`
- [ ] `location.search`
- [ ] `location.hash`
- [ ] `URLSearchParams`
- [ ] What a source is
- [ ] What a sink is
- [ ] Basic source → processing → sink data flow
- [ ] Why `innerHTML` can be security-sensitive
- [ ] Why hidden elements are not secure
- [ ] Why disabled buttons are not security controls
- [ ] Why client-side validation is not a security boundary
- [ ] How to inspect the DOM using Developer Tools

---

# 82. Final Mental Model

This is the most important thing to remember from Part 4:

```text
                BROWSER
                   │
                   ↓
                 HTML
                   │
                   ↓
                  DOM
                   │
          ┌────────┴────────┐
          ↓                 ↓
      JavaScript          User
          │                 │
          └────────┬────────┘
                   ↓
                INPUT
                   ↓
             JavaScript
                   ↓
              PROCESSING
                   ↓
                 DOM
                   ↓
              WEB PAGE
```

For cybersecurity, add one more layer:

```text
SOURCE
  ↓
User-controlled data
  ↓
JavaScript processing
  ↓
SINK
  ↓
DOM
```

Examples of possible sources:

```text
URL
Query parameters
Hash
Form input
Cookies
Storage
API responses
```

Examples of important sinks:

```text
innerHTML
outerHTML
document.write()
insertAdjacentHTML()
```

The key security question becomes:

> **Can attacker-controlled data reach a dangerous sink without being handled safely?**

You don't need to start exploiting XSS yet. First become comfortable tracing this data flow.

---

# 83. What You Should Be Able to Do Before Part 5

Build one small page containing:

```text
HTML
 ↓
Input box
 ↓
Button
 ↓
JavaScript event
 ↓
Read input
 ↓
Function
 ↓
DOM update
```

For example:

```text
Username input
      ↓
User types "Alice"
      ↓
input.value
      ↓
JavaScript function
      ↓
textContent
      ↓
"Hello Alice"
```

Then inspect the page using:

```text
F12
 ↓
Elements
 ↓
Console
```

Once you can comfortably understand this flow, you are ready for **Part 5: Events, Forms & Client-Side Validation**, where we will go deeper into form handling, user input, `submit`, validation, event flow, and the security mistakes developers commonly make with client-side validation.