Got that one. Fetching the rest now.

Got all four pages. Here are complete, interview-ready notes covering the whole Authentication topic.

---

# Authentication Vulnerabilities — Full Notes

## 1. Fundamentals

**Authentication vs Authorization**

- Authentication = verifying _who_ you are
- Authorization = verifying _what you're allowed to do_
- Example: logging in as `Carlos123` = authentication; whether `Carlos123` can delete another user's account = authorization

**Three authentication factors**

|Factor|Also called|Example|
|---|---|---|
|Something you know|Knowledge factor|Password, security question|
|Something you have|Possession factor|Phone, hardware token|
|Something you are/do|Inherence factor|Biometrics, behavior|

**Root causes of vulnerabilities**

1. Weak mechanisms — insufficient brute-force protection
2. Logic flaws / poor coding — "**broken authentication**" (auth can be bypassed entirely)

**Impact** — compromising any account grants its full data/functionality; admin account = full app/infra control; even low-priv accounts expand attack surface (internal pages often exploitable where public ones aren't).

---

## 2. Password-Based Login Vulnerabilities

### Brute-forcing usernames

- Predictable patterns: `firstname.lastname@company.com`, `admin`, `administrator`
- Leak sources: public profiles, HTTP responses disclosing emails

### Brute-forcing passwords

- Password policies (min length, mixed case, special char) get **crowbarred**: `mypassword` → `Mypassword1!`
- Predictable periodic changes: `Mypassword1!` → `Mypassword2!`

### Username enumeration — the three "tells"

|Signal|What to look for|
|---|---|
|**Status codes**|Different code for valid vs invalid username (should always be identical)|
|**Error messages**|"Invalid username" vs "invalid username or password" — even a single stray character makes them distinguishable programmatically|
|**Response time**|Valid username → extra backend step (e.g., checking password) → slower response. Can be exaggerated by sending an excessively long password|

### Flawed brute-force protection

Two common defenses, both flawed if poorly implemented:

- **Account locking** (lock account after N failed attempts)
- **IP blocking / rate limiting** (block IP after N attempts)

**Critical flaw — IP block reset via self-login**: if the failed-attempt counter resets on a _successful_ login from that IP, attacker just inserts their own valid credentials every few attempts in the wordlist to keep resetting the counter. ⭐ (common interview question)

### Account locking — exploit technique (this is your original question's topic)

1. Build a candidate username list (via enumeration or common names)
2. Pick a _password shortlist ≤ the lockout threshold_ (e.g., if lockout = 3 attempts, pick ≤3 passwords)
3. Use Burp Intruder: try each password against each username (password-first, username-second loop) — never exceeds the per-account attempt limit, so no account gets locked
4. Only need **one** user to match **one** password to succeed

**Why this works**: account locking protects a _specific_ targeted account, not _all_ accounts against a _low-and-slow spray_.

**Also fails against credential stuffing**: breached `username:password` pairs tried once each — account locking doesn't trigger because each username is only attempted once, yet people's password reuse across sites still yields hits.

### User rate limiting (IP-based)

- Unblock methods: time-based auto-unlock, admin unlock, CAPTCHA
- Generally safer than account locking (less enumeration risk, less DoS risk) but still bypassable:
    - IP spoofing (e.g., `X-Forwarded-For` header manipulation)
    - Finding a way to guess multiple passwords **in a single HTTP request** (bypasses per-request rate limit)

### HTTP Basic Authentication

- `Authorization: Basic base64(username:password)` sent on **every** request
- Weaknesses:
    - Credentials repeatedly transmitted → vulnerable to MITM if no HSTS
    - Often lacks brute-force protection (static token based on static values)
    - No built-in CSRF protection
    - Compromised credentials may be reused elsewhere (lateral value even from a "boring" page)

---

## 3. Multi-Factor Authentication (MFA/2FA) Vulnerabilities

### Key concept: factors must be _different_

- Email-based 2FA = **not** true 2FA (same knowledge factor verified twice — accessing the email only requires another password)
- SMS-based 2FA = technically two different factors, but vulnerable to **SIM swapping** and interception

### Bypassing 2FA entirely

- If login is: step 1 (password) → "logged in" state → step 2 (verification code) on a separate page
- Test: can you **directly navigate** to post-login/authenticated pages after step 1, skipping step 2? Sometimes the server never checks step 2 was completed. ⭐ common lab pattern

### Flawed 2FA verification logic (high-value finding)

Classic flow:

```
POST /login-steps/first → username=carlos&password=qwerty
Response: Set-Cookie: account=carlos
POST /login-steps/second → Cookie: account=carlos; verification-code=123456
```

**Exploit**: attacker logs in with their _own_ valid credentials (step 1), then **changes the `account` cookie value** to the victim's username before submitting step 2. If the server trusts the cookie to decide whose account to apply the code to (rather than tying it to the authenticated session from step 1), and the 2FA code can also be brute-forced → full account takeover **without ever knowing the victim's password**. ⭐⭐ very commonly asked in interviews

### Brute-forcing 2FA codes

- Codes are often just 4-6 digit numbers → trivial to brute-force without rate limiting
- Weak defense: auto-logout after N wrong codes — defeated by automating the whole multi-step flow using **Burp Intruder macros** or the **Turbo Intruder** extension

---

## 4. Other Authentication Mechanisms

### "Remember me" / persistent login tokens

- Risk: token built from **predictable/static values** (username + timestamp, or even the password itself)
- If attacker can register their own account, they can study their own cookie and reverse-engineer the generation formula, then forge/brute-force other users' tokens
- **Base64 ≠ encryption** — it's just encoding, trivially reversible, gives zero protection
- Even hashed cookies can fail if: no salt used + known hashing algorithm → attacker hashes wordlists to match (dictionary attack on the hash)
- **No salt** also risks look-up in precomputed hash databases (rainbow tables / "paste hash into search engine")
- Stealing the cookie via **XSS** is another vector even without self-registration

### Password reset mechanisms

**Method 1 — Email a new password**: insecure unless password expires quickly or user is forced to change it immediately (email is not a secure channel)

**Method 2 — Reset via URL** (more common, more robust if done right):

- **Bad**: guessable parameter — `?user=victim-user` → attacker just swaps the username directly
- **Good**: high-entropy unguessable token — `?token=a0ba0d1c...`
- Server must validate: (a) token exists, (b) which user it maps to, (c) token expires quickly, (d) token destroyed immediately after use
- **Flaw**: if the reset _form submission_ doesn't re-validate the token, an attacker can get to the reset form via their own (deleted) token and still submit a change for an arbitrary user
- **Password reset poisoning**: if the reset URL is built dynamically (e.g., using the `Host` header), an attacker can manipulate that header so the link emailed to a _victim_ actually points to an attacker-controlled domain — stealing the victim's reset token when they click it. (Related topic: Host header attacks)

### Changing passwords

- Same login-style checks apply (current password + new password twice)
- **Danger**: if username is passed in a hidden form field rather than tied to the authenticated session, an attacker can edit that field to target arbitrary accounts → enables both enumeration and password brute-forcing via the "change password" flow instead of login

---

## 5. Securing Authentication Mechanisms (Defender's Checklist)

Interview-favorite — "how would you fix this?" answers, straight from PortSwigger's own guidance:

1. **Protect credentials in transit**: HTTPS everywhere, force-redirect HTTP→HTTPS, use HSTS
2. **Audit for leaked usernames/emails**: public profiles, HTTP response bodies
3. **Don't rely on users for security**: enforce real-time password strength checking (e.g., `zxcvbn` by Dropbox) instead of rigid composition rules people game
4. **Prevent username enumeration**: identical generic error messages, identical status codes, indistinguishable response times
5. **Robust brute-force protection**: IP-based rate limiting + anti-IP-spoofing measures + CAPTCHA after threshold
6. **Triple-check verification/validation logic** — a bypassable check is barely better than no check
7. **Secure supplementary functionality too** — password reset/change is just as much attack surface as login
8. **Implement MFA properly**: must verify genuinely different factors; dedicated device/app generating codes directly > SMS (SIM-swap risk) > email (not real 2FA at all)

---

## Quick-Fire Interview Q&A Format

- **Q: What's the difference between account locking and IP rate limiting as brute-force defenses, and how is each bypassed?**  
    A: Account locking blocks by username after N failed attempts — bypassed via **password spraying** (few passwords × many usernames, staying under the threshold) or **credential stuffing**. IP rate limiting blocks by source IP — bypassed via IP spoofing (e.g. `X-Forwarded-For`) or multiplexing guesses into a single request.
- **Q: Why is email-based 2FA not real multi-factor authentication?**  
    A: Both "factors" reduce to the same knowledge factor (password) — one for the site login, one for the email account.
- **Q: How can flawed 2FA step-linking lead to full account takeover without a password?**  
    A: If the second step identifies the target account via a client-controlled value (cookie/hidden field) rather than the authenticated session from step 1, an attacker logs in as themselves, swaps that identifier to the victim, then brute-forces the verification code.
- **Q: Why is Base64 "encryption" of a cookie not a security control?**  
    A: It's an encoding scheme, not encryption — trivially reversible by anyone, provides no confidentiality.

---

Want me to put this into a downloadable file (Word doc / Markdown) so you have it as an offline revision sheet, or build a quiz from these notes to self-test before an interview?