# Injection Vulnerabilities — Beyond SQL Injection

## 1. What Is Injection?

Injection occurs when an application treats untrusted user input as instructions instead of ordinary data.

For example, an application accepts a filename or search query and places it into a command or expression without proper handling.

**Core idea:** The attacker influences how the application interprets input.

Common types include:

- OS Command Injection
- Server-Side Template Injection (SSTI)
- LDAP Injection
- XML Injection
- Expression Language Injection
- SQL Injection (covered separately)

## 2. OS Command Injection

### What is it?

OS Command Injection occurs when an application constructs an operating-system command using untrusted input.

For example, imagine a website that checks whether a server is reachable.

Unsafe conceptual code:

```python
import os

host = input("Enter hostname: ")
os.system("ping -c 1 " + host)
```

The application combines user input with a shell command. If the input is interpreted as shell syntax, the user may influence additional command execution.

### Why is it dangerous?

Depending on the application's privileges, successful exploitation might allow an attacker to:

- Read accessible files.
- Execute commands as the application's operating-system user.
- Access environment variables or secrets.
- Interact with other systems the server can reach.

### How to test safely

In PortSwigger labs or your own local test environment:

1. Identify a feature that appears to execute a system command.
2. Submit normal input and observe the response.
3. Use harmless test inputs to determine whether input affects command execution.
4. Compare the results with normal behavior.
5. Document the evidence and possible impact.

Do not run destructive commands or test systems without permission.

### Prevention

- Avoid invoking a shell when a programming-language API can perform the required task.
- Use safe subprocess APIs with argument lists.
- Validate input against an allowlist of acceptable values.
- Apply least privilege to the application process.
- Do not rely on filtering a few shell characters as the only defense.

Safer conceptual Python example:

```python
import subprocess

subprocess.run(
    ["ping", "-c", "1", "example.com"],
    shell=False,
    check=False
)
```

In a real application, validate the hostname and use the approved input rather than hardcoding it.

## 3. Server-Side Template Injection (SSTI)

SSTI occurs when user-controlled input is interpreted as template code by a server-side template engine.

For example, an application might use a template engine to generate emails or web pages.

Unsafe conceptual pattern:

```python
template = "Hello " + user_input
```

If the resulting string is subsequently compiled or evaluated as a template, user input may be interpreted as template instructions.

**Important:** Simple string concatenation alone is not necessarily SSTI. The risk arises when untrusted data becomes part of a template that is interpreted by the engine.

Potential impact depends on the engine and configuration. It can range from unintended data exposure to server-side code execution.

### How to test safely

1. Find a feature that displays customized text.
2. Use a PortSwigger SSTI lab or a local application.
3. Submit harmless template expressions supported by the training environment.
4. Check whether the server evaluates the expression or displays it literally.
5. Determine the engine and impact only within the authorized environment.

### Prevention

- Keep templates separate from user-provided data.
- Pass untrusted values as template variables.
- Avoid dynamically compiling templates from user input.
- Use a maintained template engine and a restricted execution environment.
- Apply least privilege and limit access to sensitive resources.

## 4. LDAP Injection

LDAP is a protocol used to query directory services, such as directories containing users and groups.

LDAP injection can occur when untrusted input changes the meaning of an LDAP query.

Potential impact includes authentication bypass or unauthorized directory searches, depending on the application's query and controls.

### Prevention

- Use safe LDAP query APIs and parameterization where supported.
- Escape input according to the correct LDAP context.
- Apply authorization checks independently of query filtering.
- Restrict the directory account's permissions.

## 5. XML Injection

XML injection occurs when untrusted input changes the structure or meaning of an XML document.

For example, an application may construct an XML message by directly concatenating user input into XML markup.

Potential consequences include altered application data or unexpected processing behavior. XXE is a related but distinct vulnerability covered in the next note.

### Prevention

- Use an XML library to build documents safely.
- Avoid constructing XML through raw string concatenation.
- Validate data according to the application's requirements.
- Configure XML parsers securely.

## 6. How to Investigate an Injection Finding

For every suspected injection vulnerability, record:

1. **Input point:** Where can the user supply data?
2. **Interpreter:** Which component processes the data?
3. **Evidence:** Does the input change execution or interpretation?
4. **Impact:** What can the affected process access?
5. **Root cause:** Why is user input interpreted as instructions?
6. **Fix:** How can the application preserve the boundary between data and code?

## 7. PortSwigger Practice

Official learning materials:

- [OS Command Injection](https://portswigger.net/web-security/os-command-injection)
- [Server-Side Template Injection](https://portswigger.net/web-security/server-side-template-injection)
- [SQL Injection](https://portswigger.net/web-security/sql-injection)

Start with apprentice-level labs, then progress to practitioner-level labs.

## 8. Quick Revision

- Injection occurs when untrusted input changes how an interpreter processes instructions.
- OS command injection targets operating-system command execution.
- SSTI targets server-side template processing.
- LDAP injection targets directory queries.
- XML injection targets XML structure or interpretation.
- Safe APIs, context-appropriate handling, and least privilege help prevent these vulnerabilities.

## 9. Completion Checklist

- [ ] I can explain injection in simple terms.
- [ ] I understand the difference between command injection and SSTI.
- [ ] I can identify input points in an authorized test application.
- [ ] I understand why input validation alone may not be sufficient.
- [ ] I can explain appropriate remediation.

## What Comes Next?

**Server-Side Template Injection (SSTI) — Beginner Practical Guide**

The next note explores template evaluation, safe testing, impact assessment, and remediation in greater depth.