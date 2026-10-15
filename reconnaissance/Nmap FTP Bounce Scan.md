# FTP Bounce Scanning

**Category:** Information Gathering → Reconnaissance → Specialized Scanning

## 1. What is FTP Bounce Scanning?

FTP bounce scanning is a technique in which an FTP server is used as an intermediary to send requests toward another host.

Nmap uses:

```
-b
```

for FTP bounce scanning.

### Basic concept

```
Nmap
  |
  | FTP connection
  v
FTP Server
  |
  | Request toward target
  v
Target
```

The FTP server acts as an intermediary.

---

## 2. Nmap `-b`

Basic syntax:

```
nmap -b FTP_SERVER TARGET
```

Example from your practice:

```
nmap -b 192.168.244.136 172.17.0.1
```

Here:

```
192.168.244.136 → FTP bounce server
172.17.0.1       → target
```

Another form may include FTP credentials:

```
nmap -b user:password@FTP_SERVER TARGET
```

Example structure:

```
nmap -b user:user@192.168.244.136 TARGET
```

---

## 3. Why FTP Bounce Was Important

Historically, misconfigured FTP servers could allow a third party to make connections to other systems through the FTP server.

This could potentially:

- Hide the scanner's direct source from the target
    
- Scan systems from the FTP server's network position
    
- Help identify accessible ports on another system
    

Modern FTP servers commonly restrict this behavior.

---

## 4. Important Commands From Your Practice

```
nmap -b 192.168.244.136 172.17.0.1
```

→ Attempt FTP bounce scanning using the FTP server.

```
sudo nmap -v -b 192.168.244.136 172.17.0.1
```

→ Same technique with verbose output.

```
nmap -p21 -Pn -v -b 192.168.244.136 172.17.0.1
```

→ Specifies port 21 and skips host discovery.

```
nmap -Pn -v -b user:user@192.168.244.136:21 TARGET
```

→ Specifies FTP credentials and port 21.

---

## 5. Important Limitation

FTP bounce scanning requires an FTP server that permits the necessary behavior.

If the FTP server is properly configured, the technique may fail.

Therefore:

```
FTP bounce available
        ↓
FTP server can act as intermediary
        ↓
Nmap attempts scan through it
```

If the server does not permit it:

```
FTP bounce unavailable
        ↓
Nmap cannot use it successfully
```

---

## 6. Quick Revision

```
-b → FTP bounce scan
FTP server → intermediary
Target → system being scanned
```

**Memory:**  
`-b = use an FTP server as a bounce/intermediary for scanning.`

**Lab note:** Practise FTP bounce scanning only with your own lab machines or systems for which you have explicit authorization.