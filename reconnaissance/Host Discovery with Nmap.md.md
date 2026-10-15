
# Nmap Host Discovery — Cybersecurity Notes

## 1. What is Nmap?

**Nmap (Network Mapper)** is a network scanning tool used to discover hosts, identify open ports, detect services, and gather network information.

**Purpose of these commands:** Learn host discovery using ICMP and inspect the packets Nmap sends.

## 2. Important Commands

### A. `nmap -PE`

```
sudo nmap -PE 192.0.2.10
```

- `-PE` → Uses ICMP Echo Request probes for host discovery.
    
- Similar in concept to the ping command.
    
- Without `-sn`, Nmap may also perform its default port scan after host discovery.
    

### B. `-sn` — Host Discovery Only

```
sudo nmap -PE -sn 192.0.2.10
```

- `-sn` → Disables the port scan.
    
- Checks whether the target appears to be online using the configured discovery methods.
    
- Useful during the initial reconnaissance phase.
    

**Remember:** `-sn` = discover hosts without scanning ports.

### C. `--reason` — Explain the Result

```
sudo nmap -PE -sn 192.0.2.10 --reason
```

Displays why Nmap classified a host as up or down, such as receiving an ICMP echo reply.

### D. `--packet-trace` — Inspect Packets

```
sudo nmap -PE -sn 192.0.2.10 --reason --packet-trace
```

Displays packets sent and received during the scan.

Useful for understanding:

- Which probes Nmap sends.
    
- Whether responses are received.
    
- How Nmap determines host status.
    

**Correction:** The valid option is `--packet-trace`, not `--packet -trace`.

### E. `ifconfig` — View Network Interfaces

```
ifconfig
```

Displays available network interfaces and information such as IP addresses, netmasks, and interface status.

Modern alternative:

```
ip addr
```

Useful for checking your machine's network configuration before a lab scan.

## 3. Understanding Your Command History

|Command or option|Meaning|
|---|---|
|`nmap -PE IP`|ICMP discovery; may also scan ports|
|`sudo nmap ...`|Runs with elevated privileges|
|`-sn`|Host discovery without port scanning|
|`--reason`|Explains the host-status decision|
|`--packet-trace`|Displays packet activity|
|`ifconfig`|Displays network interface information|

### Incorrect options in your history

These commands contain spelling or syntax errors:

```
--packet -trace
--diable-echo-reply
--diable-echo-reply-ping
--diable-echo-ping
```

- `--diable` is misspelled; the word is `--disable`.
    
- The listed `--diable-echo...` options are not valid Nmap options as written.
    
- Do not assume that correcting the spelling makes those options valid. Check the available options with:
    

```
nmap --help
man nmap
```

One related, valid option is `--disable-arp-ping`, which disables ARP/ND host discovery probes. It is **not** an option for disabling ICMP echo replies.

## 4. How ICMP Host Discovery Works

```
Your machine
     |
     | ICMP Echo Request
     v
Target host
     |
     | ICMP Echo Reply (if permitted)
     v
Nmap reports the host as up
```

A firewall may block probes or responses. Therefore, **no reply does not necessarily mean the host is offline**.

## 5. Quick Revision

- `-PE` → ICMP Echo Request discovery.
    
- `-sn` → Host discovery only; no port scan.
    
- `--reason` → Why Nmap reached its conclusion.
    
- `--packet-trace` → Shows packet activity.
    
- `ifconfig` / `ip addr` → Local network configuration.
    
- `nmap --help` → Check command-line options.
    

**Safety:** Practise against your own devices, authorized targets, or a cybersecurity lab. Use public IP addresses only when you have permission to test them.














# Nmap Host Discovery Probes

**Category:** Information Gathering → Reconnaissance → Host Discovery

## 1. Purpose

Nmap host discovery identifies whether a target appears reachable without performing a port scan. It supports different probe types because networks and firewalls may handle each type differently.

## 2. Important Commands

Use `TARGET` as your authorized lab IP or hostname.

### A. ICMP Echo Request — `-PE`

```
sudo nmap -PE -sn TARGET --reason --packet-trace
```

- `-PE` → Sends ICMP Echo Requests.
    
- `-sn` → Host discovery only; no port scan.
    
- `--reason` → Explains why Nmap considers the host up or down.
    
- `--packet-trace` → Displays sent and received packets.
    

**Your result:** An ICMP Echo Reply was received, so Nmap reported the host as up.

### B. ICMP Address Mask Request — `-PM`

```
sudo nmap -PM -sn TARGET --reason --packet-trace
```

- `-PM` → Uses ICMP Address Mask Requests.
    
- If no suitable response arrives, Nmap may report `Host seems down`.
    

**Your result:** Requests were sent, but no response was received. This does not prove the target was offline.

### C. ICMP Timestamp Request — `-PP`

```
sudo nmap -PP -sn TARGET --reason --packet-trace
```

- `-PP` → Uses ICMP Timestamp Requests.
    
- A response can indicate that the target is reachable.
    
- Firewalls and hosts may ignore or block these requests.
    

**Your result:** No response arrived, so Nmap reported zero hosts up.

### D. TCP SYN Discovery — `-PS`

```
sudo nmap -PS -sn TARGET --reason --packet-trace
```

- `-PS` → Sends TCP SYN probes to selected ports.
    
- If no port is specified, Nmap uses its default TCP discovery port list.
    
- A `SYN/ACK` response is evidence that the host is reachable and the tested port is accepting connections.
    

**Your result:** The target returned `SYN/ACK` from TCP port 80, so Nmap reported the host as up.

### E. TCP ACK Discovery — `-PA`

```
sudo nmap -PA -sn TARGET --reason --packet-trace
```

- `-PA` → Sends TCP ACK probes.
    
- A TCP `RST` response indicates that the target or a responding network device is reachable.
    
- An ACK probe alone does not reliably determine whether a port is open or closed.
    

**Your result:** A TCP RST was received, and Nmap reported the host as up.

### F. UDP Discovery — `-PU`

```
sudo nmap -PU -sn TARGET --reason --packet-trace
```

- `-PU` → Sends UDP probes to selected ports.
    
- If no port is specified, Nmap uses its default UDP discovery port list.
    
- An ICMP Port Unreachable response can indicate that the target is reachable, even though the UDP port is closed.
    
- No response may mean filtering, packet loss, or an unresponsive target.
    

**Your results:**

- First target: no response; Nmap reported `Host seems down`.
    
- Second target: ICMP Port Unreachable was received; Nmap reported the host as up.
    

## 3. `-Pn` — Skip Host Discovery

```
sudo nmap -Pn -sn TARGET --reason
```

- `-Pn` → Treats the target as online without first verifying it through host discovery.
    
- `-sn` → Still disables the port scan.
    

**Important:** `Host is up, received user-set` means Nmap assumed the host was up because of `-Pn`. It does not confirm that the host actually responded.

Without `-sn`, `-Pn` tells Nmap to skip host discovery and proceed with the requested scan.

## 4. `--disable-arp-ping`

```
sudo nmap -PE -sn TARGET --disable-arp-ping
```

Disables ARP/ND discovery probes. This is most relevant to local-network discovery, where Nmap would normally use ARP for IPv4 targets on the local Ethernet network.

It does **not** disable ICMP Echo Requests or disable the target's firewall.

## 5. Understanding Your Results

|Probe|Response observed|Interpretation|
|---|---|---|
|`-PE`|ICMP Echo Reply|Host responded to the echo probe|
|`-PM`|No reply|No response to this probe|
|`-PP`|No reply|No response to this probe|
|`-PS`|TCP SYN/ACK|Host reachable; tested TCP port likely open|
|`-PA`|TCP RST|Host reachable; port state not established as open|
|`-PU`|No reply|Reachability remains uncertain|
|`-PU`|ICMP Port Unreachable|Host or responding network device is reachable|
|`-Pn`|`user-set`|Nmap assumed the host was up|

## 6. Why the Firewall Matters

A firewall can block or filter ICMP, TCP, or UDP probes. Therefore:

- Firewall enabled + no response → Nmap may report `Host seems down`.
    
- Firewall disabled + response received → Nmap may identify the host as up.
    
- One probe fails while another succeeds → The probes may be handled differently.
    

**Key point:** A failed discovery probe is not proof that a host is offline. Try another appropriate discovery method only on systems you are authorized to test.

## 7. Common Mistakes

**Incorrect spelling:**

```
--diable-arp-ping
```

**Correct spelling:**

```
--disable-arp-ping
```

If you type explanatory text such as `i checked...` directly into the terminal, Bash tries to execute it as a command. Record explanations in your notes instead.

## 8. Quick Revision

- `-PE` → ICMP Echo
    
- `-PM` → ICMP Address Mask
    
- `-PP` → ICMP Timestamp
    
- `-PS` → TCP SYN
    
- `-PA` → TCP ACK
    
- `-PU` → UDP
    
- `-Pn` → Assume host is up; skip discovery
    
- `-sn` → No port scan
    
- `--reason` → Explain the discovery result
    
- `--packet-trace` → Inspect sent and received packets
    

**Memory trick:** ICMP probes test different ICMP responses; TCP probes use TCP behavior; UDP probes can reveal reachability through ICMP error responses.