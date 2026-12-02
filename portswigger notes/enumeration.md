**

# FFUF – Username & Password Testing

## 1. What is FFUF?

- FFUF = Fuzz Faster U Fool.
    
- A fast web fuzzing tool.
    
- Used for web content discovery and authorized login testing.
    
- Available on Kali Linux.
    

## 2. Installation

sudo apt update

sudo apt install ffuf seclists -y

Check version:

ffuf -V

## 3. Useful Wordlists

Username wordlist:

/usr/share/seclists/Usernames/top-usernames-shortlist.txt

Password wordlist:

/usr/share/seclists/Passwords/Common-Credentials/10-million-password-list-top-1000.txt

## 4. Basic FFUF Syntax

ffuf -w wordlist.txt -u http://127.0.0.1/FUZZ

-   
    -w = Wordlist
    
- -u = Target URL
    
- FUZZ = Position where FFUF inserts words
    
- -X = HTTP method
    
- -d = POST data
    
- -H = HTTP header
    
- -mc = Match HTTP status codes
    
- -fc = Filter HTTP status codes
    
- -fs = Filter response size
    
- -fw = Filter response word count
    
- -t = Number of threads
    
- -o = Save output
    

## 5. Authorized Login Testing

Example request structure for a local lab:

ffuf -w usernames.txt \

-u http://127.0.0.1/login \

-X POST \

-d "username=FUZZ&password=invalid" \

-H "Content-Type: application/x-www-form-urlencoded" \

-mc all

Use only against your own lab or systems you are authorized to test.

## 6. Understanding Results

Check:

- HTTP status code
    
- Response size
    
- Response word count
    
- Error messages
    
- Redirect behavior
    

Important: HTTP 200 does not automatically mean successful authentication.

## 7. Save Results

-o results.json -of json

## 8. Important Reminder

FFUF is a fuzzing tool, not a password-cracking tool. Login testing requires understanding the HTTP request, form parameters, and server responses.

## 9. Official Resources

- FFUF: [https://github.com/ffuf/ffuf](https://github.com/ffuf/ffuf)
    
- SecLists: [https://github.com/danielmiessler/SecLists](https://github.com/danielmiessler/SecLists)
    
- Kali Linux: [https://www.kali.org/](https://www.kali.org/)
    

---

Tags: #KaliLinux #CyberSecurity #FFUF #WebPentesting #Fuzzing #EthicalHacking

  