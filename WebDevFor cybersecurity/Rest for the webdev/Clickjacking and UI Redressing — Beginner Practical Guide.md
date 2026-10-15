# Clickjacking and UI Redressing — Beginner Practical Guide

## 1. What Is Clickjacking?

Clickjacking is a user-interface attack in which a victim is tricked into clicking or interacting with an interface element they did not intend to use.

A common technique embeds a legitimate website inside a transparent or disguised frame and places it over content that encourages the victim to click.

The victim believes they are clicking one thing but actually activates a control on another page.

This is also called **UI redressing**.

## 2. Simple Example

Imagine a user is logged in to a website with a button that changes account settings.

An attacker creates a deceptive webpage that encourages the user to click a visible button. The attacker's page attempts to position a hidden or disguised frame containing the real settings button beneath that location.

If the attack succeeds, the victim may unknowingly activate the real button.

The actual impact depends on the targeted action, the application's security controls, and the user's interaction.

## 3. Why Clickjacking Happens

A website may allow other websites to embed it in frames without sufficient restrictions.

Relevant protections include:

- `X-Frame-Options`
    
- Content Security Policy's `frame-ancestors` directive
    

These controls help restrict which origins can embed a page.

## 4. Important Security Headers

### A. X-Frame-Options

Example:

```
X-Frame-Options: DENY
```

`DENY` instructs browsers not to display the page in a frame.

Another value is:

```
X-Frame-Options: SAMEORIGIN
```

This restricts framing to the same origin in browsers that support the header.

### B. Content Security Policy

Example:

```
Content-Security-Policy: frame-ancestors 'none'
```

This prevents the page from being embedded in frames.

To allow only the site's own origin, a policy may use:

```
Content-Security-Policy: frame-ancestors 'self'
```

`frame-ancestors` controls which origins may embed the page. It is not the same as `frame-src`, which controls where the page may load frames from.

Use an appropriate policy for the application's legitimate embedding requirements.

## 5. How to Test for Clickjacking

Only test applications you own or are authorized to assess.

### Step 1: Identify sensitive actions

Examples include:

- Changing account settings.
    
- Updating an email address.
    
- Linking an account.
    
- Performing another sensitive operation.
    

### Step 2: Inspect response headers

Use browser Developer Tools or Burp Suite to review the response headers of the relevant page.

Check for:

- `X-Frame-Options`
    
- Content Security Policy's `frame-ancestors`
    

### Step 3: Review framing behavior

In an authorized local test environment, determine whether the page can be embedded by an untrusted origin.

Missing headers are a clue, not conclusive proof of exploitability.

### Step 4: Assess the actual impact

Consider whether the interface contains a sensitive action, whether the page can be framed, and whether the application has other protections.

Do not trick real users into performing actions during testing.

## 6. Clickjacking vs. CSRF

|Clickjacking|CSRF|
|---|---|
|Tricks a user into interacting with a disguised interface|Tricks a browser into sending an unwanted request|
|Often involves deceptive framing|May use forms, navigation, or other request mechanisms|
|Framing restrictions can help prevent it|CSRF tokens, SameSite cookies, and origin checks can help prevent it|

These attacks are different, but an application may need protection against both.

## 7. Prevention

- Set an appropriate `Content-Security-Policy` with `frame-ancestors`.
    
- Use `X-Frame-Options` where compatibility requires it.
    
- Avoid relying on JavaScript frame-busting as the primary defense.
    
- Require appropriate authorization for sensitive operations.
    
- Apply CSRF protections to state-changing requests.
    
- Consider additional confirmation for high-impact actions.
    

## 8. Burp Suite Testing Workflow

1. Open the authorized lab.
    
2. Browse to the relevant page.
    
3. Inspect the response headers.
    
4. Determine whether framing is allowed.
    
5. Follow the lab's intended demonstration of the issue.
    
6. Identify the action that could be triggered.
    
7. Document the missing or incorrect control.
    
8. Recommend a suitable framing policy.
    

## 9. PortSwigger Practice

Official topic:

[Clickjacking](https://portswigger.net/web-security/clickjacking)

Start with the introductory lab and progress to labs involving more complex interface interactions.

## 10. Quick Revision

- Clickjacking disguises an interface to trick users into unintended interactions.
    
- `X-Frame-Options` and CSP `frame-ancestors` help control framing.
    
- Missing headers alone do not prove that a sensitive action is exploitable.
    
- Clickjacking and CSRF are distinct vulnerabilities.
    
- Sensitive operations still require appropriate server-side authorization.
    

## 11. Completion Checklist

- I can explain clickjacking in simple terms.
    
- I understand how framing enables the attack.
    
- I know the purpose of `X-Frame-Options`.
    
- I understand CSP's `frame-ancestors` directive.
    
- I can inspect security headers in Burp Suite.
    
- I can explain the difference between clickjacking and CSRF.
    

## What Comes Next?

**HTTP Request Smuggling — Beginner Practical Guide**