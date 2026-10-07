# JavaScript for Cybersecurity — Part 1: Fundamentals

## 1. What is JavaScript?

**JavaScript (JS)** is a programming language mainly used to make web pages **interactive and dynamic**.

HTML → Structure  
CSS → Appearance  
JavaScript → Behavior / Logic

Example:

```html
<button onclick="alert('Hello')">Click Me</button>
```

HTML creates the button.

JavaScript makes something happen when the user clicks it.

### Why cybersecurity students need JavaScript

As a web security student, you will encounter JavaScript everywhere:

- Login pages
- Registration forms
- Search boxes
- Password validation
- API requests
- Authentication logic
- DOM manipulation
- Browser storage
- Client-side validation
- Web applications
- Single-page applications
- XSS and DOM-based vulnerabilities

You don't need to become a professional JavaScript developer.

You need to become comfortable **reading, understanding, modifying, and debugging JavaScript used by web applications.**

---

# 2. How JavaScript Works in a Browser

When you open a website:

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
HTML + CSS + JavaScript
  ↓
Browser processes them
  ↓
Web Page
```

JavaScript is executed by the browser's JavaScript engine.

Examples of JavaScript engines:

- Chrome → V8
- Firefox → SpiderMonkey
- Safari → JavaScriptCore

You don't need to learn the internal implementation of these engines yet.

### Cybersecurity connection

When testing a website, JavaScript can reveal:

- API endpoints
- Parameters
- Client-side logic
- Validation rules
- Application functionality
- Hidden functionality
- Data stored in the browser

Therefore:

> **JavaScript source code is something a security tester should be comfortable reading.**

---

# 3. Where JavaScript is Written

There are three common ways to add JavaScript to HTML.

## 3.1 Inline JavaScript

JavaScript can be written directly inside an HTML element.

```html
<button onclick="alert('Hello')">Click</button>
```

Here:

```text
onclick
```

is an event handler.

And:

```javascript
alert('Hello')
```

is JavaScript.

Inline JavaScript exists in real applications, but modern applications generally prefer separate JavaScript files.

---

# 4. Internal JavaScript

JavaScript can be placed inside a `<script>` tag.

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript</title>
</head>

<body>

<h1>Hello</h1>

<script>
    alert("Hello from JavaScript");
</script>

</body>
</html>
```

The browser executes the code inside `<script>`.

---

# 5. External JavaScript

JavaScript is commonly stored in a separate `.js` file.

### HTML

```html
<script src="script.js"></script>
```

### script.js

```javascript
console.log("Hello");
```

This is very common in real websites.

For cybersecurity, external JavaScript files are important because security testers often inspect them.

For example:

```text
/js/app.js
/js/login.js
/js/api.js
/js/main.js
```

These files may contain useful information about how the application works.

---

# 6. `defer` and `async`

You will often see:

```html
<script src="app.js" defer></script>
```

or:

```html
<script src="app.js" async></script>
```

For now, understand the basic difference.

### `defer`

The browser downloads the JavaScript while parsing HTML and executes it after HTML parsing is finished.

```html
<script src="app.js" defer></script>
```

### `async`

The browser downloads the script while parsing HTML and executes it as soon as it is available.

```html
<script src="app.js" async></script>
```

For cybersecurity, you mainly need to **recognize these attributes** at this stage.

---

# 7. JavaScript Comments

Comments are ignored by the JavaScript engine.

### Single-line comment

```javascript
// This is a comment
console.log("Hello");
```

### Multi-line comment

```javascript
/*
   This is
   a multi-line comment
*/
```

### Cybersecurity relevance

Comments in JavaScript files can sometimes accidentally reveal:

- Developer notes
- Old functionality
- Internal endpoints
- TODOs
- Debug information
- Test credentials

Example:

```javascript
// TODO: remove test endpoint
// /api/test-admin
```

Comments should **never be treated as secrets**, but security testers should notice them during source-code review.

---

# 8. Statements

A JavaScript program consists of statements.

Example:

```javascript
let username = "admin";
console.log(username);
```

There are two statements:

```javascript
let username = "admin";
```

and:

```javascript
console.log(username);
```

Semicolons are commonly used:

```javascript
let x = 10;
let y = 20;
```

JavaScript can often work without semicolons:

```javascript
let x = 10
let y = 20
```

But while learning, using semicolons consistently can make the code easier to understand.

---

# 9. Variables

A variable stores a value.

Example:

```javascript
let username = "admin";
```

Here:

```text
username → variable
"admin"  → value
```

You can later change the value:

```javascript
let username = "admin";

username = "guest";
```

Now:

```text
username = "guest"
```

---

# 10. `let`

`let` is used when the value may change.

```javascript
let age = 20;

age = 21;
```

The value changed from:

```text
20 → 21
```

---

# 11. `const`

`const` is used when the variable should not be reassigned.

```javascript
const website = "example.com";
```

You cannot do:

```javascript
website = "google.com";
```

This produces an error.

### General rule

Use:

```javascript
const
```

when the variable doesn't need reassignment.

Use:

```javascript
let
```

when the variable needs to change.

---

# 12. `var`

Older JavaScript code may use:

```javascript
var username = "admin";
```

You should understand it because you will encounter it in older applications and security challenges.

For modern JavaScript:

```text
Prefer → let / const
Understand → var
```

Don't spend too much time on `var` yet.

---

# 13. Variable Naming

Valid examples:

```javascript
let username;
let userAge;
let password;
let user_id;
```

JavaScript is case-sensitive.

These are different variables:

```javascript
let username = "admin";
let Username = "guest";
```

Because:

```text
username ≠ Username
```

---

# 14. JavaScript Data Types

A data type tells us what kind of value something is.

Important types for you:

```text
String
Number
Boolean
Undefined
Null
Object
```

There are also:

```text
BigInt
Symbol
```

You mainly need to recognize these initially.

---

# 15. String

A string represents text.

```javascript
let username = "admin";
```

Other examples:

```javascript
let name = "John";
let password = "hello123";
let message = "Welcome";
```

Strings can use:

```javascript
"Hello"
```

or:

```javascript
'Hello'
```

---

# 16. Number

Numbers are used for numeric values.

```javascript
let age = 20;
let price = 500;
let score = 95.5;
```

JavaScript uses the `number` type for both integers and floating-point numbers.

---

# 17. Boolean

A Boolean has only two values:

```javascript
true
false
```

Example:

```javascript
let isLoggedIn = true;
let isAdmin = false;
```

These are extremely common in web applications.

For example:

```javascript
if (isAdmin) {
    console.log("Admin panel");
}
```

### Cybersecurity relevance

You may encounter client-side variables such as:

```javascript
isAdmin
isLoggedIn
isVerified
isAuthenticated
hasPermission
```

Remember:

> A client-side Boolean does NOT provide real authorization.

The server must enforce authorization.

---

# 18. Undefined

A variable that has been declared but hasn't been assigned a value can be `undefined`.

```javascript
let username;

console.log(username);
```

Output:

```text
undefined
```

---

# 19. Null

`null` represents an intentionally empty value.

```javascript
let user = null;
```

Conceptually:

```text
undefined → value hasn't been assigned
null      → intentionally no value
```

You will encounter both when reading JavaScript.

---

# 20. Checking Data Types

JavaScript provides:

```javascript
typeof
```

Example:

```javascript
let username = "admin";

console.log(typeof username);
```

Output:

```text
string
```

Another example:

```javascript
let age = 20;

console.log(typeof age);
```

Output:

```text
number
```

And:

```javascript
let loggedIn = true;

console.log(typeof loggedIn);
```

Output:

```text
boolean
```

---

# 21. Operators

Operators are symbols used to perform operations.

Important categories:

```text
Arithmetic operators
Comparison operators
Logical operators
Assignment operators
```

---

# 22. Arithmetic Operators

```javascript
let a = 10;
let b = 5;
```

Addition:

```javascript
a + b
```

Subtraction:

```javascript
a - b
```

Multiplication:

```javascript
a * b
```

Division:

```javascript
a / b
```

Remainder:

```javascript
a % b
```

Example:

```javascript
console.log(10 % 3);
```

Output:

```text
1
```

---

# 23. Comparison Operators

Comparison operators compare values.

```javascript
10 > 5
```

Result:

```text
true
```

Other operators:

```text
>     greater than
<     less than
>=    greater than or equal
<=    less than or equal
==    loose equality
===   strict equality
!=    loose inequality
!==   strict inequality
```

---

# 24. `==` vs `===`

This is very important in JavaScript.

### `==`

Performs comparison with type conversion.

Example:

```javascript
5 == "5"
```

This can evaluate to:

```text
true
```

because JavaScript performs type coercion.

### `===`

Checks both:

```text
value
+
type
```

Example:

```javascript
5 === "5"
```

Result:

```text
false
```

because:

```text
5       → number
"5"     → string
```

### General rule

Prefer:

```javascript
===
```

and:

```javascript
!==
```

when writing modern JavaScript.

---

# 25. Why Type Coercion Matters in Security

**Type coercion** means JavaScript automatically converts one type into another in certain situations.

Example:

```javascript
let x = "10";
let y = 5;

console.log(x + y);
```

Result:

```text
105
```

Because `"10"` is a string, so JavaScript performs string concatenation.

But:

```javascript
console.log(x - y);
```

can produce:

```text
5
```

because JavaScript converts the string to a number for subtraction.

This behavior can become important when analyzing:

- Input validation
- Authentication logic
- Authorization logic
- Comparisons
- Application logic
- Client-side security checks

You will study JavaScript type coercion more deeply later.

---

# 26. Assignment Operators

Basic assignment:

```javascript
let x = 10;
```

You can also use:

```javascript
x += 5;
```

which means:

```javascript
x = x + 5;
```

Similarly:

```javascript
x -= 5;
x *= 5;
x /= 5;
```

You mainly need to recognize these.

---

# 27. Logical Operators

Three important logical operators are:

```text
&&    AND
||    OR
!     NOT
```

### AND

```javascript
true && true
```

Result:

```text
true
```

If one condition is false:

```javascript
true && false
```

Result:

```text
false
```

### OR

```javascript
true || false
```

Result:

```text
true
```

### NOT

```javascript
!true
```

Result:

```text
false
```

---

# 28. Conditions

Conditions allow JavaScript to make decisions.

Example:

```javascript
let age = 20;

if (age >= 18) {
    console.log("Adult");
}
```

If the condition is true, the code runs.

---

# 29. `if`, `else if`, `else`

Example:

```javascript
let score = 80;

if (score >= 90) {
    console.log("Excellent");
}
else if (score >= 60) {
    console.log("Good");
}
else {
    console.log("Needs improvement");
}
```

Basic structure:

```text
if condition is true
        ↓
     execute

otherwise
        ↓
check else if

otherwise
        ↓
execute else
```

---

# 30. Security Example — Client-Side Check

You may see code like:

```javascript
let isAdmin = true;

if (isAdmin) {
    console.log("Show admin panel");
}
```

A beginner might think:

> "The application is checking whether the user is an admin."

But this is only client-side logic.

A user controls their browser.

Therefore:

```text
Client-side check
        ↓
Can potentially be modified/bypassed
```

Real authorization must be enforced by the server.

This is one of the most important security concepts to remember.

---

# 31. Ternary Operator

A short form of `if/else` is the ternary operator.

```javascript
let age = 20;

let result = age >= 18 ? "Adult" : "Minor";
```

Conceptually:

```text
condition ? value_if_true : value_if_false
```

You don't need to use it everywhere, but you should understand it when reading JavaScript.

---

# 32. Loops

Loops repeat code.

## `for` loop

```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);
}
```

Output:

```text
0
1
2
3
4
```

---

# 33. `while` Loop

```javascript
let i = 0;

while (i < 5) {
    console.log(i);
    i++;
}
```

It continues while the condition is true.

---

# 34. `for...of`

Used to iterate through values.

```javascript
let names = ["Alice", "Bob", "Charlie"];

for (let name of names) {
    console.log(name);
}
```

Output:

```text
Alice
Bob
Charlie
```

You will study arrays more deeply in Part 3.

---

# 35. `for...in`

Used to iterate through object properties.

Example:

```javascript
let user = {
    name: "Alice",
    age: 20
};

for (let key in user) {
    console.log(key);
}
```

Output:

```text
name
age
```

For now, just understand what it does.

---

# 36. `console.log()`

One of the most important tools while learning JavaScript.

```javascript
console.log("Hello");
```

You can inspect values:

```javascript
let username = "admin";

console.log(username);
```

You can also inspect expressions:

```javascript
console.log(10 + 20);
```

Output:

```text
30
```

---

# 37. Browser Console

Open a website.

Press:

```text
F12
```

or:

```text
Right Click → Inspect
```

Then open:

```text
Console
```

You can execute JavaScript directly.

For example:

```javascript
console.log("Hello");
```

You can also perform simple calculations:

```javascript
10 + 20
```

Result:

```text
30
```

This is extremely useful for cybersecurity.

Later, you'll use the Console to understand:

- DOM
- JavaScript behavior
- Client-side validation
- Events
- Browser APIs
- Web application logic

---

# 38. Strings

Strings are especially important because web applications constantly process user input.

Example:

```javascript
let username = "admin";
```

Useful properties/methods:

```javascript
username.length
```

```javascript
username.toUpperCase()
```

```javascript
username.toLowerCase()
```

```javascript
username.includes("admin")
```

```javascript
username.startsWith("ad")
```

```javascript
username.endsWith("min")
```

Example:

```javascript
let username = "admin";

console.log(username.length);
```

Output:

```text
5
```

---

# 39. String Concatenation

You can combine strings.

```javascript
let firstName = "John";
let lastName = "Doe";

let fullName = firstName + " " + lastName;
```

Result:

```text
John Doe
```

---

# 40. Template Literals

Modern JavaScript commonly uses template literals.

They use backticks:

```javascript
let username = "admin";

console.log(`Welcome ${username}`);
```

Output:

```text
Welcome admin
```

This is useful when working with dynamic data.

---

# 41. User Input

JavaScript can receive user input in different ways.

One simple method is:

```javascript
let name = prompt("Enter your name");

console.log(name);
```

The user enters:

```text
Alice
```

Then:

```text
name = "Alice"
```

### Security mindset

Anything entered by a user should be treated as:

```text
UNTRUSTED INPUT
```

This principle becomes extremely important later when learning:

- XSS
- SQL injection
- Command injection
- Path traversal
- Authentication attacks
- Input validation

---

# 42. Client-Side Validation

Suppose a website checks:

```javascript
if (password.length < 8) {
    console.log("Password too short");
}
```

This is client-side validation.

It improves user experience.

But it is **not a security boundary**.

Why?

Because the user controls the browser.

A user can potentially:

- Disable JavaScript
- Modify JavaScript
- Change HTML
- Change requests
- Send requests directly
- Use tools such as Burp Suite

Therefore:

> Client-side validation improves usability, but server-side validation is required for security.

---

# 43. JavaScript Sent to the Browser Is Visible

Suppose a website sends:

```javascript
const apiKey = "secret123";
```

to the browser.

That value should NOT be considered secret.

Why?

Because the JavaScript is delivered to the client.

A user can inspect the application using:

```text
View Source
Developer Tools
Sources
Network
Downloaded JavaScript files
```

### Important rule

> Never put real secrets, passwords, private keys, or sensitive credentials in client-side JavaScript.

---

# 44. JavaScript and Cybersecurity

A web security tester may inspect JavaScript to understand:

```text
What functionality exists?
        ↓
What endpoints are used?
        ↓
What parameters are sent?
        ↓
What validation is performed?
        ↓
What data is stored?
        ↓
What happens after user input?
```

For example, you might encounter:

```javascript
fetch("/api/profile");
```

This tells you that the application communicates with:

```text
/api/profile
```

You will learn `fetch()` and APIs properly in **Part 6**.

---

# 45. JavaScript and HTML

JavaScript can access HTML elements.

For example:

```html
<p id="message">Hello</p>
```

JavaScript can later access this element:

```javascript
document.getElementById("message");
```

And change its content:

```javascript
document.getElementById("message").textContent = "Welcome";
```

Don't worry about DOM methods yet.

**DOM is Part 4.**

For now, understand:

```text
JavaScript
     ↓
Can interact with
     ↓
HTML / DOM
```

---

# 46. JavaScript and the DOM

DOM means:

**Document Object Model**

The browser converts HTML into a structure that JavaScript can interact with.

Example HTML:

```html
<body>

    <h1>Hello</h1>

    <p>Welcome</p>

</body>
```

Conceptually:

```text
Document
   │
   └── body
       ├── h1
       └── p
```

JavaScript can interact with these elements.

This becomes extremely important for understanding:

- DOM manipulation
- DOM-based XSS
- Client-side validation
- Event handling
- Browser behavior

---

# 47. Important Security Principles

These should become part of your cybersecurity mindset.

### Principle 1

**Never trust client-side input.**

```text
Browser input = untrusted
```

### Principle 2

**Client-side validation is not security.**

```text
JavaScript validation ≠ server-side security
```

### Principle 3

**Hidden JavaScript is not secret.**

If JavaScript is sent to the browser, users can inspect it.

### Principle 4

**Hidden HTML is not necessarily secure.**

Something hidden with CSS or JavaScript can still be accessible to the client.

### Principle 5

**Client-side variables cannot enforce authorization.**

For example:

```javascript
isAdmin = true;
```

doesn't make someone a real administrator.

The server must verify permissions.

### Principle 6

**User-controlled data should be treated as untrusted.**

This includes:

```text
Form input
URL parameters
Cookies
Local storage
Headers
Uploaded files
JavaScript variables controlled by the client
```

You will study these more deeply later.

---

# 48. What You Should Practice in Part 1

Create a file:

```text
index.html
```

and:

```text
script.js
```

### index.html

```html
<!DOCTYPE html>
<html>

<head>
    <title>JavaScript Practice</title>
</head>

<body>

    <h1>JavaScript Practice</h1>

    <script src="script.js"></script>

</body>

</html>
```

### script.js

```javascript
const username = "admin";
let age = 20;
let isLoggedIn = true;

console.log("Username:", username);
console.log("Age:", age);
console.log("Logged in:", isLoggedIn);
```

Open the HTML file in your browser.

Then open:

```text
F12 → Console
```

You should see the values.

---

# 49. Mini Practice Tasks

Try these yourself.

### Task 1 — Variables

Create variables for:

```text
username
password
age
isAdmin
```

Print all of them.

---

### Task 2 — Comparison

Create:

```javascript
let age = 20;
```

Check:

```text
Is age greater than or equal to 18?
```

---

### Task 3 — Login Logic

Create:

```javascript
let username = "admin";
let password = "12345";
```

Use `if` to check whether the username is `"admin"`.

---

### Task 4 — String

Create:

```javascript
let username = "cybersecurity";
```

Find:

```text
Length
Uppercase version
Lowercase version
Whether it contains "security"
```

---

### Task 5 — Loop

Print numbers:

```text
1
2
3
4
5
```

using a `for` loop.

---

### Task 6 — Security Thinking

Consider:

```javascript
let isAdmin = false;

if (isAdmin) {
    console.log("Access granted");
}
```

Ask yourself:

> Can this client-side variable alone provide real security?

Answer:

**No.**

Real authorization must be checked on the server.

---

# 50. What You DON'T Need to Learn Yet

Don't go into these topics deeply in Part 1:

```text
Classes
Prototypes
Promises
Async/Await
Fetch API
DOM manipulation
Events
Modules
Advanced objects
Advanced array methods
Web APIs
Node.js
React
TypeScript
```

These will come later.

---

# 51. Part 1 — Cybersecurity Priority

| Topic | Priority |
|---|---|
| What JavaScript is | ⭐⭐⭐⭐⭐ |
| Variables | ⭐⭐⭐⭐⭐ |
| Data types | ⭐⭐⭐⭐⭐ |
| Operators | ⭐⭐⭐⭐⭐ |
| `==` vs `===` | ⭐⭐⭐⭐⭐ |
| Type coercion | ⭐⭐⭐⭐⭐ |
| Conditions | ⭐⭐⭐⭐⭐ |
| Loops | ⭐⭐⭐⭐ |
| Strings | ⭐⭐⭐⭐⭐ |
| Console | ⭐⭐⭐⭐⭐ |
| Client-side validation | ⭐⭐⭐⭐⭐ |
| Client vs server | ⭐⭐⭐⭐⭐ |
| JavaScript source visibility | ⭐⭐⭐⭐⭐ |
| Basic DOM concept | ⭐⭐⭐⭐ |
| Advanced JavaScript | ⏳ Later |

---

# 52. Part 1 Completion Checklist

You should be able to explain:

- [ ] What JavaScript is
- [ ] Why cybersecurity students need JavaScript
- [ ] How JavaScript runs in a browser
- [ ] Inline JavaScript
- [ ] Internal JavaScript
- [ ] External JavaScript
- [ ] `<script>`
- [ ] `defer`
- [ ] `async`
- [ ] Comments
- [ ] Statements
- [ ] `let`
- [ ] `const`
- [ ] `var`
- [ ] Strings
- [ ] Numbers
- [ ] Booleans
- [ ] `undefined`
- [ ] `null`
- [ ] `typeof`
- [ ] Arithmetic operators
- [ ] Comparison operators
- [ ] `==` vs `===`
- [ ] Type coercion
- [ ] Logical operators
- [ ] `if / else`
- [ ] Ternary operator
- [ ] `for` loop
- [ ] `while` loop
- [ ] `for...of`
- [ ] `for...in`
- [ ] `console.log()`
- [ ] Basic string methods
- [ ] Template literals
- [ ] User input
- [ ] Client-side validation
- [ ] Why client-side validation is not security
- [ ] Why JavaScript sent to the browser is visible
- [ ] Why client-side variables cannot enforce authorization
- [ ] Basic relationship between JavaScript, HTML and DOM

---

# 53. Final Mental Model

For cybersecurity, don't think of JavaScript as:

> "I need to learn a programming language because developers use it."

Think of it as:

```text
Web Application
      ↓
HTML
      ↓
CSS
      ↓
JavaScript
      ↓
Browser Logic
      ↓
User Input
      ↓
DOM
      ↓
HTTP Requests
      ↓
APIs
      ↓
Server
```

Your goal is to understand **what the JavaScript is doing and whether the application's security assumptions can be trusted.**

The most important mindset is:

```text
Client = User controlled

User controlled = Untrusted

Untrusted input
        ↓
Must be validated
        ↓
Server must enforce security
```

This mindset will become the foundation for learning XSS, authentication flaws, authorization issues, API testing, and web penetration testing.