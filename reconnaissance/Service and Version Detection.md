# Nmap Service and Version Detection

**Category:** Reconnaissance → Service Enumeration

## 1. Purpose

Service detection identifies services running on accessible ports and attempts to determine their software versions.

### Basic command

```
sudo nmap -sV TARGET
```

Example:

```
sudo nmap -sV 192.168.244.136
```

- `-sV` → Probes open ports to identify services and versions.
    
- Helps identify software that may require security updates.
    

Example of possible findings:

|Port|Service|Possible version|
|---|---|---|
|22/tcp|SSH|OpenSSH version|
|80/tcp|HTTP|Web server version|
|443/tcp|HTTPS|HTTPS service details|

These are examples only; actual results depend on the target.

## 2. Why Version Detection Matters

It helps security testers:

- Identify exposed services.
    
- Determine software versions.
    
- Research known vulnerabilities associated with identified software.
    
- Prioritize further investigation.
    

A reported version alone does not prove a vulnerability exists.

## 3. Difference Between `-sV` and `-O`

|Option|Purpose|
|---|---|
|`-sV`|Identifies services and software versions|
|`-O`|Attempts to identify the operating system|

Example:

```
sudo nmap -O -sV TARGET
```

Runs OS detection and service/version detection in the same scan.

## 4. Quick Revision

- `-sV` → Service/version detection
    
- `-O` → OS detection
    
- `-sV` helps identify software; further validation is needed to confirm vulnerabilities.