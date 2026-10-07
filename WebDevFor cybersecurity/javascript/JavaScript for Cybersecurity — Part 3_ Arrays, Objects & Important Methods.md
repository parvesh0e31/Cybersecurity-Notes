# JavaScript for Cybersecurity — Part 3: Arrays, Objects & Important Methods

## 1. Why This Part Matters for Cybersecurity

Real-world JavaScript applications constantly work with:

- User information
- API responses
- JSON data
- Authentication data
- Product information
- Configuration
- Permissions
- Application state
- Lists of users
- Request/response data

Much of this data is represented using:

```text
Arrays
Objects
```

For example:

```javascript
let user = {
    username: "admin",
    role: "admin",
    loggedIn: true
};
```

Or:

```javascript
let users = [
    "admin",
    "alice",
    "bob"
];
```

You need to understand how JavaScript reads, modifies, searches, and processes this data.

---

# 2. What is an Array?

An **array** is a collection of multiple values stored in a single variable.

Example:

```javascript
let users = ["admin", "alice", "bob"];
```

Instead of:

```javascript
let user1 = "admin";
let user2 = "alice";
let user3 = "bob";
```

we can use:

```javascript
let users = ["admin", "alice", "bob"];
```

Conceptually:

```text
users
 │
 ├── admin
 ├── alice
 └── bob
```

---

# 3. Array Index

Array elements have an index.

**JavaScript arrays start at index 0.**

Example:

```javascript
let users = ["admin", "alice", "bob"];
```

The indexes are:

```text
Index 0 → admin
Index 1 → alice
Index 2 → bob
```

You can access an element using:

```javascript
users[0]
```

Result:

```text
admin
```

And:

```javascript
users[2]
```

Result:

```text
bob
```

### Important

Remember:

```text
First element → index 0
Second element → index 1
Third element → index 2
```

---

# 4. Changing an Array Element

Arrays can be modified.

```javascript
let users = ["admin", "alice", "bob"];

users[1] = "john";
```

Now:

```text
admin
john
bob
```

So:

```javascript
users[1]
```

returns:

```text
john
```

---

# 5. Array Length

Use:

```javascript
.length
```

Example:

```javascript
let users = ["admin", "alice", "bob"];

console.log(users.length);
```

Output:

```text
3
```

The important thing to remember:

```text
length = number of elements
```

---

# 6. Adding an Element — `push()`

`push()` adds an element to the end of an array.

```javascript
let users = ["admin", "alice"];

users.push("bob");
```

Now:

```text
admin
alice
bob
```

Example:

```javascript
console.log(users);
```

Output:

```text
["admin", "alice", "bob"]
```

---

# 7. Removing the Last Element — `pop()`

`pop()` removes the last element.

```javascript
let users = ["admin", "alice", "bob"];

users.pop();
```

Now:

```text
admin
alice
```

---

# 8. Removing the First Element — `shift()`

```javascript
let users = ["admin", "alice", "bob"];

users.shift();
```

Now:

```text
alice
bob
```

---

# 9. Adding to the Beginning — `unshift()`

```javascript
let users = ["alice", "bob"];

users.unshift("admin");
```

Now:

```text
admin
alice
bob
```

---

# 10. `includes()`

`includes()` checks whether an array contains a particular value.

```javascript
let users = ["admin", "alice", "bob"];

console.log(users.includes("admin"));
```

Output:

```text
true
```

And:

```javascript
console.log(users.includes("john"));
```

Output:

```text
false
```

### Cybersecurity relevance

You may see logic such as:

```javascript
if (roles.includes("admin")) {
    // ...
}
```

You should immediately understand that the application is checking whether `"admin"` exists in a list.

But remember:

> A client-side role check should not be considered real authorization.

---

# 11. `indexOf()`

`indexOf()` finds the position of a value.

```javascript
let users = ["admin", "alice", "bob"];

console.log(users.indexOf("alice"));
```

Output:

```text
1
```

If the value doesn't exist:

```javascript
users.indexOf("john");
```

Result:

```text
-1
```

---

# 12. Joining Array Elements

`join()` combines array elements into a string.

```javascript
let users = ["admin", "alice", "bob"];

console.log(users.join(", "));
```

Output:

```text
admin, alice, bob
```

Another example:

```javascript
users.join("-");
```

Output:

```text
admin-alice-bob
```

---

# 13. Splitting a String Into an Array

The opposite operation is:

```javascript
split()
```

Example:

```javascript
let data = "admin,alice,bob";

let users = data.split(",");
```

Now:

```text
users
 ↓
["admin", "alice", "bob"]
```

This is useful when processing strings.

---

# 14. `slice()`

`slice()` extracts part of an array.

```javascript
let users = ["admin", "alice", "bob", "john"];

let result = users.slice(1, 3);
```

Result:

```text
["alice", "bob"]
```

The original array is not changed.

---

# 15. `splice()`

`splice()` can add, remove, or replace elements.

Example:

```javascript
let users = ["admin", "alice", "bob"];

users.splice(1, 1);
```

This removes one element starting at index 1.

Result:

```text
["admin", "bob"]
```

`splice()` is powerful, so pay attention when reading it in real JavaScript code.

---

# 16. Looping Through an Array

You can use a normal `for` loop.

```javascript
let users = ["admin", "alice", "bob"];

for (let i = 0; i < users.length; i++) {
    console.log(users[i]);
}
```

Output:

```text
admin
alice
bob
```

---

# 17. `for...of`

A simpler way:

```javascript
let users = ["admin", "alice", "bob"];

for (let user of users) {
    console.log(user);
}
```

Output:

```text
admin
alice
bob
```

This is very common in modern JavaScript.

---

# 18. `forEach()`

Another common method is:

```javascript
forEach()
```

Example:

```javascript
let users = ["admin", "alice", "bob"];

users.forEach(function(user) {
    console.log(user);
});
```

You may also see:

```javascript
users.forEach((user) => {
    console.log(user);
});
```

Both perform an operation for each array element.

---

# 19. `map()`

`map()` creates a new array by transforming each element.

Example:

```javascript
let numbers = [1, 2, 3];

let doubled = numbers.map((number) => {
    return number * 2;
});
```

Result:

```text
[2, 4, 6]
```

Think:

```text
Original
[1, 2, 3]

    ↓ map()

New
[2, 4, 6]
```

---

# 20. `filter()`

`filter()` creates a new array containing elements that satisfy a condition.

Example:

```javascript
let numbers = [1, 2, 3, 4, 5];

let result = numbers.filter((number) => {
    return number > 3;
});
```

Result:

```text
[4, 5]
```

### Security relevance

You may encounter:

```javascript
users.filter(...)
```

while reading code that filters:

- Users
- Permissions
- Products
- Requests
- API results
- Search results

---

# 21. `find()`

`find()` returns the first element that matches a condition.

Example:

```javascript
let users = [
    "alice",
    "admin",
    "bob"
];

let result = users.find((user) => {
    return user === "admin";
});
```

Result:

```text
admin
```

If nothing matches, the result is:

```text
undefined
```

---

# 22. `some()`

`some()` checks whether **at least one** element satisfies a condition.

```javascript
let users = ["alice", "admin", "bob"];

let result = users.some((user) => {
    return user === "admin";
});
```

Result:

```text
true
```

Think:

```text
Does at least one element match?
```

---

# 23. `every()`

`every()` checks whether **all** elements satisfy a condition.

Example:

```javascript
let numbers = [2, 4, 6];

let result = numbers.every((number) => {
    return number % 2 === 0;
});
```

Result:

```text
true
```

Because every number is even.

---

# 24. Array Methods You Should Know

For cybersecurity/web analysis, prioritize:

```text
length
push()
pop()
shift()
unshift()
includes()
indexOf()
join()
split()
slice()
splice()
forEach()
map()
filter()
find()
some()
every()
```

You don't need to memorize every JavaScript array method.

Your goal is to recognize these when reading application code.

---

# 25. What is an Object?

An **object** stores data using key-value pairs.

Example:

```javascript
let user = {
    username: "admin",
    age: 20,
    isAdmin: true
};
```

Think:

```text
user
 │
 ├── username → admin
 ├── age → 20
 └── isAdmin → true
```

Objects are extremely important in JavaScript.

---

# 26. Object Properties

In:

```javascript
let user = {
    username: "admin",
    age: 20
};
```

These are properties:

```text
username
age
```

And their values are:

```text
admin
20
```

---

# 27. Accessing Object Properties

There are two main ways.

## Dot notation

```javascript
console.log(user.username);
```

Output:

```text
admin
```

## Bracket notation

```javascript
console.log(user["username"]);
```

Output:

```text
admin
```

Both access the same property.

---

# 28. Dot Notation vs Bracket Notation

Dot notation:

```javascript
user.username
```

Bracket notation:

```javascript
user["username"]
```

Bracket notation is especially useful when the property name is stored in a variable.

Example:

```javascript
let key = "username";

console.log(user[key]);
```

Result:

```text
admin
```

---

# 29. Changing Object Properties

Example:

```javascript
let user = {
    username: "admin",
    age: 20
};

user.age = 21;
```

Now:

```text
age → 21
```

---

# 30. Adding a New Property

You can add a property:

```javascript
user.role = "admin";
```

Now:

```javascript
console.log(user);
```

Conceptually:

```text
{
    username: "admin",
    age: 21,
    role: "admin"
}
```

---

# 31. Deleting a Property

JavaScript provides:

```javascript
delete
```

Example:

```javascript
delete user.age;
```

The `age` property is removed.

You may encounter this while reading application code.

---

# 32. Objects Can Contain Different Data Types

Example:

```javascript
let user = {
    username: "admin",
    age: 20,
    isAdmin: true,
    password: "example"
};
```

An object can contain:

```text
String
Number
Boolean
Array
Object
Function
```

and more.

---

# 33. Nested Objects

Objects can contain other objects.

Example:

```javascript
let user = {
    username: "admin",

    profile: {
        name: "Alice",
        age: 20
    }
};
```

Access:

```javascript
user.profile.name
```

Result:

```text
Alice
```

Conceptually:

```text
user
 │
 ├── username
 │
 └── profile
      ├── name
      └── age
```

Nested objects are extremely common in API responses.

---

# 34. Arrays of Objects

This is one of the most important structures you will see.

Example:

```javascript
let users = [
    {
        username: "admin",
        role: "admin"
    },

    {
        username: "alice",
        role: "user"
    },

    {
        username: "bob",
        role: "user"
    }
];
```

This is:

```text
Array
  ↓
Multiple objects
```

You can access:

```javascript
users[0].username
```

Result:

```text
admin
```

And:

```javascript
users[1].role
```

Result:

```text
user
```

---

# 35. Why Arrays of Objects Matter in Cybersecurity

API responses frequently look conceptually like:

```javascript
[
    {
        "id": 1,
        "username": "alice",
        "role": "user"
    },

    {
        "id": 2,
        "username": "bob",
        "role": "admin"
    }
]
```

If you understand:

```text
Array
+
Object
+
Properties
```

you can understand this structure quickly.

This becomes very important when working with APIs and JSON.

---

# 36. Object Methods

An object can contain functions.

Example:

```javascript
let user = {

    username: "admin",

    greet: function() {
        console.log("Hello");
    }
};
```

Call it:

```javascript
user.greet();
```

Output:

```text
Hello
```

The function inside an object is commonly called a **method**.

---

# 37. `this` — Basic Introduction

Inside an object method, you may see:

```javascript
this
```

Example:

```javascript
let user = {

    username: "admin",

    greet: function() {
        console.log(this.username);
    }
};

user.greet();
```

Output:

```text
admin
```

Here:

```text
this
 ↓
refers to the relevant object context
```

You will learn `this` more deeply later if needed.

For now, understand what it means when reading code.

---

# 38. Object Methods You Should Know

### `Object.keys()`

Returns an array containing object property names.

```javascript
let user = {
    username: "admin",
    age: 20,
    role: "admin"
};

console.log(Object.keys(user));
```

Conceptually:

```text
["username", "age", "role"]
```

---

# 39. `Object.values()`

Returns the values.

```javascript
console.log(Object.values(user));
```

Conceptually:

```text
["admin", 20, "admin"]
```

---

# 40. `Object.entries()`

Returns key-value pairs.

```javascript
console.log(Object.entries(user));
```

Conceptually:

```text
[
    ["username", "admin"],
    ["age", 20],
    ["role", "admin"]
]
```

This is useful when you need to iterate through object properties.

---

# 41. Checking a Property

You may see:

```javascript
"user" in userObject
```

Example:

```javascript
let user = {
    username: "admin"
};

console.log("username" in user);
```

Result:

```text
true
```

This checks whether a property exists.

---

# 42. Optional Chaining `?.`

Modern JavaScript often uses:

```javascript
?.
```

Example:

```javascript
let user = {
    profile: {
        name: "Alice"
    }
};

console.log(user.profile?.name);
```

Result:

```text
Alice
```

If `profile` doesn't exist:

```javascript
user.profile?.name
```

JavaScript can safely return:

```text
undefined
```

instead of immediately throwing an error.

You may see this frequently in modern web applications.

---

# 43. Nullish Coalescing `??`

Another operator you may encounter:

```javascript
??
```

Example:

```javascript
let username = null;

let result = username ?? "Guest";
```

Result:

```text
Guest
```

Meaning roughly:

```text
If the left value is null or undefined,
use the value on the right.
```

Another example:

```javascript
let username = "admin";

let result = username ?? "Guest";
```

Result:

```text
admin
```

---

# 44. Objects and References — Basic Concept

Consider:

```javascript
let user1 = {
    name: "Alice"
};

let user2 = user1;
```

Now both variables refer to the same object.

If:

```javascript
user2.name = "Bob";
```

then:

```javascript
console.log(user1.name);
```

may output:

```text
Bob
```

This is because objects are handled by reference.

You don't need to master memory internals yet.

Just remember:

> Assigning an object to another variable does not necessarily create an independent copy.

---

# 45. Copying an Object

A common technique is:

```javascript
let user2 = { ...user1 };
```

This uses the **spread syntax**.

Example:

```javascript
let user1 = {
    name: "Alice",
    age: 20
};

let user2 = { ...user1 };
```

Now `user2` is a separate shallow copy.

You may encounter this frequently in modern JavaScript.

---

# 46. Spread Syntax with Arrays

The same syntax works with arrays.

```javascript
let users = ["alice", "bob"];

let newUsers = [...users];
```

Now:

```text
newUsers
↓
["alice", "bob"]
```

This is common in modern web applications.

---

# 47. Destructuring

You may encounter code like:

```javascript
let user = {
    username: "admin",
    role: "admin"
};

let { username, role } = user;
```

Now you can use:

```javascript
console.log(username);
console.log(role);
```

This is called **object destructuring**.

---

# 48. Array Destructuring

Example:

```javascript
let users = ["alice", "bob"];

let [first, second] = users;
```

Now:

```text
first → alice
second → bob
```

You mainly need to recognize destructuring when reading modern JavaScript.

---

# 49. JSON

**JSON** stands for:

**JavaScript Object Notation**

It is a common format for exchanging data between applications.

Example:

```json
{
    "username": "admin",
    "role": "user",
    "loggedIn": true
}
```

JSON looks similar to a JavaScript object, but there are important differences.

---

# 50. JavaScript Object vs JSON

JavaScript object:

```javascript
let user = {
    username: "admin",
    age: 20
};
```

JSON:

```json
{
    "username": "admin",
    "age": 20
}
```

Notice that JSON normally uses **double quotes around property names and string values**.

You will learn JSON more deeply in **Part 6**, together with APIs and `fetch()`.

For now, understand:

```text
JavaScript object
       ↕
JSON data
```

---

# 51. Converting Object to JSON

JavaScript provides:

```javascript
JSON.stringify()
```

Example:

```javascript
let user = {
    username: "admin",
    role: "user"
};

let jsonData = JSON.stringify(user);

console.log(jsonData);
```

Result:

```text
{"username":"admin","role":"user"}
```

This converts a JavaScript value into a JSON string.

---

# 52. Converting JSON to Object

The opposite is:

```javascript
JSON.parse()
```

Example:

```javascript
let jsonData = '{"username":"admin","role":"user"}';

let user = JSON.parse(jsonData);

console.log(user.username);
```

Output:

```text
admin
```

This is extremely important because APIs commonly send JSON.

---

# 53. Cybersecurity Importance of JSON

You will encounter JSON everywhere in modern web applications.

For example:

```json
{
    "id": 10,
    "username": "alice",
    "role": "user",
    "authenticated": true
}
```

When testing an API, you need to understand:

```text
What data is being sent?
What data is being returned?
Which fields exist?
Which values are controlled by the client?
Which values should be trusted?
```

This becomes especially important for:

- API testing
- Authentication testing
- Authorization testing
- IDOR/BOLA
- Information disclosure
- Web application testing

---

# 54. Important Security Example

Consider this response:

```json
{
    "username": "alice",
    "role": "user",
    "isAdmin": false
}
```

You might see client-side code:

```javascript
if (user.isAdmin) {
    showAdminPanel();
}
```

Remember:

```text
Showing/hiding a panel
        ≠
Real authorization
```

The server must independently verify permissions.

A security tester should understand the difference between:

```text
UI restriction
```

and:

```text
Server-side authorization
```

---

# 55. Arrays + Objects + Functions

Now combine the concepts.

```javascript
let users = [
    {
        username: "alice",
        role: "user"
    },

    {
        username: "bob",
        role: "admin"
    }
];

function findAdmin(users) {

    return users.find((user) => {
        return user.role === "admin";
    });
}

let admin = findAdmin(users);

console.log(admin);
```

Flow:

```text
users
 ↓
Array
 ↓
Objects
 ↓
find()
 ↓
Check role
 ↓
Return matching object
```

This type of code is very common.

---

# 56. Using `filter()` With Objects

Example:

```javascript
let users = [
    {
        username: "alice",
        role: "user"
    },

    {
        username: "bob",
        role: "admin"
    },

    {
        username: "charlie",
        role: "admin"
    }
];

let admins = users.filter((user) => {
    return user.role === "admin";
});
```

Result:

```text
[
    {
        username: "bob",
        role: "admin"
    },

    {
        username: "charlie",
        role: "admin"
    }
]
```

This is important when reading application logic involving roles or permissions.

Again:

> Client-side role filtering is not a security control.

---

# 57. Using `map()` With Objects

Example:

```javascript
let users = [
    { username: "alice" },
    { username: "bob" },
    { username: "charlie" }
];

let names = users.map((user) => {
    return user.username;
});
```

Result:

```text
["alice", "bob", "charlie"]
```

This pattern is extremely common when processing API responses.

---

# 58. Chaining Methods

JavaScript methods can be combined.

Example:

```javascript
let users = [
    { username: "alice", role: "user" },
    { username: "bob", role: "admin" },
    { username: "charlie", role: "admin" }
];

let admins = users
    .filter((user) => user.role === "admin")
    .map((user) => user.username);
```

Result:

```text
["bob", "charlie"]
```

Flow:

```text
Array
 ↓
filter()
 ↓
admin users
 ↓
map()
 ↓
usernames
```

When reading real JavaScript, this kind of chain can initially look confusing.

Read it **one method at a time**.

---

# 59. Reading Complex Data

Suppose you see:

```javascript
let response = {
    data: {
        users: [
            {
                id: 1,
                username: "alice"
            },

            {
                id: 2,
                username: "bob"
            }
        ]
    }
};
```

To access Bob:

```javascript
response.data.users[1].username
```

Flow:

```text
response
  ↓
data
  ↓
users
  ↓
index 1
  ↓
username
  ↓
bob
```

Learning to mentally follow this path is very useful for API analysis.

---

# 60. Security-Oriented Data Reading

When inspecting JavaScript, look for objects containing:

```text
user
username
email
role
admin
permission
token
session
auth
password
id
userId
accountId
```

For example:

```javascript
let user = {
    id: 15,
    username: "alice",
    role: "user"
};
```

Ask:

```text
What is the ID?
What is the role?
Where did this data come from?
Is the user allowed to control it?
Is the server validating it?
```

This mindset becomes important later when learning authorization vulnerabilities.

---

# 61. Important Array/Object Concepts for Pentesting

You should become comfortable reading:

```javascript
users[0]
```

```javascript
user.username
```

```javascript
user["username"]
```

```javascript
users.length
```

```javascript
users.map(...)
```

```javascript
users.filter(...)
```

```javascript
users.find(...)
```

```javascript
users.forEach(...)
```

```javascript
Object.keys(user)
```

```javascript
Object.values(user)
```

```javascript
JSON.parse(...)
```

```javascript
JSON.stringify(...)
```

---

# 62. Common Mistake — Assuming Client-Side Data Is Trusted

Consider:

```javascript
let user = {
    role: "admin"
};
```

A beginner might think:

> "The user is an admin because the object says so."

Not necessarily.

The browser is controlled by the client.

Therefore:

```text
Client-side data
       ↓
Can potentially be modified
       ↓
Should not be trusted for authorization
```

The server should determine the actual permissions.

---

# 63. Mini Practice Project — User List

Create:

```javascript
let users = [
    {
        username: "alice",
        role: "user"
    },

    {
        username: "bob",
        role: "admin"
    },

    {
        username: "charlie",
        role: "user"
    }
];
```

Now practice:

### Task 1

Print the first user.

```javascript
users[0]
```

### Task 2

Print Bob's role.

### Task 3

Find how many users exist.

### Task 4

Check whether `"admin"` exists as a role.

### Task 5

Find all admins using `filter()`.

### Task 6

Extract only usernames using `map()`.

---

# 64. Mini Practice Project — JSON

Create:

```javascript
let jsonData = `{
    "username": "alice",
    "role": "user",
    "loggedIn": true
}`;
```

Convert it:

```javascript
let user = JSON.parse(jsonData);
```

Then print:

```text
username
role
loggedIn
```

Finally convert it back:

```javascript
let newJson = JSON.stringify(user);
```

---

# 65. Mini Practice Project — Security Thinking

Consider:

```javascript
let user = {
    username: "alice",
    role: "user",
    isAdmin: false
};

if (user.isAdmin) {
    console.log("Admin panel");
}
```

Answer these questions yourself:

```text
1. Where is the role stored?
2. Where is isAdmin stored?
3. Is this data on the client?
4. Can client-side JavaScript be modified?
5. Should this alone provide authorization?
```

Correct security conclusion:

> **No. Client-side role or permission checks cannot replace server-side authorization.**

---

# 66. What You DON'T Need to Master Yet

Do not spend too much time on:

```text
Advanced prototypes
Deep object internals
WeakMap
WeakSet
Iterators
Generators
Advanced functional programming
Complex recursion
Advanced data structures
```

Those are not priorities for your current web-security path.

---

# 67. Part 3 — Cybersecurity Priority

| Topic | Priority |
|---|---|
| Arrays | ⭐⭐⭐⭐⭐ |
| Array indexes | ⭐⭐⭐⭐⭐ |
| `length` | ⭐⭐⭐⭐⭐ |
| `push()` / `pop()` | ⭐⭐⭐⭐ |
| `includes()` | ⭐⭐⭐⭐⭐ |
| `indexOf()` | ⭐⭐⭐⭐ |
| `join()` / `split()` | ⭐⭐⭐⭐ |
| `slice()` / `splice()` | ⭐⭐⭐⭐ |
| `forEach()` | ⭐⭐⭐⭐⭐ |
| `map()` | ⭐⭐⭐⭐⭐ |
| `filter()` | ⭐⭐⭐⭐⭐ |
| `find()` | ⭐⭐⭐⭐⭐ |
| `some()` / `every()` | ⭐⭐⭐⭐ |
| Objects | ⭐⭐⭐⭐⭐ |
| Object properties | ⭐⭐⭐⭐⭐ |
| Dot notation | ⭐⭐⭐⭐⭐ |
| Bracket notation | ⭐⭐⭐⭐⭐ |
| Nested objects | ⭐⭐⭐⭐⭐ |
| Arrays of objects | ⭐⭐⭐⭐⭐ |
| Object methods | ⭐⭐⭐⭐ |
| `this` | ⭐⭐⭐ |
| `Object.keys()` | ⭐⭐⭐⭐⭐ |
| `Object.values()` | ⭐⭐⭐⭐ |
| `Object.entries()` | ⭐⭐⭐⭐ |
| Optional chaining | ⭐⭐⭐⭐ |
| Nullish coalescing | ⭐⭐⭐⭐ |
| Spread syntax | ⭐⭐⭐⭐ |
| Destructuring | ⭐⭐⭐⭐ |
| JSON | ⭐⭐⭐⭐⭐ |
| `JSON.parse()` | ⭐⭐⭐⭐⭐ |
| `JSON.stringify()` | ⭐⭐⭐⭐⭐ |

---

# 68. Part 3 Completion Checklist

You should be able to explain:

- [ ] What an array is
- [ ] Array indexes
- [ ] Why arrays start at index 0
- [ ] `.length`
- [ ] `push()`
- [ ] `pop()`
- [ ] `shift()`
- [ ] `unshift()`
- [ ] `includes()`
- [ ] `indexOf()`
- [ ] `join()`
- [ ] `split()`
- [ ] `slice()`
- [ ] `splice()`
- [ ] `forEach()`
- [ ] `map()`
- [ ] `filter()`
- [ ] `find()`
- [ ] `some()`
- [ ] `every()`
- [ ] What an object is
- [ ] Object properties
- [ ] Dot notation
- [ ] Bracket notation
- [ ] Adding properties
- [ ] Changing properties
- [ ] Deleting properties
- [ ] Nested objects
- [ ] Arrays of objects
- [ ] Object methods
- [ ] Basic `this`
- [ ] `Object.keys()`
- [ ] `Object.values()`
- [ ] `Object.entries()`
- [ ] Optional chaining
- [ ] Nullish coalescing
- [ ] Spread syntax
- [ ] Destructuring
- [ ] What JSON is
- [ ] JavaScript object vs JSON
- [ ] `JSON.parse()`
- [ ] `JSON.stringify()`
- [ ] How API data can be structured
- [ ] Why client-side objects should not automatically be trusted
- [ ] How to follow data through arrays and objects

---

# 69. Final Mental Model

For cybersecurity, think of Part 3 like this:

```text
Web Application
      ↓
Data
      ↓
Arrays + Objects
      ↓
Functions process the data
      ↓
Data may come from:
      ↓
User input / API / URL / Storage / Server
      ↓
Application uses the data
```

When you see JavaScript such as:

```javascript
response.data.users[0].role
```

you should be able to mentally read it as:

```text
response
   ↓
data
   ↓
users
   ↓
first user
   ↓
role
```

And when you see:

```javascript
users
    .filter(...)
    .map(...)
```

you should understand:

```text
Users
 ↓
Filter some users
 ↓
Transform the remaining data
```

The cybersecurity mindset is:

> **Understand what data exists, where it came from, how the application processes it, and whether the client is being trusted when it shouldn't be.**