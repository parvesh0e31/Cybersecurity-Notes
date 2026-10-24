

WEEK 9 — Packet Sniffing, Social Engineering, and DoS Attacks

  

Q1. In the context of packet sniffing, what must be done to the Network Interface Card (NIC) to allow it to read all traffic on the network segment irrespective of the sender and receiver? A. It must be set to stealth mode. B.It must be set to promiscuous mode. C. It must be configured with a static ARP table. D. It must bypass the data-link layer. Correct answer: B Explanation: While running a sniffer like Wireshark, the machine's NIC is put into promiscuous mode, allowing it to capture all traffic on the network segment it is connected to. Exam takeaway: Promiscuous mode allows a NIC to capture all network traffic, not just traffic addressed to it.

  

Q2. What level of system privilege is required to set a Network Interface Card (NIC) to promiscuous mode for packet sniffing? A. Guest privileges B. Standard user privileges C. Root privileges D. Remote execution privileges Correct answer: C Explanation: According to the notes, setting the NIC to promiscuous mode requires root (administrative) privileges. Exam takeaway: Packet sniffing tools require root/admin privileges to change NIC hardware modes.

  

Q3. When using Wireshark, how does the filter bar visually indicate that the entered filter syntax is incorrect?A. The filter bar turns yellow. B. The filter bar turns red. C. A pop-up window appears. D. The filter text becomes crossed out. Correct answer: B Explanation: For a correct filter, the bar converts from white to green.For a wrong filter, it is shown as red. Exam takeaway: Wireshark filter bar: Green = valid syntax, Red = invalid syntax.

  

Q4. Which of the following is considered an effective countermeasure against packet sniffing on a Local Area Network? Select ALL correct options. A. Using a hub instead of a switch. B. Permanently adding the MAC address of the gateway to the ARP cache. C. Using IPv6 instead of IPv4. D. Using SFTP instead of FTP.Correct answer: B, C, D Explanation: Countermeasures include using a switch (not a hub), using IPv6, using SFTP (encrypted), and using static IP/ARP entries or permanently adding the gateway's MAC to the ARP cache. Exam takeaway: Switches, IPv6, static ARP tables, and encrypted protocols (SFTP, SSH, HTTPS) prevent sniffing.

  

Q5. Which Nmap command and script is used to detect if a target on a local Ethernet has its network card running in promiscuous mode? A. `nmap --script=promisc-detect` B. `nmap --script=sniffer-detect` C. `nmap -sP --detect-sniffer` D. `nmap --script=vulnerability-scan` Correct answer: B Explanation: Nmap's NSE script `sniffer-detect` allows checking if a target's NIC is in promiscuous mode. The exact command is `nmap --script=sniffer-detect [Target IP]`. Exam takeaway: Use `--script=sniffer-detect` in Nmap to find active sniffers on the network.

  

Q6. Ettercap is a powerful network security tool. According to the notes, what unique capability does Ettercap possess regarding SSH connections? A. It is the only tool that can brute-force SSH2 connections. B. It is the first software capable of sniffing an SSH1 connection in full duplex. C. It completely decrypts SSH3 traffic in real-time. D. It prevents SSH traffic from leaving the local network. Correct answer: B Explanation: Ettercap is recognized as the first software capable of sniffing an SSH1 connection in full duplex, capturing usernames,passwords, and data. Exam takeaway: Ettercap = First to sniff SSH1 in full duplex.

  

Q7. In BurpSuite, which module is specifically designed for manipulating and reissuing HTTP requests and analyzing the application's response? A. Spider B. Intruder C. Repeater D. Proxy Correct answer: C Explanation: The "Repeater" module in BurpSuite is used for manipulating and reissuing HTTP requests and analyzing application responses. Exam takeaway: BurpSuite Repeater = manual manipulation and reissuing of HTTP requests.

  

Q8. Which BurpSuite module is used for automating customized attacks against web applications? A. Spider B. Intruder C. Proxy D. Scanner Correct answer: B Explanation: The "Intruder" module in BurpSuite is used for automating customized attacks against web applications. Exam takeaway: BurpSuite Intruder = automated customized attacks.

  

Q9. What is the correct chronological order of the four phases of a Social Engineering Attack? A. Develop Relationship -> Select Victim -> Research on Target -> Exploit B. Research on Target -> Select Victim -> Develop Relationship -> Exploit C. Select Victim -> Research on Target -> Exploit -> Develop Relationship D.Research on Target -> Develop Relationship -> Select Victim -> Exploit Correct answer: B Explanation: The four phases are: 1. Research on Target Company, 2. Select Victim, 3. Develop Relationship, 4. Exploit the Relationship. Exam takeaway: Social engineering follows a strict path: Research -> Select -> Build trust (Relationship) -> Exploit.

  

Q10. An attacker approaches a company building and tells an employee, "I forgot my ID badge at home.Please help me," and the employee intentionally lets them through the secure door. Which specific social engineering technique is this? A. Tailgating B. Piggybacking C. Impersonation D. Shoulder Surfing Correct answer: B Explanation: Piggybacking occurs when an authorized person allows (intentionally or unintentionally) an unauthorized person to pass. Tailgating is when an unauthorized person closely follows an authorized person without their explicit help, often wearing a fake ID. Exam takeaway: Piggybacking relies on the victim's consent/help; Tailgating relies on sneaking in behind them.

  

Q11. A situation in which an attacker presents himself as an authority figure, causing the target to actively seek his advice and offer the sensitive information he needs, is known as: A. Reverse Social Engineering B. Spear Phishing C. Authority Exploitation D. Impersonation Correct answer: A Explanation: Reverse Social Engineering involves the attacker establishing authority so the victim comes to _them_ voluntarily with sensitive information seeking advice or help. Exam takeaway: Reverse Social Engineering = the victim approaches the attacker.

  

Q12. Which of the following is considered a "Computer-based" Social Engineering attack? Select ALL correct options. A. Pop-up Windows B. Eavesdropping C. Chain Letters D. Instant Chat Messenger Correct answer: A,C, D Explanation: Pop-up windows, Chain Letters, and Instant Chat Messengers are classified under computer-based social engineering. Eavesdropping is a human-based social engineering technique. Exam takeaway: Human-based SE involves physical presence (eavesdropping, shoulder surfing). Computer-based SE relies on software/internet mediums.

  

Q13. How does "Spear Phishing" differ from general "Phishing"? A. Spear phishing relies on SMS messages instead of emails. B. Spear phishing is a direct, targeted attack aimed at a specific individual or small group. C.Spear phishing uses malicious mobile apps. D. Spear phishing only targets high-level executives (CEOs).Correct answer: B Explanation: Spear phishing is a direct, targeted phishing attack aimed at specific individuals within an organization, utilizing specialized content. (Targeting only CEOs is specifically known as "Whaling", though not explicitly named in these notes). Exam takeaway: Phishing = broad net; Spear Phishing = targeted at specific people.

  

Q14. In mobile-based social engineering, attackers often send messages appearing to be from a bank,claiming there is an urgent need to call a specific number. What is the primary purpose of this attack? A. To install a rootkit on the mobile device. B. To get the victim to call and verbally provide credit/debit card numbers.C. To redirect the user to a fake mobile app store. D. To deplete the user's SMS balance. Correct answer: B Explanation: The notes describe using SMS to send an urgent message so the victim calls the attacker, who then asks for sensitive information like credit/debit card numbers. Exam takeaway: Malicious SMS often relies on creating a false sense of urgency to extract financial details over the phone.

  

Q15. Which of the following is NOT a recommended countermeasure against social engineering attacks? A.Using two-factor authentication for VPNs. B. Running user-level applications on the highest privileges to ensure proper updates. C. Categorizing information as top secret, proprietary, or public. D. Conducting background checks before hiring. Correct answer: B Explanation: To defend against privilege escalation and social engineering, you should run user-level applications on the _least_ privileges, not the highest. Exam takeaway: Always enforce the principle of "least privilege."

  

Q16. What is the defining characteristic of a Denial-of-Service (DoS) attack? A. Modifying data in transit to deceive the recipient. B. Overloading a victim's system resources to prevent access by legitimate users. C.Sniffing passwords over a local area network. D. Gaining root access to a web server. Correct answer: B Explanation: A DoS attack reduces, restricts, or prevents accessibility of system resources to legitimate users by flooding the system with non-legitimate requests. Exam takeaway: DoS = Exhausting resources to deny access to legitimate users.

  

Q17. In a SYN Flooding attack, what specific mechanism of the TCP protocol is exploited? A. The sequence number prediction. B. The "listen queue" tracking partially-opened connections. C. The FIN-WAIT-2 state timeout. D. The window advertisement size. Correct answer: B Explanation: SYN flooding takes advantage of how hosts implement the TCP 3-way handshake. A host must keep track of partially-opened connections in a "listen queue." The attacker exploits the small size of this queue by sending multiple SYN requests and never replying to the SYN/ACK. Exam takeaway: SYN Flooding directly targets and exhausts the target's "listen queue."

  

Q18. How does a standard "SYN Attack" (as defined in the notes) primarily prevent the target machine from completing the connection? A. It sends a malformed ACK packet that crashes the server. B. It sends SYN packets with fake (spoofed) source IP addresses. C. It fragments the SYN packet into sizes smaller than the MTU. D. It sends the SYN packet to a broadcast address. Correct answer: B Explanation: In a SYN Attack, the attacker sends a large number of SYN packets with fake source IP addresses. The target sends SYN/ACKs to these fake addresses and waits for an ACK that never comes. Exam takeaway: Fake source IP addresses ensure the final ACK in the 3-way handshake is never sent.

  

Q19. Which of the following tools is designed to perform a "low and slow" DDoS attack by sending partial HTTP requests and holding connections open without completing them? A. Low Orbit Ion Cannon (LOIC) B.Nmap C. Slowloris D. R.U.D.Y. Correct answer: C Explanation: Slowloris is a highly effective tool that works by opening thousands of connections to a web server and holding them open by sending partial HTTP requests that are never completed. Exam takeaway: Slowloris = Partial HTTP requests, low bandwidth requirement.

  

Q20. What is the primary attack mechanism used by the R.U.D.Y. (R U Dead Yet?) tool? A. Sending massive UDP floods to the target. B. Submitting legitimate HTTP POST requests with abnormally long content-length headers and injecting data one byte at a time. C. Sending fragmented ICMP packets larger than 65,536 bytes.D. Sending partial HTTP GET requests to exhaust the listen queue. Correct answer: B Explanation: R.U.D.Y.browses the target, detects embedded web forms, sends an HTTP POST request with a massive 'content-length', and injects form information one byte at a time. Exam takeaway: R.U.D.Y. targets web forms using slow, byte-by-byte HTTP POST injections.

  

Q21. Which tool turns a computer's network connection into a "firehose of garbage requests" (UDP, TCP, or HTTP) to disrupt a target server's services? A. Slowloris B. R.U.D.Y. C. Low Orbit Ion Cannon (LOIC) D.Ettercap Correct answer: C Explanation: LOIC is a network stress testing and DoS tool that sends a massive flood (firehose) of garbage UDP, TCP, or HTTP requests to the target. Exam takeaway: LOIC = Brute-force firehose of garbage packets.

  

Q22. Which of the following are valid countermeasures to defend against DoS and DDoS attacks? Select ALL correct options. A. Replicate servers to provide failsafe protection. B. Increase bandwidth on critical connections. C. Disable unnecessary services and unused applications. D. Reply to all partially-opened connections immediately with an RST packet. Correct answer: A, B, C Explanation: The notes explicitly recommend shutting down services during an attack, installing AV, increasing awareness, disabling unnecessary services, increasing bandwidth on critical connections, and replicating servers. Option D is not a standard countermeasure listed in the notes. Exam takeaway: Mitigation involves increasing capacity (bandwidth/replication) and reducing attack surface (disabling unused services).

  

Q23. Which term describes a huge network of compromised systems used by an attacker to launch coordinated denial-of-service attacks? A. Phishing net B. Botnet C. Proxy chain D. Rainbow table Correct answer: B Explanation: A botnet is a huge network of compromised systems (running bots) used by an attacker to perform automated tasks like DDoS attacks. Exam takeaway: Botnet = Army of compromised zombie computers.

  

Q24. In the context of password cracking, what is a "Rainbow Table"? A. A list of default manufacturer passwords. B. A precomputed table containing word lists and their corresponding hash values. C. A hardware device used to intercept wireless keystrokes. D. A tool that captures raw network traffic to extract passwords in cleartext. Correct answer: B Explanation: A rainbow table is a precomputed table that contains word lists (like dictionary files) and their hash values to rapidly crack passwords. Exam takeaway: Rainbow Tables = Precomputed hashes for fast cracking.

  

Q25. Which of the following best describes an "Application-Level Flood Attack"? A. It overloads network routing equipment using ICMP echo requests. B. It exploits weaknesses in programming source code to prevent the application from processing legitimate requests. C. It relies entirely on spoofed ARP entries to overload the switch's CAM table. D. It intercepts SSL certificates and degrades them to cleartext. Correct answer: B Explanation: Application-level flood attacks target the application itself, exploiting weaknesses in programming source code to tie up resources (e.g., repeatedly submitting invalid login attempts or heavy database queries). Exam takeaway: Application-level floods target software code weaknesses, not just network bandwidth.

  

Q26. If an attacker gains access to a network using a non-admin account and subsequently exploits an OS bug to gain administrative privileges, what is this specific attack called? A. Horizontal Privilege Escalation B.Application Execution C. Vertical Privilege Escalation D. Rainbow Table Attack Correct answer: C Explanation:Vertical Privilege Escalation refers to gaining higher privileges than the existing one (e.g., standard user to administrator). Horizontal is assuming the identity of another user with _similar_ privileges. Exam takeaway:Vertical = moving UP in privilege (Admin). Horizontal = moving LATERALLY (another standard user).

  

Q27. When setting up a proxy for ethical hacking, what is the primary goal regarding the victim system? A. To increase the speed of the brute-force attack. B. To mask the actual source of the attack by impersonating a fake source address. C. To automatically download malware onto the victim's computer. D. To decrypt SSL/TLS certificates locally. Correct answer: B Explanation: Proxy servers are prepared to work as an intermediary, hiding the attacker's source IP address so an attack can be mounted without revealing the true origin. Exam takeaway: Proxies mask the attacker's true IP address.

  

Q28. What is the fundamental difference between the "Spider" and "Scanner" modules in BurpSuite? A. Spider modifies raw traffic; Scanner crawls the web pages. B. Spider automates the crawling of web applications; Scanner finds vulnerabilities in them. C. Spider brute-forces passwords; Scanner intercepts HTTP requests. D.Spider performs DDoS attacks; Scanner performs Ping of Death. Correct answer: B Explanation: The Spider is used for automated crawling of web application content. The Scanner is used for finding vulnerabilities within that application. Exam takeaway: Spider = Crawl/Map. Scanner = Detect vulnerabilities.

  

Q29. According to the notes on System Hacking, which tool is specifically mentioned as a utility that allows admins (or attackers) to silently install almost any application or patch remotely? A. DameWare Remote Support B. PDQ Deploy C. Nmap D. Hashcat Correct answer: B Explanation: The notes explicitly mention "PDQ Deploy: A tool that allows admins to silently install almost any application or patch" under the section for Application Execution and File Hiding. Exam takeaway: PDQ Deploy = Silent remote software installation.

  

Q30. In Wireshark, the interface provides three main panes for analyzing traffic. Which of the following is NOT one of those standard panes shown in the notes? A. Packet Summary B. Protocol Window (Packet Details) C.Data Window (Data in Hex/ASCII) D. Intrusion Detection Alert Window Correct answer: D Explanation: The Wireshark interface shown in the slides consists of the Packet Summary (top), Protocol Window (middle), and Data Window showing Hexadecimal and ASCII (bottom). It does not feature a dedicated "Intrusion Detection Alert Window" natively in the main capture screen. Exam takeaway: Wireshark panes = Summary, Protocol (Details), Data (Hex/ASCII).