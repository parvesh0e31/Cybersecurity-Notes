# CSS for Cybersecurity

> [!info] Goal
> Learn enough CSS to understand how webpages are styled, how CSS connects with HTML and the DOM, how to read CSS while inspecting websites, and which CSS concepts are relevant to browser security and web pentesting.
>
> **Important:** You do NOT need to become a CSS expert or frontend developer.

---

# 1. What is CSS?

**CSS = Cascading Style Sheets**

CSS is used to control the **appearance and layout** of HTML elements.

HTML provides:

```text
Structure
```

CSS provides:

```text
Appearance + Layout
```

JavaScript provides:

```text
Behaviour
```

Think:

```text
HTML
 ↓
What exists?

CSS
 ↓
How does it look?

JavaScript
 ↓
How does it behave?
```

Example:

```html
<h1>Login</h1>
```

CSS:

```css
h1 {
    color: blue;
}
```

HTML creates the heading.

CSS changes its appearance.

---

# 2. Why Does a Cybersecurity Student Need CSS?

You do not need CSS mainly to design beautiful websites.

You need enough CSS to:

- Read webpages comfortably.
- Understand HTML classes and IDs.
- Understand selectors.
- Understand how styles are applied.
- Inspect webpages using Developer Tools.
- Understand the relationship between HTML, CSS and the DOM.
- Recognize CSS while analyzing source code.
- Understand browser-side behaviour relevant to security.

You will spend much more time on:

```text
HTML
JavaScript
HTTP
Cookies
Sessions
APIs
Authentication
Authorization
SQL
Web vulnerabilities
Burp Suite
```

than on advanced CSS.

---

# 3. Basic CSS Syntax

A CSS rule looks like:

```css
selector {
    property: value;
}
```

Example:

```css
h1 {
    color: blue;
}
```

Break it down:

```text
h1
↓
selector

color
↓
property

blue
↓
value
```

The complete part is called a **CSS rule**.

---

# 4. CSS Property

A property defines what you want to change.

Examples:

```css
color
background
font-size
width
height
margin
padding
display
position
```

Example:

```css
p {
    color: red;
}
```

Here:

```text
property = color
value    = red
```

---

# 5. CSS Declaration

A property and its value together form a declaration.

```css
color: red;
```

Another:

```css
font-size: 20px;
```

Multiple declarations:

```css
h1 {
    color: blue;
    font-size: 30px;
}
```

---

# 6. Three Ways to Add CSS

CSS can be added in three common ways:

```text
Inline CSS
Internal CSS
External CSS
```

---

# 7. Inline CSS

CSS can be written directly inside an HTML element.

```html
<p style="color: red;">
    Hello
</p>
```

The `style` attribute contains CSS.

### Security relevance

When inspecting HTML, you may encounter inline styles.

You should be able to recognize:

```html
style="..."
```

You don't need to use inline CSS frequently.

---

# 8. Internal CSS

CSS can be written inside a `<style>` element.

```html
<head>

    <style>

        h1 {
            color: blue;
        }

    </style>

</head>
```

The CSS is inside the HTML document.

---

# 9. External CSS

CSS can be stored in a separate file.

HTML:

```html
<link rel="stylesheet" href="style.css">
```

CSS:

```css
h1 {
    color: blue;
}
```

This is very common in real websites.

When inspecting a website, you will often see:

```html
<link rel="stylesheet" href="/css/style.css">
```

This tells you that the application loads a CSS file from:

```text
/css/style.css
```

---

# 10. CSS Comments

CSS comments are written as:

```css
/* This is a CSS comment */
```

Example:

```css
/* Login page styles */

.login-form {
    width: 300px;
}
```

Comments are not normally displayed as webpage content.

### Cybersecurity relevance

Comments can sometimes contain:

```text
Developer notes
TODOs
Testing information
Internal paths
Old functionality
Debug information
```

Example:

```css
/* TODO: remove old admin panel styles */
```

Comments should not contain secrets.

---

# 11. CSS Selectors

A selector tells CSS:

> Which HTML elements should receive this style?

Example:

```css
p {
    color: red;
}
```

The selector is:

```text
p
```

It targets paragraph elements.

Selectors are one of the most important CSS concepts you should learn.

---

# 12. Element Selector

Example:

```css
p {
    color: red;
}
```

This targets all:

```html
<p>
```

elements.

Another:

```css
h1 {
    font-size: 30px;
}
```

Targets all `<h1>` elements.

---

# 13. ID Selector

HTML:

```html
<input id="username">
```

CSS:

```css
#username {
    border: 1px solid black;
}
```

The `#` represents an ID selector.

```text
#username
```

targets:

```html
id="username"
```

### Remember

```text
HTML:
id="username"

CSS:
#username
```

---

# 14. Class Selector

HTML:

```html
<input class="form-input">
```

CSS:

```css
.form-input {
    padding: 10px;
}
```

The `.` represents a class selector.

```text
.form-input
```

targets:

```html
class="form-input"
```

### Remember

```text
HTML:
class="form-input"

CSS:
.form-input
```

---

# 15. ID vs Class

Example:

```html
<input id="username" class="input-field">

<input id="email" class="input-field">
```

CSS:

```css
.input-field {
    padding: 10px;
}
```

Both inputs receive the same style.

But:

```css
#username {
    border: 1px solid black;
}
```

targets only the username field.

Think:

```text
#id
↓
specific element

.class
↓
group of elements
```

---

# 16. Universal Selector

The universal selector is:

```css
*
```

Example:

```css
* {
    box-sizing: border-box;
}
```

It targets all elements.

You will frequently see this in real CSS.

---

# 17. Grouping Selectors

You can target multiple selectors together.

```css
h1, h2, h3 {
    font-family: Arial;
}
```

This applies the same rule to:

```text
h1
h2
h3
```

---

# 18. Descendant Selector

Example HTML:

```html
<div class="login">
    <input>
</div>
```

CSS:

```css
.login input {
    border: 1px solid black;
}
```

Meaning:

```text
Find input elements
inside .login
```

The space between selectors means descendant.

---

# 19. Child Selector

Example:

```css
.login > input {
    border: 1px solid black;
}
```

The `>` means direct child.

Conceptually:

```text
.login
  ↓
direct child
  ↓
input
```

You don't need to master complex selectors for cybersecurity.

Just recognize them.

---

# 20. Attribute Selectors

CSS can select elements based on attributes.

Example:

```css
input[type="password"] {
    border: 1px solid red;
}
```

This selects:

```html
<input type="password">
```

Another:

```css
input[name="username"] {
    ...
}
```

This selects an input whose:

```text
name = username
```

### Cybersecurity relevance

This helps you understand how the frontend identifies important inputs.

For example:

```html
<input
    type="password"
    name="password"
>
```

could be targeted by:

```css
input[name="password"]
```

---

# 21. Pseudo-Classes

Pseudo-classes describe a particular state.

Example:

```css
button:hover {
    background: black;
}
```

This applies when the mouse is over the button.

Other examples:

```css
input:focus {
    border: 1px solid blue;
}
```

```css
input:disabled {
    opacity: 0.5;
}
```

Common pseudo-classes:

```text
:hover
:focus
:active
:visited
:checked
:disabled
:enabled
```

You only need to understand what they represent.

---

# 22. Pseudo-Elements

Pseudo-elements target a particular part of an element.

Examples:

```css
p::before {
    content: "→ ";
}
```

```css
p::after {
    content: "!";
}
```

Common ones:

```text
::before
::after
::first-letter
::first-line
```

For cybersecurity, recognize them but don't spend much time mastering them.

---

# 23. CSS Cascade

The word **Cascading** in CSS is important.

Multiple CSS rules can apply to the same element.

Example:

```css
p {
    color: red;
}

p {
    color: blue;
}
```

The browser has rules for deciding which declaration wins.

This is part of the **cascade**.

You don't need to deeply memorize the CSS specification.

Understand the basic idea:

```text
Multiple rules
      ↓
Browser determines which rule applies
```

---

# 24. Specificity

CSS specificity determines how strongly a selector targets an element.

For example:

```css
p {
    color: red;
}
```

is less specific than:

```css
#message {
    color: blue;
}
```

Generally:

```text
Element selector
      ↓
Class selector
      ↓
ID selector
```

ID selectors are generally more specific than class selectors.

---

# 25. `!important`

Example:

```css
color: red !important;
```

`!important` gives a declaration very high priority within the cascade.

Example:

```css
p {
    color: red !important;
}
```

You will see it in real CSS.

Don't use it everywhere.

For cybersecurity, simply understand what it does.

---

# 26. CSS Colors

Common formats include:

### Name

```css
color: red;
```

### Hex

```css
color: #ff0000;
```

### RGB

```css
color: rgb(255, 0, 0);
```

### RGBA

```css
color: rgba(255, 0, 0, 0.5);
```

You do not need to memorize colors.

---

# 27. Background

Example:

```css
body {
    background: white;
}
```

Or:

```css
body {
    background-color: black;
}
```

---

# 28. Text Styling

Common properties:

```css
color
font-size
font-family
font-weight
text-align
text-decoration
line-height
```

Example:

```css
h1 {
    color: blue;
    font-size: 30px;
    font-weight: bold;
}
```

For cybersecurity, just understand what these properties do.

---

# 29. Width and Height

Example:

```css
.box {
    width: 300px;
    height: 200px;
}
```

Common units:

```text
px
%
em
rem
vh
vw
```

You don't need deep responsive-design knowledge.

---

# 30. CSS Box Model ⭐

The CSS box model is very important for understanding webpage layout.

Every element can be thought of as:

```text
+-----------------------+
|        Margin         |
|  +-----------------+  |
|  |     Border      |  |
|  |  +-----------+  |  |
|  |  |  Padding  |  |  |
|  |  | +-------+ |  |  |
|  |  | |Content| |  |  |
|  |  | +-------+ |  |  |
|  |  +-----------+  |  |
|  +-----------------+  |
+-----------------------+
```

Four main parts:

```text
Content
Padding
Border
Margin
```

---

# 31. Content

The actual content of the element.

Example:

```css
.box {
    width: 200px;
}
```

---

# 32. Padding

Space between content and border.

```css
.box {
    padding: 20px;
}
```

Conceptually:

```text
Border
 ↓
Padding
 ↓
Content
```

---

# 33. Border

A border surrounds the element.

```css
.box {
    border: 1px solid black;
}
```

---

# 34. Margin

Margin creates space outside the element.

```css
.box {
    margin: 20px;
}
```

---

# 35. `box-sizing`

A common rule:

```css
* {
    box-sizing: border-box;
}
```

This changes how width and height calculations work.

You will see this frequently in real websites.

You don't need to memorize the mathematics behind it.

---

# 36. Display Property

The `display` property controls how an element participates in layout.

Common values:

```text
block
inline
inline-block
none
flex
grid
```

Example:

```css
div {
    display: block;
}
```

---

# 37. `display: none`

Example:

```css
.admin-panel {
    display: none;
}
```

The element is not normally displayed.

### Security warning

This does **not** provide security.

For example:

```html
<div class="admin-panel">
    Secret content
</div>
```

If CSS hides it:

```css
.admin-panel {
    display: none;
}
```

that does not make the content secret.

A user may inspect the HTML/DOM.

> [!important]
> **Hidden in the UI ≠ access control.**

Real authorization must be enforced server-side.

---

# 38. Visibility

Example:

```css
visibility: hidden;
```

This can hide an element visually.

Again:

```text
Hidden visually
≠
Protected data
```

---

# 39. Opacity

Example:

```css
opacity: 0;
```

The element becomes visually transparent.

But the element may still exist in the DOM.

This reinforces an important security concept:

```text
Not visible
≠
Not accessible
```

---

# 40. Position

CSS provides positioning such as:

```text
static
relative
absolute
fixed
sticky
```

Example:

```css
.box {
    position: absolute;
}
```

You don't need advanced positioning for cybersecurity.

Just recognize these values while inspecting websites.

---

# 41. `z-index`

Example:

```css
.modal {
    z-index: 1000;
}
```

It controls stacking order when elements overlap.

This is mainly a layout concept.

---

# 42. Flexbox

Flexbox is a CSS layout system.

Example:

```css
.container {
    display: flex;
}
```

Common properties:

```text
justify-content
align-items
flex-direction
gap
```

For cybersecurity:

```text
Know what Flexbox is.
Recognize it.
Don't spend days mastering it.
```

---

# 43. CSS Grid

Grid is another layout system.

Example:

```css
.container {
    display: grid;
}
```

Common properties:

```text
grid-template-columns
grid-template-rows
gap
```

Again:

> Recognize it, but don't spend significant cybersecurity study time mastering it.

---

# 44. CSS Units

Common units:

```text
px
%
em
rem
vh
vw
```

Examples:

```css
width: 300px;
width: 50%;
font-size: 1rem;
height: 100vh;
```

You only need a basic understanding.

---

# 45. CSS Variables

CSS supports variables.

Example:

```css
:root {
    --main-color: blue;
}

button {
    color: var(--main-color);
}
```

Here:

```text
--main-color
```

is a CSS variable.

You may encounter these frequently in modern websites.

---

# 46. CSS and HTML Connection

Example HTML:

```html
<button class="login-button">
    Login
</button>
```

CSS:

```css
.login-button {
    background: blue;
}
```

The relationship is:

```text
HTML
 ↓
class="login-button"
 ↓
CSS selector
 ↓
.login-button
 ↓
style applied
```

This is why understanding HTML `class` and `id` is important.

---

# 47. CSS and the DOM

The browser creates a DOM from HTML.

Conceptually:

```text
HTML
 ↓
DOM
 ↓
CSS applied to DOM
 ↓
Rendered webpage
```

Example:

```html
<div id="login">
    <button>Login</button>
</div>
```

The browser creates a DOM structure:

```text
div#login
└── button
```

CSS can target:

```css
#login {
    ...
}
```

or:

```css
#login button {
    ...
}
```

---

# 48. CSS and JavaScript

JavaScript can change CSS dynamically.

Example:

```javascript
document.getElementById("message").style.display = "none";
```

JavaScript can also change classes:

```javascript
element.classList.add("hidden");
```

Therefore:

```text
HTML
 ↓
DOM
 ↓
CSS
 ↑
JavaScript
```

JavaScript can modify the DOM and CSS dynamically.

This becomes important later when studying:

```text
DOM XSS
Client-side logic
Dynamic content
Browser security
```

---

# 49. CSS Classes and JavaScript

HTML:

```html
<div id="message">
    Hello
</div>
```

CSS:

```css
.hidden {
    display: none;
}
```

JavaScript:

```javascript
document
    .getElementById("message")
    .classList
    .add("hidden");
```

Flow:

```text
JavaScript
    ↓
Adds class
    ↓
CSS recognizes class
    ↓
Element becomes hidden
```

This is why understanding CSS classes helps when reading JavaScript.

---

# 50. CSS and Client-Side Security

CSS itself usually isn't where major application vulnerabilities occur.

But CSS can be part of the larger browser environment.

For cybersecurity, remember:

```text
HTML
 +
CSS
 +
JavaScript
 +
DOM
 +
Browser
```

work together to create the client-side application.

A security tester should understand how these pieces interact.

---

# 51. CSS Does NOT Provide Authorization

Suppose:

```css
.admin {
    display: none;
}
```

This does not mean:

```text
Only admins can access admin functionality.
```

It only means:

```text
The browser visually hides the element.
```

Correct security architecture:

```text
User
 ↓
Request
 ↓
Server
 ↓
Authentication
 ↓
Authorization
 ↓
Response
```

---

# 52. CSS Does NOT Protect Secrets

Bad idea:

```html
<div class="secret">
    API_KEY=123456
</div>
```

```css
.secret {
    display: none;
}
```

The value is still present in the page.

A user can inspect the HTML/DOM.

Security principle:

```text
If the browser receives it,
the client may be able to inspect it.
```

---

# 53. CSS and Hidden Elements

There are many ways to hide something visually:

```css
display: none;
```

```css
visibility: hidden;
```

```css
opacity: 0;
```

```css
position: absolute;
left: -9999px;
```

These are UI techniques.

They are **not security mechanisms**.

---

# 54. CSS and Clickjacking

CSS can be involved in controlling the visual positioning and transparency of elements.

For example, an attacker may attempt to visually overlay elements.

However, actual clickjacking protection is primarily handled through browser security mechanisms and HTTP response headers such as:

```text
X-Frame-Options
Content-Security-Policy: frame-ancestors
```

You will study these later under:

```text
Browser Security
HTTP Headers
Clickjacking
```

For now, remember:

```text
CSS positioning
+
iframes
+
browser security
```

can be related to clickjacking.

---

# 55. CSS and External Resources

CSS can reference external resources.

Example:

```css
background-image: url("/images/background.jpg");
```

You may also encounter:

```css
@import url("theme.css");
```

When analyzing an application, external resources can reveal:

```text
Paths
Directories
Asset locations
External domains
Technology information
```

---

# 56. CSS `url()`

Example:

```css
background-image: url("/images/logo.png");
```

The browser loads the resource specified by:

```text
/images/logo.png
```

This is useful to recognize during source-code analysis.

---

# 57. CSS `@import`

Example:

```css
@import url("theme.css");
```

This loads another stylesheet.

You don't need to use it frequently.

Just recognize it when reading CSS.

---

# 58. CSS Media Queries

Media queries allow styles to change depending on screen/device conditions.

Example:

```css
@media (max-width: 600px) {

    body {
        font-size: 14px;
    }

}
```

This is mainly used for responsive design.

For cybersecurity:

```text
Recognize it.
Don't spend significant time mastering it.
```

---

# 59. Browser Developer Tools and CSS

Open Developer Tools:

```text
F12
```

Go to:

```text
Elements
```

Select an HTML element.

You may see:

```text
HTML
Styles
Computed
Layout
```

This is very useful for understanding how the page is built.

---

# 60. Styles Panel

Suppose the HTML is:

```html
<button class="login-button">
    Login
</button>
```

The browser may show:

```css
.login-button {
    background: blue;
    padding: 10px;
}
```

You can see:

```text
Which CSS rule applies
Which selector matched
Which properties are active
Which properties were overridden
```

---

# 61. Computed Styles

Developer Tools can show the final styles applied to an element.

For example:

```text
display: block
width: 200px
height: 40px
color: white
```

This is useful when trying to understand how a webpage is rendered.

---

# 62. Inspecting a Real Website

When you inspect a website, you may see something like:

```html
<form class="login-form" action="/login" method="POST">

    <input
        class="form-input"
        type="text"
        name="username"
    >

    <input
        class="form-input"
        type="password"
        name="password"
    >

    <button class="login-button">
        Login
    </button>

</form>
```

CSS:

```css
.login-form {
    width: 300px;
}

.form-input {
    padding: 10px;
}

.login-button {
    background: blue;
}
```

You should be able to understand:

```text
HTML
 ↓
Structure

class
 ↓
Connection to CSS

CSS selector
 ↓
Style applied to element
```

---

# 63. Important CSS Selectors

You should recognize these:

```css
p
```

Element selector.

```css
#username
```

ID selector.

```css
.form-input
```

Class selector.

```css
input[type="password"]
```

Attribute selector.

```css
.login input
```

Descendant selector.

```css
.login > input
```

Child selector.

```css
button:hover
```

Pseudo-class.

---

# 64. CSS Concepts You MUST Know

For your cybersecurity path, focus on:

```text
CSS syntax
Selectors
Element selectors
Class selectors
ID selectors
Attribute selectors
Descendant selectors
Basic pseudo-classes
Cascade
Specificity
Basic box model
display
position
visibility
opacity
CSS comments
External stylesheets
CSS variables
CSS + HTML relationship
CSS + DOM relationship
Developer Tools
```

---

# 65. CSS Concepts You Only Need to Recognize

You don't need deep knowledge of:

```text
Flexbox
Grid
Animations
Transitions
Advanced responsive design
Complex positioning
Advanced typography
Complex selectors
Advanced CSS architecture
CSS frameworks
```

You should know enough to read them.

---

# 66. CSS Concepts You Don't Need to Master

For your cybersecurity goal, don't spend weeks on:

```text
❌ UI/UX design
❌ Pixel-perfect designs
❌ Advanced animations
❌ Advanced responsive layouts
❌ Bootstrap
❌ Tailwind CSS
❌ Sass/SCSS
❌ Design systems
❌ CSS architecture
```

You can learn these later if needed.

---

# 67. CSS Security Principles

Remember:

### Principle 1

```text
CSS controls appearance, not authorization.
```

### Principle 2

```text
display: none does not protect information.
```

### Principle 3

```text
visibility: hidden does not protect information.
```

### Principle 4

```text
opacity: 0 does not make content secure.
```

### Principle 5

```text
Client-side code should not be trusted for security decisions.
```

### Principle 6

```text
If sensitive data is sent to the browser, the client may be able to inspect it.
```

---

# 68. CSS → JavaScript Connection

You should understand this basic relationship:

```text
HTML
 ↓
DOM
 ↓
CSS
 ↓
Visual presentation
```

and:

```text
JavaScript
 ↓
DOM modification
 ↓
CSS/class changes
 ↓
Visual/interactive changes
```

Example:

```javascript
element.classList.add("hidden");
```

CSS:

```css
.hidden {
    display: none;
}
```

JavaScript changes the class.

CSS changes the appearance.

---

# 69. CSS → Security Connection

CSS itself is not your main security target.

Instead, understand its place in the application:

```text
HTML
 ↓
Structure
 ↓
CSS
 ↓
Appearance
 ↓
JavaScript
 ↓
Behaviour
 ↓
HTTP
 ↓
Server
 ↓
Database
```

Your security testing will eventually focus more heavily on:

```text
HTTP
Requests
Responses
Parameters
Authentication
Authorization
Sessions
APIs
Input handling
Business logic
XSS
SQL Injection
CSRF
File Upload
Access Control
```

---

# 70. Small CSS Practice Project

Create:

```text
cyber-login/
│
├── index.html
└── style.css
```

HTML:

```html
<!DOCTYPE html>

<html>

<head>

    <title>Cyber Login</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <div class="login-box">

        <h1>Login</h1>

        <form action="/login" method="POST">

            <input
                type="text"
                name="username"
                placeholder="Username"
            >

            <input
                type="password"
                name="password"
                placeholder="Password"
            >

            <button type="submit">
                Login
            </button>

        </form>

    </div>

</body>

</html>
```

CSS:

```css
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
}

.login-box {
    width: 300px;
    padding: 20px;
    margin: 50px auto;
}

.login-box input {
    width: 100%;
    padding: 10px;
    margin-bottom: 10px;
}

.login-box button {
    width: 100%;
    padding: 10px;
}
```

The purpose is not to make a beautiful login page.

The purpose is to understand:

```text
HTML
 ↓
class
 ↓
CSS selector
 ↓
Styling
```

---

# 71. CSS Inspection Practice

After creating the project:

1. Open the page in your browser.
2. Press `F12`.
3. Open **Elements**.
4. Select the login form.
5. Select the username input.
6. Look at the CSS rules.
7. Find the `.login-box` rule.
8. Find the `.login-box input` rule.
9. Temporarily disable a CSS property.
10. Observe the visual change.

For example, disable:

```css
padding: 10px;
```

and see what changes.

This teaches you how CSS is connected to the DOM.

---

# 72. Security-Oriented Inspection Practice

Take a simple webpage and inspect:

```text
HTML
 ↓
IDs
 ↓
Classes
 ↓
Forms
 ↓
Inputs
 ↓
Hidden elements
 ↓
CSS
 ↓
JavaScript
```

Ask:

```text
Is something merely hidden?
Is sensitive information present in the HTML?
What classes are used?
What IDs are used?
Which JavaScript files are loaded?
What forms exist?
What inputs exist?
```

This develops your browser-inspection skills.

---

# 73. CSS Completion Checklist

You should be comfortable with:

- [ ] What CSS is
- [ ] CSS syntax
- [ ] Selectors
- [ ] Properties
- [ ] Values
- [ ] Declarations
- [ ] Inline CSS
- [ ] Internal CSS
- [ ] External CSS
- [ ] CSS comments
- [ ] Element selectors
- [ ] Class selectors
- [ ] ID selectors
- [ ] Attribute selectors
- [ ] Descendant selectors
- [ ] Child selectors
- [ ] Basic pseudo-classes
- [ ] Cascade
- [ ] Specificity
- [ ] `!important`
- [ ] Colors
- [ ] Basic text styling
- [ ] Width/height
- [ ] Box model
- [ ] Margin
- [ ] Padding
- [ ] Border
- [ ] `box-sizing`
- [ ] `display`
- [ ] `display: none`
- [ ] `visibility`
- [ ] `opacity`
- [ ] Basic `position`
- [ ] `z-index`
- [ ] Flexbox recognition
- [ ] Grid recognition
- [ ] CSS variables
- [ ] `url()`
- [ ] `@import`
- [ ] Media queries recognition
- [ ] CSS + HTML relationship
- [ ] CSS + DOM relationship
- [ ] CSS + JavaScript relationship
- [ ] Developer Tools
- [ ] Styles panel
- [ ] Computed styles
- [ ] Why CSS hiding is not security
- [ ] Why client-side controls are not security boundaries

---

# 74. What You Should NOT Do

Don't spend:

```text
2 weeks → CSS
3 weeks → CSS
1 month → CSS
```

for a cybersecurity roadmap.

You don't need to become:

```text
Frontend Developer
```

Your target is:

```text
Cybersecurity Student
        ↓
Understand Web Applications
        ↓
Understand Browser
        ↓
Understand HTTP
        ↓
Understand Web Security
```

---

# 75. Recommended CSS Learning Time

For your cybersecurity goal:

```text
Day 1
CSS basics + syntax

Day 2
Selectors + classes + IDs

Day 3
Box model + display + positioning

Day 4
Cascade + specificity + browser inspection

Day 5
Practice + revise
```

You can finish the **cybersecurity-relevant CSS foundation in about 3–5 days**.

Don't extend CSS unnecessarily.

---

# 76. Final CSS Mental Model

When you see CSS, think:

```text
HTML
 ↓
Element
 ↓
class / id / attributes
 ↓
CSS selector
 ↓
CSS property
 ↓
Browser applies style
 ↓
Rendered webpage
```

For security:

```text
Is the element only hidden?
        ↓
Is sensitive information still in DOM?
        ↓
Is the restriction only client-side?
        ↓
Can the request still be sent manually?
        ↓
Does the server actually enforce the restriction?
```

That is the important cybersecurity mindset.

---

# CSS → Next Step

You now have:

```text
HTML
 ↓
CSS
 ↓
JavaScript
 ↓
HTTP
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

> [!success] CSS is complete when...
> You can look at an unfamiliar webpage, recognize CSS selectors and classes/IDs, understand how CSS is connected to HTML and the DOM, inspect styles in Developer Tools, and understand why visually hiding something is **not** a security control.

# Most Important CSS Topics for You

If you are short on time, prioritize these:

```text
1. CSS syntax
2. Selectors
3. Classes
4. IDs
5. Attribute selectors
6. Cascade
7. Specificity
8. Box model
9. display
10. display: none
11. visibility
12. opacity
13. CSS + HTML
14. CSS + DOM
15. Developer Tools
16. Client-side ≠ security
```

Everything else is secondary for your current cybersecurity goal.