
## 1. `host`

**Purpose:** Performs basic DNS lookups.

```bash
host nptel.ac.in
```

**Use case:** Find the **IP address** and **mail servers (MX)** of a domain.

Example output:

```text
nptel.ac.in has address 8.233.49.88
nptel.ac.in mail is handled by ...
```

### Useful commands

```bash
host -t ns nptel.ac.in
```

→ Find **Name Servers (NS)**.

```bash
host -t mx nptel.ac.in
```

→ Find **Mail Servers (MX)**.

```bash
host -t ns nptel.ac.in ns-cloud-a3.googledomains.com.
```

→ Query a **specific DNS server**.

### Zone Transfer

```bash
host -l zonetransfer.me nsztm1.digi.ninja.
```

→ Attempts a **DNS Zone Transfer (AXFR)**.

If allowed, it can reveal many DNS records/subdomains.

In your NPTEL example:

```text
Host nptel.ac.in not found: 5(REFUSED)
```

→ Zone transfer was **refused**.

---

# 2. `dig`

**Purpose:** Detailed DNS query tool.

Basic:

```bash
dig nptel.ac.in
```

→ Get DNS information, including the **A record/IP address**.

### Short output

```bash
dig nptel.ac.in +short
```

→ Shows only the important answer.

Example:

```text
8.233.49.88
```

### Query Name Servers

```bash
dig nptel.ac.in -t ns
```

→ Finds **NS records**.

### Query Mail Servers

```bash
dig nptel.ac.in -t mx
```

→ Finds **MX records**.

### Zone Transfer

```bash
dig axfr zonetransfer.me @nsztm2.digi.ninja.
```

Breakdown:

```text
dig       → DNS query tool
axfr      → request zone transfer
zonetransfer.me → target domain
@server   → use this DNS server
```

If successful, it can reveal a large number of DNS records/subdomains.

Your test returned **52 records**.

> **Security point:** An improperly configured DNS server allowing AXFR can expose internal information.

---

# 3. DNS Record Types

These are important for enumeration:

|Record|Meaning|Information|
|---|---|---|
|`A`|IPv4 address|Domain → IPv4|
|`AAAA`|IPv6 address|Domain → IPv6|
|`NS`|Name Server|DNS servers|
|`MX`|Mail Exchange|Mail servers|
|`CNAME`|Canonical Name|Alias → another domain|
|`TXT`|Text record|Verification / other text|
|`SOA`|Start of Authority|Zone information|
|`PTR`|Pointer|IP → hostname|
|`SRV`|Service|Service + port information|

For example:

```bash
dig nptel.ac.in -t ns
```

→ `NS`

```bash
dig nptel.ac.in -t mx
```

→ `MX`

---

# 4. `dnsenum`

**Purpose:** Automates several DNS enumeration techniques.

Basic:

```bash
dnsenum nptel.ac.in
```

It can gather:

- IP addresses
    
- Name servers
    
- MX/mail servers
    
- Possible zone transfers
    
- Subdomains through brute force
    
- Reverse DNS information
    

Your `dnsenum` output discovered subdomains such as:

```text
archive.nptel.ac.in
beta.nptel.ac.in
dev.nptel.ac.in
forums.nptel.ac.in
staging.nptel.ac.in
```

### Help

```bash
dnsenum -h
```

Important options:

```bash
--dnsserver <server>
```

→ Use a specific DNS server.

```bash
-f <file>
```

→ Use a custom subdomain wordlist.

```bash
--enum
```

→ Shortcut for enumeration options.

```bash
--threads <number>
```

→ Number of parallel queries.

```bash
--subfile <file>
```

→ Save discovered subdomains to a file.

```bash
-o <file>
```

→ Save output in XML format.

---

# 5. DNS Zone Transfer — Important Concept

### Normal DNS lookup

```text
Attacker
   ↓
DNS Server
   ↓
"Give me IP of example.com"
   ↓
IP address
```

### Zone Transfer

```text
Attacker
   ↓
DNS Server
   ↓
"Give me the entire DNS zone"
   ↓
All allowed DNS records
```

Command:

```bash
dig axfr example.com @nameserver
```

or:

```bash
host -l example.com nameserver
```

### Why security testers care

A successful zone transfer may expose:

```text
subdomains
internal hosts
mail servers
VPN hosts
staging servers
development servers
IP addresses
other DNS records
```

Your `zonetransfer.me` test demonstrates this clearly.

---

# 6. What You Should Remember for NPTEL

### `host`

**Simple DNS lookup**

```bash
host example.com
```

### `dig`

**Detailed DNS querying**

```bash
dig example.com
```

### Specific DNS records

```bash
dig example.com -t ns
dig example.com -t mx
```

### Zone transfer

```bash
dig axfr example.com @nameserver
```

### Automated DNS enumeration

```bash
dnsenum example.com
```

### One-line memory trick

> **host = quick lookup → dig = detailed lookup → dnsenum = automated enumeration → AXFR = attempt to retrieve the DNS zone**


### DNSRecon

**Use case:**  
`dnsrecon` is a DNS enumeration tool used to gather information about a domain, such as **DNS records, nameservers, mail servers, subdomains, and possible zone transfers**.

**Basic command:**

```bash
dnsrecon -d example.com
```

**Example:**

```bash
dnsrecon -d nptel.ac.in
```

**Useful commands:**

```bash
# Enumerate DNS records
dnsrecon -d example.com

# Attempt DNS zone transfer
dnsrecon -d example.com -t axfr

# Brute-force subdomains using a wordlist
dnsrecon -d example.com -D subdomains.txt -t brt
```

**For cybersecurity:**  
Useful during the **Information Gathering / Enumeration** phase to discover the target's DNS infrastructure and possible subdomains.

**Memory:**  
`dnsrecon = automated DNS information gathering`