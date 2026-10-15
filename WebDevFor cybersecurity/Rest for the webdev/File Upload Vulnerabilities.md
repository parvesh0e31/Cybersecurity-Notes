# File Upload Vulnerabilities — Beginner Practical Guide

## 1. Learning Objectives

After studying this topic, you should be able to:

- Understand how file uploads work.
    
- Identify common file-upload security weaknesses.
    
- Inspect upload requests using Burp Suite.
    
- Test upload functionality in authorized labs.
    
- Understand how developers can secure file uploads.
    

## 2. What Is a File Upload Vulnerability?

A file upload vulnerability occurs when a web application handles uploaded files insecurely.

For example, an application allows users to upload a profile picture. If the server trusts the uploaded file without properly checking it, an attacker may upload a file that causes unexpected behavior.

**Security principle:** Never trust a file simply because the browser says it is safe.

## 3. How File Uploads Work

A typical upload process:

1. The user selects a file.
    
2. The browser sends the file in an HTTP request.
    
3. The server checks the request and file.
    
4. The server stores or processes the file.
    
5. The application returns a success or failure response.
    

Example HTTP request structure:

```
POST /upload HTTP/1.1
Host: example.com
Content-Type: multipart/form-data; boundary=----Boundary

------Boundary
Content-Disposition: form-data; name="file"; filename="photo.jpg"
Content-Type: image/jpeg

[file contents]
------Boundary--
```

Important parts:

- `POST`: sends the upload request.
    
- `multipart/form-data`: commonly used to transmit files.
    
- `filename`: the name supplied for the file.
    
- `Content-Type`: the declared media type.
    
- File contents: the actual uploaded data.
    

**Important:** The filename and `Content-Type` are supplied by the client and cannot, by themselves, prove that a file is safe.

## 4. Common File Upload Vulnerabilities

### A. Weak Extension Validation

An application may check only the filename extension.

For example, it might allow `.jpg` files but fail to verify the file's actual contents.

**Risk:** A filename alone is not reliable evidence of file type.

**Defensive measure:** Use a strict allowlist of permitted extensions and validate the actual file format.

### B. Trusting the Client-Supplied MIME Type

The browser may declare a file as:

```
Content-Type: image/jpeg
```

But that declaration does not guarantee the file contains a valid JPEG image.

**Defensive measure:** Check the file signature and parse the file using appropriate, secure libraries. No single check is sufficient for every file type.

### C. Dangerous File Storage

An application might store uploaded files in a directory where the web server can execute them.

**Risk:** Depending on the server configuration and file type, this could lead to server-side code execution.

**Defensive measures:**

- Store uploads outside the webroot where practical.
    
- Disable execution in upload directories.
    
- Use generated server-side filenames.
    
- Serve uploaded files through a controlled download handler.
    

### D. Unsafe Filenames and Path Handling

Applications that directly use user-supplied filenames may encounter path-handling problems.

**Risk:** Poor handling can cause files to be stored in unintended locations or overwrite other files.

**Defensive measures:**

- Generate random or unique filenames on the server.
    
- Do not trust client-supplied paths.
    
- Normalize and validate paths.
    
- Prevent overwriting existing files.
    

### E. Stored Cross-Site Scripting (XSS)

Uploaded files can contain active content, such as HTML or SVG, depending on what the application accepts and how it serves the file.

**Risk:** If a browser interprets uploaded content as active content in the application's security origin, it may execute unwanted scripts.

**Defensive measures:**

- Allow only necessary file types.
    
- Serve user uploads from a separate origin when appropriate.
    
- Set suitable `Content-Type` and `Content-Disposition` headers.
    
- Apply appropriate browser security policies.
    

### F. Missing Size Limits

An application may accept extremely large files or too many uploads.

**Risk:** Excessive storage use, resource exhaustion, or denial of service.

**Defensive measures:** Set file-size limits, request limits, quotas, and rate limits.

### G. Missing Access Control

A user may be able to access, replace, or delete files belonging to another user.

**Risk:** Unauthorized data access or modification.

**Defensive measures:** Check authorization on the server for every upload, replacement, deletion, and private-file download.

### H. Unsafe File Processing

Uploaded documents and images may be processed by parsers, converters, preview generators, or other libraries.

**Risk:** Vulnerabilities in processing software may expose the application to attacks.

**Defensive measures:** Keep processing libraries updated, isolate processing where practical, and use resource limits.

## 5. The Secure Upload Model

A secure file-upload process should follow this general flow:

```
User selects a file
        |
        v
Server checks authentication
        |
        v
Server checks authorization
        |
        v
Validate size and allowed file type
        |
        v
Parse/inspect file safely
        |
        v
Generate a server-side filename
        |
        v
Store in a controlled location
        |
        v
Serve through an authorized handler
```

Each step addresses a different risk. For example, validating an image's format does not prove that the current user is authorized to upload it to a particular account.

## 6. Practical Testing with Burp Suite

**Practice only on PortSwigger Academy labs, your own applications, or systems where you have explicit authorization.**

### Step 1: Find an Upload Feature

Look for functionality such as:

- Profile-picture uploads
    
- Document submissions
    
- Support-ticket attachments
    
- Resume uploads
    
- Image or media uploads
    

### Step 2: Establish a Baseline

Upload an ordinary, harmless file of an allowed type.

Record:

- The HTTP method and endpoint
    
- Request content type
    
- File field name
    
- Server response and status code
    
- Whether the application displays the uploaded file
    
- Where and how the file can be accessed
    

### Step 3: Inspect the Request

In Burp Suite:

1. Open **Proxy → HTTP history**.
    
2. Find the upload request.
    
3. Inspect the request headers and multipart body.
    
4. Send the request to **Repeater** if you need to examine it again in your authorized lab.
    

### Step 4: Test Validation Behavior

Follow the instructions for the specific lab. Use harmless test files and change one property at a time.

Observe whether the application correctly handles:

- Unsupported file types
    
- Invalid file contents
    
- Files exceeding the permitted size
    
- Duplicate filenames
    
- Unauthorized upload or download attempts
    

Record what the server actually does rather than assuming that an error message proves the file is secure.

### Step 5: Examine How Files Are Served

If the lab permits it, check:

- Whether the file is publicly accessible
    
- Whether private files require authorization
    
- Whether the server returns an appropriate content type
    
- Whether uploaded content is downloaded or rendered in the browser
    

A file being accepted does not automatically mean a vulnerability exists. The impact depends on how it is stored, processed, and accessed.

## 7. PortSwigger Web Security Academy

Start with the official learning material:

**File Upload Vulnerabilities:**  
[https://portswigger.net/web-security/file-upload](https://portswigger.net/web-security/file-upload)

Recommended workflow:

1. Read the introduction.
    
2. Understand the root cause of each vulnerability.
    
3. Attempt the beginner lab.
    
4. Use Burp Suite to observe the request and response.
    
5. Read the solution only after making a genuine attempt.
    
6. Write down the weakness, impact, and defense.
    

## 8. How to Write a Lab Note

Use this template for every lab:

```
# File Upload Lab

## Objective
What behavior am I investigating?

## Environment
PortSwigger lab / local application

## Upload Endpoint
Method:
Path:

## Normal Behavior
What happens with an allowed file?

## Test Performed
What single property did I change?

## Observation
What did the server accept or reject?

## Security Impact
What could an attacker achieve in this scenario?

## Root Cause
Which validation, storage, processing, or authorization
control was missing or ineffective?

## Remediation
What should the developer change?

## Lesson Learned
What will I check in future applications?
```

## 9. Common Mistakes

- Trusting the filename extension alone.
    
- Assuming the browser's MIME type is trustworthy.
    
- Believing that client-side validation is enough.
    
- Assuming every accepted file represents a vulnerability.
    
- Ignoring authorization on file downloads.
    
- Testing on real websites without permission.
    
- Reporting a vulnerability without demonstrating its actual impact in the authorized environment.
    

## 10. Quick Revision

|Concept|Remember|
|---|---|
|Extension validation|Check against a strict allowlist|
|MIME type|Client-supplied and potentially misleading|
|File signature|Useful evidence of file format, not proof of safety|
|Storage|Prefer a controlled location outside the webroot|
|Filename|Generate it on the server|
|File size|Enforce limits|
|File access|Apply authorization checks|
|Active content|Prevent unsafe browser interpretation|
|File processing|Use secure, updated libraries|
|Testing|Use authorized labs and controlled files|

## 11. Final Checklist

- I understand the HTTP file-upload request.
    
- I can locate an upload request in Burp Suite.
    
- I understand extension and MIME-type validation.
    
- I can explain unsafe storage and filename handling.
    
- I understand stored XSS risks from uploaded content.
    
- I can explain size limits and access-control checks.
    
- I have attempted at least one authorized practice lab.
    
- I have recorded the root cause and remediation.
    

## What Comes Next?

**Path Traversal — Beginner Practical Guide**

You will learn how applications handle file paths, why unsafe path construction can expose unintended files, how to recognize the issue in authorized labs, and how developers prevent it.