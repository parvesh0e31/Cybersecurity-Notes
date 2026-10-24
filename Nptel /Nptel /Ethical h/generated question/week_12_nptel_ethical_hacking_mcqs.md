WEEK 12 — The NMAP Tool and Network Analysis using Wireshark

Q1. Who developed the NMAP tool and in which year was it originally released?
A. Linus Torvalds in 1991
B. Gordon Lyon in 1997
C. Kevin Mitnick in 1995
D. Tim Berners-Lee in 1989
Correct answer: B
Explanation: According to the notes, NMAP is a well-known security scanner developed by Gordon Lyon in 1997.
Exam takeaway: NMAP was developed by Gordon Lyon in 1997.

Q2. Which of the following represents the four main features of NMAP?
A. Packet Sniffing, Proxy Preparation, SQL Injection, Buffer Overflow
B. Host Discovery, Port Scanning, Service/Version Detection, OS Detection
C. Mac Flooding, ARP Poisoning, DHCP Starvation, Route Tracing
D. Firewall Bypassing, Password Cracking, Cross-Site Scripting, DNS Spoofing
Correct answer: B
Explanation: The main features of NMAP are Host Discovery, Port Scanning, Service and Version Detection, and OS Detection.
Exam takeaway: NMAP's core capabilities are Host Discovery, Port Scanning, Service/Version Detection, and OS Detection.

Q3. When performing Host Discovery using ICMP Sweep in NMAP, which option sends an ICMP ECHO request (type 8)?
A. -PM
B. -PP
C. -PE
D. -PU
Correct answer: C
Explanation: The -PE option is used to perform an ICMP echo sweep, sending an ICMP ECHO request (type 8) to see if the target is alive.
Exam takeaway: -PE = ICMP Echo Request sweep.

Q4. Which NMAP option is used to discover hosts by sending an ICMP Address Mask Request (type 17)?
A. -PM
B. -PP
C. -PE
D. -PS
Correct answer: A
Explanation: The -PM option is used to send ICMP Address Mask Requests (type 17), a feature often used by diskless workstations during booting.
Exam takeaway: -PM = ICMP Address Mask Request.

Q5. In an NMAP UDP sweep (-PU), how does the scanner determine that a target host is ALIVE?
A. The target replies with an ICMP ECHO reply.
B. The target replies with a TCP SYN/ACK packet.
C. The scanner receives NO ICMP PORT UNREACHABLE message.
D. The scanner receives an ICMP PORT UNREACHABLE message.
Correct answer: C
Explanation: In a UDP sweep, if no ICMP PORT UNREACHABLE message is received, the target is marked as ALIVE. If it is received, the target is marked as DOWN (or the port is considered closed).
Exam takeaway: No ICMP Port Unreachable = Target is ALIVE in UDP sweep.

Q6. What is the function of the `-sL` option in NMAP?
A. It performs a stealth scan to evade firewalls.
B. It lists the IP addresses of the targets to scan without sending any packets to determine if they are online.
C. It performs a service version detection scan.
D. It actively sweeps the network using TCP ACK packets.
Correct answer: B
Explanation: The `-sL` option stands for List Scan, which simply lists the targets (IP addresses or hostnames) to scan without actually pinging or scanning them.
Exam takeaway: -sL = List Scan (enumerates IPs without actively probing).

Q7. Which NMAP option should an attacker use to skip the host discovery phase entirely, treating all targets as online?
A. -sP
B. -sL
C. -Pn (or -PN)
D. -F
Correct answer: C
Explanation: The `-Pn` (or `-PN`) option instructs NMAP to treat all hosts as online and skip the host discovery (ping) phase. This is useful when a firewall blocks ping probes.
Exam takeaway: -Pn = Skip host discovery (treat as online).

Q8. What does the `-F` option do when executing an NMAP port scan?
A. Forces the scan to bypass the firewall.
B. Performs a Fast mode scan, scanning fewer ports than the default scan.
C. Finds the MAC address of the target.
D. Floods the target with UDP packets.
Correct answer: B
Explanation: The `-F` option activates Fast mode, which scans fewer ports than the default NMAP port scan, speeding up the process.
Exam takeaway: -F = Fast mode (scans fewer ports).

Q9. Which NMAP option is used to perform an IP Protocol scan, identifying which IP protocols (TCP, ICMP, IGMP, etc.) are supported by the target?
A. -sO
B. -sV
C. -O
D. -sP
Correct answer: A
Explanation: The `-sO` option is used to perform an IP protocol scan. `-O` is for OS detection, and `-sV` is for version detection.
Exam takeaway: -sO = IP Protocol scan.

Q10. If NMAP's standard OS detection cannot definitively identify the target's operating system, which option can be used to force NMAP to guess the OS more aggressively?
A. --osscan-limit
B. --osscan-guess
C. --version-light
D. --version-all
Correct answer: B
Explanation: The `--osscan-guess` option tells NMAP to guess the OS more aggressively when standard detection yields ambiguous results.
Exam takeaway: --osscan-guess = Aggressive OS guessing.

Q11. Which option allows an attacker to limit OS detection to only promising targets, saving time during a large network scan?
A. --osscan-guess
B. --osscan-limit
C. --version-light
D. --top-ports
Correct answer: B
Explanation: The `--osscan-limit` option limits OS detection to promising targets (typically those with at least one open and one closed TCP port).
Exam takeaway: --osscan-limit = Restrict OS detection to promising targets.

Q12. Select ALL correct options. Which of the following NMAP scan types are classified as TCP Stealth scans (Inverse Mapping)?
A. TCP Null scan (-sN)
B. TCP Connect scan (-sT)
C. TCP FIN scan (-sF)
D. TCP Xmas scan (-sX)
Correct answer: A, C, D
Explanation: TCP Null (-sN), FIN (-sF), and Xmas (-sX) scans are stealth scans that rely on inverse mapping (where only closed ports respond with an RST). TCP Connect (-sT) completes the 3-way handshake and is not considered a stealth inverse mapping scan.
Exam takeaway: Null, FIN, and Xmas scans are stealth scans exploiting RFC 793 anomalies.

Q13. In a TCP Stealth scan (like FIN or Xmas), how does the scanner infer that a port is OPEN?
A. The target replies with a SYN/ACK.
B. The target replies with a RESET (RST) packet.
C. The target ignores the packet and provides no response.
D. The target replies with an ICMP Port Unreachable message.
Correct answer: C
Explanation: In inverse mapping (stealth scans), according to RFC 793, closed ports reply with a RESET (RST) packet, while open ports ignore the incorrect packet and provide no response.
Exam takeaway: Stealth scans: No response = Port OPEN; RST = Port CLOSED.

Q14. Which NMAP option is used to explicitly detect the version of the service running on an open port?
A. -O
B. -sV
C. -sO
D. -sT
Correct answer: B
Explanation: The `-sV` option is used to probe open ports to determine service/version information.
Exam takeaway: -sV = Service / Version Detection.

Q15. To avoid detection by Intrusion Detection Systems (IDS), which of the following techniques can a scanner employ?
Select ALL correct options.
A. Perform a slow scan (e.g., 2 packets/day/site) to stay below detection thresholds.
B. Randomize the sequence of ports being scanned.
C. Always scan sequentially from port 1 to 65535.
D. Use coordinated scans from multiple scanners.
Correct answer: A, B, D
Explanation: Scanners avoid detection by randomizing the sequence of ports, scanning extremely slowly, using spoofed addresses, and executing coordinated scans. Sequential scanning (C) makes detection much easier.
Exam takeaway: IDS evasion = Slow scans, randomized ports, coordinated scanning.

Q16. What does the NMAP option `--version-trace` do?
A. It traces the route of packets to the target.
B. It shows detailed version scan activity for debugging purposes.
C. It limits version detection to intensity level 2.
D. It tracks the MAC address of the target over time.
Correct answer: B
Explanation: The `--version-trace` option displays detailed version scan activity, which is primarily used for debugging.
Exam takeaway: --version-trace = Debugging output for version scanning.

Q17. A security analyst wants to scan the 10 most commonly used ports on a target system. Which NMAP option accomplishes this?
A. -F 10
B. -p 1-10
C. --top-ports 10
D. -sV 10
Correct answer: C
Explanation: The `--top-ports <number>` option instructs NMAP to scan the specified number of the most commonly used ports.
Exam takeaway: --top-ports <n> scans the 'n' highest-probability ports.

Q18. Which NMAP command option is used to prevent the tool from randomizing the order of ports scanned, forcing it to scan ports consecutively?
A. -F
B. -r
C. -n
D. -PN
Correct answer: B
Explanation: The `-r` option tells NMAP to scan ports consecutively rather than randomizing the order, which is the default behavior.
Exam takeaway: -r = Scan ports consecutively (no randomization).

Q19. Which NMAP script is used to detect if a target is infected with malware by checking specific headers and responses?
A. --script vuln
B. --script smb-brute.nse
C. --script http-methods
D. --script http-malware-host
Correct answer: D
Explanation: The `--script http-malware-host` option is used to detect malware infections on a web server by examining responses.
Exam takeaway: http-malware-host = Nmap script to detect malware presence.

Q20. In Wireshark, if you enter an invalid syntax into the display filter bar, how does the interface visually notify you?
A. A pop-up error dialog appears.
B. The filter bar background turns red.
C. The filter bar background turns green.
D. The text color changes to yellow.
Correct answer: B
Explanation: In Wireshark, for a correct filter, the bar turns green. For a wrong filter, it turns red.
Exam takeaway: Wireshark filter bar: Green = Valid; Red = Invalid.

Q21. Which Wireshark menu contains the "Follow TCP Stream" option, allowing a user to see the complete reconstructed payload of a TCP connection?
A. File Menu
B. Edit Menu
C. View Menu
D. Analyze Menu
Correct answer: D
Explanation: The "Follow -> TCP Stream" option is located under the Analyze Menu (or by right-clicking a packet and selecting Follow).
Exam takeaway: Analyze Menu -> Follow TCP/HTTP Stream.

Q22. Which menu in Wireshark should be used to change the coloring rules of the packets displayed in the packet list pane?
A. View Menu
B. Capture Menu
C. Statistics Menu
D. Edit Menu
Correct answer: A
Explanation: The View menu in Wireshark is used to manage the look of the windows, expand/collapse details, and handle the coloring rules of packets.
Exam takeaway: View Menu = Coloring Rules and Interface Appearance.

Q23. In Wireshark, which menu allows you to set or unset a "Time Reference" for analyzing packet delays?
A. Analyze Menu
B. View Menu
C. Edit Menu
D. Statistics Menu
Correct answer: C
Explanation: The Edit menu contains options for finding packets, marking packets, and setting/unsetting the Time Reference.
Exam takeaway: Edit Menu = Time Reference, Find, Mark.

Q24. A network administrator wants to display only the packets destined for or originating from the IP address `192.0.2.1` in Wireshark. Which of the following is the correct display filter syntax?
A. `ip.address = 192.0.2.1`
B. `ip.addr == 192.0.2.1`
C. `host 192.0.2.1`
D. `ip 192.0.2.1`
Correct answer: B
Explanation: In Wireshark, the correct display filter syntax to filter by IP address is `ip.addr == 192.0.2.1`.
Exam takeaway: Wireshark IP filter = `ip.addr == <IP>`.

Q25. Which of the following Wireshark filters will successfully display packets that use either TCP port 80 OR UDP port 80?
A. `tcp.port = 80 AND udp.port = 80`
B. `tcp.port == 80 | udp.port == 80`
C. `tcp.port == 80 || udp.port == 80`
D. `port 80`
Correct answer: C
Explanation: The double pipe `||` is the logical OR operator in Wireshark display filters. The correct syntax is `tcp.port == 80 || udp.port == 80`.
Exam takeaway: Wireshark logical OR = `||`.

Q26. Which Wireshark feature, found under the Statistics menu, displays a tree view showing the percentage of packets and bytes corresponding to different protocols (e.g., Ethernet -> IP -> TCP -> HTTP)?
A. Conversations
B. Endpoints
C. Protocol Hierarchy
D. Capture File Properties
Correct answer: C
Explanation: The "Protocol Hierarchy" under the Statistics menu displays a hierarchical tree view of protocol statistics (percent packets, bytes, etc.).
Exam takeaway: Protocol Hierarchy = Tree view of protocol percentages.

Q27. You want to view the full hardware and OS details of the machine that captured the pcap file, as well as the capture duration. Which Wireshark option provides this?
A. Statistics -> Capture File Properties
B. Analyze -> Expert Information
C. View -> Internals
D. Edit -> Configuration Profiles
Correct answer: A
Explanation: "Capture File Properties" under the Statistics menu shows the full system detail of the capturing machine, duration, interface used, and OS details.
Exam takeaway: Capture File Properties = Machine and capture file metadata.

Q28. The Wireshark "Telephony" menu is specifically designed to provide analysis for which type of network traffic?
A. HTTPS web traffic
B. Encrypted SSH tunneling
C. Media streaming and VoIP calls (e.g., SIP, RTP)
D. SQL database queries
Correct answer: C
Explanation: The Telephony menu provides analysis for telephony and media streaming-related network traffic, tracking details for VoIP calls (start time, initiator IP, etc.).
Exam takeaway: Telephony Menu = VoIP and Media Streaming analysis.

Q29. A user captures an HTTP session in Wireshark, right-clicks a packet, and selects "Follow -> HTTP Stream". What is the primary benefit of this action?
A. It encrypts the payload to prevent unauthorized viewing.
B. It reconstructs and displays the complete application-layer payload (data details) of the connection in a readable format.
C. It applies a permanent firewall rule to block the source IP.
D. It resets the TCP connection automatically.
Correct answer: B
Explanation: Following a stream reconstructs the fragmented packets into a complete, readable transcript of the application-layer conversation (like HTML or text).
Exam takeaway: Follow Stream = View the complete, reconstructed payload.

Q30. What does the NMAP option `-n` accomplish during a scan?
A. It never performs DNS resolution, which speeds up the scan.
B. It forces NMAP to use the OS's native DNS resolver.
C. It performs a Null scan against the target ports.
D. It actively resolves all IP addresses to hostnames.
Correct answer: A
Explanation: The `-n` option tells NMAP to never do DNS resolution. Avoiding reverse-DNS lookups significantly speeds up the scanning process.
Exam takeaway: -n = Never do DNS resolution.