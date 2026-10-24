WEEK 5 — Vulnerability Scanning, System Hacking, Malware, and Packet Sniffing

Q1. In Kali Linux, where are the NMAP scripts (NSE) typically located by default?
A. /etc/nmap/scripts
B. /usr/share/nmap/scripts
C. /var/lib/nmap/scripts
D. /bin/nmap/scripts
Correct answer: B
Explanation: The notes specify that all NMAP scripts can be found by typing `ls -al /usr/share/nmap/scripts` in the Kali Linux command prompt.
Exam takeaway: NMAP script location = /usr/share/nmap/scripts.

Q2. Which of the following commands is used to run a specific NMAP script against a target?
A. nmap -sV  
B. nmap -O  
C. nmap --script  
D. nmap --run-script  
Correct answer: C
Explanation: Any script can be run using the command: `nmap --script <script name> <port # if required> <target>`.
Exam takeaway: --script option is used to run NMAP scripts.

Q3. Which of the following is a remote security scanning tool that is highly popular for vulnerability assessment but does NOT have a fully free version (only a 7-day trial)?
A. NMAP
B. OpenVAS
C. MBSA
D. Nessus
Correct answer: D
Explanation: Nessus is a remote security scanning tool heavily used by organizations. A free version is not available (only a 7-day trial), and it must be purchased.
Exam takeaway: Nessus = Paid vulnerability scanner (7-day trial).

Q4. Select ALL correct options. Why do attackers use proxy servers before mounting an attack?
A. To securely patch vulnerabilities in the victim's system.
B. To act as an intermediary for connecting with the victim system.
C. To mask the actual source of the attack by impersonating a fake source address.
D. To hide the source IP address to avoid legal corollaries.
Correct answer: B, C, D
Explanation: Proxy servers act as intermediaries to hide the attacker's source IP address (avoiding legal consequences) and mask the actual source by impersonating a fake address.
Exam takeaway: Proxy = Hides source IP and acts as an intermediary.

Q5. Which password cracking technique relies on a precomputed table containing word lists and their corresponding hash values?
A. Dictionary Attack
B. Rainbow Table
C. Rule-based Attack
D. Brute-Force Attack
Correct answer: B
Explanation: A Rainbow Table is a precomputed table that contains word lists (like dictionary files and brute force lists) and their hash values to speed up password cracking.
Exam takeaway: Rainbow Table = Precomputed hashes.

Q6. If an attacker has managed to gather partial information about a user's password structure (e.g., it ends with "2023"), which password cracking method is most suitable?
A. Rainbow Table
B. Rule-based Attack
C. Shoulder Surfing
D. Brute-Force Attack
Correct answer: B
Explanation: A Rule-based Attack is used when the attacker gets some information about the password (like its length, starting letter, or a specific pattern).
Exam takeaway: Rule-based attack = Attacker has partial password info.

Q7. Which of the following is NOT listed as a tool used for password cracking in the notes?
A. John the Ripper
B. Hydra
C. Nexpose
D. Hashcat
Correct answer: C
Explanation: John the Ripper, Hydra, Hashcat, and Crunch are password cracking tools. Nexpose is a vulnerability scanning tool.
Exam takeaway: Password tools = John the Ripper, Hydra, Hashcat, Crunch.

Q8. An attacker compromises a regular user account and subsequently manages to assume the identity of another regular user who has the EXACT SAME level of access rights. What type of privilege escalation is this?
A. Vertical Privilege Escalation
B. Lateral Privilege Escalation
C. Horizontal Privilege Escalation
D. Diagonal Privilege Escalation
Correct answer: C
Explanation: Horizontal Privilege Escalation refers to acquiring the same level of privileges that already has been granted but assuming the identity of another user with similar privileges.
Exam takeaway: Horizontal = Same level, different user; Vertical = Higher level (admin).

Q9. Which of the following tools allows administrators (or attackers) to silently install almost any application or patch remotely?
A. PDQ Deploy
B. DameWare Remote Support
C. Nessus
D. Hashcat
Correct answer: A
Explanation: PDQ Deploy is a tool that allows admins to silently install almost any application or patch remotely.
Exam takeaway: PDQ Deploy = Silent remote installation of apps/patches.

Q10. What is a "Trojan" in the context of malware?
A. A self-replicating program that attaches itself to the boot sector.
B. A program where malicious code is contained inside apparently harmless code or data.
C. A malware that restricts access to the system until a ransom is paid.
D. A tool used to quietly escalate privileges on a network.
Correct answer: B
Explanation: A Trojan is a program where malicious code is contained inside apparently harmless code or data in such a way that it can get control and cause damage upon predefined actions.
Exam takeaway: Trojan = Malicious code hidden in apparently harmless code.

Q11. According to the notes, which two distinct phases define the life cycle of a Virus or Worm?
A. Penetration Phase and Reconnaissance Phase
B. Replication Phase and Hibernation Phase
C. Infection Phase and Attack Phase
D. Delivery Phase and Exploitation Phase
Correct answer: C
Explanation: The two phases are the Infection Phase (the virus replicates itself and attaches to a file) and the Attack Phase (trigger events activate and corrupt systems).
Exam takeaway: Virus phases = Infection Phase and Attack Phase.

Q12. What type of malware restricts access to a computer system's files and folders and demands a payment to remove the restriction?
A. Adware
B. Spyware
C. Rootkit
D. Ransomware
Correct answer: D
Explanation: Ransomware restricts access to files/folders and demands an online ransom payment to the malware creator to remove the restrictions.
Exam takeaway: Ransomware = Demands payment for file access.

Q13. What is the standard string used to safely test whether an antivirus tool is functioning correctly?
A. The EICAR test string
B. The NMAP test script
C. The LOIC target string
D. The MBSA payload string
Correct answer: A
Explanation: The EICAR standard anti-virus test file is used to test antivirus software safely, starting with `X5O!P%@AP[4\PZX54...`
Exam takeaway: EICAR = Standard Antivirus test string.

Q14. In a VBScript `MsgBox` popup designed for a fake virus warning, the command `MsgBox("Warning", 0+48, "Title")` is used. What does the value `48` represent?
A. Critical Icon
B. Help Icon
C. Warning Icon
D. Information Icon
Correct answer: C
Explanation: In the VBScript MsgBox function, the value 16 is for Critical Icon, 32 for Help Icon, 48 for Warning Icon, and 64 for Information Icon.
Exam takeaway: MsgBox 48 = Warning Icon.

Q15. In a VBScript `MsgBox` popup, which value for `num1` will generate a popup with "Abort, Retry and Ignore" buttons?
A. 1
B. 2
C. 3
D. 5
Correct answer: B
Explanation: For button types in a VBS popup: 0=OK, 1=OK & Cancel, 2=Abort, Retry & Ignore, 3=Yes, No & Cancel, 4=Yes & No, 5=Retry & Cancel.
Exam takeaway: MsgBox num1 = 2 generates Abort/Retry/Ignore.

Q16. Select ALL correct options. Which of the following methods are listed as ways malware can get into a system?
A. Removable devices
B. NetBIOS (File Sharing)
C. IRC (Internet Relay Chat)
D. Purely through passive packet sniffing
Correct answer: A, B, C
Explanation: Instant messengers, IRC, removable devices, attachments, browser bugs, NetBIOS, fake programs, and untrusted sites are ways malware enters. Packet sniffing captures data; it doesn't directly infect a system.
Exam takeaway: NetBIOS and IRC are valid malware entry vectors.

Q17. What does "Packet Sniffing" fundamentally involve?
A. Injecting malicious code into a database.
B. Monitoring and capturing all data packets passing through a given network.
C. Forcing a switch to disable MAC address filtering.
D. Guessing passwords by brute-forcing a web login.
Correct answer: B
Explanation: Packet sniffing is the process of monitoring and capturing all data packets passing through a given network using sniffing tools. It acts as a wiretap.
Exam takeaway: Sniffing = capturing and monitoring network packets.

Q18. To capture all traffic on a network segment (irrespective of the sender and receiver), the sniffer tool sets the Network Interface Card (NIC) to which mode?
A. Stealth Mode
B. Forwarding Mode
C. Promiscuous Mode
D. Learning Mode
Correct answer: C
Explanation: In promiscuous mode, the sniffer can read all traffic on the network segment to which the NIC is connected.
Exam takeaway: Sniffing requires NIC in Promiscuous Mode.

Q19. Why is "Passive Sniffing" considered outdated on modern networks?
A. It cannot capture TCP traffic.
B. It only works on wireless networks.
C. Modern networks use switches instead of hubs, and switches deliver data only to intended recipients.
D. It relies on the ARP protocol, which has been replaced by IPv6.
Correct answer: C
Explanation: Passive sniffing works by sniffing through a hub, where traffic is sent to all ports. It is outdated today because most modern networks use switches, requiring "Active Sniffing" methods instead.
Exam takeaway: Passive sniffing = Hubs (outdated); Active sniffing = Switches.

Q20. Active sniffing is used to sniff a switch-based network. This is often achieved by flooding the switch's CAM table. What does the CAM table store?
A. IP addresses with their associated DNS names.
B. MAC addresses available on ports with their associated VLAN parameters.
C. TCP session states and sequence numbers.
D. Routing paths for different autonomous systems.
Correct answer: B
Explanation: The Content Addressable Memory (CAM) table stores MAC addresses available on ports with their associated VLAN parameters.
Exam takeaway: CAM table = Maps MAC addresses to switch ports and VLANs.

Q21. What happens to a switch when its CAM table becomes completely full during a MAC Flooding attack?
A. The switch shuts down completely to prevent data leakage.
B. The switch resets and erases all IP routing configurations.
C. Additional ARP request traffic floods every port, changing the switch's behavior to act like a hub (learning mode).
D. The switch automatically blocks all MAC addresses not in the table.
Correct answer: C
Explanation: Once the CAM table is full, additional ARP request traffic will flood every port on the switch. It changes the behavior of the switch to reset to its learning mode, effectively acting like a hub.
Exam takeaway: Full CAM table = Switch acts like a Hub.

Q22. Which of the following protocols is considered vulnerable to sniffing because it sends passwords and data in clear text?
A. SSH
B. IMAP
C. HTTPS
D. SFTP
Correct answer: B
Explanation: Protocols like HTTP, Telnet, Rlogin, POP, IMAP, SMTP, NNTP, and FTP all send data and passwords in clear text. SSH, HTTPS, and SFTP are encrypted.
Exam takeaway: IMAP, POP, FTP, Telnet = Clear text protocols.

Q23. In which attack does the attacker broadcast forged DHCP requests to lease all available IP addresses, preventing legitimate users from obtaining an IP?
A. ARP Poisoning
B. MAC Flooding
C. DHCP Starvation Attack
D. SYN Flooding Attack
Correct answer: C
Explanation: In a DHCP Starvation Attack, the attacker broadcasts forged DHCP requests and tries to lease all of the DHCP addresses available in the scope.
Exam takeaway: DHCP Starvation = Leases all available IPs via forged requests.

Q24. ARP Poisoning involves sending fake ARP messages to divert communications between two machines. This enables the attacker to perform which type of attack?
A. Dictionary Attack
B. Man-in-the-Middle Attack
C. Buffer Overflow Attack
D. Vertical Privilege Escalation
Correct answer: B
Explanation: ARP poisoning diverts traffic so it is exchanged via the attacker's PC, directly facilitating a Man-in-the-Middle (MitM) attack, packet sniffing, and session hijacking.
Exam takeaway: ARP Poisoning = Man-in-the-Middle (MitM).

Q25. Which of the following are mentioned in the notes as ARP Poisoning tools?
A. Cain & Abel and WinArpAttacker
B. PDQ Deploy and DameWare
C. Nessus and OpenVAS
D. Hydra and John the Ripper
Correct answer: A
Explanation: Cain & Abel and WinArpAttacker are explicitly listed in the notes as ARP Poisoning Tools.
Exam takeaway: Cain & Abel, WinArpAttacker = ARP Poisoning tools.

Q26. Which of the following is a common countermeasure against Privilege Escalation?
A. Ensure the CAM table is cleared periodically.
B. Avoid using SSH and rely on Telnet for local connections.
C. Run user-level applications on the least privileges necessary.
D. Use a 7-day trial of Nessus continuously.
Correct answer: C
Explanation: To defend against privilege escalation, one should restrict interactive logon privileges, use encryption, and run user-level applications on the least privileges.
Exam takeaway: Privilege Escalation defense = Principle of Least Privilege.

Q27. True or False: In a purely passive sniffing attack on a hub, the attacker sends forged ARP packets to intercept the data.
A. True
B. False
Correct answer: B
Explanation: False. Passive sniffing involves *only* monitoring the packets sent by others without sending any additional data packets. Sending forged ARP packets is part of *Active* Sniffing.
Exam takeaway: Passive sniffing = No injected traffic. Active sniffing = Injecting traffic (like ARP).

Q28. What is the primary purpose of a "Botnet"?
A. To scan the local network for open ports automatically.
B. To act as a protective firewall around a victim's PC.
C. To function as a huge network of compromised systems used by an attacker to launch DDoS attacks.
D. To securely store precomputed hashes for password cracking.
Correct answer: C
Explanation: A botnet is a huge network of compromised systems and can be used by an attacker to launch denial-of-service attacks.
Exam takeaway: Botnet = Network of compromised systems for DDoS.

Q29. Select ALL correct options. Which actions do hackers commonly perform using a Trojan?
A. Generate fake traffic to create DoS attacks.
B. Record screenshots, audio, and video of the victim's PC.
C. Enhance the victim's firewall automatically to lock out other hackers.
D. Create backdoors to gain remote access.
Correct answer: A, B, D
Explanation: Hackers use Trojans to generate fake DoS traffic, record screens/audio, disable firewalls (not enhance them), and create backdoors for remote access.
Exam takeaway: Trojans = Backdoors, spying (screenshots/audio), DoS generation, disabling security.

Q30. What is the function of the `ipconfig /release` and `ipconfig /renew` commands when demonstrated alongside a fake virus script?
A. To physically reset the computer's MAC address in the CAM table.
B. To test an antivirus tool's ability to block DHCP starvation.
C. To turn the internet connection off and on via the command line interface.
D. To immediately decrypt files locked by Ransomware.
Correct answer: C
Explanation: In the notes demonstrating the execution of a batch script testing malware, `@Echo off` followed by `ipconfig /release` is used to turn off the internet connection, and `ipconfig /renew` turns it back on.
Exam takeaway: `ipconfig /release` and `renew` = Disable and re-enable network IP connection.