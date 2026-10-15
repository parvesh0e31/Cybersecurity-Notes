# Server-Side Request Forgery (SSRF) — Beginner Practical Guide

## 1. Learning Objectives

After studying this topic, you should be able to:

- Explain SSRF in simple terms.
    
- Understand how a server makes requests to other systems.
    
- Recognize common SSRF entry points.
    
- Inspect relevant requests using Burp Suite.
    
- Understand how to prevent SSRF vulnerabilities.
    

## 2. What Is SSRF?

**Server-Side Request Forgery (SSRF)** is a vulnerability that occurs when an application can be tricked into making server-side requests to unintended destinations.

Normally, a server might fetch a URL to generate a preview, retrieve an image, or communicate with an external API.

If the application accepts a user-controlled URL without sufficient restrictions, an attacker may influence where the server sends its request.

**Core idea:** The attacker influences a request that originates from the server, rather than directly from the attacker's browser.

## 3. How SSRF Works

Imagine a website that generates a preview of a webpage from a URL.

```
User submits a URL
        |
        v
Application receives the URL
        |
        v
Server fetches the specified resource
        |
        v
Server processes the response
        |
        v
Application returns a result
```

The security problem occurs if the server can be persuaded to access destinations that should not be reachable through this feature.

Depending on the server's network access and permissions, possible consequences include:

- Access to internal services.
    
- Exposure of sensitive responses.
    
- Requests to systems not intended to be accessible to users.
    
- In cloud environments, potential exposure of instance metadata or credentials if additional protections are missing.
    

SSRF does not automatically provide server access or remote code execution. Its impact depends on the application's behavior and the reachable services.

## 4. Common SSRF Entry Points

Look for features that cause a server to retrieve or process remote resources.

Examples include:

- URL preview generators.
    
- Image import from a URL.
    
- Webhook configuration.
    
- PDF generation from a webpage.
    
- Remote document import.
    
- URL-based screenshot services.
    
- Integrations that retrieve external API resources.
    

Example request:

```
POST /api/preview HTTP/1.1
Host: example.test
Content-Type: application/json

{
  "url": "https://public.example/"
}
```

The `url` parameter is worth examining because the server may fetch the supplied destination.

However, a URL parameter alone does not prove SSRF. You must establish that the server makes the request and that its destination can be influenced.

## 5. SSRF Types

### A. Basic SSRF

The server fetches a destination influenced by user input and returns some of the response to the user.

**Potential impact:** Information disclosure or access to unintended resources.

### B. Blind SSRF

The server makes the request, but its response is not directly returned to the user.

Evidence may instead come from controlled logs, application behavior, or a lab-provided callback mechanism.

**Potential impact:** Depends on what the server can reach and what the request causes.

### C. Internal-Service SSRF

A server may be able to reach services on a private network that are not directly accessible from the public internet.

**Potential impact:** Exposure of internal service functionality or data, depending on access controls.

### D. Cloud Metadata SSRF

Some cloud environments provide metadata services to instances.

If an application can reach a metadata service and protections are inadequate, SSRF may expose sensitive information.

**Defensive lesson:** Restrict metadata access and use the cloud provider's recommended protections. Never test against real metadata services unless explicitly authorized.

## 6. SSRF vs. Client-Side Requests

|Feature|Client-side request|Server-side request|
|---|---|---|
|Origin|User's browser|Application server|
|Network access|Browser-accessible destinations|Destinations reachable by the server|
|Main security concern|Browser-origin and user-session protections|Server network boundaries and outbound request controls|
|Example|Browser loads an image|Server fetches a URL to generate a preview|

A server may have access to resources that the user's browser cannot reach. This difference is central to SSRF.

## 7. How to Test SSRF with Burp Suite

**Use PortSwigger labs, your own local application, or a system where you have explicit authorization.**

### Step 1: Identify URL-Fetching Features

Explore the application for features that retrieve remote content.

Look for parameters such as:

- `url`
    
- `image_url`
    
- `callback_url`
    
- `webhook_url`
    
- `import_url`
    

These names are only clues; an application may use different names.

### Step 2: Capture the Normal Request

In Burp Suite:

1. Open **Proxy → HTTP history**.
    
2. Use the application's URL-fetching feature.
    
3. Find the request that submits the URL.
    
4. Inspect its method, parameters, and response.
    

### Step 3: Establish a Baseline

Use the application's normal, intended functionality.

Record:

- Which URL was submitted.
    
- Whether the server fetched the resource.
    
- Whether response content was returned.
    
- Whether the application displayed a preview or status message.
    

### Step 4: Follow the Lab Instructions

Send the request to **Repeater** if appropriate.

In the designated lab, follow its instructions to determine whether the destination can be influenced beyond the intended use. For blind SSRF, use only the lab's approved verification mechanism.

Observe the results instead of assuming that an unusual response proves SSRF.

### Step 5: Confirm the Finding

A useful finding should establish:

- The user-controlled input.
    
- Evidence of a server-originated request.
    
- Whether an unintended destination was reached.
    
- What information or action became accessible.
    
- The application's relevant network restrictions.
    

Do not probe public services, private networks, or cloud metadata endpoints without explicit authorization.

## 8. How Developers Prevent SSRF

### A. Allowlist Permitted Destinations

If the application only needs to fetch content from approved services, restrict requests to those services.

For example, a business integration may only need to contact a known API hostname.

### B. Validate URLs Carefully

Check:

- Allowed schemes, such as HTTPS where required.
    
- Hostnames and ports.
    
- Resolved IP addresses.
    
- Redirect destinations.
    
- IPv4 and IPv6 representations.
    

Simple string checks are not enough. Validation must account for how URLs are parsed and how network destinations are resolved.

### C. Control Redirects

A permitted URL might redirect to an unapproved destination.

Disable redirects when unnecessary, or validate every redirect target before following it.

### D. Restrict Outbound Network Access

Use network-level controls to prevent application servers from reaching sensitive internal systems unless necessary.

Application validation and network restrictions should complement each other.

### E. Protect Cloud Metadata

Follow the cloud provider's guidance for metadata-service access, identity permissions, and network isolation. Avoid giving application components unnecessary access to instance credentials.

### F. Use Safe Timeouts and Response Limits

Restrict request duration, response size, and resource consumption to reduce denial-of-service risks.

### G. Avoid Arbitrary URLs When Possible

If users only need to choose from a few approved resources, use server-defined identifiers rather than accepting unrestricted URLs.

## 9. Local Practice Exercise

Create a local application that fetches public webpage titles for a preview.

Your exercise:

1. Build a simple URL-preview endpoint.
    
2. Record the submitted URL.
    
3. Implement a strict allowlist for permitted destinations.
    
4. Restrict schemes and ports.
    
5. Validate DNS resolution and the destination IP.
    
6. Disable redirects or validate every redirect target.
    
7. Add timeouts and response-size limits.
    
8. Test rejection behavior using controlled local test cases.
    

Do not let the exercise make unrestricted requests to internal networks or cloud metadata services.

## 10. Lab Notebook Template

```
# SSRF Lab

## Objective
What server-side request behavior am I investigating?

## Environment
PortSwigger lab / local application

## Endpoint
Method:
Path:
URL parameter:

## Normal Behavior
What happens with an intended URL?

## Test
What behavior did I examine?

## Evidence
How did I establish that the server made the request?

## Impact
Was an unintended resource reached?

## Root Cause
Which destination restriction was missing or ineffective?

## Remediation
What should the developer change?

## Lesson Learned
What will I check next time?
```

## 11. PortSwigger Practice

Official learning material:

[https://portswigger.net/web-security/ssrf](https://portswigger.net/web-security/ssrf)

Recommended workflow:

1. Read the SSRF introduction.
    
2. Start with an apprentice-level lab.
    
3. Identify the URL-fetching feature.
    
4. Inspect the request with Burp Suite.
    
5. Follow the lab's instructions and verify the result.
    
6. Explain the root cause and remediation in your notes.
    

## 12. Quick Revision Checklist

- I can define SSRF.
    
- I understand why server-side network access matters.
    
- I can identify URL-fetching features.
    
- I understand basic and blind SSRF.
    
- I know why internal services and metadata require protection.
    
- I can inspect requests with Burp Suite.
    
- I understand allowlists, redirect validation, and outbound network controls.
    
- I have attempted an authorized lab.
    
- I can explain the vulnerability without confusing it with XSS or CSRF.
    

## What Comes Next?

**Business Logic Vulnerabilities — Beginner Practical Guide**

You will learn how applications can be exploited when their workflows, rules, or assumptions are flawed—even when the code has no obvious injection vulnerability.