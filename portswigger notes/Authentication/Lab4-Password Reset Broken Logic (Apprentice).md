Here are notes for this lab, written for the ZAP workflow:

---

## Lab: Password Reset Broken Logic (Apprentice)

**Vulnerability:** The password-reset endpoint doesn't actually validate the `temp-forgot-password-token` — it trusts the `username` parameter in the POST body instead. So you can set _anyone's_ password without a valid token, as long as you know their username.

### Steps (using ZAP)

1. **Set up interception**
    - Open ZAP, make sure the browser traffic is routed through ZAP's proxy (via FoxyProxy or ZAP's own browser).
    - Open the lab in the ZAP browser.
2. **Trigger a password reset for your own account**
    - Click **Forgot your password?**
    - Enter your username: `wiener`
    - Submit.
3. **Grab the reset link**
    - Click the **Email client** button (top of the lab page) to view the simulated inbox.
    - Open the reset email, click the reset link — this loads the "reset password" form with a `temp-forgot-password-token` in the URL.
4. **Capture the reset request**
    - In ZAP, go to **History** tab and find the `POST /forgot-password?temp-forgot-password-token=...`request (it's sent when you submit the new password form).
    - Right-click it → **Open/Resend with Request Editor** (or send to **Manual Request Editor** / **Fuzzer** — "Request Editor" is ZAP's equivalent of Burp Repeater).
5. **Confirm the token isn't validated**
    - In the Request Editor, delete the value of `temp-forgot-password-token`:
        - In the URL query string (`?temp-forgot-password-token=`)
        - In the request body parameter too
    - Resend the request. It still succeeds — confirming the server never checks the token server-side when processing the new password.
6. **Exploit it for Carlos's account**
    - Back in the browser, trigger **another** password reset for your own account (`wiener`) again, just to get a fresh valid-looking request to reuse as a template.
    - Capture that new `POST /forgot-password?temp-forgot-password-token=...` request in ZAP's Request Editor.
    - In the editor:
        - Blank out `temp-forgot-password-token` in both the URL and the body.
        - Change the `username` parameter in the body from `wiener` to `carlos`.
        - Set `new-password` (and `confirm-password` if present) to a password of your choice.
    - Send the request.
7. **Log in as Carlos**
    - In the browser, go to the login page.
    - Log in with `carlos` and the new password you just set.
    - Click **My account** → lab solved.

---

### Root cause

The reset-token is correctly generated and emailed, but the backend **never checks the token's validity against the `username` submitted in the final POST request**. It just trusts whatever username is in the hidden form field, letting an attacker swap it for any other account.

### Key ZAP vs Burp mapping

|Burp|ZAP|
|---|---|
|Proxy > HTTP history|History tab|
|Send to Repeater|Open/Resend with Request Editor|
|Repeater tabs|Multiple Request Editor windows/tabs|