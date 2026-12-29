Here are organized notes for this lab:

## Lab: Password Brute-Force via Password Change

**Category:** Authentication vulnerabilities — other mechanisms  
**Difficulty:** Practitioner

### Setup

- Your account: `wiener:peter`
- Target account: `carlos` (password unknown — must brute-force from a candidate list)
- Goal: log in as `carlos` and reach "My account"

### Root Cause

The password-change endpoint leaks information through **different error messages**, which lets you distinguish a correct current-password guess from an incorrect one — even though you're testing _carlos's_ password, not your own.

### Key Behavior to Discover

On `POST /my-account/change-password`, submit mismatched new passwords and observe:

|Current password entered|New password 1 vs 2|Response message|
|---|---|---|
|Wrong|Match|Account gets **locked** ⚠️ (avoid this)|
|Wrong|Don't match|`Current password is incorrect`|
|**Correct**|Don't match|`New passwords do not match`|

→ This message difference is the oracle: if you see "New passwords do not match" instead of "Current password is incorrect," the guessed current password was correct.

### Step-by-Step Solution

1. **Log in** as `wiener:peter`. Go to password change feature in Burp, and intercept the request. Note that `username` is sent as a **hidden form field** — meaning you can swap it to target `carlos` instead of yourself.
2. Submit a change-password request with your correct current password but **two different (mismatched) new passwords** — confirms the distinguishing error message.
3. Send that request to **Burp Intruder**.
4. In Intruder:
    
    - Change `username` → `carlos`
    - Add a **payload position** around the `current-password` value
    - Keep `new-password-1` and `new-password-2` as two different dummy values (so you never trigger account lockout)
    
    Example request body:
    
    ```
    username=carlos&current-password=§incorrect-password§&new-password-1=123&new-password-2=abc
    ```
    
5. **Payloads tab:** load the candidate password list (from PortSwigger's lab password list).
6. **Settings tab:** add a **Grep - Match** rule for the string:
    
    ```
    New passwords do not match
    ```
    
7. **Start the attack.**
8. Find the one response flagged with that grep match — that row's payload is **carlos's real password**.
9. **Log out**, log back in as `carlos` with that discovered password.
10. Open **My account** → lab solved.

### Core Takeaway

Never let functionality (like password change) reveal **differentiated error states** tied to whether a _current password guess_ is valid — this effectively turns the feature into a password oracle, enabling brute-force attacks against any username, not just your own.