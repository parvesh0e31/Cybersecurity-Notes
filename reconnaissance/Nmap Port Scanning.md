# Nmap Port Scanning

**Category:** Information Gathering → Reconnaissance → Port Scanning

## 1. What is Port Scanning?

**Port scanning** checks a target system for network ports and determines their state, such as:

- Open
    
- Closed
    
- Filtered
    

It helps identify which network services may be accessible.

---

## 2. TCP SYN Scan — `-sS`

```
sudo nmap -sS TARGET
```

**Purpose:** Performs a TCP SYN scan.

Nmap sends a TCP SYN packet and analyzes the response.

### Basic process

```
Nmap → SYN → Target
Nmap ← SYN/ACK ← Target
```

A SYN/ACK generally indicates an **open** TCP port.

If the target responds with RST, the port is generally **closed**.

If there is no response or filtering occurs, the port may be **filtered**.

### Example

```
sudo nmap -sS 184.107.183.196
```

---

## 3. Scan a Specific Port — `-p`

```
sudo nmap -sS -p22 TARGET
```

→ Scans only TCP port `22`.

Example:

```
sudo nmap -sS -p22 184.107.183.196
```

Port `22` is commonly associated with **SSH**.

Another example:

```
sudo nmap -sS -p1043 184.107.183.196
```

→ Scans TCP port `1043`.

### Multiple ports

```
sudo nmap -sS -p22,80,443 TARGET
```

### Port range

```
sudo nmap -sS -p1-1000 TARGET
```

---

## 4. TCP Connect Scan — `-sT`

```
nmap -sT TARGET
```

**Purpose:** Performs a TCP connect scan using the operating system's normal TCP connection mechanism.

Unlike `-sS`, it completes the TCP connection.

### Basic difference

|Scan|Meaning|
|---|---|
|`-sS`|TCP SYN scan|
|`-sT`|TCP Connect scan|

### Example

```
sudo nmap -sT 184.107.183.196
```

### `-sS` vs `-sT`

**SYN scan:**

```
SYN → 
← SYN/ACK
RST →
```

The connection is not fully established.

**Connect scan:**

```
SYN →
← SYN/ACK
ACK →
```

The TCP connection is established through the OS networking stack.

---

## 5. `--reason`

```
sudo nmap -sS TARGET --reason
```

Shows why Nmap classified a port or host in a particular state.

For example, Nmap may report that an open port was identified because it received a `syn-ack`.

---

## 6. `--packet-trace`

```
sudo nmap -sS TARGET --packet-trace
```

Displays packets sent and received during the scan.

Useful for understanding what Nmap is actually doing at the network level.

---

## 7. `--disable-arp-ping`

```
sudo nmap -sS TARGET --disable-arp-ping
```

Disables ARP/ND host discovery.

This is mainly relevant when scanning hosts on a local network.

It does **not** disable the target's firewall.

---

## 8. `-Pn`

```
sudo nmap -Pn TARGET
```

Skips Nmap's normal host-discovery phase and treats the target as online.

Useful when host-discovery probes are blocked.

Example:

```
sudo nmap -sS -Pn TARGET
```

---

## 9. Understanding Port States

|State|Meaning|
|---|---|
|`open`|An application is listening on the port|
|`closed`|Host is reachable, but no application is listening|
|`filtered`|A firewall/filter prevents Nmap from determining the state|
|`unfiltered`|Port is accessible, but Nmap cannot determine whether it is open or closed|

---

## 10. Commands from Your Practice

```
nmap -sS 184.107.183.196 --reason --packet-trace --disable-arp-ping
```

→ SYN scan with reason and packet tracing.

```
nmap -sS -p22 184.107.183.196 --reason --packet-trace --disable-arp-ping
```

→ SYN scan of TCP port 22.

```
nmap -sS -p1043 184.107.183.196 --reason --packet-trace --disable-arp-ping
```

→ SYN scan of TCP port 1043.

```
nmap -sT 184.107.183.196
```

→ TCP Connect scan.

---

## 11. Quick Revision

```
-sS  → TCP SYN scan
-sT  → TCP Connect scan
-p   → Specify port(s)
-Pn  → Skip host discovery
--reason → Explain result
--packet-trace → Show packets
```

**Memory:**  
`-sS = SYN scan`  
`-sT = TCP Connect`  
`-p = port selection`