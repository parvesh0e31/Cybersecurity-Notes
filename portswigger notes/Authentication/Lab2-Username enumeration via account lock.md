I did it today Lab-Username enumeration via account lock 
I used zap


This lab is vulnerable to username enumeration. It uses account locking, but this contains a logic flaw. To solve the lab, enumerate a valid username, brute-force this user's password, then access their account page.

what  I did for username enumeration I saw that it was giving invalid username and password for invalid usernames but I thought that for real username it will give something different so there was concept of account locking if I input wrong  passwords again and again of a correct username then they'r gonna to lock the account so in first time I took a usernames list and added as a payload and after that for password's payload I just pasted randomly 10 passwords then did fuzz and I found that the response length of a username was different from anothers and I checked it in the browser and response was like you have made too many attempts so I got the correct username and after that I enumerated password from provided passwords



# Username Enumeration via Account Lock

**Category:** Authentication  
**Vulnerability:** Username Enumeration  
**Tool:** Burp Suite – zap fuzzer

### Concept

The application reveals valid usernames through different account-lockout responses after repeated failed login attempts.

### Attack methodology

**1. Enumerate usernames**

- Capture `POST /login` request.
    
- Send to Burp Intruder.
    
- Attack type: Cluster Bomb.
    
- Payload 1: Candidate usernames.
    
- Payload 2: Null payload (5 repetitions).
    
- Compare response lengths and error messages.
    

**Result:** `argentina`

**Detection:** `You have made too many incorrect login attempts.`

**2. Enumerate password**

- Fix username as `argentina`.
    
- Set password as the payload position.
    
- Attack type: Sniper.
    
- Load candidate password list.
    
- Configure Grep Extract to identify the login error message.
    
- Find the response without the error message.
    

**Result:** `master`

**3. Verify**

- Wait approximately 1 minute for the account lock to reset.
    
- Log in using the discovered credentials.
    
- Access the account page.
    

### Discovered credentials (Lab only)

- Username: `argentina`
    
- Password: `master`
    

### Key learning

- Account lockout can leak valid usernames.
    
- Response length and error messages are useful enumeration indicators.
    
- Grep Extract helps identify different authentication responses.
    
- Account lockout mechanisms must not reveal whether an account exists.
    

**Lab status:** SOLVED



