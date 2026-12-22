## Super Notes: Brute-forcing a Stay-Logged-In Cookie

**Lab:** PortSwigger Web Security Academy — Authentication  
**Goal:** Log in as `carlos` by brute-forcing his `stay-logged-in` cookie

---

### Core Vulnerability

The "stay logged in" cookie is generated as:

```
base64( username + ":" + md5(password) )
```

Username is known/guessable (`carlos`), and MD5 has no salt/pepper — so if the password is in a weak/common wordlist, the cookie can be reconstructed offline and brute-forced without ever submitting a login form (no lockout, no rate-limit on this vector).

---

### Step-by-Step Logic

1. **Log in as `wiener`** (known creds) with "Stay logged in" checked.
2. **Capture the cookie**, Base64-decode it → reveals `wiener:<md5hash>`.
3. **Confirm the hash** = MD5(`peter`) → confirms the cookie format.
4. **Log out**, grab a fresh `GET /my-account` request (unauthenticated).
5. **Strip identifying info**: remove `?id=wiener` from the URL and matching `Referer` — the request should be generic, not tied to a specific user.
6. **Set brute-force point** on the `stay-logged-in` cookie value.
7. **Chain payload transforms** (critical step — same in Burp/ZAP/Caido):
    - Hash → MD5
    - Prefix → `carlos:`
    - Encode → Base64
8. **Wordlist** = candidate passwords from the lab description (test first with `peter`/`wiener` to confirm the pipeline works).
9. **Detect success** by matching `Update email` in the response body (only appears on an authenticated account page) — or compare response length/status as a fallback signal.
10. **Extract the winning cookie value**, set it as your browser's `stay-logged-in` cookie, reload `/my-account` → logged in as `carlos` → lab solved.

---

### Key Takeaways / Why This Matters

- **Never derive session tokens from predictable, reversible data** (username + hash of password) — tokens should be random, unguessable, server-side-mapped values.
- **Unsalted MD5 is broken for this purpose** — identical passwords across users produce identical hashes, and the hash can be brute-forced or even found in public MD5 lookup tables.
- **No rate-limiting on cookie reconstruction** — the brute-force happens entirely offline/client-side against a format, not against the live login endpoint, so typical anti-brute-force defenses (lockouts, CAPTCHAs) don't help here.
- **Fix:** persistent login tokens should be cryptographically random, stored server-side (or signed with a secret key using a proper MAC), and not derivable from username/password alone.

---

### Tool Mapping Cheat Sheet

|Concept|Burp Suite|ZAP|Caido|
|---|---|---|---|
|Inspect/decode cookie|Inspector|Encode/Decode/Hash|Convert panel|
|Brute-force tool|Intruder|Fuzzer|Automate|
|Mark injection point|Highlight + Add (`§`)|Highlight + Add|Highlight + injection marker|
|Chained payload processing|Payload Processing rules|Payload Processors|Payload transformations|
|Success detection|Grep - Match|Manual filter/sort (length/status)|Custom column/filter on response body|