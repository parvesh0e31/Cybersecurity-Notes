WEEK 6 — Basic Concepts of Cryptography

Q1. In the context of security attacks, "Fabrication" is an attack primarily directed against which security service?
A. Confidentiality
B. Integrity
C. Availability
D. Authenticity
Correct answer: D
Explanation: According to the notes, Fabrication is an attack on authenticity, where an entity pretends to be a different entity or creates a false stream.
Exam takeaway: Fabrication = Authenticity; Interruption = Availability; Interception = Confidentiality; Modification = Integrity.

Q2. Which of the following is considered a "Passive" attack because it is very difficult to detect?
A. Denial of Service (DoS)
B. Replay attack
C. Traffic analysis
D. Masquerade
Correct answer: C
Explanation: Passive attacks obtain information being transmitted (eavesdropping) and include the release of message contents and traffic analysis. They do not alter data, making them hard to detect.
Exam takeaway: Passive attacks = Eavesdropping, Traffic analysis, Release of message contents.

Q3. What is the formula to calculate the total number of keys required for a private (symmetric) key cryptosystem involving 'n' different parties?
A. n(n+1)/2
B. n(n-1)/2
C. 2^n
D. n^2
Correct answer: B
Explanation: In a symmetric key system, to establish a unique key before communication between any two parties in a group of 'n', exactly n(n-1)/2 keys are needed.
Exam takeaway: Number of symmetric keys for n parties = n(n-1)/2.

Q4. In a classical Transposition Cipher, what is a major drawback that makes it vulnerable to cryptanalysis?
A. The number of possible keys is limited to 26!.
B. It is computationally intensive and requires modern hardware.
C. The ciphertext has the exact same letter frequency as the original plaintext.
D. It relies heavily on prime factorization.
Correct answer: C
Explanation: A transposition cipher permutes the letters without substituting them. Thus, the ciphertext retains the exact same letter frequency as the plaintext, which can be exploited by guessing column sizes and probable words.
Exam takeaway: Transposition cipher = Same letter frequency as plaintext.

Q5. What are the key size and block size for the Data Encryption Standard (DES) algorithm?
A. Block size: 128 bits, Key size: 128 bits
B. Block size: 64 bits, Key size: 56 bits
C. Block size: 64 bits, Key size: 128 bits
D. Block size: 56 bits, Key size: 64 bits
Correct answer: B
Explanation: In DES, the plaintext is processed in 64-bit blocks, and the key used for encryption is 56 bits in length.
Exam takeaway: DES = 64-bit block, 56-bit key, 16 rounds.

Q6. How does the Triple DES (3DES) algorithm operate on a plaintext block 'P' using three keys (K1, K2, K3)?
A. Encrypt with K1, Encrypt with K2, Encrypt with K3
B. Encrypt with K1, Decrypt with K2, Encrypt with K3
C. Decrypt with K1, Encrypt with K2, Decrypt with K3
D. Encrypt with K1, Encrypt with K2, Decrypt with K3
Correct answer: B
Explanation: Triple DES uses three keys and three executions of the DES algorithm in the sequence of encrypt-decrypt-encrypt: C = E_K3 [ D_K2 [ E_K1 [P] ] ].
Exam takeaway: Triple DES = Encrypt-Decrypt-Encrypt (E-D-E); Effective key length = 168 bits.

Q7. In the Advanced Encryption Standard (AES), what is the fixed block length specified by the standard?
A. 64 bits
B. 128 bits
C. 192 bits
D. 256 bits
Correct answer: B
Explanation: While the original Rijndael proposal allowed block lengths of 128, 192, or 256 bits, the AES standard strictly limits the block length to exactly 128 bits (with key sizes of 128, 192, or 256 bits).
Exam takeaway: AES Standard Block Size = Exactly 128 bits.

Q8. Which step in an AES round involves a non-linear substitution?
A. ShiftRows
B. MixColumns
C. SubBytes
D. AddRoundKey
Correct answer: C
Explanation: The SubBytes step in an AES round performs non-linear substitution. ShiftRows is transposition, MixColumns mixes column operations, and AddRoundKey adds the round key to the state.
Exam takeaway: SubBytes = Non-linear substitution.

Q9. In Public Key Cryptography, if Sender A wants to ensure ONLY Receiver B can read a message (Confidentiality), which key should Sender A use to encrypt the message?
A. Sender A's Private Key
B. Sender A's Public Key
C. Receiver B's Private Key
D. Receiver B's Public Key
Correct answer: D
Explanation: For confidentiality (encryption), the sender encrypts the message with the recipient's public key. Only the recipient has the corresponding private key to decrypt it.
Exam takeaway: Confidentiality = Encrypt with Receiver's Public Key.

Q10. In Public Key Cryptography, if Sender A wants to prove their identity to Receiver B (Authentication/Digital Signature), which key should Sender A use?
A. Sender A's Private Key
B. Sender A's Public Key
C. Receiver B's Private Key
D. Receiver B's Public Key
Correct answer: A
Explanation: For digital signature and authentication, the sender signs/encrypts the message with their own Private Key. Anyone can verify it using the sender's Public Key.
Exam takeaway: Authentication/Signature = Sign with Sender's Private Key.

Q11. In the RSA algorithm, if p = 7 and q = 17, what is the value of Euler's totient function, Φ(n)?
A. 119
B. 96
C. 120
D. 24
Correct answer: B
Explanation: Φ(n) = (p - 1)(q - 1). Therefore, Φ(n) = (7 - 1) * (17 - 1) = 6 * 16 = 96.
Exam takeaway: Φ(n) = (p-1)(q-1) in RSA.

Q12. The security of the RSA algorithm relies on the computational difficulty of which mathematical problem?
A. Calculating discrete logarithms
B. Solving elliptic curve equations
C. Factoring a large integer (n) into its two prime factors (p and q)
D. Reversing a cryptographic hash function
Correct answer: C
Explanation: RSA is secure because the problem of factoring 'n' into two prime factors is computationally very difficult. Knowing p and q allows an intruder to calculate Φ(n) and eventually the private key 'd'.
Exam takeaway: RSA security = Difficulty of Prime Factorization.

Q13. Which of the following statements about the Diffie-Hellman Key Exchange is TRUE?
A. It is primarily used to encrypt and decrypt large data files.
B. It requires the sender and receiver to share a key prior to communication.
C. It cannot be used to encrypt and decrypt messages directly.
D. Its security relies on the difficulty of prime factorization.
Correct answer: C
Explanation: The Diffie-Hellman algorithm allows a group of users to agree on a secret key over an insecure channel, but it cannot be used to encrypt and decrypt messages. Its effectiveness depends on discrete logarithms.
Exam takeaway: Diffie-Hellman = Key exchange ONLY (no encryption/decryption).

Q14. The Diffie-Hellman key exchange is most susceptible to which of the following active attacks?
A. Dictionary Attack
B. Rainbow Table Attack
C. Man-in-the-Middle (Intruder-in-the-Middle) Attack
D. Denial of Service (DoS) Attack
Correct answer: C
Explanation: Diffie-Hellman is susceptible to a Man-in-the-Middle (MITM) attack by an active intruder who intercepts the public values exchanged between A and B.
Exam takeaway: Diffie-Hellman vulnerability = Man-in-the-Middle attack.

Q15. Select ALL correct options. Which of the following statements accurately compare Symmetric and Asymmetric encryption?
A. Symmetric encryption is much faster than asymmetric encryption.
B. DES is about 100 times faster than RSA.
C. RSA uses kilobits/second, while DES uses megabits/second.
D. Asymmetric encryption uses a single shared key.
Correct answer: A, B, C
Explanation: Symmetric encryption (like DES) is much faster (megabits/second) than asymmetric encryption like RSA (kilobits/second)—about 100 times faster. Asymmetric encryption uses a pair of keys, not a single shared key.
Exam takeaway: Symmetric encryption is significantly faster than Asymmetric.

Q16. What is the fundamental difference between an MDC (Modification Detection Code) and a MAC (Message Authentication Code)?
A. MDC uses a secret key, while MAC does not.
B. MDC is an unkeyed hash function used for integrity, while MAC is a keyed hash function used for both integrity and source authentication.
C. MDC is used for asymmetric encryption, while MAC is used for symmetric encryption.
D. MAC relies on AES, while MDC relies on RSA.
Correct answer: B
Explanation: Unkeyed hash functions (MDC) are used to preserve message integrity. Keyed hash functions (MAC) use a secret key to authenticate the source in addition to preserving integrity.
Exam takeaway: MDC = Unkeyed (Integrity); MAC = Keyed (Integrity + Authentication).

Q17. In cryptographic hash functions, the property where it is difficult to find *any* two arbitrary messages x and x' such that H(x) = H(x') is called:
A. First preimage resistance
B. Second preimage resistance
C. Collision resistance
D. Message authentication
Correct answer: C
Explanation: Collision resistance means it should be computationally infeasible to find *any* pair (x, x') where x != x' and H(x) = H(x').
Exam takeaway: Collision resistance = Finding ANY two messages with the same hash.

Q18. What is the size of the hash output generated by the SHA-1 algorithm?
A. 128 bits
B. 160 bits
C. 256 bits
D. 512 bits
Correct answer: B
Explanation: The SHA family sizes are: SHA-1 (160-bit), SHA-256 (256-bit), SHA-384 (384-bit), and SHA-512 (512-bit). The MD family uses 128-bit hashes.
Exam takeaway: SHA-1 = 160 bits; MD5 = 128 bits.

Q19. In the SHA-512 algorithm, the message is processed in blocks of what size?
A. 128 bits
B. 256 bits
C. 512 bits
D. 1024 bits
Correct answer: D
Explanation: The SHA-512 compression function processes the message in 1024-bit blocks. It consists of 80 rounds for each 1024-bit block and updates a 512-bit buffer.
Exam takeaway: SHA-512 processes data in 1024-bit blocks.

Q20. How many calls to the underlying hash function (H) are required to generate an HMAC?
A. One
B. Two
C. Three
D. Dependent on the message size
Correct answer: B
Explanation: The formula for HMAC is HMAC(M) = H(K || P || H(K || Q || M)). This structure explicitly involves two calls to the underlying hash function H.
Exam takeaway: HMAC requires exactly TWO hash function calls.

Q21. According to the Birthday Attack principles, if a hash function produces an n-bit hash value, approximately how many random messages must be hashed to have a high probability of finding a collision?
A. 2^n
B. n^2
C. 2^(n/2)
D. 2^(n-1)
Correct answer: C
Explanation: A birthday attack dictates that if about $2^{n/2}$ random messages are hashed, it is highly probable to find a collision (two messages with the same hash).
Exam takeaway: Birthday attack collision probability = $2^{n/2}$ messages.

Q22. Based on the rules of the Birthday Attack to maintain security, what is the RECOMMENDED minimum bit-size for hash values?
A. 64 bits
B. 128 bits
C. 160 bits (or greater)
D. 256 bits
Correct answer: C
Explanation: The notes explicitly state that the bit-size n of hash values should be at least 128, but values greater than or equal to 160 are recommended to resist birthday attacks.
Exam takeaway: Recommended hash size to prevent birthday attacks >= 160 bits.

Q23. Assertion (A): Cryptographic hash computation is generally much faster than symmetric/asymmetric encryption.
Reason (R): Hash functions do not use a secret key to map a message to a fixed-length digest.
A. Both A and R are true and R is the correct explanation of A.
B. Both A and R are true but R is not the correct explanation of A.
C. A is true but R is false.
D. A is false but R is true.
Correct answer: B
Explanation: Assertion A is true; hash computations execute faster in software than encryption algorithms. Reason R is partially true (unkeyed hashes don't use keys, though MACs do), but the speed difference is fundamentally due to the design of the algorithms (like SHA vs AES/RSA), not purely the absence of a key.
Exam takeaway: Hash functions are significantly faster than encryption algorithms.

Q24. In an RSA scenario, Sender A encrypts a message using $C = M^e \pmod n$. How will the receiver recover the original plaintext message $M$?
A. $M = C^e \pmod n$
B. $M = C^d \pmod n$
C. $M = (C+d) \pmod n$
D. $M = C \pmod{\Phi(n)}$
Correct answer: B
Explanation: In RSA, decryption is performed using the private key $d$ with the formula $M = C^d \pmod n$.
Exam takeaway: RSA Decryption = $C^d \pmod n$.

Q25. Which classical cipher replaces each letter of the alphabet with the letter three places after it?
A. Transposition Cipher
B. Caesar Cipher
C. Playfair Cipher
D. IDEA Cipher
Correct answer: B
Explanation: The Caesar Cipher is the earliest known substitution cipher, which replaces each letter with the letter three places after it.
Exam takeaway: Caesar Cipher = Substitution cipher (shift by 3).

Q26. Which of the following best defines "Non-repudiation" in security services?
A. Ensuring the data has not been altered.
B. Confirming the identity of the sender.
C. Preventing either party from later denying their participation in a communication.
D. Protecting data against eavesdropping.
Correct answer: C
Explanation: Non-repudiation ensures that parties cannot later deny sending or receiving the data.
Exam takeaway: Non-repudiation = Parties cannot deny their actions.

Q27. A "Blind Signature" in digital signatures possesses which unique characteristic?
A. The signer does not use their private key.
B. The verifier does not need the public key.
C. The signer actively participates but is not allowed to know the message they are signing.
D. It relies entirely on symmetric encryption.
Correct answer: C
Explanation: In a Blind Signature, the signer is not allowed to know the message they are signing, though their active participation (using their private key on blinded data) is necessary.
Exam takeaway: Blind Signature = Signer signs without seeing the actual message.

Q28. In AES, which block sizes and key sizes were originally permitted in the Rijndael proposal before AES was standardized?
A. Block size: 64 bits; Key sizes: 56, 112, 168 bits
B. Block size: 128, 192, or 256 bits; Key size: 128, 192, or 256 bits
C. Block size: exactly 128 bits; Key sizes: exactly 256 bits
D. Block size: 64 bits; Key size: 128 bits
Correct answer: B
Explanation: The Rijndael proposal allowed both block length and key length to be independently specified to be 128, 192, or 256 bits. AES later limited the block length strictly to 128 bits.
Exam takeaway: Rijndael allowed 128/192/256 for BOTH block and key sizes.

Q29. Which of the following is considered an attack on "Availability" (Interruption)?
A. Man-in-the-Middle Attack
B. Traffic Analysis
C. Eavesdropping
D. Denial of Service (DoS)
Correct answer: D
Explanation: A Denial of Service attack prevents access to resources, making it an attack on availability (Interruption).
Exam takeaway: Interruption / DoS = Attack on Availability.

Q30. In Diffie-Hellman Key Exchange, if User A chooses random 'x' and User B chooses random 'y', which mathematical formula represents the final shared secret key computed by both users?
A. $g^{(x+y)} \pmod n$
B. $g^{(x-y)} \pmod n$
C. $g^{xy} \pmod n$
D. $(g^x \times g^y) \pmod n$
Correct answer: C
Explanation: Both parties arrive at the same key by raising the received value to their own random number. User A computes $(g^y)^x \pmod n$ and User B computes $(g^x)^y \pmod n$, which both equal $g^{xy} \pmod n$.
Exam takeaway: Diffie-Hellman Shared Secret = $g^{xy} \pmod n$.