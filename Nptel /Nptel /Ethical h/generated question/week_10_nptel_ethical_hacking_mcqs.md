

Q1. An attacker plants a physical probe directly into a smart card's chip to read the data flowing through its internal buses. Which category of hardware attack does this represent? A. Non-invasive attack B. Black Box Testing C. Side Channel Analysis D. Invasive attack Correct answer: D Explanation: Physical probing is an invasive attack because it requires physically altering or directly interacting with the internal circuitry of the chip using sophisticated instrumentation. Exam takeaway: Invasive attacks (like physical probing and reverse engineering) physically interfere with the hardware, whereas non-invasive attacks (like side-channel and black-box) do not.

  

Q2. Which of the following countermeasures is specifically designed to protect an Integrated Circuit (IC) against physical probing attacks? A. Adding dummy computational loops B. Adding a metal mesh on top of the circuit C. Introducing a random noise generator D. Applying software masking schemes Correct answer: B Explanation: Adding a metal mesh on top of the circuit ensures that if the circuit is physically probed, it will cause a short circuit and reset the stored data, preventing the attacker from reading it. Exam takeaway: A metal mesh is a physical countermeasure designed to destroy data upon invasive physical tampering.

  

Q3. What is the fundamental premise of a Side Channel Attack? A. It targets the mathematical weaknesses of the underlying cryptographic algorithm (e.g., RSA or AES). B. It exploits the unintended leakage of physical information (like time, power, or heat) during the device's normal operation. C. It relies on intercepting plaintext data before it reaches the encryption module. D. It involves physically destroying the IC to extract the hardcoded key from ROM. Correct answer: B Explanation: A side channel attack does not question the mathematical security of an algorithm. Instead, it exploits the implementation of the algorithm by capturing unintended physical leakages, such as power consumption, timing, or electromagnetic emissions. Exam takeaway: Side channel attacks target the _implementation_ of an algorithm, not the mathematics behind it.

  

Q4. In a timing analysis attack against the Square-and-Multiply algorithm (used in RSA), what specific relationship does the attacker try to exploit? A. The execution time depends linearly on the number of '1' bits in the secret key. B. The execution time depends exponentially on the size of the modulus 'n'. C. The execution time is shorter when the key contains more '0' bits than '1' bits. D. The execution time fluctuates based on the temperature of the processor. Correct answer: A Explanation: In the standard square-and-multiply algorithm, a '1' bit requires both a square and a multiply operation, while a '0' bit requires only a square operation.Therefore, the total execution time depends linearly on the number of '1' bits in the key. Exam takeaway:Standard square-and-multiply reveals the count of '1' bits through varying execution times.

  

Q5. How can developers implement a countermeasure against timing analysis attacks on the Square-and-Multiply algorithm? A. By switching from RSA to AES encryption. B. By making the code branches symmetric (e.g., executing dummy multiplication for '0' bits). C. By increasing the key size from 1024 bits to 2048 bits. D.By storing the private key in a non-volatile memory (NVM). Correct answer: B Explanation: Making the execution time data-independent is the primary defense. By making the branches symmetric (doing a dummy multiplication even if the bit is '0'), the execution time becomes uniform regardless of the key's bit sequence.Exam takeaway: Dummy operations mask timing differences, making the execution time independent of the key.

  

Q6. Which of the following are valid side channels that can be exploited by an attacker? Select ALL correct options. A. Power Consumption B. Electromagnetic (EM) Emissions C. Heat D. Faulty Outputs Correct answer: A, B, C, D Explanation: All of these are recognized side channels. An operating cryptographic device can leak information through power consumption, EM emissions, heat, faulty outputs, timing, and data coupling. Exam takeaway: Side channels encompass almost any observable physical trait of a running microchip.

  

Q7. In the context of Power Analysis attacks, what is the primary difference between Simple Power Analysis (SPA) and Differential Power Analysis (DPA)? A. SPA requires millions of traces, whereas DPA requires only a single trace. B. SPA involves the visual examination of power waveforms, while DPA partitions data and uses statistical differences to find peaks. C. SPA is an invasive attack, while DPA is a non-invasive attack. D. SPA targets symmetric key algorithms, while DPA exclusively targets public-key algorithms. Correct answer: B Explanation: Simple Power Analysis (SPA) relies on directly viewing the power consumption waveforms to identify large features (like rounds or bit values). Differential Power Analysis (DPA) is more complex; it involves capturing many traces, partitioning them based on guessed bits, and calculating statistical differences to reveal the key. Exam takeaway: SPA = Visual inspection; DPA = Statistical analysis of multiple traces.

  

Q8. Which of the following is considered a Software-based countermeasure against power analysis attacks?A. Implementing special logic styles that minimize data-dependent leakage. B. Introducing a random noise generator in the hardware. C. Introducing redundant computations and internal randomization (e.g., multiplying intermediate values by a random number). D. Random process interrupts for timing de-synchronization.Correct answer: C Explanation: Redundant computations and internal randomization (masking data representations with random values) are software-level fixes. The other options are hardware-based countermeasures. Exam takeaway: Software countermeasures alter the code's execution flow or data representation, while hardware countermeasures alter the physical circuit properties.

  

Q9. What does the acronym PUF stand for in the context of hardware security? A. Protected User Facility B.Physical Unclonable Function C. Programmable Universal Firewall D. Private Unilateral Function Correct answer: B Explanation: PUF stands for Physical Unclonable Function. It acts as a digital fingerprint for a device based on the complex and variable nature of its physical material. Exam takeaway: PUF = Physical Unclonable Function.

  

Q10. Which of the following are desirable properties of a Physical Unclonable Function (PUF)? Select ALL correct options. A. Evaluatable B. Unique C. Unclonable D. One-way Correct answer: A, B, C, D Explanation:A PUF must be Evaluatable (easy to compute y from x), Unique (contains identity information), Unclonable (hard to physically or mathematically duplicate), and One-way (hard to find the challenge x given the response y). Exam takeaway: A strong PUF is easy to use but practically impossible to replicate or reverse-engineer.

  

Q11. How does an Arbiter PUF generate a 1-bit response? A. By measuring the initial power-up state of an SRAM cell. B. By comparing the oscillation frequencies of two different ring oscillators. C. By comparing the accumulated propagation delay of a signal racing through two symmetric paths. D. By measuring the heat dissipated by a specific logic gate. Correct answer: C Explanation: An Arbiter PUF is composed of switching stages where a challenge selects a path. An arbiter circuit at the end compares the accumulated delay of the signal racing through the two paths to output a 1 or 0. Exam takeaway: Arbiter PUF = Path delay comparison.

  

Q12. In a Ring Oscillator PUF (ROPUF), what physical characteristic causes the oscillators to behave differently, creating the unique response? A. Deliberately misaligned clock signals B. Unavoidable manufacturing process variations C. Variations in the external power supply voltage D. Dynamic RAM refreshing rates Correct answer: B Explanation: Even if two Ring Oscillators are designed identically,unavoidable manufacturing process variations at the deep-submicron level cause them to have slightly different oscillation frequencies. Exam takeaway: Process variations during manufacturing provide the "randomness" that makes PUFs unique.

  

Q13. Why is an SRAM PUF difficult to implement securely on an FPGA? A. FPGAs do not contain SRAM memory blocks. B. SRAM modules in FPGAs are cleared by default on power-up. C. FPGAs operate at too high a frequency for SRAM PUFs to stabilize. D. The power consumption of FPGAs masks the SRAM startup values. Correct answer: B Explanation: An SRAM PUF relies on the random initial state (0 or 1) of the SRAM cells immediately upon power-up. However, FPGAs typically clear their SRAM modules by default during the boot/configuration process, destroying this randomness. Exam takeaway: Default memory clearing on FPGAs ruins the initial random state required for SRAM PUFs.

  

Q14. What is a major security advantage of using a PUF to generate a private/public key pair over traditional key storage methods? Select ALL correct options. A. The key never leaves the IC's cryptographic boundary. B.The key does not need to be stored in non-volatile memory (NVM) like EEPROM. C. The key generation process takes zero clock cycles. D. The key is generated from intrinsic device properties and deleted from RAM after use. Correct answer: A, B, D Explanation: PUFs allow a key to be generated "on the fly" using the device's intrinsic properties. This means the key does not need to be burned into EEPROM (which an attacker could physically extract), it never leaves the boundary, and it can be deleted from volatile memory immediately after use. Exam takeaway: PUFs eliminate the need to store static secret keys in hackable non-volatile memory.

  

Q15. A Hardware Trojan consists of two main components. What are they? A. Infiltrator and Exfiltrator B.Trigger and Payload C. Mask and Capacitor D. Arbiter and Oscillator Correct answer: B Explanation: A Hardware Trojan is completely characterized by its Trigger (the condition that activates the Trojan) and its Payload (the malicious activity it executes once triggered). Exam takeaway: Hardware Trojan = Trigger + Payload.

  

Q16. Based on the Trojan Taxonomy by Banga and Hsiao, a Hardware Trojan that activates based on a specific sequence of clock cycles using an internal counter is classified as: A. Combinational Trojan B. Analog Trojan C. Sequential Trojan D. Information Leakage Trojan Correct answer: C Explanation: A Sequential (or Synchronous) Trojan, often called a "Time Bomb", relies on sequential logic (like a k-bit counter) to trigger after a certain number of clock cycles or a specific state sequence. Combinational Trojans trigger based on a specific input pattern without memory/state. Exam takeaway: Sequential Trojans use state/memory (counters),while Combinational Trojans rely only on current inputs.

  

Q17. Which of the following best describes an "Analog Trojan"? A. A Trojan that only infects analog telephone lines. B. A Trojan that uses a temperature sensor to trigger, or a capacitor to slowly accumulate charge before activating the payload. C. A Trojan that modifies the digital logic gates into an XOR cascade. D. A Trojan that leaks information via an FM radio signal. Correct answer: B Explanation: Analog Trojans interact with the physical analog properties of the chip, such as using a temperature sensor for an activity-triggered event or an analog payload (like a slowly charging capacitor attached to a logic line) to disrupt operation. Exam takeaway:Analog Trojans rely on continuous physical parameters (temperature, voltage, capacitance) rather than discrete digital logic.

  

Q18. How does an "Information Leakage Trojan" generally operate? A. It deletes all the data inside the CPU cache. B. It leaks the secret key via a modified Pseudo-Random Number Generator (PRNG) or by purposely inducing side-channel leakage. C. It sends the key over the internet via an HTTP POST request. D. It opens a physical port on the motherboard for debugging. Correct answer: B Explanation: An Information Leakage Trojan modifies the hardware (like a crypto module or PRNG) to subtly leak the key through predictable outputs or by intentionally increasing side-channel emissions (like power or EM). Exam takeaway: Leakage Trojans compromise keys stealthily by tweaking PRNGs or amplifying side channels.

  

Q19. Why is detecting a Hardware Trojan extremely difficult using traditional logic testing? Select ALL correct options. A. They have extremely small hardware overhead, making them hard to spot. B. They are designed to be highly stealthy. C. The trigger nodes intentionally have very low observability and controllability. D. There is no single detection method that covers all possible types of Trojans. Correct answer: A, B, C, D Explanation:Hardware Trojans are incredibly hard to detect because they add minimal logic, they hide in massive circuits,trigger conditions are exceptionally rare (low observability/controllability), and the sheer variety of designs means no single test works for all of them. Exam takeaway: High complexity, low trigger probability, and small size make Trojans highly evasive to standard testing.

  

Q20. Assertion (A): Hardware Trojans can sometimes be used for defensive purposes. Reason (R): Designers can intentionally insert hidden circuitry to detect unauthorized modifications or to serve as a unique IC fingerprint for copyright protection. A. Both A and R are true, and R is the correct explanation of A. B. Both A and R are true, but R is not the correct explanation of A. C. A is true, but R is false. D. A is false, but R is true.Correct answer: A Explanation: While Trojans are typically malicious, the same underlying concept (hidden,tightly controlled logic) can be used defensively to create IC fingerprints for copyright protection or to trigger a lockdown if tampering is detected. Exam takeaway: Hidden hardware logic (Trojans) can be weaponized by attackers or used as tamper-detection by defenders.

  

Q21. In the modern IC design and manufacturing lifecycle, which of the following stages introduces a risk of Hardware Trojan insertion? A. Using third-party IPs B. Using standard cells and CAD tools from EDA vendors C. Offshore fabrication (Fab) D. All of the above Correct answer: D Explanation: The modern fabless manufacturing model relies on outsourced IP, third-party EDA tools, and offshore foundries. An intelligent adversary could insert a Trojan at any of these untrusted stages. Exam takeaway: The entire outsourced IC supply chain (IP, tools, fab) represents an attack surface for Hardware Trojans.

  

Q22. What characterizes a "Multi-Level Attack" regarding Hardware Trojans? A. An attack that requires administrative software privileges to trigger the hardware. B. An attack that relies on a nexus (collaboration) between multiple untrusted parties in the supply chain (e.g., IP vendor and Foundry). C. An attack that hits the L1, L2, and L3 cache simultaneously. D. An attack that uses timing, power, and EM side channels at the same time. Correct answer: B Explanation: A Multi-Level Attack involves a nexus between multiple parties in the supply chain. This collaboration eases the burden on individual attackers and makes the Trojan even harder to detect. Exam takeaway: Multi-level attacks involve conspiracy among different entities in the IC manufacturing lifecycle.

  

Q23. Which of the following Hardware Trojan detection approaches is categorized as "Destructive"? A. Run-time monitoring B. Side-channel analysis C. Reverse Engineering (De-packaging and imaging the IC) D. Logic Testing Correct answer: C Explanation: Destructive detection (a non-mainstream approach) involves de-packaging the IC, dissolving layers, and taking images (Reverse Engineering). Run-time, side-channel, and logic testing are non-destructive. Exam takeaway: Destructive detection destroys the chip to verify its layout against the original blueprints.

  

Q24. True or False: In a Side Channel Attack, the mathematical robustness of the encryption algorithm (like AES or RSA) is directly broken. A. True B. False Correct answer: B Explanation: Side channel attacks do not question or break the mathematical security of the algorithms. They exploit weaknesses in how the algorithm is _implemented_ on the physical hardware (e.g., leaking power or time). Exam takeaway: Side channel attacks bypass the math by attacking the physics of the implementation.

  

Q25. Which characteristic of an asymmetric key algorithm (like RSA) makes it particularly vulnerable to Timing Analysis attacks? A. It relies on extremely large keys that take too long to transmit. B. The computation time for the private key operation depends directly on the sequence of bits in the key. C. It requires a constant connection to a Certificate Authority. D. The public key is broadcasted in plaintext. Correct answer: B Explanation: In RSA, operations like modular exponentiation (square-and-multiply) execute differently depending on whether a bit is 0 or 1. This means the overall computation time is dependent on the key. Exam takeaway: Data-dependent execution paths in asymmetric algorithms create timing vulnerabilities.

  

Q26. Which type of attack analyzes the behavior of a circuit by simply sending inputs and observing the outputs, without physically tampering with the device? A. Physical Probing B. Black Box Testing C. Reverse Engineering D. Destructive Testing Correct answer: B Explanation: Black Box testing is a non-invasive attack where the attacker only monitors the input/output behavior of the circuit to deduce the algorithm or secrets,without opening the chip. Exam takeaway: Black box testing = Non-invasive I/O analysis.

  

Q27. In the context of a Hardware Trojan, what does the "Payload" do? A. It dictates the specific condition under which the Trojan wakes up. B. It executes the malicious activity, such as corrupting data or leaking a key. C. It powers the Trojan using a hidden battery. D. It prevents the Trojan from being detected during logic testing. Correct answer: B Explanation: The payload is the part of the Trojan that performs the actual malicious action (the "what"). The trigger is the condition that wakes it up (the "when"). Exam takeaway: Trigger = When to attack; Payload = What the attack does.

  

Q28. What is the primary difference between a "Virus" and a "Hardware Trojan"? A. A virus is a software-level malware, whereas a Hardware Trojan is a physical modification of an IC's circuitry. B. A virus steals data, but a Hardware Trojan only destroys hardware. C. A virus requires an internet connection, whereas a Hardware Trojan operates via Bluetooth. D. There is no difference; they are synonymous. Correct answer: A Explanation:A virus is malicious software (code) that infects an OS or application. A Hardware Trojan is a deliberate,physical, malicious alteration of the actual silicon or circuitry of a microchip during its design or fabrication.Exam takeaway: Hardware Trojans exist at the physical/silicon level, far beneath the operating system where traditional software viruses live.

  

Q29. A smart card developer uses a mechanism where the cryptographic operations are occasionally interrupted by random process pauses to misalign the execution time. What is this a countermeasure against?A. Physical Probing B. Social Engineering C. Power and Timing Side Channel Attacks D. Phishing Correct answer: C Explanation: Random process interrupts provide internal timing de-synchronization. This misaligns the power traces and timing measurements, making it incredibly difficult for an attacker to average the traces effectively in DPA or Timing Analysis attacks. Exam takeaway: Random interrupts destroy the trace alignment necessary for statistical side-channel attacks.

  

Q30. If a company wants to authenticate a microchip without storing any secret cryptographic keys in its vulnerable non-volatile memory (EEPROM), what technology should they implement? A. Advanced Encryption Standard (AES) B. Physical Unclonable Function (PUF) C. Public Key Infrastructure (PKI) D. Hardware Trojan Correct answer: B Explanation: A PUF leverages the intrinsic physical variations of the microchip to generate a unique response (a fingerprint) on demand. This eliminates the need to store a static digital key in memory where it could be stolen. Exam takeaway: PUFs provide hardware-based authentication without requiring secure permanent memory.

  

**I have successfully completed generating the questions for all 10 weeks!**

  

To ensure you receive the complete and comprehensive **FINAL REVISION LIST** (Step 8)—including the top 50 questions, 30 confusing distinctions, 30 key facts/tools, 20 trickiest statements, and the last-minute revision sheet—without running into response length limits, please reply with **"FINAL REVISION"** and I will generate it for you immediately!