# OS Command Injection — Beginner Practical Guide

## 1. What Is OS Command Injection?

OS Command Injection occurs when an application uses untrusted input to construct an operating-system command, allowing that input to change how the command is interpreted.

For example, a website might provide a feature to check whether a server is reachable. If the application builds a shell command using user input unsafely, an attacker may influence command execution.

**Main idea:** User input should be treated as data, not as executable instructions.

## 2. How It Happens

Consider this unsafe Python example:

```
import os

hostname = input("Enter hostname: ")
os.system("ping -c 1 " + hostname)
```

The application combines user input with a command and passes the resulting string to the operating system.

If the input is interpreted as shell syntax, it may change the command's behavior.

This example is intentionally unsafe. Do not expose it as a real service.

### Safer approach

```
import subprocess

hostname = "example.com"

subprocess.run(
    ["ping", "-c", "1", hostname],
    shell=False,
    check=False
)
```

This avoids shell interpretation of the command string. A real application must also validate the hostname and restrict what destinations users may request.

## 3. Common Types of Command Injection

### A. Direct command injection

The application returns the output of an injected command in the response.

### B. Blind command injection

The application does not display command output, so the tester must use other safe evidence to determine whether execution occurred.

### C. Time-based behavior

A response delay may sometimes indicate command execution, but network delays and application processing can produce false positives.

### D. Out-of-band behavior

In an authorized lab, an application may trigger an observable interaction with a controlled external service. This can help identify blind injection.

Never use external callback infrastructure against systems without authorization.

## 4. How to Test in PortSwigger Labs

1. Open an OS Command Injection lab.
    
2. Use Burp Suite to intercept the request.
    
3. Identify parameters that might be used by a system command.
    
4. Establish the normal response using ordinary input.
    
5. Follow the lab's harmless testing instructions.
    
6. Compare the response or other authorized evidence.
    
7. Determine the root cause and appropriate fix.
    

A parameter containing a hostname or filename is only a clue. It does not prove command injection.

## 5. Potential Impact

Depending on the application's permissions, successful exploitation may allow an attacker to:

- Read files accessible to the application.
    
- Execute operating-system commands.
    
- Access environment variables or credentials.
    
- Interact with internal services.
    
- Disrupt application availability.
    

Command execution does not automatically mean administrator or root access. The impact depends on the privileges of the affected process and the surrounding environment.

## 6. Prevention

- Avoid shell commands when a library or direct API can perform the task.
    
- Use argument lists rather than concatenating command strings.
    
- Disable shell interpretation when it is unnecessary.
    
- Validate input against an allowlist.
    
- Apply least privilege.
    
- Restrict network access from application servers.
    
- Log suspicious behavior without logging secrets.
    

**Important:** Escaping characters alone is not a reliable substitute for safe command construction.

## 7. Common Mistakes

- Assuming every parameter containing a hostname is vulnerable.
    
- Confusing a slow response with proof of command execution.
    
- Assuming command execution grants root access.
    
- Testing against systems without permission.
    
- Relying on input filtering while still passing input into an unsafe shell command.
    

## 8. PortSwigger Practice

Official topic and labs:

[https://portswigger.net/web-security/os-command-injection](https://portswigger.net/web-security/os-command-injection)

Complete apprentice-level labs first, then progress to practitioner-level labs.

For each lab, record the affected parameter, evidence, impact, root cause, and fix.

## 9. Quick Revision

- Command injection targets operating-system command execution.
    
- Unsafe command construction creates the vulnerability.
    
- Blind injection may not display command output.
    
- Safe APIs, argument lists, validation, and least privilege reduce risk.
    

## 10. Completion Checklist

- I can explain OS Command Injection.
    
- I understand why shell command concatenation is dangerous.
    
- I can investigate a suspected issue in an authorized lab.
    
- I can distinguish direct and blind injection.
    
- I can explain safe command construction.
    

## What Comes Next?

**OAuth 2.0 and OpenID Connect Security — Beginner Practical Guide**