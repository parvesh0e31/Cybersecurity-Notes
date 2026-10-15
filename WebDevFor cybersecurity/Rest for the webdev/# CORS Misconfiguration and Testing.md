# CORS Misconfiguration and Testing

## 1. What Is CORS?

CORS stands for **Cross-Origin Resource Sharing**.

Browsers use the same-origin policy to restrict how a webpage can read resources from another origin.

An origin consists of:

- Scheme — such as `https`
    
- Hostname — such as `example.com`
    
- Port — such as `443`
    

These are different origins:

```
https://example.com
https://api.example.com
http://example.com
```

CORS allows a server to specify which origins may read certain cross-origin responses through browser JavaScript.

**Important:** CORS is a browser security mechanism, not a replacement for server-side authentication or authorization.

## 2. How CORS Works

Suppose a frontend at:

```
https://app.example.test
```

requests information from:

```
https://api.example.test
```

The browser sends an HTTP request. The server may return a header such as:

```
Access-Control-Allow-Origin: https://app.example.test
```

This tells the browser that JavaScript running at that origin may read the response, subject to the applicable CORS rules.

The header does not, by itself, prove that the user is authenticated or authorized.

## 3. Important CORS Headers

|Header|Purpose|
|---|---|
|`Origin`|Identifies the requesting origin|
|`Access-Control-Allow-Origin`|Specifies an allowed origin|
|`Access-Control-Allow-Credentials`|Indicates whether credentialed browser requests may expose responses|
|`Access-Control-Allow-Methods`|Lists permitted methods for applicable cross-origin requests|
|`Access-Control-Allow-Headers`|Lists request headers permitted for applicable requests|
|`Access-Control-Expose-Headers`|Specifies response headers JavaScript may read|

Some cross-origin requests trigger a **preflight request**, which typically uses the `OPTIONS` method.

A preflight request asks whether a cross-origin request with the proposed method and headers is permitted.

## 4. What Is a CORS Misconfiguration?

A misconfiguration occurs when the server's CORS policy allows origins or credentials more broadly than intended.

Examples include:

- Reflecting arbitrary origins without proper validation.
    
- Allowing untrusted origins to read sensitive responses.
    
- Trusting origins based on unsafe suffix or substring checks.
    
- Allowing credentialed access from an unintended origin.
    

The impact depends on the response data, browser behavior, and whether the attacker can obtain a response using the victim's credentials.

## 5. Wildcard Origins

Example response:

```
Access-Control-Allow-Origin: *
```

This permits browser JavaScript from any origin to read responses that qualify under the CORS policy.

However, the wildcard cannot be combined with `Access-Control-Allow-Credentials: true` for credentialed browser access under standard CORS rules.

A wildcard is not automatically a vulnerability. Public, non-sensitive resources may legitimately allow access from any origin.

## 6. Credentialed CORS Requests

A server may return:

```
Access-Control-Allow-Origin: https://trusted.example
Access-Control-Allow-Credentials: true
```

This allows qualifying browser requests from the specified origin to expose responses when credentials are included and the remaining browser and server conditions are satisfied.

The key question is whether the origin is genuinely trusted.

If a sensitive authenticated response is readable by an attacker-controlled origin, the configuration may create a security vulnerability.

## 7. How to Test CORS with Burp Suite

Use an authorized training lab.

1. Capture a request to an API or sensitive endpoint.
    
2. Review the response's CORS headers.
    
3. Inspect the request's `Origin` header.
    
4. In Repeater, compare behavior using origins specified by the lab's instructions.
    
5. Check whether the server reflects an origin or permits an unintended one.
    
6. Determine whether credentials are involved.
    
7. Verify whether sensitive data can actually be read in the browser.
    
8. Document the evidence and appropriate fix.
    

**Important:** Changing the `Origin` header in Burp and receiving a response does not by itself prove CORS exploitation. CORS is enforced by browsers, so the impact depends on the headers and browser behavior.

Do not use real users' sessions or test unauthorized websites.

## 8. Prevention

- Allowlist specific trusted origins.
    
- Compare complete origins rather than using loose substring checks.
    
- Avoid reflecting arbitrary `Origin` values.
    
- Allow credentialed requests only from trusted origins.
    
- Return only necessary sensitive information.
    
- Keep authentication and authorization checks on the server.
    
- Review CORS rules whenever new frontend domains are added.
    

CORS is not a substitute for CSRF protection. Credentialed cross-origin requests and cross-site request forgery are related but distinct security concerns.

## 9. Common Mistakes

- Assuming every `Access-Control-Allow-Origin: *` response is vulnerable.
    
- Treating a response visible in Burp as proof that browser JavaScript can read it.
    
- Confusing CORS with authentication.
    
- Assuming CORS prevents all cross-site requests.
    
- Using substring matching to decide whether an origin is trusted.
    

## 10. PortSwigger Practice

Official resources:

- [Cross-Origin Resource Sharing (CORS)](https://portswigger.net/web-security/cors)
    
- [Cross-Site Request Forgery (CSRF)](https://portswigger.net/web-security/csrf)
    

Complete the introductory CORS labs first, then investigate credentialed cross-origin requests and origin-validation weaknesses.

## 11. Completion Checklist

- I can explain the same-origin policy.
    
- I understand the purpose of CORS.
    
- I can identify important CORS response headers.
    
- I understand wildcard and credentialed CORS behavior.
    
- I can investigate a CORS policy in an authorized lab.
    
- I know why a Burp response alone does not prove browser exploitation.
    

## What Comes Next?

**Clickjacking and UI Redressing — Beginner Practical Guide**