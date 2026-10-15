# Path Traversal — Beginner Practical Guide

## 1. Learning Objectives

After studying this topic, you should be able to:

- Explain path traversal in simple terms.
    
- Understand how web applications access files.
    
- Recognize unsafe file-path handling.
    
- Inspect relevant HTTP requests using Burp Suite.
    
- Understand how to prevent path traversal vulnerabilities.
    

## 2. What Is Path Traversal?

Path traversal is a vulnerability that occurs when an application allows user-controlled input to influence a file path without properly restricting access.

Imagine an application that displays a product image using a filename supplied by the user.

```
filename = request.args.get("file")
path = "/var/www/images/" + filename
```

If the application does not validate the resulting path, a user might be able to access files outside the intended image directory.

**Core idea:** The application intends to provide access to specific files, but unsafe path handling may allow access to other files.

Path traversal is also called **directory traversal**.

## 3. Understand File Paths

A file path identifies a file or directory in a filesystem.

Examples:

Linux:

```
/home/student/notes.txt
/etc/hosts
/var/www/images/photo.jpg
```

macOS:

```
/Users/student/Documents/notes.txt
```

Windows:

```
C:\Users\Student\Documents\notes.txt
```

### What does `..` mean?

In a path, `..` normally represents the parent directory.

For example:

```
/home/student/Documents/..
```

Resolves to the parent directory:

```
/home/student
```

Repeated parent-directory references can move upward through a directory structure. Applications must ensure that user-controlled paths cannot escape their intended directory.

## 4. How a Vulnerable Application Works

Consider a file-viewing endpoint:

```
GET /download?file=report.pdf HTTP/1.1
Host: example.test
```

The intended behavior is:

1. Read the `file` parameter.
    
2. Locate the requested file.
    
3. Return its contents.
    

The problem occurs when the application treats user input as a trustworthy filesystem path.

```
User input
    |
    v
Application builds a file path
    |
    v
Filesystem accesses the path
    |
    v
File contents returned
```

If the application fails to constrain the resolved path, unintended files may become accessible.

**Important:** Hiding filenames in the interface does not provide security. The server must enforce file-access restrictions.

## 5. Common Path Traversal Weaknesses

### A. Unvalidated User Input

The application accepts a path or filename without checking whether it belongs to an approved directory.

**Risk:** Unauthorized file access.

### B. Unsafe String Concatenation

The application combines a trusted directory with an untrusted filename.

```
path = "/app/uploads/" + user_input
```

String concatenation alone does not ensure that the final path stays within the intended directory.

### C. Incorrect Filtering

An application might remove certain suspicious characters or strings but fail to validate the final resolved path.

**Risk:** Filtering rules may not account for all filesystem behaviors, encodings, or path representations.

**Defensive principle:** Validate the canonical resolved path against an approved directory rather than relying only on a blacklist.

### D. Excessive File Permissions

Even if a traversal weakness exists, the impact depends on which files the application process can read.

**Defensive measures:**

- Run the application with least privilege.
    
- Restrict filesystem permissions.
    
- Keep secrets outside directories that serve user requests.
    
- Avoid storing application credentials in publicly accessible locations.
    

### E. Authorization Failures

A file may have a valid path but still belong to another user.

**Risk:** Private documents or account data may be exposed.

**Defensive principle:** Correct path validation and correct authorization are separate requirements. Both are necessary.

## 6. Path Traversal vs. Related Vulnerabilities

|Vulnerability|Main problem|
|---|---|
|Path traversal|Accessing files outside the intended directory|
|Local File Inclusion (LFI)|An application includes a local file, potentially interpreting its contents|
|Remote File Inclusion (RFI)|An application includes a remote resource as code or content, where supported|
|IDOR|Accessing another user's resource by manipulating an object reference|
|File upload vulnerability|Unsafe handling of uploaded files|

These vulnerabilities can overlap, but they are not interchangeable.

## 7. Practical Testing with Burp Suite

**Use PortSwigger labs, your own local application, or another explicitly authorized test environment.**

### Step 1: Identify File-Related Functionality

Look for features such as:

- Downloading documents
    
- Viewing images
    
- Opening reports
    
- Displaying attachments
    
- Retrieving files through a query parameter
    

### Step 2: Inspect the HTTP Request

Open **Burp Suite → Proxy → HTTP history**.

Look for requests containing file-related parameters, such as:

```
GET /download?file=report.pdf HTTP/1.1
Host: example.test
```

Observe:

- The endpoint
    
- The HTTP method
    
- The parameter containing the filename or path
    
- The response status
    
- Whether the response contains file content
    

### Step 3: Establish Normal Behavior

Request a file that the application is intended to serve.

Record the response and confirm what a successful request looks like.

### Step 4: Follow the Lab Instructions

Send the request to **Repeater** if needed.

In the designated lab, follow the exercise instructions to test whether path validation prevents access outside the permitted directory. Observe whether the server rejects the request or returns unexpected file content.

Do not test traversal strings against public systems without explicit authorization.

### Step 5: Verify the Impact

A meaningful finding should establish:

- Which input controls the path
    
- Which restriction is missing or ineffective
    
- Whether an unintended file is actually accessible
    
- What information or capability is exposed
    

An unusual response alone is not sufficient proof of a vulnerability.

## 8. How Developers Prevent Path Traversal

### A. Use an Allowlist

If users should select a report, accept a report identifier rather than an arbitrary filesystem path.

```
REPORTS = {
    "annual": "/app/reports/annual.pdf",
    "summary": "/app/reports/summary.pdf",
}

def get_report(report_id):
    return REPORTS.get(report_id)
```

This example demonstrates the principle: users choose from approved identifiers instead of supplying arbitrary paths. In a real application, file access must also include authorization checks.

### B. Resolve and Constrain Paths

When dynamic paths are necessary:

1. Resolve the intended base directory.
    
2. Resolve the requested path.
    
3. Confirm that the resolved path remains within the approved base directory.
    
4. Reject paths that escape the permitted location.
    
5. Apply authorization before returning the file.
    

Be careful with symbolic links and filesystem race conditions; simple string-prefix comparisons are not sufficient.

### C. Apply Least Privilege

The web application should only have filesystem permissions it genuinely needs.

### D. Keep Sensitive Files Separate

Do not place passwords, secret keys, configuration files, or private user documents in directories intended for public access.

### E. Enforce Authorization

Check that the current user has permission to access the requested file, even when its path is valid.

## 9. Local Practice Exercise

Create a small directory structure:

```
file-lab/
├── app.py
├── public/
│   └── welcome.txt
└── private/
    └── sample-secret.txt
```

Your exercise:

1. Build a small local application that serves `welcome.txt`.
    
2. Understand how the application receives the requested filename.
    
3. Identify why directly combining a base directory and user input is unsafe.
    
4. Implement a safe file-selection approach.
    
5. Confirm that the application cannot serve files outside its permitted directory.
    
6. Record your findings.
    

Use only dummy data. Never put real credentials or sensitive information into this exercise.

## 10. Lab Notebook Template

```
# Path Traversal Lab

## Objective
What file-access behavior am I testing?

## Environment
PortSwigger lab / local application

## Endpoint
Method:
Path:
File parameter:

## Normal Behavior
What happens with an approved filename?

## Test
What input behavior did I investigate?

## Observation
What response did the server return?

## Impact
Was unintended file access demonstrated?

## Root Cause
Why did the application allow or prevent it?

## Remediation
How should the developer fix it?

## Lesson Learned
What will I check next time?
```

## 11. PortSwigger Practice

Official learning material and labs:

[https://portswigger.net/web-security/file-path-traversal](https://portswigger.net/web-security/file-path-traversal)

Recommended workflow:

1. Read the introduction.
    
2. Attempt a beginner lab.
    
3. Inspect the request and response in Burp Suite.
    
4. Explain the root cause in your own words.
    
5. Review the solution only after attempting the lab.
    
6. Write down the remediation.
    

## 12. Quick Revision Checklist

- I understand `..` and parent directories.
    
- I can identify file-related parameters in HTTP requests.
    
- I understand why string concatenation is unsafe.
    
- I know why blacklists alone are unreliable.
    
- I understand canonical path validation.
    
- I can distinguish path traversal from IDOR and LFI.
    
- I understand filesystem permissions and authorization.
    
- I have attempted an authorized lab.
    
- I can explain at least one effective defense.
    

## What Comes Next?

**Cross-Site Request Forgery (CSRF) — Beginner Practical Guide**

You will learn how a malicious website can attempt to trigger unwanted actions using another user's authenticated browser, why cookies matter, and how applications use CSRF tokens and other defenses.