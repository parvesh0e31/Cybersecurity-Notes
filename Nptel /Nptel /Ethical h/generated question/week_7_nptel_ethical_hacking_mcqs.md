WEEK 7 — Cryptographic Hash Functions, Digital Signatures, and Network Security Applications

Q1. In the classification of hash functions, what is the primary difference between a Modification Detection Code (MDC) and a Message Authentication Code (MAC)?
A. MDC uses a secret key, whereas MAC does not.
B. MDC is used to preserve message integrity, while MAC authenticates the source in addition to preserving integrity.
C. MDC is used for asymmetric encryption, and MAC is used for symmetric encryption.
D. MAC applies to blocks of data, while MDC applies to streams.
Correct answer: B
Explanation: An unkeyed hash function (MDC) is used to preserve the integrity of a message. A keyed hash function (MAC) is used to authenticate the source of a message in addition to preserving its integrity.
Exam takeaway: MDC = Integrity only (unkeyed); MAC = Integrity + Authentication (keyed).

Q2. Which property of a cryptographic hash function states that given a message 'x', it should be difficult to find another message 'x\'' such that H(x) = H(x\')?
A. First preimage resistance
B. Second preimage resistance
C. Collision resistance
D. Message authentication
Correct answer: B
Explanation: Second preimage resistance means that if you are given a specific message 'x', you cannot easily find a different message 'x\'' that hashes to the exact same value.
Exam takeaway: Second preimage resistance = Hard to find a match for a *given* message.

Q3. According to the notes on the Birthday Attack, if a hash function produces an n-bit hash value, approximately how many random messages must be hashed to have a high probability of finding a collision?
A. 2^n
B. n^2
C. 2^(n/2)
D. 2^(n-1)
Correct answer: C
Explanation: The birthday attack principle states that if about 2^(n/2) random messages are hashed by H, it is highly probable to find two messages x and x' satisfying H(x) = H(x').
Exam takeaway: Birthday attack collision probability = 2^(n/2) messages.

Q4. In the SHA-512 algorithm, the message is processed in blocks of what size, and how many rounds are performed for each block?
A. 512-bit blocks, 64 rounds
B. 1024-bit blocks, 80 rounds
C. 512-bit blocks, 80 rounds
D. 1024-bit blocks, 64 rounds
Correct answer: B
Explanation: The SHA-512 compression function processes the message in 1024-bit blocks and consists of 80 rounds for each 1024-bit block.
Exam takeaway: SHA-512 = 1024-bit blocks, 80 rounds.

Q5. How many times is the underlying unkeyed hash function (H) called during the computation of an HMAC?
A. One time
B. Two times
C. Three times
D. Four times
Correct answer: B
Explanation: The HMAC function is defined as HMAC(M) = H(K || P || H(K || Q || M)). This formula explicitly involves two calls to the hash function H.
Exam takeaway: HMAC requires exactly two hash function calls.

Q6. In which type of digital signature is the signing transformation applied to the message itself, allowing the verification transformation to retrieve the original message?
A. Signature with appendix
B. Signature with message recovery
C. Blind signature
D. Probabilistic signature
Correct answer: B
Explanation: In a signature with message recovery, the signing transformation is applied to the message itself, and the verification transformation retrieves (recovers) the message.
Exam takeaway: Message recovery signature = Verification recovers the original message.

Q7. What is the primary advantage of using Probabilistic signatures over Deterministic signatures?
A. They execute much faster on older hardware.
B. They use symmetric keys instead of public keys.
C. They offer better protection against some kinds of forgery by generating different signatures for the same message on different runs.
D. They do not require a Certification Authority (CA).
Correct answer: C
Explanation: Probabilistic signatures generate different signatures on different runs even if the message remains the same. This randomness offers better protection against certain forgery attacks.
Exam takeaway: Probabilistic signature = Different signature each time = Better forgery protection.

Q8. Which type of digital signature requires the active participation of the signer, but does NOT allow the signer to know the actual message they are signing?
A. Undeniable Signature
B. Blind Signature
C. ElGamal Signature
D. Deterministic Signature
Correct answer: B
Explanation: In a Blind Signature, the signer is not allowed to know the message to sign, but their active participation is still necessary to generate the signature (e.g., using a blinded message $m^*$).
Exam takeaway: Blind Signature = Signer signs without seeing the message.

Q9. What characterizes an "Undeniable Signature"?
A. The signature can be verified offline by anyone with the public key.
B. The signer does not know the contents of the message being signed.
C. Active participation of the signer is necessary during signature verification.
D. The signature is generated using a symmetric key.
Correct answer: C
Explanation: For an undeniable signature, the active participation of the signer is necessary during the signature verification process, preventing them from later denying a legitimate signature.
Exam takeaway: Undeniable Signature = Signer must actively participate in verification.

Q10. In digital signature attacks, what type of forgery occurs when the attacker can generate signatures on certain messages over which the attacker has NO control?
A. Total break
B. Selective forgery
C. Existential forgery
D. Chosen-message forgery
Correct answer: C
Explanation: Existential forgery means the attacker can generate signatures on certain messages, but the attacker has no control over what those messages are.
Exam takeaway: Existential forgery = Attacker cannot control the message content being forged.

Q11. Which of the following fields is NOT part of the X.509 v3 Digital Certificate format?
A. Certificate Serial Number
B. Validity Period
C. Subject Public Key Information
D. Subject Private Key Information
Correct answer: D
Explanation: A digital certificate binds a public key to an entity. It contains the Subject's Public Key Information, but it NEVER contains the private key.
Exam takeaway: Digital certificates contain PUBLIC keys, never private keys.

Q12. What mechanism does a Certification Authority (CA) use to maintain a list of certificates that have been compromised or are no longer valid?
A. X.509 Blacklist
B. Certificate Revocation List (CRL)
C. Digital Signature Algorithm (DSA)
D. Master Secret Table
Correct answer: B
Explanation: If a certificate is compromised or expires, the CA revokes it and maintains a list of these revoked certificates known as the Certificate Revocation List (CRL).
Exam takeaway: CRL = List of revoked/invalid certificates maintained by CA.

Q13. In the network protocol stack, where does the Secure Socket Layer (SSL) reside?
A. Above the Application Layer and below the Transport Layer.
B. Below the Application Layer and above the Transport Layer (TCP/IP).
C. Inside the Network Layer (IP).
D. At the Datalink Layer.
Correct answer: B
Explanation: SSL sits between the Application Layer (HTTP, LDAP, POP3) and the Network/Transport Layer (TCP/IP) to provide reliable end-to-end secure service.
Exam takeaway: SSL operates between the Application layer and Transport layer (TCP).

Q14. What is the basic function of the SSL Record Protocol regarding data fragmentation?
A. It fragments application message data into blocks of 16 Kbytes or smaller.
B. It fragments application message data into blocks of 64 Kbytes.
C. It never fragments data; it relies entirely on IP fragmentation.
D. It fragments data into exactly 1024-byte chunks.
Correct answer: A
Explanation: The SSL Record Protocol takes an application message, fragments it into 16 Kbytes or smaller chunks, encapsulates it with headers, encrypts it, and forwards it to TCP.
Exam takeaway: SSL Record Protocol fragments data to <= 16 Kbytes.

Q15. In the SSL Alert Protocol, what happens if the first byte of the alert message contains the value 2?
A. A warning is issued, but the connection continues.
B. The SSL session is considered fatal and is terminated immediately.
C. The cipher suite is renegotiated.
D. A request is sent for the client's certificate.
Correct answer: B
Explanation: The SSL Alert Protocol uses 2 bytes. The first byte is 1 for a warning and 2 for fatal. If "fatal", the SSL session is terminated.
Exam takeaway: SSL Alert Byte 1: 1 = Warning, 2 = Fatal (terminates session).

Q16. What is the specific purpose of the SSL ChangeCipherSpec Protocol?
A. To securely exchange the server's digital certificate.
B. To alert the client of a fatal error in the connection.
C. To cause the pending session state to be established as a fixed state.
D. To fragment the application data into 16 KB records.
Correct answer: C
Explanation: The SSL ChangeCipherSpec Protocol consists of a single message carrying the value 1. Its purpose is to cause the pending session state to be established as a fixed state, finalizing the negotiated cipher suite.
Exam takeaway: ChangeCipherSpec = Establishes pending state as fixed state.

Q17. Which of the following correctly maps an SSL-based service to its well-known port number?
A. HTTPS -> 80
B. LDAP -> 443
C. POP3 -> 995
D. SMTP -> 25
Correct answer: C
Explanation: According to the notes, the secure SSL-based ports are HTTPS (443), LDAP (646), SMTP (465), and POP3 (995).
Exam takeaway: Secure Ports: HTTPS=443, POP3=995, SMTP=465, LDAP=646.

Q18. During Phase 1 of the SSL Handshake Protocol, which of the following items is sent by the client in the "Client Hello" message? (Select ALL correct options)
A. SSL version
B. Random number (used to protect key exchange)
C. Server's digital certificate
D. CipherSuite
Correct answer: A, B, D
Explanation: In Phase 1, the client sends the SSL version, a Random number, Session ID, and CipherSuite. The server's digital certificate is sent by the server in a later phase.
Exam takeaway: Client Hello = SSL version + Random + Session ID + CipherSuite.

Q19. In the SSHv1 protocol, the server uses a short-term encryption key to ensure perfect forward secrecy (making later recovery impossible). What are the characteristics of this short-term key?
A. 1024-bit RSA, changed every 24 hours.
B. 768-bit RSA, changed every hour.
C. 256-bit AES, changed every session.
D. 128-bit MD5, changed every minute.
Correct answer: B
Explanation: The SSHv1 server uses two keys. The short-term encryption key is a 768-bit RSA key that is regenerated as a background task and changed every hour.
Exam takeaway: SSHv1 Short-term key = 768-bit RSA, changes every hour.

Q20. Which of the following is a key feature of the Secure Shell (SSH) protocol that makes it a powerful tool for ethical hackers and sysadmins?
A. It provides security directly at the IP layer.
B. It allows port forwarding (tunneling over SSH).
C. It relies exclusively on UDP for faster transmission.
D. It requires a physical hardware token for authentication.
Correct answer: B
Explanation: SSH was designed as a secure replacement for telnet/rlogin and explicitly allows port forwarding (tunneling over SSH), along with built-in support for proxies/firewalls.
Exam takeaway: SSH feature = Port forwarding (tunneling).

Q21. What is the fundamental difference between IPSec "Tunnel Mode" and "Transport Mode"?
A. Tunnel mode encrypts only the transport layer info, while Transport mode encrypts the entire IP packet.
B. Tunnel mode encapsulates the entire IP packet, while Transport mode encapsulates only the transport layer information.
C. Tunnel mode is used exclusively for IPv4, and Transport mode is used for IPv6.
D. Tunnel mode does not provide confidentiality, whereas Transport mode does.
Correct answer: B
Explanation: In Tunnel Mode, the entire IP packet is encapsulated within IPSec protection (often used firewall-to-firewall). In Transport Mode, only the transport layer information is encapsulated (used host-to-host).
Exam takeaway: Tunnel Mode = Entire IP packet; Transport Mode = Transport layer info only.

Q22. Which of the following statements about IPSec implementation is correct?
A. It is optional for both IPv4 and IPv6.
B. It is required for IPv4, but optional for IPv6.
C. It is required for IPv6, but optional for IPv4.
D. It operates at the Application Layer.
Correct answer: C
Explanation: IPSec is security built into the IP layer. It is required for IPv6 but remains optional for IPv4.
Exam takeaway: IPSec = Required for IPv6, optional for IPv4.

Q23. Which of the following is cited as a major problem or limitation of using IPSec?
A. It does not provide replay protection.
B. It is easily broken by brute-force attacks.
C. It does not allow the use of Network Address Translation (NAT).
D. It only supports MD5 hashing.
Correct answer: C
Explanation: The notes explicitly list problems with IPSec as: excessively complex, does not allow the use of NAT, and routers need to be made IPSec aware.
Exam takeaway: IPSec limitation = Breaks/Does not allow NAT.

Q24. How does Secure HTTP (S-HTTP) fundamentally differ from HTTPS?
A. S-HTTP secures the entire connection, while HTTPS secures only the password fields.
B. HTTPS requires client-side public certificates, while S-HTTP requires biometric authentication.
C. HTTPS secures the entire connection channel (running on top of SSL/TLS), while S-HTTP is designed to send individual messages securely.
D. S-HTTP uses UDP, while HTTPS uses TCP.
Correct answer: C
Explanation: S-HTTP is designed to send individual messages securely over the web, whereas HTTPS (HTTP over SSL/TLS) establishes a secure connection channel between two hosts.
Exam takeaway: S-HTTP = Secures individual messages; HTTPS = Secures the entire connection.

Q25. An attacker possesses a set of messages and the corresponding digital signatures generated by the victim. The attacker uses this to forge a new signature. What type of attack is this?
A. Key-only attack
B. Known-message attack
C. Chosen-message attack
D. Ciphertext-only attack
Correct answer: B
Explanation: In a known-message attack, the attacker knows some messages and the signatures of the signer on these messages, and uses them to compromise the system.
Exam takeaway: Known-message attack = Attacker has pre-existing messages + signatures.

Q26. Which specific hash algorithm utilizes a round constant based on the cube root of the first 80 prime numbers?
A. MD5
B. SHA-1
C. SHA-256
D. SHA-512
Correct answer: D
Explanation: The SHA-512 compression function consists of 80 rounds, using a 64-bit value Wt and a round constant based on the cube root of the first 80 prime numbers.
Exam takeaway: SHA-512 constant = Cube root of first 80 primes.

Q27. When a user connects to a secure website, how do they verify that the server's public key actually belongs to that organization and not an attacker?
A. By pinging the server and checking the TTL.
B. By validating the server's Digital Certificate, which is digitally signed by a trusted Certification Authority (CA).
C. By performing a reverse DNS lookup.
D. By comparing the MAC address of the server with the IP address.
Correct answer: B
Explanation: Digital certificates bind public keys to entities and are digitally signed by the private key of a trusted CA. If signatures are unforgeable, nobody other than the CA can generate a valid certificate.
Exam takeaway: CA signature on a Digital Certificate guarantees the public key belongs to the entity.

Q28. During the SSL Handshake Protocol, both the client and the server generate and exchange random numbers. What is the primary purpose of these random numbers?
A. To determine the size of the application data fragments.
B. To select the SSL version to be used.
C. To protect the key exchange process (e.g., against replay attacks).
D. To compress the digital certificates.
Correct answer: C
Explanation: In the Client Hello and Server Hello phases, a random number is sent. The notes specify that this random number is "used to protect key exchange."
Exam takeaway: SSL Random numbers = Protect key exchange.

Q29. A user receives a digital certificate, but their browser warns them that it is invalid. Upon checking the CA's records, it is found on the CRL. What does this mean?
A. The certificate was encrypted using a weak algorithm.
B. The certificate's private key has been published online.
C. The certificate has been officially revoked by the CA due to compromise or expiration.
D. The certificate is a self-signed Root CA.
Correct answer: C
Explanation: The Certificate Revocation List (CRL) is maintained by the CA to list certificates that have become invalid (e.g., due to expiry or compromised private keys) and are revoked.
Exam takeaway: CRL = List of revoked certificates.

Q30. True or False: A Message Authentication Code (MAC) is calculated purely as a function of the message M, without any secret keys, making it identical to an MDC.
A. True
B. False
Correct answer: B
Explanation: False. A Message Authentication Code (MAC) is a *keyed* hash function calculated as a function of the message AND a secret key: MAC = F(K, M). This differentiates it from an MDC, which is unkeyed.
Exam takeaway: MAC = F(K, M) [Key is required].