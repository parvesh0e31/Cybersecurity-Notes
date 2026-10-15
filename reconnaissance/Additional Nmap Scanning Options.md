# Additional Nmap Scanning Options

## 1. Specify a Port Range — `-p`

```
sudo nmap -sT -p10-25 TARGET
```

Scans TCP ports 10 through 25.

```
sudo nmap -p1-10 TARGET
```

Scans ports 1 through 10.

```
sudo nmap -sT -p10-25 -Pn TARGET
```

Skips host discovery and scans the specified TCP ports.

## 2. `--open` — Show Open Ports

```
sudo nmap -sT -p10-25 -Pn --open TARGET
```

Displays only ports that Nmap classifies as open or potentially open, rather than listing every port state.

**Use case:** Focus your review on potentially accessible services.

## 3. `-F` — Fast Scan

```
sudo nmap -F TARGET
```

Scans a smaller set of commonly used ports instead of Nmap's default 1,000 most common TCP ports.

**Correction:** `-F100` is not the standard syntax for scanning 100 ports. To scan the first 100 ports, use:

```
sudo nmap -p1-100 TARGET
```

## 4. `-r` — Sequential Port Scanning

```
sudo nmap -r TARGET
```

Scans ports sequentially instead of randomizing their order.

**Important:** `-r` controls port order. It does not specify a target IP range.

## 5. `-A` — Aggressive Detection Options

```
sudo nmap -A TARGET
```

Enables several detection features:

- OS detection
    
- Service/version detection
    
- Default script scanning
    
- Traceroute
    

`-A` can generate more network traffic and take longer than a basic scan.

Use it only on authorized targets.

## 6. Scan Multiple Targets or an IP Range

```
sudo nmap -sT 192.168.244.136 172.17.0.1
```

Scans two specified targets.

```
sudo nmap -sT 192.168.244.136-250
```

Scans the addresses from `192.168.244.136` through `192.168.244.250`.

```
sudo nmap -sT 192.168.244.0-250
```

Scans the addresses from `192.168.244.0` through `192.168.244.250`.

Use IP ranges only when the entire range is within your authorized lab or assessment scope.

## 7. Common Command Mistakes

|Incorrect or questionable input|Correction|
|---|---|
|`-O` used when saving output|Use `-oN filename.txt` for normal output|
|`-F100`|Use `-p1-100` to scan ports 1–100|
|`--rason`|Correct spelling: `--reason`|
|`--disable -arp-ping`|Correct option: `--disable-arp-ping`|
|`92.168.244.136`|Check whether you meant `192.168.244.136`|

**Important:** Do not automatically replace an IP address based on a guess. Verify the address before scanning.

## 8. Quick Revision

|Option|Purpose|
|---|---|
|`-p22`|Scan TCP port 22 by default|
|`-p10-25`|Scan ports 10–25|
|`-F`|Fast scan of common ports|
|`-r`|Scan ports in sequential order|
|`--open`|Filter results to open or potentially open ports|
|`-A`|OS detection, version detection, default scripts and traceroute|
|`-Pn`|Skip host discovery|
|`-sT`|TCP Connect scan|
|`-sV`|Service/version detection|
|`-O`|OS detection|

**Memory:** `-p` selects ports, `-F` scans fewer common ports, `-r` changes port order, and `-A` enables several advanced detection features.