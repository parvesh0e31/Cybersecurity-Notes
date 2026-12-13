Here are organized notes for both labs — written in the order you actually completed them.

## Lab 1: 2FA Simple Bypass

**Category:** Authentication — Broken 2FA (missing step enforcement)

**Vulnerability concept:**  
The app lets you reach the authenticated area without ever completing the second factor, because it never checks server-side whether the 2FA step was actually finished before serving protected pages.

**Steps performed:**

1. Logged in with the given valid credentials (username + password).
2. App redirected to the 2FA code entry page (something like `/login2`).
3. Instead of entering the verification code, manually edited the URL to drop the 2FA step and navigated straight to the account page (e.g. `/my-account`).
4. Got full access to the account — no code required.

**Root cause:**  
Access control for the authenticated page relied on the client reaching that page in the "right order," not on a server-side session flag confirming 2FA was completed. So any direct navigation to the post-login page skipped verification entirely.

**Fix/remediation:**

- Track 2FA completion as a server-side session state (e.g. `mfa_verified: true/false`).
- Every protected endpoint should check that flag before granting access, regardless of how the user navigated there.

---

## Lab 2: 2FA Broken Logic (session mix-up + brute force)

**Category:** Authentication — Broken 2FA (no binding between session and verified identity) + missing rate limiting

**Vulnerability concept:**  
The verification step trusts a client-controlled value (a cookie naming _which_ user's code is being checked) instead of binding the check to the already-authenticated session. Combined with no brute-force protection on the 4-digit code, this lets you verify as a different user than the one you logged in as.

**Steps performed:**

1. Logged in with your own given credentials (e.g. `wiener`), which produced a 2FA prompt and set a cookie identifying whose code was being verified (e.g. `verify=wiener`).
2. Intercepted that request in ZAP and changed the `verify` cookie value from `wiener` to `carlos` — now the app would validate a code _for Carlos's session_ instead of yours.
3. Since you don't know Carlos's real code, fuzzed/brute-forced the 4-digit field from `0000`–`9999` using ZAP's fuzzer.
4. Because there was no lockout or rate limiting, one of the requests hit the correct code and returned a `302`(success/redirect) response instead of the usual failure.
5. That successful response included a valid authenticated session cookie for Carlos.
6. Copied that session ID into the browser's cookie storage — fully logged in as Carlos.

**Root cause (two stacked flaws):**

- The app determined "whose code is this" from a client-supplied cookie rather than tying the check to the user's already-established session identity — letting you redirect the verification at a different account.
- No rate limiting/lockout on 4-digit codes made brute-forcing (only 10,000 possibilities) trivial.

**Fix/remediation:**

- Never let the client specify which account's 2FA step is being checked — derive it only from the server-side session created at step 1 of login.
- Enforce strict rate limiting / lockout after a handful of failed 2FA attempts.
- Use longer, non-guessable codes with short expiry, and invalidate the code after N failed tries.

---

Want me to put this into a downloadable doc/markdown file for your notes collection?