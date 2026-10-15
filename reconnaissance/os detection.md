# Nmap OS Detection

**Category:** Reconnaissance → Operating System Detection

## 1. Purpose

OS detection attempts to identify the operating system running on a target by analyzing network responses.

### Basic command

```
sudo nmap -O TARGET
```

Example:

```
sudo nmap -O 192.168.244.136
```

- `sudo` → Runs Nmap with elevated privileges.
    
- `-O` → Enables operating system detection.
    
- `TARGET` → Authorized target IP address.
    

## 2. Useful Options

```
sudo nmap -O TARGET --reason
```

Displays reasons for reported states where available.

```
sudo nmap -O TARGET --packet-trace
```

Displays packets sent and received.

```
sudo nmap -O TARGET --disable-arp-ping
```

Disables ARP/ND discovery probes; it does not disable the firewall.

## 3. How OS Detection Works

Nmap sends network probes and analyzes characteristics of the responses, then compares them with known operating-system fingerprints.

Possible results include:

- A likely operating system
    
- A device type
    
- An OS fingerprint or possible matches
    

**Limitation:** OS detection may be inaccurate or inconclusive when few ports are accessible, responses are filtered, or the target's network stack resembles other systems.

## 4. Important Difference: `-o` vs `-O`

```
nmap -O TARGET
```

`-O` (capital O) → Attempts OS detection.

```
nmap -oN scan.txt TARGET
```

`-oN` → Saves normal output to a file named `scan.txt`.

Your command `sudo nmap -o 157.48.101.227` is incomplete or incorrectly formed as an output option: `-o` requires a valid output format and filename. It does not mean OS detection.

## 5. Quick Revision

- `-O` → OS detection
    
- `-oN file.txt` → Save normal output
    
- `-oX file.xml` → Save XML output
    
- `-oA filename` → Save output in multiple formats
    

**Memory:** Capital `O` = OS detection; lowercase `o` = output options.