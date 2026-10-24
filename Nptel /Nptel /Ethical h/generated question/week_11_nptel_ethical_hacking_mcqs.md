WEEK 11 — Metasploit, Webserver Attacks, SQLMAP, and XSS

Q1. What is the Metasploit Framework primarily used for?
A. Designing web applications securely.
B. Patching database vulnerabilities automatically.
C. Penetration testing, exploitation, and vulnerability validation.
D. Monitoring network traffic like a firewall.
Correct answer: C
Explanation: Metasploit is a penetration testing platform and an exploitation/vulnerability validation tool.
Exam takeaway: Metasploit = Penetration testing and exploit development platform.

Q2. In which programming language is the Metasploit framework written?
A. Python
B. C++
C. Java
D. Ruby
Correct answer: D
Explanation: Everything in Metasploit, including exploits and payloads, is written in the Ruby programming language.
Exam takeaway: Metasploit is written in Ruby.

Q3. Which Metasploit module consists of malicious codes used to establish a communication channel between the framework and the target system?
A. Exploit Module
B. Payload Module
C. Auxiliary Module
D. Encoder Module
Correct answer: B
Explanation: The Payload module consists of malicious codes used to establish a communication channel between the Metasploit framework and the target system.
Exam takeaway: Payload = Malicious code to establish communication/control.

Q4. Which specific payload in Metasploit enables users to control the screen of a device using VNC, and to browse, upload, and download files?
A. Command shell
B. Static payload
C. Dynamic payload
D. Meterpreter
Correct answer: D
Explanation: Meterpreter is a payload that enables users to control the screen of a device using VNC and to browse, upload, and download files.
Exam takeaway: Meterpreter = VNC control + file browsing/transfer.

Q5. Which Metasploit module is used to perform brute force attacks, DoD attacks, and host/port scanning, but CANNOT give control of the user system?
A. Auxiliary Module
B. Exploit Module
C. NOPS Module
D. POST Module
Correct answer: A
Explanation: The Auxiliary module performs scanning, brute forcing, etc., but cannot give control to the user system like exploits and payloads do.
Exam takeaway: Auxiliary = Scanning & Brute-forcing (No system control).

Q6. How does the Encoder module in Metasploit assist an attacker?
A. It encrypts the target's hard drive for ransomware attacks.
B. It bypasses the anti-virus installed in the target system by encoding bad hexadecimal codes.
C. It generates no-operation instructions to prevent crashes.
D. It performs deep network scanning.
Correct answer: B
Explanation: The Encoder module is used to bypass the anti-virus installed in the target system by encoding payloads to avoid detection of bad hexadecimal codes.
Exam takeaway: Encoder = Bypass Anti-Virus.

Q7. Which Metasploit module helps prevent a payload from crashing by generating no-operation instructions if blocked by applications?
A. POST Module
B. NOPS Module
C. Exploit Module
D. Encoder Module
Correct answer: B
Explanation: The NOPS module provides additional support to payloads to prevent them from crashing by generating no-operation instructions.
Exam takeaway: NOPS = Prevents payload from crashing.

Q8. Which Metasploit command is used to list all files inside a module in alphabetical order?
A. info
B. search
C. show
D. use
Correct answer: C
Explanation: The "show" command lists all files inside a module in alphabetical order.
Exam takeaway: "show" = list files in a module.

Q9. What is the basic difference between an Exploit and a Payload in Metasploit?
A. An exploit establishes the communication channel, while a payload takes advantage of the bug.
B. An exploit bypasses antivirus, while a payload prevents crashes.
C. An exploit takes advantage of a system bug, while a payload is the malicious code that establishes the communication channel.
D. There is no difference; they are synonymous.
Correct answer: C
Explanation: An exploit is a piece of code made to take advantage of system bugs, whereas the payload is the malicious code placed on the target to establish communication/control.
Exam takeaway: Exploit = Uses the vulnerability; Payload = The actual malicious package delivered.

Q10. What is the purpose of the POST module in Metasploit?
A. To gather information before an attack.
B. To perform deeper penetration testing once the attacker is already accessing the target system.
C. To bypass firewalls during the initial connection.
D. To provide a user interface for Metasploit.
Correct answer: B
Explanation: The POST module is used to perform deeper penetration testing once the attacker is already accessing (has compromised) the target system.
Exam takeaway: POST = Actions taken *after* gaining access.

Q11. Why are web servers often considered highly vulnerable compared to general OS-level networks?
A. They do not support firewalls.
B. They use outdated hardware.
C. They are accessible from anywhere on the Internet, making them a broad attack path.
D. They cannot implement IDS (Intrusion Detection Systems).
Correct answer: C
Explanation: Network and OS level attacks can be defended using firewalls/IDS, but web servers must be accessible from anywhere on the Internet, making them less secured and more vulnerable.
Exam takeaway: Web servers = Universally accessible = Highly vulnerable.

Q12. Which of the following is NOT listed as a webserver vulnerability scanning/attacking tool in the notes?
A. Acunetix
B. dirb
C. Hydra
D. Wireshark
Correct answer: D
Explanation: The notes explicitly list Metasploit, Hydra, dirb, SQLMAP, and Acunetix as webserver attacking/scanning tools. Wireshark is a packet sniffer (covered in earlier weeks).
Exam takeaway: Webserver tools = Metasploit, Hydra, dirb, SQLMAP, Acunetix.

Q13. What is the primary mechanism of a SQL Injection attack?
A. Flooding the database with ping requests.
B. Taking advantage of non-validated input vulnerabilities to pass SQL commands for execution by a backend database.
C. Stealing database files directly via FTP.
D. Guessing the database administrator's password using a dictionary file.
Correct answer: B
Explanation: SQL injection is a technique used to take advantage of non-validated input vulnerabilities to pass SQL commands through a web application for execution by a backend database.
Exam takeaway: SQL Injection = Exploiting non-validated input.

Q14. Which type of SQL injection intentionally inserts bad input to cause database errors, which the attacker then analyzes to extract data?
A. Error-Based SQL Injection
B. Time-Based Blind SQL Injection
C. Boolean-Based Blind SQL Injection
D. DOM-Based SQL Injection
Correct answer: A
Explanation: Error-Based SQL Injection involves inserting bad input to throw database errors, and then analyzing those error messages to extract data (e.g., UNION query-based, stacked queries).
Exam takeaway: Error-Based SQLi = Uses DB error messages to extract data.

Q15. In Blind SQL Injection, how does an attacker determine vulnerabilities when the web application only shows generic error messages?
A. By downloading the database schema directly.
B. By asking the database true or false questions and determining the answer based on the application's response.
C. By bypassing the web server and connecting to the database port directly.
D. By exploiting buffer overflows in the SQL service.
Correct answer: B
Explanation: Blind SQL injection asks the database true or false questions and determines the answer based on the application's response, especially when generic errors hide direct output.
Exam takeaway: Blind SQLi = Asks True/False questions.

Q16. Which type of Blind SQL Injection analyzes the output based on how long the database takes to respond?
A. Boolean-based blind
B. Error-based blind
C. Time-based blind
D. Stacked queries
Correct answer: C
Explanation: In Time-based blind SQL injection, the output of the SQL query is analyzed by time (e.g., how much time it takes to respond confirms if a condition is true).
Exam takeaway: Time-based blind = Analyzes response delays.

Q17. What is the main purpose of the SQLMAP tool?
A. To design relational databases visually.
B. To automate the process of detecting and exploiting SQL injection flaws and taking over database servers.
C. To prevent SQL injections by filtering user inputs.
D. To backup database contents securely.
Correct answer: B
Explanation: SQLMAP is an open-source penetration testing tool that automates the process of detecting and exploiting SQL injection flaws.
Exam takeaway: SQLMAP = Automates SQLi detection and exploitation.

Q18. Which SQLMAP command is used to determine if the current user is a database administrator?
A. `--current-user`
B. `--is-dba`
C. `--privileges`
D. `--dbs`
Correct answer: B
Explanation: The `--is-dba` command finds if the current user is the database administrator.
Exam takeaway: `--is-dba` = Checks for DBA privileges.

Q19. In SQLMAP, what information does the `-f` command provide?
A. It forces the injection even if a WAF is present.
B. It produces the DBMS version, OS information, architecture, and patch level information.
C. It finds the fastest injection point.
D. It fetches the current database name.
Correct answer: B
Explanation: The `-f` command in SQLMAP produces DBMS version, OS information, architecture, and patch level information (fingerprinting).
Exam takeaway: `-f` in SQLMAP = Fingerprints OS and DBMS version.

Q20. Which SQLMAP command is used to extract all users along with their hashed passwords?
A. `--dump`
B. `--user`
C. `--passwords`
D. `--sql-shell`
Correct answer: C
Explanation: The `--passwords` command lists all users along with their hashed passwords.
Exam takeaway: `--passwords` = Extracts users + hashed passwords.

Q21. When using SQLMAP, which flags are used to specify the Database name, Table name, and Column name respectively?
A. `-d`, `-t`, `-c`
B. `--db`, `--table`, `--column`
C. `-D`, `-T`, `-C`
D. `-DB`, `-TB`, `-COL`
Correct answer: C
Explanation: The uppercase flags `-D` (database name), `-T` (table name), and `-C` (column name) are used to specify these targets in SQLMAP.
Exam takeaway: Targets in SQLMAP = `-D`, `-T`, `-C`.

Q22. What does Cross-Site Scripting (XSS) entail?
A. Crossing data between two different databases securely.
B. Injecting malicious scripts (usually browser-side scripts) into websites, executed by an unsuspecting user's browser.
C. Executing SQL commands on a web server's backend.
D. Cracking website passwords using cross-site rainbow tables.
Correct answer: B
Explanation: XSS attacks are a type of injection in which malicious browser-side scripts are injected into websites and executed by the end user's browser.
Exam takeaway: XSS = Injecting malicious browser-side scripts.

Q23. Which type of XSS occurs when malicious user input is saved on the target server (like in a database or message forum) and executed when victims retrieve the data?
A. Reflected XSS
B. Stored XSS (Persistent / Type I)
C. DOM Based XSS (Type 0)
D. Non-Persistent XSS
Correct answer: B
Explanation: Stored XSS generally occurs when user input is stored on the target server. When a victim retrieves the stored data, the malicious payload is executed.
Exam takeaway: Stored XSS = Persistent = Stored on Server.

Q24. Reflected XSS (Non-Persistent or Type II) occurs when:
A. The payload is stored in a database and reflected to all users globally.
B. The entire tainted data flow takes place exclusively in the browser's DOM.
C. User input is immediately returned by a web application in an error message or search result.
D. The web server crashes and reflects a core dump.
Correct answer: C
Explanation: Reflected XSS occurs when user input is immediately returned by a web application (e.g., in an error message or search result) as part of the response.
Exam takeaway: Reflected XSS = Immediate return of input (Non-Persistent).

Q25. In which type of XSS does the entire tainted data flow from source to sink take place within the browser, never leaving it?
A. Stored XSS
B. Reflected XSS
C. DOM Based XSS
D. Server XSS
Correct answer: C
Explanation: In DOM Based XSS (Type 0), the source of the data is in the DOM, the sink is in the DOM, and the data flow never leaves the browser.
Exam takeaway: DOM Based XSS = Tainted data stays entirely in the browser.

Q26. True or False: According to the notes, it is impossible for DOM Based XSS to overlap with Stored or Reflected XSS types.
A. True
B. False
Correct answer: B
Explanation: The notes explicitly state: "The three different types of XSS can overlap. We can have both Stored and Reflected DOM Based XSS."
Exam takeaway: XSS types can overlap (e.g., Stored DOM Based XSS).

Q27. How do the notes define "Server XSS"?
A. Untrusted data is used to update the DOM with an unsafe JavaScript call.
B. Untrusted user-supplied data is included in an HTTP response generated by the server.
C. An attacker takes over the server using an SSH brute-force attack.
D. A vulnerability where the server's OS is compromised by a malicious payload.
Correct answer: B
Explanation: Server XSS occurs when untrusted user-supplied data is included in an HTTP response generated by the server. The vulnerability is in the server-side code.
Exam takeaway: Server XSS = Vulnerability is in server-side code generating the HTTP response.

Q28. "Client XSS" occurs when:
A. Untrusted user-supplied data is used to update the DOM with an unsafe JavaScript call.
B. A server reflects bad input back to the user.
C. An attacker uses SQLMAP to extract user passwords.
D. A client's computer is infected with a Trojan horse.
Correct answer: A
Explanation: Client XSS occurs when untrusted user-supplied data is used to update the DOM with an unsafe JavaScript call on the client side.
Exam takeaway: Client XSS = Unsafe JavaScript DOM update.

Q29. Select ALL correct options. Which of the following are recommended countermeasures against Webserver and XSS attacks?
A. Disabling client-side scripting and cookies.
B. Using proxy servers for content filtering.
C. Blocking unsigned applets.
D. Installing highly privileged scripting languages on the web server to process inputs faster.
Correct answer: A, B, C
Explanation: Countermeasures include keeping software patched, blocking unsigned applets, disabling client-side scripting/cookies, using proxy servers for filtering, and specifically *NOT* installing scripting languages on web servers.
Exam takeaway: XSS Countermeasures = Disable client scripting/cookies, block unsigned applets, use proxies.

Q30. In Metasploit payloads, what is the key difference between Dynamic payloads and Static payloads?
A. Dynamic payloads establish VNC control; Static payloads run command shells.
B. Dynamic payloads enable users to evade anti-virus by generating unique payloads, while Static payloads enable static IP/port forwarding.
C. Dynamic payloads are written in C++; Static payloads are written in Ruby.
D. Dynamic payloads crash systems intentionally; Static payloads fix them.
Correct answer: B
Explanation: Dynamic payloads enable users to evade anti-virus defense by generating unique payloads, whereas Static payloads enable static IP address/port forwarding to communicate between host and client systems.
Exam takeaway: Dynamic Payload = AV Evasion via uniqueness; Static Payload = Static IP/Port forwarding.