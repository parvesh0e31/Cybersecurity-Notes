# JavaScript for Cybersecurity — Part 2: Functions, Scope & Error Handling

## 1. What is a Function?

A **function** is a reusable block of code designed to perform a specific task.

Example:

```javascript
function greet() {
    console.log("Hello");
}
```

To execute the function:

```javascript
greet();
```

Output:

```text
Hello
```

Think of a function as:

```text
Function
   ↓
Receives data
   ↓
Processes data
   ↓
Returns result
```

Functions are extremely common in web applications.

You may see:

```javascript
validateLogin()
checkPassword()
getUser()
sendRequest()
processData()
showMessage()
```

As a cybersecurity student, you need to be able to **read and understand what these functions are doing**.

---

# 2. Why Functions Matter in Cybersecurity

Suppose you find this code:

```javascript
function checkAdmin(user) {
    if (user.role === "admin") {
        return true;
    }

    return false;
}
```

A security tester needs to understand:

```text
What data enters the function?
        ↓
How is it processed?
        ↓
What condition is checked?
        ↓
What result is returned?
```

This becomes especially important when analyzing:

- Authentication
- Authorization
- Input validation
- Password checks
- Client-side security logic
- API requests
- Data processing
- DOM manipulation

---

# 3. Creating a Function

Basic syntax:

```javascript
function functionName() {
    // code
}
```

Example:

```javascript
function sayHello() {
    console.log("Hello");
}
```

Calling it:

```javascript
sayHello();
```

---

# 4. Function Parameters

A function can receive data.

```javascript
function greet(name) {
    console.log("Hello " + name);
}
```

Now:

```javascript
greet("Alice");
```

Output:

```text
Hello Alice
```

Here:

```text
name → parameter
"Alice" → argument
```

### Important distinction

```javascript
function greet(name) {
}
```

`name` is the **parameter**.

```javascript
greet("Alice");
```

`"Alice"` is the **argument**.

---

# 5. Multiple Parameters

A function can accept multiple parameters.

```javascript
function add(a, b) {
    console.log(a + b);
}
```

Call it:

```javascript
add(10, 20);
```

Output:

```text
30
```

Another example:

```javascript
function login(username, password) {
    console.log(username);
    console.log(password);
}
```

This type of function is common in web applications.

---

# 6. Return Values

A function can return a result.

```javascript
function add(a, b) {
    return a + b;
}
```

Then:

```javascript
let result = add(10, 20);

console.log(result);
```

Output:

```text
30
```

The important keyword is:

```javascript
return
```

---

# 7. `return`

`return` sends a value back from the function.

Example:

```javascript
function checkAge(age) {
    if (age >= 18) {
        return true;
    }

    return false;
}
```

Then:

```javascript
let result = checkAge(20);

console.log(result);
```

Output:

```text
true
```

---

# 8. `return` Stops the Function

When JavaScript reaches `return`, the function stops executing.

Example:

```javascript
function test() {
    console.log("First");

    return;

    console.log("Second");
}
```

Calling:

```javascript
test();
```

Output:

```text
First
```

`"Second"` is never printed.

---

# 9. Function Example — Login Check

Consider:

```javascript
function checkLogin(username, password) {

    if (username === "admin" && password === "12345") {
        return true;
    }

    return false;
}
```

Call:

```javascript
let result = checkLogin("admin", "12345");

console.log(result);
```

Output:

```text
true
```

### Security thinking

As a security tester, you should ask:

> Is this only client-side logic?

If this check is happening only in the browser, it should **not** be trusted as the actual authentication mechanism.

Real authentication must be enforced by the server.

---

# 10. Functions Can Process User Input

Example:

```javascript
function checkUsername(username) {

    if (username.length < 3) {
        return false;
    }

    return true;
}
```

Then:

```javascript
let username = "ab";

console.log(checkUsername(username));
```

Output:

```text
false
```

This is a simple example of input validation.

Remember:

```text
User input
    ↓
Function
    ↓
Validation
```

Later, you'll see much more complicated versions of this in real applications.

---

# 11. Default Parameters

A function can have a default value.

```javascript
function greet(name = "Guest") {
    console.log("Hello " + name);
}
```

If you provide a name:

```javascript
greet("Alice");
```

Output:

```text
Hello Alice
```

If you don't:

```javascript
greet();
```

Output:

```text
Hello Guest
```

You should recognize this when reading JavaScript.

---

# 12. Function Expressions

Functions can also be stored inside variables.

```javascript
const greet = function() {
    console.log("Hello");
};
```

Then:

```javascript
greet();
```

This is called a **function expression**.

You will encounter both:

```javascript
function greet() {
}
```

and:

```javascript
const greet = function() {
};
```

in real applications.

---

# 13. Arrow Functions

Modern JavaScript frequently uses **arrow functions**.

Example:

```javascript
const greet = () => {
    console.log("Hello");
};
```

Call it:

```javascript
greet();
```

---

# 14. Arrow Function With Parameters

```javascript
const add = (a, b) => {
    return a + b;
};
```

Then:

```javascript
console.log(add(10, 20));
```

Output:

```text
30
```

---

# 15. Short Arrow Functions

If the function contains only a return statement:

```javascript
const add = (a, b) => a + b;
```

This is equivalent to:

```javascript
const add = (a, b) => {
    return a + b;
};
```

You don't need to write arrow functions everywhere.

You mainly need to **recognize them while reading code**.

---

# 16. Function Syntax You Should Recognize

You may encounter all of these:

### Normal function

```javascript
function greet() {
    console.log("Hello");
}
```

### Function with parameters

```javascript
function greet(name) {
    console.log(name);
}
```

### Function expression

```javascript
const greet = function(name) {
    console.log(name);
};
```

### Arrow function

```javascript
const greet = (name) => {
    console.log(name);
};
```

All of them represent functions.

---

# 17. Scope

**Scope** determines where a variable can be accessed.

This is very important when reading JavaScript.

There are several types of scope, but focus on:

```text
Global scope
Function scope
Block scope
```

---

# 18. Global Scope

A variable declared outside functions or blocks can generally be accessed from many places.

Example:

```javascript
let username = "admin";

function showUser() {
    console.log(username);
}

showUser();
```

Output:

```text
admin
```

`username` is available inside the function because it is in the outer/global scope.

---

# 19. Function Scope

Variables declared inside a function are normally available only inside that function.

Example:

```javascript
function test() {
    let secret = "hello";

    console.log(secret);
}
```

This works:

```javascript
test();
```

But:

```javascript
console.log(secret);
```

outside the function will produce an error because `secret` is not available there.

Conceptually:

```text
Function
│
├── secret
│
└── only accessible here
```

---

# 20. Block Scope

A block is generally code surrounded by `{ }`.

Example:

```javascript
if (true) {
    let username = "admin";

    console.log(username);
}
```

`username` exists inside that block.

With modern JavaScript:

```text
let → block scoped
const → block scoped
```

---

# 21. Why Scope Matters in Security

Suppose you find:

```javascript
function authenticate() {

    const token = "example";

    // authentication logic
}
```

The location and scope of variables help you understand:

- Where data is created
- Where data is accessible
- How information flows
- Which functions use it
- Whether sensitive values are exposed

When reading JavaScript, always ask:

> **Where was this variable created, and where can it be accessed?**

---

# 22. `var` and Scope

You already learned that modern JavaScript prefers:

```javascript
let
const
```

`var` behaves differently because it is **function-scoped**, not block-scoped.

Example:

```javascript
if (true) {
    var username = "admin";
}

console.log(username);
```

`username` can still be accessible outside the `if` block.

With `let`:

```javascript
if (true) {
    let username = "admin";
}

console.log(username);
```

The variable is not accessible outside that block.

For cybersecurity, this is mainly something you should recognize when reading older JavaScript.

---

# 23. Nested Functions

A function can exist inside another function.

Example:

```javascript
function outer() {

    function inner() {
        console.log("Inside inner");
    }

    inner();
}

outer();
```

Structure:

```text
outer()
   │
   └── inner()
```

This appears in real applications.

You don't need to master advanced nested-function behavior yet.

---

# 24. Lexical Scope — Basic Idea

JavaScript determines variable access based largely on **where code is written**.

Example:

```javascript
let username = "admin";

function showUser() {
    console.log(username);
}
```

The function can access the variable from its surrounding scope.

Think:

```text
Current scope
     ↓
Look for variable
     ↓
Not found?
     ↓
Look in outer scope
```

This is called **lexical scoping**.

For now, understand the concept rather than memorizing the terminology.

---

# 25. Scope Chain

Consider:

```javascript
let a = 10;

function outer() {

    let b = 20;

    function inner() {

        let c = 30;

        console.log(a);
        console.log(b);
        console.log(c);
    }

    inner();
}

outer();
```

`inner()` can access:

```text
c → its own scope
b → outer scope
a → global/outer scope
```

Conceptually:

```text
inner
  ↓
outer
  ↓
global
```

This is the **scope chain**.

---

# 26. What If a Variable Doesn't Exist?

Example:

```javascript
console.log(username);
```

If `username` has never been defined, JavaScript produces an error such as:

```text
ReferenceError
```

This brings us to error handling.

---

# 27. What is an Error?

An error occurs when JavaScript cannot correctly execute something.

Example:

```javascript
console.log(username);
```

If `username` doesn't exist, you may get:

```text
ReferenceError: username is not defined
```

Errors are important when debugging applications.

They can also reveal information during security testing.

---

# 28. Common JavaScript Errors

You should recognize these three:

```text
ReferenceError
TypeError
SyntaxError
```

---

# 29. ReferenceError

Occurs when JavaScript tries to access something that doesn't exist.

Example:

```javascript
console.log(username);
```

If `username` is not defined:

```text
ReferenceError
```

---

# 30. TypeError

Occurs when an operation is performed on an inappropriate type or value.

Example:

```javascript
let user = null;

console.log(user.name);
```

This can result in:

```text
TypeError
```

because `null` doesn't have a `name` property.

---

# 31. SyntaxError

Occurs when JavaScript code doesn't follow valid syntax.

Example:

```javascript
if (true {
    console.log("Hello");
}
```

The syntax is incorrect because the closing `)` is missing.

The browser will report a syntax error.

---

# 32. Why Errors Matter in Cybersecurity

Errors can sometimes reveal useful information.

For example:

```text
ReferenceError
TypeError
API errors
Stack traces
Debug messages
```

A poorly configured production application might expose:

```text
Internal file paths
Function names
Framework information
Database information
API details
Debug information
```

This can contribute to **information disclosure**.

However:

> Don't assume every JavaScript error is a vulnerability.

An error becomes security-relevant depending on **what information it exposes and how the application handles it**.

---

# 33. `try...catch`

JavaScript provides `try...catch` for handling errors.

Example:

```javascript
try {
    console.log(username);
}
catch (error) {
    console.log("An error occurred");
}
```

Conceptually:

```text
try
 ↓
Run code
 ↓
Error?
 ↓
catch
 ↓
Handle error
```

---

# 34. Accessing the Error

You can inspect the error:

```javascript
try {
    console.log(username);
}
catch (error) {
    console.log(error);
}
```

The `error` variable contains information about the error.

You can also use:

```javascript
console.log(error.message);
```

to inspect the error message.

---

# 35. `finally`

There is also:

```javascript
finally
```

Example:

```javascript
try {
    console.log("Trying");
}
catch (error) {
    console.log("Error");
}
finally {
    console.log("Finished");
}
```

`finally` runs whether an error occurs or not.

Basic structure:

```javascript
try {
    // code
}
catch (error) {
    // handle error
}
finally {
    // runs afterward
}
```

You mainly need to recognize this structure.

---

# 36. Throwing an Error

JavaScript allows developers to create an error intentionally.

```javascript
throw new Error("Invalid input");
```

Example:

```javascript
function checkAge(age) {

    if (age < 18) {
        throw new Error("Age must be 18 or above");
    }

    return true;
}
```

Calling:

```javascript
checkAge(15);
```

produces an error.

---

# 37. Error Handling Example

```javascript
function checkAge(age) {

    if (age < 18) {
        throw new Error("User is underage");
    }

    return true;
}

try {
    checkAge(15);
}
catch (error) {
    console.log(error.message);
}
```

Output:

```text
User is underage
```

---

# 38. Security Connection — Error Disclosure

Imagine an application returns an error like:

```text
Error: Database connection failed
```

That alone might not be serious.

But imagine it reveals:

```text
/database/mysql/production/users.js
```

or:

```text
Internal server path:
C:\app\production\server\database.js
```

That could reveal information about the application's internal structure.

Therefore, while testing:

```text
Error
  ↓
What information does it reveal?
  ↓
Is sensitive information exposed?
  ↓
Can an attacker use that information?
```

---

# 39. Debugging

Debugging means finding and fixing problems in code.

The browser's Developer Tools are extremely useful.

Open:

```text
F12 → Console
```

You may see:

```text
Errors
Warnings
Logs
```

For example:

```javascript
console.log("Username:", username);
```

This helps developers understand what the application is doing.

It also helps security testers understand client-side behavior.

---

# 40. `console.error()`

Instead of:

```javascript
console.log("Something went wrong");
```

developers may use:

```javascript
console.error("Something went wrong");
```

This usually appears as an error message in the browser console.

---

# 41. `console.warn()`

Another useful method:

```javascript
console.warn("Warning");
```

It produces a warning message.

Common console methods to recognize:

```text
console.log()
console.error()
console.warn()
```

---

# 42. Function + User Input

Now combine what you learned in Part 1 and Part 2.

```javascript
function checkUsername(username) {

    if (username.length < 3) {
        return false;
    }

    return true;
}

let username = "ab";

console.log(checkUsername(username));
```

Flow:

```text
User input
    ↓
username
    ↓
checkUsername()
    ↓
length check
    ↓
true / false
```

This type of flow is very important for security analysis.

---

# 43. Function + Validation

Another example:

```javascript
function validatePassword(password) {

    if (password.length < 8) {
        return false;
    }

    return true;
}
```

The application may call:

```javascript
validatePassword(userPassword);
```

As a security tester, you should identify:

```text
Input
 ↓
Function
 ↓
Validation
 ↓
Result
```

Then ask:

> Is this validation also enforced on the server?

If not, client-side validation alone should not be trusted.

---

# 44. Function + Authorization

Consider:

```javascript
function showAdminPanel(user) {

    if (user.isAdmin) {
        return true;
    }

    return false;
}
```

This looks like an authorization check.

But ask:

```text
Where does user.isAdmin come from?
```

If it comes entirely from client-controlled data, it should not be trusted.

The server should determine whether the user actually has permission.

---

# 45. Reading Real JavaScript

When you encounter a large JavaScript file, don't try to understand every line immediately.

Look for:

```text
function
const
let
if
return
fetch
XMLHttpRequest
document
localStorage
sessionStorage
cookie
token
auth
login
admin
user
api
```

You will study many of these later.

Your first goal is to understand the **flow**.

For example:

```text
Function A
   ↓
receives input
   ↓
checks input
   ↓
calls Function B
   ↓
Function B sends request
   ↓
server response
   ↓
Function C processes response
```

This is much more useful for a security tester than trying to memorize JavaScript syntax.

---

# 46. Function Call Flow

Consider:

```javascript
function validate(username) {
    return username.length >= 3;
}

function login(username) {

    if (validate(username)) {
        console.log("Continue");
    }
}

login("admin");
```

Flow:

```text
login("admin")
      ↓
validate("admin")
      ↓
username.length >= 3
      ↓
true
      ↓
"Continue"
```

Learning to trace this flow is an important skill.

---

# 47. Important Security Questions

When reading a function, ask:

### 1. What is the input?

```javascript
function process(data)
```

Input:

```text
data
```

### 2. Where did the input come from?

Possibilities:

```text
User input
URL
Form
Cookie
Local storage
API response
Server response
```

### 3. What does the function do with it?

Does it:

```text
Validate it?
Modify it?
Store it?
Display it?
Send it?
Compare it?
Execute something?
```

### 4. What does it return?

```javascript
return result;
```

### 5. Can the client control the input?

If yes:

```text
Treat it as untrusted.
```

---

# 48. Important Concept — Data Flow

For cybersecurity, start thinking about JavaScript as **data flow**.

Example:

```text
User Input
    ↓
Function
    ↓
Validation
    ↓
Transformation
    ↓
DOM / API / Storage
```

Later, this becomes extremely important for understanding XSS.

For example:

```text
Source
  ↓
User-controlled input
  ↓
Processing
  ↓
Sink
  ↓
Potential security issue
```

You will study sources and sinks properly in the XSS section later.

---

# 49. Practice Project — JavaScript Validator

Create:

```text
index.html
script.js
```

### index.html

```html
<!DOCTYPE html>
<html>

<head>
    <title>JavaScript Validator</title>
</head>

<body>

    <h1>Username Validator</h1>

    <script src="script.js"></script>

</body>

</html>
```

### script.js

```javascript
function validateUsername(username) {

    if (username.length < 3) {
        return false;
    }

    return true;
}

let username = "admin";

let result = validateUsername(username);

console.log("Username:", username);
console.log("Valid:", result);
```

Run it and check the browser console.

---

# 50. Practice Project — Login Logic

Create:

```javascript
function checkLogin(username, password) {

    if (username === "admin" && password === "12345") {
        return true;
    }

    return false;
}

let result = checkLogin("admin", "12345");

console.log("Login result:", result);
```

Then change:

```javascript
"12345"
```

to:

```javascript
"wrong"
```

Observe the result.

### Security question

Ask yourself:

> Would this function alone be sufficient for real authentication?

Answer:

**No.**

It is only client-side JavaScript.

---

# 51. Practice Project — Error Handling

Try:

```javascript
function divide(a, b) {

    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }

    return a / b;
}

try {

    let result = divide(10, 0);

    console.log(result);

}
catch (error) {

    console.error(error.message);

}
```

Observe the error in the Console.

---

# 52. What You Should NOT Learn Yet

Don't go deeply into these topics yet:

```text
Closures
Higher-order functions
Callbacks
Promises
Async/Await
Generators
Decorators
Prototypes
Classes
Advanced functional programming
```

Some of these will appear later when needed.

For cybersecurity, first become comfortable with:

```text
Functions
Parameters
Arguments
Return
Scope
Scope chain
Arrow functions
Errors
try/catch
Data flow
```

---

# 53. Part 2 — Cybersecurity Priority

| Topic | Priority |
|---|---|
| Functions | ⭐⭐⭐⭐⭐ |
| Parameters | ⭐⭐⭐⭐⭐ |
| Arguments | ⭐⭐⭐⭐⭐ |
| Return values | ⭐⭐⭐⭐⭐ |
| Function expressions | ⭐⭐⭐⭐ |
| Arrow functions | ⭐⭐⭐⭐⭐ |
| Scope | ⭐⭐⭐⭐⭐ |
| Global scope | ⭐⭐⭐⭐ |
| Function scope | ⭐⭐⭐⭐⭐ |
| Block scope | ⭐⭐⭐⭐⭐ |
| Scope chain | ⭐⭐⭐⭐ |
| ReferenceError | ⭐⭐⭐⭐ |
| TypeError | ⭐⭐⭐⭐ |
| SyntaxError | ⭐⭐⭐⭐ |
| `try...catch` | ⭐⭐⭐⭐ |
| `throw` | ⭐⭐⭐⭐ |
| Debugging | ⭐⭐⭐⭐⭐ |
| Data flow | ⭐⭐⭐⭐⭐ |
| Advanced closures | ⏳ Later |

---

# 54. Part 2 Completion Checklist

You should be able to explain:

- [ ] What a function is
- [ ] Why functions are important
- [ ] How to create a function
- [ ] How to call a function
- [ ] Parameters
- [ ] Arguments
- [ ] Return values
- [ ] `return`
- [ ] Default parameters
- [ ] Function expressions
- [ ] Arrow functions
- [ ] Global scope
- [ ] Function scope
- [ ] Block scope
- [ ] `let` and `const` scope
- [ ] `var` scope
- [ ] Nested functions
- [ ] Lexical scope
- [ ] Scope chain
- [ ] What an error is
- [ ] `ReferenceError`
- [ ] `TypeError`
- [ ] `SyntaxError`
- [ ] `try`
- [ ] `catch`
- [ ] `finally`
- [ ] `throw`
- [ ] Basic debugging
- [ ] `console.error()`
- [ ] `console.warn()`
- [ ] How functions process user input
- [ ] How to trace JavaScript data flow
- [ ] Why client-side authentication/authorization logic cannot be trusted

---

# 55. Final Mental Model

The most important concept from Part 2 is:

```text
INPUT
  ↓
FUNCTION
  ↓
PROCESSING
  ↓
VALIDATION / CHECK
  ↓
RESULT
```

As a cybersecurity student, you should constantly ask:

```text
Where did the input come from?
        ↓
Can the user control it?
        ↓
Which function processes it?
        ↓
What validation happens?
        ↓
What does the function return?
        ↓
Where is the result used?
```

This is the beginning of **JavaScript security analysis**.

You are not learning JavaScript just to write websites.

You are learning it so that when you see a web application's JavaScript, you can understand:

> **"What data is coming in, what is happening to it, and where is it going?"**