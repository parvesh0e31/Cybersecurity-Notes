Here are notes for this lab, adapted for ZAP:

---

## Lab: Password Reset Poisoning via Middleware (Practitioner)

**Vulnerability:** The app generates the password reset link using a host header (trusting `X-Forwarded-Host`) instead of a fixed, trusted domain. This lets an attacker redirect the victim's reset-link generation to an attacker-controlled domain, leaking the victim's reset token via the exploit server's access log — a classic **host header injection → password reset poisoning** chain.

### Steps (using ZAP)

1. **Explore the normal flow first**
    - In ZAP, with the browser proxied through ZAP, trigger a password reset for your own account (`wiener`) via **Forgot your password?**
    - Check the **Email client** on the lab — confirm the reset email contains a link with a unique `temp-forgot-password-token`.
2. **Capture the reset request**
    - In ZAP's **History** tab, find the `POST /forgot-password` request.
    - Right-click → **Open/Resend with Request Editor** (ZAP's equivalent of Burp Repeater).
3. **Test for header injection**
    - In the Request Editor, add a header:
        
        ```
        X-Forwarded-Host: anything.example.com
        ```
        
    - Resend and check if the behavior changes / is accepted (this confirms the app uses this header to build the reset link's host).
4. **Get your exploit server URL**
    - Go to the lab's **Go to exploit server** page.
    - Copy your unique exploit server URL, e.g. `YOUR-EXPLOIT-ID.exploit-server.net`.
5. **Poison the reset request for Carlos**
    - Back in the Request Editor, set:
        
        ```
        X-Forwarded-Host: YOUR-EXPLOIT-ID.exploit-server.net
        ```
        
    - Change the body parameter `username` from `wiener` to `carlos`.
    - Send the request.
6. **Steal Carlos's token from the exploit server log**
    - Go to the exploit server page → **Access log**.
    - Look for a `GET /forgot-password?temp-forgot-password-token=...` request — this is the victim's (simulated) click/fetch hitting your malicious domain, leaking his token.
    - Copy that token value.
7. **Use your own valid reset link as a template**
    - Go to your email client (wiener's inbox) and copy the legitimate reset link (the one pointing to the real lab domain, **not** the exploit server), e.g.:
        
        ```
        https://LAB-ID.web-security-academy.net/forgot-password?temp-forgot-password-token=YOUR_OWN_TOKEN
        ```
        
8. **Swap in Carlos's stolen token**
    - In the browser address bar, paste that legitimate URL.
    - Replace the `temp-forgot-password-token` value with the token you stole for Carlos.
    - Load the URL — this should bring up the "set new password" form, but now tied to Carlos's reset request.
9. **Set Carlos's new password**
    - Submit a new password on that form.
10. **Log in as Carlos**
    - Go to the login page, log in with `carlos` and the new password you set.
    - Click **My account** → lab solved.

---

### Root cause

The server builds the password-reset link's domain dynamically from a client-controllable header (`X-Forwarded-Host`), typically because it sits behind a reverse proxy/load balancer and trusts forwarded host info without validation. An attacker can trigger a reset for the victim while injecting their own domain into that header, causing the victim's token to leak to attacker-controlled infrastructure when the email's (or any automated/link-prefetch) request is made.

### Key ZAP vs Burp mapping

|Burp|ZAP|
|---|---|
|Proxy > HTTP history|History tab|
|Send to Repeater|Open/Resend with Request Editor|
|Repeater|Request Editor|

### Key takeaway

Never trust `X-Forwarded-Host` (or similar headers) for generating security-sensitive URLs like password reset links unless it's strictly validated against an allow-list. Use a fixed, server-side-configured domain instead.