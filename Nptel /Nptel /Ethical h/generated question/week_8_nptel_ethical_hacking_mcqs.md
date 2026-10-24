WEEK 8 — Steganography, Biometrics, Network Attacks, and Email Security

Q1. Which equation correctly represents the basic concept of steganography according to the notes?
A. Plaintext + Encryption Key = Stego-medium
B. Cover-medium + Embedded-message + Stego-key = Stego-medium
C. Embedded-message + Hash Function = Stego-medium
D. Cover-medium + Digital Signature = Stego-medium
Correct answer: B
Explanation: The basic concept of steganography is represented as: Cover-medium + Embedded-message + Stego-key = Stego-medium.
Exam takeaway: Cover + Message + Key = Stego-medium.

Q2. What is the primary difference between Digital Watermarking and Steganography?
A. Watermarking uses symmetric keys, while steganography uses asymmetric keys.
B. Steganography is used for copyright protection, while watermarking is used to hide malicious code.
C. They are completely different in their operational and functional behaviors.
D. They differ only in the intent of hiding (e.g., embedding copyright vs. covert communication).
Correct answer: D
Explanation: Digital watermarking embeds copyright, ownership, and license information. It differs from steganography only in the intent of hiding, as they share the same operational and functional behaviors.
Exam takeaway: Watermarking vs Steganography = Difference in intent, not operation.

Q3. Select ALL correct options. Which of the following are properties of Least Significant Bit (LSB) insertion in steganography?
A. It is extremely vulnerable to image manipulations.
B. It is compatible with lossy compression only.
C. It is better adapted to 24-bit images.
D. It is highly resistant to formatting changes.
Correct answer: A, C
Explanation: LSB insertion is compatible with lossless compression, better adapted to 24-bit images, works well with gray-scale images, but is extremely vulnerable to image manipulations.
Exam takeaway: LSB insertion is simple but highly vulnerable to image manipulation.

Q4. In image steganography, how does the Discrete Cosine Transform (DCT) used in JPEG images help in hiding a message?
A. It replaces the exact pixel values without altering the file size.
B. It uses floating-point calculations with rounding-off errors, which can be modified to hide a message.
C. It alters the color-map table index directly.
D. It encrypts the image using AES before applying LSB insertion.
Correct answer: B
Explanation: JPEG uses lossy compression based on DCT. DCT uses floating-point calculations with rounding-off errors; suitably modifying this arithmetic can hide a message.
Exam takeaway: JPEG/DCT = Hides data using floating-point rounding errors.

Q5. Which of the following biometric recognition methods is described as one of the most secure, yet stressful to the subject and requiring significant effort?
A. Iris Recognition
B. Fingerprint Recognition
C. Retina Recognition
D. Hand Geometry
Correct answer: C
Explanation: Retina recognition is one of the most secure means of biometrics (unique to each person and eye) but the problem is that it requires effort on the part of the subject and is often stressful.
Exam takeaway: Retina recognition = Highly secure but stressful/high effort.

Q6. According to the notes on Biometrics, how does Hand Geometry compare to Fingerprint Recognition?
A. Hand geometry is less accurate but uses smaller scanners.
B. Hand geometry uses infrared light to convert images to vectors.
C. Hand geometry is more accurate than fingerprints but requires a larger scanner.
D. Hand geometry relies purely on minutiae pattern matching.
Correct answer: C
Explanation: Hand geometry is captured using a CCD camera or LED, is more accurate than fingerprints, but requires a larger scanner.
Exam takeaway: Hand Geometry = More accurate than fingerprints, larger scanner.

Q7. In the notes, which biometric process model involves checking an acquired feature against "All Stored Templates" in the database?
A. Authentication (1:1)
B. Verification (1:N)
C. Segmentation
D. Feature Extraction
Correct answer: B
Explanation: According to the flowcharts provided in the notes, Authentication (1:1) compares the input against a single template, whereas Verification (1:N) compares the input against all stored templates to identify or reject the user.
Exam takeaway: Verification (1:N) = Compares against ALL stored templates.

Q8. Which physical features does Voice Verification rely on to recognize a subject?
A. Volume, dialect, tone, and grammar
B. Pitch, intensity, quality, and duration
C. Resonance, wavelength, and background noise
D. Frequency, amplitude, and language
Correct answer: B
Explanation: Voice verification features rely on pitch, intensity, quality, and duration. It also requires proper handling of background noise.
Exam takeaway: Voice verification = Pitch, intensity, quality, duration.

Q9. In a Smurf DoS Attack, what specific protocol and message type does the attacker send to a broadcast address?
A. TCP SYN Request
B. UDP Port Unreachable
C. ICMP Echo Request
D. HTTP GET Request
Correct answer: C
Explanation: A Smurf attack sends a "ping request" (ICMP Echo Request) to a broadcast address. Every host on the network then generates a "ping reply" to the spoofed victim address, overloading it.
Exam takeaway: Smurf Attack = ICMP Echo Request to a broadcast address.

Q10. How can a network administrator effectively prevent a Smurf DoS attack on their network?
A. By blocking all incoming TCP connections.
B. By configuring the edge router to reject external packets directed to the broadcast address.
C. By reducing the maximum size of the TCP listen queue.
D. By disabling all ICMP replies internally.
Correct answer: B
Explanation: Prevention for a Smurf attack involves configuring the edge router to reject external packets addressed to the broadcast address.
Exam takeaway: Smurf Prevention = Reject external broadcast packets at the edge router.

Q11. What is the underlying vulnerability exploited in a "Ping-of-Death" attack?
A. The victim's listen queue is too small.
B. The victim cannot handle ICMP packets fragmented over 1024 bytes.
C. The attacker sends an echo packet larger than the maximum allowed size of 65,536 bytes.
D. The attacker spoofs the MAC address of the default gateway.
Correct answer: C
Explanation: In a Ping-of-Death attack, an echo packet is sent that is larger than the maximum allowed size of 65,536 bytes. When reassembled, it overflows the receiving buffer and crashes the system.
Exam takeaway: Ping-of-Death = ICMP packet > 65,536 bytes.

Q12. What Linux command is provided in the notes to mount a Ping of Death attack rapidly?
A. `ping -s 65535 <target>`
B. `ping -f -s 65537 <target>`
C. `nmap -sP 65536 <target>`
D. `ping -t -l 65536 <target>`
Correct answer: B
Explanation: The attack can be mounted from within Linux by typing `ping -f -s 65537`. The `-f` switch causes the packets to be sent as quickly as possible.
Exam takeaway: Ping of Death command = `ping -f -s 65537`.

Q13. In a SYN Flooding Attack, what causes the victim's server to eventually deny requests from legitimate clients?
A. The server's hard drive space is filled with ICMP echo requests.
B. The server accumulates "half-open" connections until the listen queue becomes full.
C. The server receives too many FIN packets, causing it to shut down its interfaces.
D. The attacker guesses the server's cookies and spoofs legitimate sessions.
Correct answer: B
Explanation: A SYN flood exploits the 3-way handshake. The attacker sends many SYN requests with spoofed IPs, the server allocates resources for "half-open" connections, and the queue fills up, blocking legitimate requests.
Exam takeaway: SYN Flood = Half-open connections exhaust listen queue.

Q14. Which specific countermeasure is used to ensure that a TCP responder remains stateless until the initiator produces at least two messages, thereby preventing SYN floods?
A. ARP Spoofing
B. Base-64 encoding
C. TCP Cookies
D. IPsec Tunneling
Correct answer: C
Explanation: Cookies ensure that the responder is stateless. The responder's state is stored in a cookie and sent to the initiator. Only after the initiator responds with the valid cookie is the connection established.
Exam takeaway: TCP Cookies prevent SYN floods by keeping the server stateless.

Q15. Why is a Distributed Denial of Service (DDoS) attack generally more difficult to detect and block than a standard DoS attack?
A. DDoS uses encrypted packets that firewalls cannot inspect.
B. DDoS attacks are launched from a single, highly powerful server that constantly changes its IP.
C. DDoS attacks are launched from multiple compromised systems (sources) simultaneously.
D. DDoS attacks solely exploit zero-day vulnerabilities.
Correct answer: C
Explanation: A DDoS attack uses multiple compromised systems (slaves/botnet) to attack a single target. Because it is launched from multiple sources, it is much harder to block than a single-source DoS attack.
Exam takeaway: DDoS = Multiple compromised sources (Botnets).

Q16. Which type of HTTP Flood Attack is particularly resource-intensive for the target server because it forces the server to handle incoming data and push it into a persistence layer (like a database)?
A. HTTP GET attack
B. HTTP POST attack
C. HTTP PUT attack
D. HTTP HEADER attack
Correct answer: B
Explanation: In an HTTP POST attack, the server must handle incoming request data and push it into a persistence layer (database). This disparity in resource consumption makes it highly effective.
Exam takeaway: HTTP POST Flood = Resource-intensive database operations.

Q17. Which of the following is a recommended mitigation technique against HTTP flood attacks to test whether the requesting machine is a bot?
A. Using a JavaScript computational challenge or CAPTCHA.
B. Blocking all UDP traffic at the edge router.
C. Implementing TCP cookies.
D. Increasing the maximum allowed size of ICMP packets.
Correct answer: A
Explanation: Mitigating HTTP flood attacks involves implementing a challenge to the requesting machine to test if it's a bot, such as a CAPTCHA test or a JavaScript computational challenge.
Exam takeaway: HTTP Flood Mitigation = CAPTCHA / JS Challenge.

Q18. What general defense measure against DoS/DDoS attacks should Internet Service Providers (ISPs) deploy to prevent attackers from using fake IP addresses?
A. Turn on directed broadcasts internally.
B. Deploy source address anti-spoof filters.
C. Disable all TCP ports above 1024.
D. Enforce mandatory HTTP cookies for all clients.
Correct answer: B
Explanation: General defense by ISPs includes deploying source address anti-spoof filters (very important) and turning off directed broadcasts.
Exam takeaway: ISP Defense = Source address anti-spoof filters.

Q19. In the Domain Name System (DNS), what type of query resolution requires the contacted DNS server to respond with either the requested resource record or an error message (handling the entire lookup process for the client)?
A. Iterative Name Resolution
B. Recursive Name Resolution
C. Authoritative Name Resolution
D. Direct Name Resolution
Correct answer: B
Explanation: In Recursive Name Resolution, the DNS client requires the DNS server to respond with either the requested record or an error, meaning the server recursively gets the info for the client. In Iterative, the server responds with the name of the next server to contact.
Exam takeaway: Recursive DNS = Server fetches the final answer for the client.

Q20. Why is DNS particularly vulnerable to IP address spoofing and cache poisoning?
A. It relies mostly on TCP, which does not verify sequence numbers.
B. It mostly relies on UDP packets, which have no sequence or acknowledgement numbers.
C. It relies on ICMP packets, which can be easily fragmented.
D. DNS servers do not support caching by default.
Correct answer: B
Explanation: DNS mostly relies on UDP packets. IP address spoofing is rather easy for UDP packets because there are no sequence or acknowledgement numbers (no 3-way handshake).
Exam takeaway: DNS Vulnerability = Uses UDP (easy to spoof).

Q21. How does a DNS Cache Poisoning attack successfully redirect legitimate users to a malicious website?
A. By overflowing the DNS server's buffer with a ping request larger than 65536 bytes.
B. By sending a massive volume of SYN packets to the DNS port.
C. By giving the DNS server false IP records, which the server caches and serves to downstream users.
D. By modifying the routing table of the core ISP routers.
Correct answer: C
Explanation: The basic idea of cache poisoning is to give DNS servers false records and get them cached. The server accepts a spoofed response and caches a wrong DNS entry, misdirecting downstream users.
Exam takeaway: Cache Poisoning = Forging and caching fake IP records.

Q22. Select ALL correct options. Which of the following guarantees are provided by DNSSEC (Secure DNS Server)?
A. Authenticity of DNS response origin.
B. Confidentiality of DNS queries via encryption.
C. Integrity of DNS query response.
D. Authenticity of denial of existence.
Correct answer: A, C, D
Explanation: DNSSEC guarantees authenticity of the response origin, integrity of the response, and authenticity of denial of existence by digitally signing responses. It does NOT encrypt queries for confidentiality.
Exam takeaway: DNSSEC = Authenticity + Integrity + Denial of Existence (NO Confidentiality).

Q23. Pretty Good Privacy (PGP) provides confidentiality and authentication services primarily for which types of applications?
A. Live video streaming
B. Electronic mail and file storage
C. VoIP Call Tapping
D. Real-time web browsing (HTTPS)
Correct answer: B
Explanation: PGP provides confidentiality and authentication services that can be used for electronic mail and file storage applications.
Exam takeaway: PGP = Securing Email and File Storage.

Q24. PGP provides five main services. Which service compresses the message using ZIP after applying a signature?
A. Authentication
B. Confidentiality
C. Compression
D. E-mail compatibility
Correct answer: C
Explanation: PGP uses Compression as one of its five services, which compresses the message using ZIP after applying the signature but before encryption.
Exam takeaway: PGP Compression uses ZIP.

Q25. To ensure E-mail compatibility, PGP uses a specific encoding method to convert raw binary data into printable ASCII characters. Which encoding does it use?
A. UTF-8
B. Base-64 encoding
C. Hexadecimal string encoding
D. RSA 1024-bit encoding
Correct answer: B
Explanation: For E-mail compatibility, PGP uses base-64 encoding (Radix-64) to ensure the encrypted binary data can pass safely through email systems expecting text.
Exam takeaway: PGP Email Compatibility = Base-64 encoding.

Q26. What is the maximum segment length enforced by PGP's Segmentation service before it breaks a message into multiple segments?
A. 16 KB
B. 50 KB
C. 64 KB
D. 128 KB
Correct answer: B
Explanation: PGP's Segmentation service has a maximum segment length of 50 KB; it breaks messages into multiple segments as required if they exceed this limit.
Exam takeaway: PGP Max Segment Length = 50 KB.

Q27. In a Botnet architecture, what is the role of a "Handler"?
A. It is the automated program executing the actual DoS flood on the victim.
B. It is the target server that handles incoming traffic.
C. It acts as an intermediary command and control node between the attacker and the botnets.
D. It is an ISP filter designed to stop spoofed packets.
Correct answer: C
Explanation: According to the diagram in the notes, the Attacker communicates with Handlers, which in turn command the Botnets to attack the Victim.
Exam takeaway: Handler = Intermediary between Attacker and Bots.

Q28. Why are multimodal biometrics considered a feasible option for practical systems?
A. They are much cheaper to implement than single biometrics.
B. No single biometric feature may be accurate enough on its own.
C. They do not require any scanning hardware.
D. They guarantee 100% security against digital watermarking.
Correct answer: B
Explanation: Because no single biometric feature may be accurate enough on its own, multimodal biometrics (e.g., Voice + Face, Fingerprint + Hand Geometry + Face) are used as a feasible option to improve accuracy.
Exam takeaway: Multimodal Biometrics = Used because single features lack sufficient accuracy.

Q29. Which steganography method operates by subtly increasing the intensity at certain locations of the image, typically choosing noisy and busy areas to hide the message?
A. Least Significant Bit (LSB) insertion
B. Lempel-Ziv compression
C. Masking and filtering
D. Discrete Cosine Transform (DCT) manipulation
Correct answer: C
Explanation: Masking and filtering mark the image in a non-detectable manner (e.g., increasing intensity subtly) and typically choose noisy and busy areas of an image to hide the message.
Exam takeaway: Masking and filtering = Targets noisy/busy areas of an image.

Q30. True or False: In steganography, modifying the Least Significant Bits (LSBs) in the color-map table (index values) of an 8-bit GIF image is completely undetectable by human observers.
A. True
B. False
Correct answer: B
Explanation: False. The notes explicitly state that changes in the index values in the color-map table of a GIF may lead to easily detectable patterns in the image (for example, a red spot in a blue sky).
Exam takeaway: LSB in 8-bit GIF color-maps = Can create noticeable visual artifacts.