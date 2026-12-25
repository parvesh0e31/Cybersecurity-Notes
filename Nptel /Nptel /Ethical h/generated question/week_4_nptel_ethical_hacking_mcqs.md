WEEK 4 — Software Installation, Information Gathering, and NMAP Scanning

Q1. Which of the following best describes a "Hypervisor" in the context of setting up an ethical hacking laboratory?
A. A malicious software designed to compromise host systems.
B. A software that creates and runs virtual machines, allowing one host to support multiple guest OSs.
C. A dedicated hardware device used strictly for packet sniffing.
D. A built-in Kali Linux tool used for active reconnaissance.
Correct answer: B
Explanation: A Hypervisor (or Virtual Machine Monitor) is a software that creates and runs virtual machines (VMs), allowing one host computer to support multiple guest VMs by sharing resources.
Exam takeaway: Hypervisor = Creates and runs virtual machines (e.g., VMware, VirtualBox).

Q2. When setting up a network in VirtualBox, which mode should be enabled to seamlessly establish a connection between the host system and the systems installed inside the virtual box?
A. NAT (Network Address Translation) Mode
B. Host-Only Adapter Mode
C. Bridge Adapter Mode
D. Internal Network Mode
Correct answer: C
Explanation: While NAT separates the Virtual OS from the outside, the best option to establish a connection between the host and other systems inside the virtual box is to enable Bridge Adapter mode.
Exam takeaway: Bridge Adapter mode = Connects host directly with VirtualBox guest systems.

Q3. What is the primary purpose of "Metasploitable" machines in a laboratory setup?
A. They are used to host the primary hypervisor.
B. They are intentionally vulnerable virtual machines designed for exploit testing and general target practice.
C. They are secure versions of Linux used by attackers to hide their tracks.
D. They act as high-speed packet sniffers.
Correct answer: B
Explanation: Metasploitable machines (like Metasploitable 2 and 3) are intentionally vulnerable virtual machines designed for training, exploit testing, and target practice.
Exam takeaway: Metasploitable = Intentionally vulnerable machines for practice.

Q4. Which phase is considered the FIRST step before mounting any attack on a target network?
A. Privilege Escalation
B. Reconnaissance (Information Gathering)
C. Exploitation
D. Maintaining Access
Correct answer: B
Explanation: Reconnaissance is the process of collecting as much information as possible about a target network and is the first step before mounting any attack.
Exam takeaway: Reconnaissance = First step, collecting target information.

Q5. What is the key difference between Passive and Active Reconnaissance?
A. Passive reconnaissance involves direct communication with the target, while active does not.
B. Passive reconnaissance collects publicly available data without direct communication, while active communicates directly with the victim system.
C. Passive reconnaissance uses tools like NMAP, while active uses tools like Whois and archive.org.
D. There is no difference; both require sending packets directly to the victim.
Correct answer: B
Explanation: Passive reconnaissance collects information indirectly (without direct communication), whereas active reconnaissance collects information directly by communicating with the victim system.
Exam takeaway: Passive = Indirect/Public data; Active = Direct communication (risks detection).

Q6. Which passive reconnaissance tool allows an attacker to get a complete history of a website, including past updates and mirrored files?
A. Netcraft
B. Whois
C. archive.org
D. NMAP
Correct answer: C
Explanation: archive.org allows users to view the complete history of a website, go back to specific dates, and mirror websites to observe the directories used.
Exam takeaway: archive.org = Website history and previous versions.

Q7. Select ALL correct options. Which of the following pieces of information can typically be accessed using a Whois database lookup?
A. Domain owner
B. Open ports on the server
C. Contact number and Email ID
D. Name servers
Correct answer: A, C, D
Explanation: A Whois database lookup provides registration details, IP address, contact number, email ID, domain owner, name servers, and Regional Internet Registries. It does not scan for open ports.
Exam takeaway: Whois = Domain registration and ownership details.

Q8. If an attacker wants to find web pages that have a specific search term explicitly within the URL itself, which search engine operator should they use?
A. site:
B. intitle:
C. inurl:
D. cache:
Correct answer: C
Explanation: The "inurl:" operator finds pages on a site that have the targeted search term specifically in the URL.
Exam takeaway: inurl = search term inside the URL.

Q9. In Active Reconnaissance, the process of locating all domain name servers and their corresponding records for an organization to yield usernames and IPs is known as:
A. DNS and Mail Server Enumeration
B. Ping Sweeping
C. Reverse Engineering
D. Packet Sniffing
Correct answer: A
Explanation: DNS/Mail Server enumeration is the process of locating all DNS servers and their records, which can yield usernames, computer names, and IP addresses.
Exam takeaway: Enumeration = directed queries to gain detailed server records and IPs.

Q10. What is the generic command format to run NMAP on the command prompt?
A. nmap <target> [scan types] [options]
B. nmap [scan types] [options] <host or network>
C. scan-nmap <host> [options]
D. nmap-run [options] <target>
Correct answer: B
Explanation: The generic command to run NMAP is: nmap [scan types] [options] <host or network>.
Exam takeaway: NMAP syntax = nmap [scan types] [options] <target>.

Q11. In an NMAP ICMP Sweep (-PE option), what happens if the scanner sends an ICMP ECHO request (type 8) and receives no response?
A. The target is marked as ALIVE.
B. The target is marked as DOWN or filtered.
C. The target's firewall is bypassed.
D. The scanner automatically switches to an ARP sweep.
Correct answer: B
Explanation: If an ICMP ECHO reply (type 0) is received, the target is ALIVE. If no response is received, the target is marked as DOWN.
Exam takeaway: ICMP Sweep No Response = TARGET IS DOWN.

Q12. Why might the "Broadcast ICMP" host discovery technique fail to identify active hosts on a modern network?
A. It is too slow to execute.
B. It requires advanced decryption keys.
C. Most routers block broadcast ICMP requests and Windows ignores them.
D. It only works on Linux systems.
Correct answer: C
Explanation: The notes explicitly state that for Broadcast ICMP, most routers block this request, and Windows machines ignore these requests.
Exam takeaway: Broadcast ICMP = Often blocked by routers and ignored by Windows.

Q13. In Non-ECHO ICMP host discovery, which option is used to send an ICMP type 13 message (TIMESTAMP) to query the current time from the target?
A. -PE
B. -PM
C. -PP
D. -PU
Correct answer: C
Explanation: The -PP option is used to send an ICMP type 13 message (TIMESTAMP), whereas -PM is used for an Address Mask Request (type 17).
Exam takeaway: Nmap -PP = ICMP Timestamp request.

Q14. According to the notes, what is a major drawback of using a TCP Sweep for host discovery?
A. It cannot detect open ports.
B. It is easily blocked by basic antivirus software.
C. Firewalls can spoof a RESET packet for an IP address, making it unreliable.
D. It only works on port 80.
Correct answer: C
Explanation: A drawback of TCP sweep is that firewalls can spoof a RESET packet for an IP address, making the TCP Sweep unreliable.
Exam takeaway: TCP Sweep drawback = Firewalls spoofing RESET packets.

Q15. According to the provided notes, during a UDP Sweep using the `-PU` option, how does the scanner conclude that the target is ALIVE?
A. It receives an ICMP ECHO reply.
B. It receives an ICMP PORT UNREACHABLE message.
C. It receives no ICMP PORT UNREACHABLE message.
D. It receives a TCP SYN/ACK packet.
Correct answer: C
Explanation: The notes state: "If no ICMP PORT UNREACHABLE message is received -> TARGET IS ALIVE. If an ICMP PORT UNREACHABLE message is received -> TARGET IS DOWN."
Exam takeaway: In Nmap UDP sweep, NO ICMP Port Unreachable = Target Alive (based on the specific course notes).

Q16. Which NMAP port scanning technique completes the full 3-way handshake and is consequently very easy to detect by inspecting the system log?
A. TCP Connect scan
B. TCP SYN scan
C. TCP Stealth scan
D. FTP Bounce scan
Correct answer: A
Explanation: The TCP Connect scan uses the basic TCP connection establishment mechanism and completes the 3-way handshake, making it easy to detect in system logs.
Exam takeaway: TCP Connect scan = Completes handshake = easily logged/detected.

Q17. Which scan type is also known as "half-open scanning"?
A. TCP Connect scan
B. TCP SYN scan
C. TCP XMAS scan
D. UDP scan
Correct answer: B
Explanation: The TCP SYN scan does not establish a complete connection; it immediately terminates the connection by sending an RST when a SYN/ACK is received. Thus, it is called half-open scanning.
Exam takeaway: TCP SYN Scan = Half-open scanning.

Q18. In a TCP SYN scan, if the scanner receives an RST/ACK packet in response to its initial SYN packet, what is the state of the port?
A. OPEN
B. FILTERED
C. LISTENING
D. CLOSED (NON-LISTENING)
Correct answer: D
Explanation: In a SYN scan, if a SYN/ACK is received, the port is LISTENING (open). If an RST/ACK is received, the port is NON-LISTENING (closed).
Exam takeaway: SYN scan receives RST/ACK = Port is CLOSED.

Q19. Which Nmap scan uses the `-sT` option and actually uses both TCP SYN and TCP ACK packets?
A. TCP Connect scan
B. TCP SYN scan
C. TCP Stealth scan
D. TCP Null scan
Correct answer: A
Explanation: The TCP Connect scan is executed using the `-sT` option. It uses both TCP SYN and TCP ACK packets to complete the full handshake.
Exam takeaway: `-sT` = TCP Connect Scan.

Q20. Select ALL correct options. Which of the following are characteristics of a TCP Stealth Scan?
A. It completes the 3-way handshake to avoid firewall detection.
B. A response is sent back only by a closed port.
C. It determines what services do not exist and infers the ones that do.
D. It uses a very fast scan rate to overwhelm the target.
Correct answer: B, C
Explanation: A TCP Stealth scan (like FIN, XMAS, Null) relies on Inverse Mapping where a response (RESET) is sent back ONLY by a closed port. It uses a slow scan rate to avoid detection and does not complete the handshake.
Exam takeaway: Stealth scan / Inverse mapping = Only closed ports respond.

Q21. According to RFC793, how should an open port behave if it receives a TCP packet with the FIN flag set (a stealth probe)?
A. It should reply with a SYN/ACK packet.
B. It should reply with a RESET packet.
C. It should ignore the packet.
D. It should crash.
Correct answer: C
Explanation: According to RFC793 handling of wrong packets: Closed ports reply with a RESET packet. Open ports ignore any packet in question.
Exam takeaway: In stealth scans, open ports ignore the wrong packet (no response).

Q22. Which Nmap command option is used to perform an FTP Bounce scan?
A. `-sS`
B. `-sT`
C. `-sN`
D. `-b`
Correct answer: D
Explanation: The FTP bounce scan is executed using the `-b <FTP relay host>` option. `-sS` is SYN, `-sT` is Connect, `-sN` is Null.
Exam takeaway: `-b` = FTP bounce scan.

Q23. Which Nmap command option instructs the scanner to treat all hosts as online and skip the host discovery phase entirely?
A. `-sL`
B. `-sP`
C. `-PN`
D. `-O`
Correct answer: C
Explanation: The `-PN` (or `-Pn`) option treats all hosts as online and skips the ping/host discovery step. `-sL` is list scan, `-sP` is ping scan.
Exam takeaway: `-PN` (or `-Pn`) = Skip host discovery.

Q24. An attacker wants to scan a target network but wants to limit the scan to only the 100 most common ports to save time. Which Nmap option should be used?
A. `-F`
B. `--top-ports 100`
C. `-p 1-100`
D. `-sV`
Correct answer: B
Explanation: The `--top-ports <number>` option scans the specified number of the most common ports. `-F` scans fewer ports than the default (Fast mode), but `--top-ports` specifically lets you specify the number.
Exam takeaway: `--top-ports <n>` = Scans top 'n' most common ports.

Q25. Which Nmap option enables OS detection?
A. `-sV`
B. `-O`
C. `-A`
D. `-sO`
Correct answer: B
Explanation: The `-O` option enables OS detection. `-sV` is for Service/Version detection, and `-sO` is for IP protocol scan.
Exam takeaway: `-O` = OS detection.

Q26. What type of response indicates a Windows operating system when a FIN/PSH/URG packet is sent to a closed port during TCP/IP fingerprinting?
A. An ACK with the same sequence number.
B. An ACK with sequence number + 1.
C. An ICMP_PORT_UNREACHABLE message with TOS = 0.
D. No response at all.
Correct answer: B
Explanation: During OS fingerprinting, sending a FIN/PSH/URG to a closed port results in most OSs returning an ACK with the same sequence number, whereas Windows returns an ACK with sequence number + 1.
Exam takeaway: Windows fingerprinting = ACK with sequence number + 1.

Q27. When using NMAP scripts, which generic command format allows you to run a specific script against a target?
A. `nmap -sC <script name> <target>`
B. `nmap --script <script name> <target>`
C. `nmap -script-run <script name> <target>`
D. `nmap --vuln <script name> <target>`
Correct answer: B
Explanation: A script can be run using the command: `nmap --script <script name> <port # if required> <target>`.
Exam takeaway: `--script` executes specific NMAP scripts.

Q28. Which of the following is considered a valid reconnaissance countermeasure?
A. Releasing critical internal topology data publicly to confuse attackers.
B. Enabling directory listing on web servers.
C. Using split DNS and restricting zone transfers.
D. Always using standard, predictable port numbers for backend services.
Correct answer: C
Explanation: Valid countermeasures include: using split DNS, restricting zone transfers, disabling directory listing, encrypting passwords, and using footprint techniques to remove sensitive info.
Exam takeaway: Restrict zone transfers and split DNS prevent attackers from mapping the network.

Q29. How can a scanner avoid detection by an Intrusion Detection System (IDS) during a port scan? (Select ALL correct options)
A. Scanning ports sequentially from 1 to 65535.
B. Randomizing the sequence of ports being scanned.
C. Performing a slow scan (e.g., 2 packets/day/site) to stay below the detection threshold.
D. Using coordinated scans from multiple scanners.
Correct answer: B, C, D
Explanation: Scanners avoid detection by randomizing port sequences, scanning slowly to stay under IDS thresholds, using spoofed addresses, and executing coordinated scans from multiple hosts.
Exam takeaway: Slow, randomized, and coordinated scans evade IDS.

Q30. If an administrator notices several ICMP Type 17 messages hitting the network's diskless workstations during boot time, what type of NMAP host discovery is likely being attempted by an attacker?
A. ICMP Timestamp request (-PP)
B. Address Mask request (-PM)
C. Broadcast ICMP
D. UDP Sweep (-PU)
Correct answer: B
Explanation: ICMP type 17 is an Address Mask Request, triggered in Nmap via the `-PM` option, and is notably used by diskless workstations during booting.
Exam takeaway: `-PM` = Address Mask Request (ICMP Type 17).