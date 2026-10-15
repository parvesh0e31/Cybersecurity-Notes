# XML External Entity (XXE) Injection — Beginner Practical Guide

## 1. What Is XML?

XML stands for **Extensible Markup Language**. It represents structured data using elements and attributes.

Example:

```
<?xml version="1.0"?>
<user>
    <name>Alex</name>
    <role>student</role>
</user>
```

Applications may use XML for data exchange, document processing, integrations, and APIs.

An XML parser reads the document and interprets its structure.

## 2. What Is XXE?

XML External Entity (XXE) injection occurs when an application processes attacker-controlled XML using a parser that permits unsafe external entity resolution.

An external entity can instruct an XML parser to retrieve content from an external resource. Depending on the parser and its configuration, this can expose files or trigger server-side network requests.

**Simple mental model:** An application accepts XML, and its parser is allowed to follow external references that should not be trusted.

## 3. What Is an XML Entity?

An entity is a named reference that can represent content inside XML.

For example:

```
<?xml version="1.0"?>
<!DOCTYPE message [
    <!ENTITY greeting "Hello">
]>
<message>&greeting;</message>
```

The internal entity `greeting` represents the text `Hello`.

An **external entity** refers to content outside the XML document. If a parser resolves a dangerous external reference, the application may process content it was never supposed to access.

The example above uses an internal entity only; it does not demonstrate an external file read.

## 4. Why XXE Happens

Common causes include:

- External entity processing is enabled unnecessarily.
    
- XML parser settings are insecure.
    
- User-controlled XML is accepted without safe parser configuration.
    
- A document-processing feature uses an unsafe XML library.
    
- Developers assume XML input is trustworthy because it follows a standard format.
    

XXE is not automatically present whenever an application accepts XML. Parser configuration and the application's processing behavior are important.

## 5. Potential Impact

Depending on the parser, operating environment, and application permissions, XXE may lead to:

### A. Local File Disclosure

The parser may be able to read files that the application process is permitted to access.

### B. Server-Side Request Forgery (SSRF)

The parser may make requests to other resources reachable from the server.

### C. Information Disclosure

Error messages or processed output may reveal sensitive content.

### D. Denial of Service

Certain XML entity-expansion patterns can consume excessive resources when parser protections are inadequate.

The actual impact must be demonstrated in an authorized environment; it should not be assumed from the presence of XML alone.

## 6. How to Identify Potential XXE

### Step 1: Find XML processing features

Look for features such as:

- XML-based APIs
    
- Document imports
    
- SVG uploads
    
- SOAP services
    
- Office-document processing
    
- Integrations that accept XML
    

Some formats, including certain document types, may contain XML internally.

### Step 2: Inspect requests

Using Burp Suite against an authorized application, inspect requests for:

- XML content types
    
- XML request bodies
    
- File-import functionality
    
- Responses containing parser errors
    

A request might use:

```
Content-Type: application/xml
```

This is an indicator of XML data, not proof of XXE.

### Step 3: Establish baseline behavior

Submit a valid, harmless XML document in the authorized lab. Record the normal response.

### Step 4: Test parser behavior

Use the exact benign tests provided by the PortSwigger lab to determine whether external entities are processed.

Avoid testing file disclosure or server-side network access against real systems without explicit authorization.

### Step 5: Record the evidence

Document:

- The XML input point.
    
- The parser behavior.
    
- The evidence of unsafe external entity processing.
    
- The demonstrated impact.
    
- The appropriate fix.
    

## 7. Prevention

### Disable unnecessary external entities

Configure XML parsers to disable external general entities, external parameter entities, and external DTD loading where these features are not required.

### Use secure parser settings

Follow the security recommendations for the exact parser and framework being used. Secure defaults vary between libraries and versions.

### Validate input appropriately

Validate the structure and size of XML documents against the application's requirements. Input validation is helpful, but it does not replace secure parser configuration.

### Limit application permissions

The application should not be able to read unrelated sensitive files or access unnecessary internal services.

### Restrict network access

Use network controls to prevent application components from making unauthorized requests to internal or sensitive destinations.

### Keep dependencies updated

Use maintained XML libraries and follow their security advisories.

## 8. XXE vs. SSRF

|XXE|SSRF|
|---|---|
|Often begins with unsafe XML external entity processing|Occurs when a server can be induced to make unintended requests|
|Depends on XML parser behavior|Can arise from many features, including URL-fetching functions|
|May cause file disclosure or server-side requests|Commonly involves access to unintended network resources|
|Can be a route to SSRF|Does not require XML|

XXE can sometimes lead to SSRF, but the terms are not interchangeable.

## 9. Practical PortSwigger Workflow

Use the official XXE labs:

[XML External Entity (XXE) Injection](https://portswigger.net/web-security/xxe)

Suggested workflow:

1. Read the introductory material.
    
2. Start with an apprentice-level lab.
    
3. Open the application through Burp Suite.
    
4. Identify the XML-processing request.
    
5. Follow the lab's intended testing steps.
    
6. Compare the request and response before and after the change.
    
7. Read the explanation and record the root cause.
    
8. Attempt another lab without viewing the solution first.
    

Do not apply lab payloads to third-party systems without permission.

## 10. Common Mistakes

- Assuming every XML endpoint is vulnerable.
    
- Confusing XXE with SQL injection.
    
- Assuming all XML parsers resolve external entities by default.
    
- Treating an error message alone as proof of file disclosure.
    
- Forgetting that parser configuration differs across libraries.
    
- Fixing input validation but leaving unsafe external entity processing enabled.
    

## 11. Quick Revision

- XML represents structured data.
    
- XML parsers interpret XML documents.
    
- External entities can reference content outside the document.
    
- XXE occurs when unsafe parser behavior allows untrusted XML to trigger dangerous external entity processing.
    
- Possible impact includes file disclosure, SSRF, and resource exhaustion.
    
- Secure parser configuration is the primary defense.
    

## 12. Completion Checklist

- I can read and explain a basic XML document.
    
- I understand internal versus external entities.
    
- I can explain how XXE occurs.
    
- I can identify XML-processing features in authorized testing.
    
- I understand the relationship between XXE and SSRF.
    
- I can explain how developers disable unsafe external entity processing.
    

## What Comes Next?

**OS Command Injection — Beginner Practical Guide**

The next note explores how untrusted input can influence operating-system commands, how to identify the risk in authorized labs, and how developers prevent it.