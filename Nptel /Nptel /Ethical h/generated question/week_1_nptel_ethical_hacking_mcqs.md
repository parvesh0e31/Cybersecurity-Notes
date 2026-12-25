WEEK 1 — Introduction to Ethical Hacking and Networking Concepts

Q1. Which of the following best describes "Ethical Hacking"?
A. Illegally accessing a computer system to steal data
B. Locating weaknesses and vulnerabilities by replicating the actions of malicious hackers
C. Flooding a host with sufficient network traffic to prevent responses
D. Faking the originating IP address in a datagram
Correct answer: B
Explanation: Ethical hacking refers to the act of locating weaknesses and vulnerabilities of computer and information systems by replicating the intent and actions of malicious hackers.
Exam takeaway: Ethical hacking = Penetration testing = Intrusion testing = Red teaming.

Q2. What is the key difference between a Penetration Test and a Security Test according to the notes?
A. A penetration test offers solutions, whereas a security test only reports findings.
B. A penetration test only reports findings, while a security test also analyzes policies and offers solutions.
C. A security test is illegal, while a penetration test is legal.
D. There is no difference; they are exactly the same.
Correct answer: B
Explanation: A penetration tester only reports findings and does not provide solutions. A security test includes analyzing company policies and the tester offers solutions to secure the network.
Exam takeaway: Pen Test = Report only; Security Test = Report + Solutions.

Q3. Which terminology refers to faking the originating IP address in a datagram?
A. Cracking
B. Port Scanning
C. Spoofing
D. DoS
Correct answer: C
Explanation: Spoofing is defined as faking the originating IP address in a datagram.
Exam takeaway: Spoofing = Faking IP address.

Q4. In which penetration testing methodology is the tester told everything about the network topology and authorized to interview IT personnel?
A. Black box model
B. Gray box model
C. Tiger box model
D. White box model
Correct answer: D
Explanation: In a white box model, the tester is given full details about the network topology and technology, and is authorized to interview employees.
Exam takeaway: White box = Full information; Black box = No information.

Q5. Which of the following represents inexperienced hackers who copy codes and techniques from knowledgeable hackers?
A. Packet monkeys
B. Tiger box testers
C. Red teamers
D. Ethical hackers
Correct answer: A
Explanation: Script kiddies or packet monkeys are young or inexperienced hackers who copy codes and techniques from knowledgeable hackers.
Exam takeaway: Script kiddies / Packet monkeys = Inexperienced copycats.

Q6. Which of the following is NOT a phase in circuit switching?
A. Connection establishment
B. Data transfer
C. Packet encapsulation
D. Connection termination
Correct answer: C
Explanation: The three steps required for circuit switching communication are connection establishment, data transfer, and connection termination.
Exam takeaway: Circuit switching requires a dedicated path established before data transfer.

Q7. What is a major drawback of circuit switching for data communication?
A. It cannot be used for voice communication.
B. Network resources are not dedicated.
C. Channel capacity is dedicated during the entire duration, making it inefficient for bursty traffic.
D. Packets may be delivered out of order.
Correct answer: C
Explanation: In circuit switching, the channel capacity is dedicated, which is acceptable for voice but very inefficient for bursty traffic like data.
Exam takeaway: Circuit switching = dedicated capacity, inefficient for bursty data.

Q8. Which approach to packet switching establishes a route before packet transmission starts, with all packets following the same path?
A. Datagram approach
B. Virtual Circuit approach
C. Circuit switching approach
D. Message switching approach
Correct answer: B
Explanation: In the Virtual Circuit approach, a route is established a priori, and all packets follow the same path using a store-and-forward scheme.
Exam takeaway: Virtual Circuit = Pre-established route, but links are NOT dedicated.

Q9. In the datagram approach of packet switching, which of the following statements is true?
A. A route is established before transmission.
B. Packets are guaranteed to arrive in order.
C. Duplicate packets are never generated.
D. Each packet is transmitted as an independent entity.
Correct answer: D
Explanation: In a datagram network, no route is established beforehand, and each packet is transmitted independently, which may lead to out-of-order delivery.
Exam takeaway: Datagram = Independent packets, no fixed route, dynamic routing.

Q10. The time taken by a network node to process a packet is known as:
A. Propagation delay
B. Processing delay
C. Transmission time
D. Routing delay
Correct answer: B
Explanation: Processing delay is the time taken by a node to process a packet. Propagation delay is the time for a signal to travel, and transmission time is the time to push the packet onto the link.
Exam takeaway: Processing delay = time taken by node to process.

Q11. According to the 4-layer TCP/IP Model, which layer is responsible for end-to-end message transfer?
A. Application
B. Transport
C. Network
D. Datalink
Correct answer: B
Explanation: The Transport layer in the 4-layer TCP/IP model handles end-to-end message transfer.
Exam takeaway: Transport layer = End-to-end message transfer.

Q12. Which internetworking device works at the Network layer level (Layer-3)?
A. Hub
B. Bridge
C. Router
D. Layer-2 Switch
Correct answer: C
Explanation: A Router or Layer-3 Switch works at the network layer level to connect any combination of LANs and WANs.
Exam takeaway: Router = Layer 3 (Network Layer).

Q13. Which protocol maps hardware (MAC) addresses to IP addresses?
A. ARP
B. RARP
C. ICMP
D. IGMP
Correct answer: B
Explanation: Reverse Address Resolution Protocol (RARP) maps hardware addresses to IP addresses. ARP does the reverse (IP to MAC).
Exam takeaway: RARP = MAC to IP; ARP = IP to MAC.

Q14. Which protocol allows a network device to send error messages and other information?
A. IGMP
B. UDP
C. ICMP
D. TCP
Correct answer: C
Explanation: Internet Control Message Protocol (ICMP) is used by network devices to send error messages and other operational information.
Exam takeaway: ICMP = Error messages.

Q15. Which of the following is a characteristic of UDP?
A. Connection-oriented service
B. Reliable service
C. Splits data into multiple packets automatically
D. Does not care about error control
Correct answer: D
Explanation: UDP provides a connectionless, unreliable service, never splits data into multiple packets, and does not care about error control.
Exam takeaway: UDP = Connectionless, unreliable, fast.

Q16. In TCP/IP addressing, what is the length of a Port Address?
A. 8 bits
B. 16 bits
C. 32 bits
D. 48 bits
Correct answer: B
Explanation: A Port Address is 16 bits long. An IP address is 32 bits, and a Physical (MAC) address is 48 bits.
Exam takeaway: Port = 16 bits; IP = 32 bits; MAC = 48 bits.

Q17. During data encapsulation, when a TFTP client transfers data, what is the sequence of headers appended before it becomes an Ethernet frame?
A. H-IP, H-UDP, H-TFTP
B. H-UDP, H-IP, H-TFTP
C. H-TFTP, H-UDP, H-IP, H-Eth
D. H-Eth, H-IP, H-UDP, H-TFTP
Correct answer: C
Explanation: As data flows down, headers are appended. TFTP (Application) adds H-TFTP, UDP (Transport) adds H-UDP, IP (Network) adds H-IP, and finally Ethernet (Datalink) adds H-Eth and a trailer.
Exam takeaway: Encapsulation order from data outward: App -> Transport -> Network -> Datalink.

Q18. What is the minimum size of an IP header in bytes?
A. 15 bytes
B. 20 bytes
C. 32 bytes
D. 64 bytes
Correct answer: B
Explanation: The IP layer prepends a header of a minimum of 20 bytes.
Exam takeaway: IP Header minimum size = 20 bytes.

Q19. In the IP header, the HLEN field is 4 bits long. What does it represent?
A. The total length of the datagram in bytes.
B. The length of the header expressed as the number of 32-bit words.
C. The length of the header expressed in bytes.
D. The length of the data payload only.
Correct answer: B
Explanation: HLEN represents the length of the header, expressed as the number of 32-bit words. The minimum value is 5 (which equals 20 bytes).
Exam takeaway: HLEN = number of 32-bit words.

Q20. What is the maximum possible size of an IP datagram?
A. 1500 bytes
B. 32768 bytes
C. 65535 bytes
D. 65536 bytes
Correct answer: D
Explanation: The Total Length field is 16 bits, meaning the maximum datagram size is 2^16 = 65536 bytes.
Exam takeaway: Total Length field (16 bits) -> Max size = 65536 bytes.

Q21. Which IP header field prevents a packet from traveling in a loop indefinitely?
A. Service Type
B. Fragment Offset
C. Time to Live (TTL)
D. Header Checksum
Correct answer: C
Explanation: Time to Live (TTL) prevents a packet from traveling in a loop. It is decremented at each hop; if it reaches zero, the packet is discarded.
Exam takeaway: TTL = Loop prevention.

Q22. How is the Header Checksum computed in an IP datagram?
A. By adding the entire packet using twos complement.
B. By adding the header as 16-bit integers using ones complement arithmetic, then taking the ones complement of the sum.
C. By performing an XOR operation on all 32-bit words in the header.
D. By applying an MD5 hash to the header fields.
Correct answer: B
Explanation: The header is treated as a sequence of 16-bit integers, added using ones complement arithmetic, and the ones complement of the final sum is the checksum.
Exam takeaway: Header Checksum = 16-bit ones complement addition.

Q23. Which of the following is NOT a packet sniffer tool mentioned in the notes?
A. Wireshark
B. tcpdump
C. Windump
D. Tiger box
Correct answer: D
Explanation: Wireshark, Windump, tcpdump, Tshark, and SolarWinds are packet sniffers. A Tiger box is a collection of OSs and hacking tools, not specifically just a packet sniffer tool.
Exam takeaway: Sniffers = Wireshark, tcpdump, Tshark.

Q24. In order to capture all traffic on a network segment using Wireshark, the Network Interface Card (NIC) must be put in which mode?
A. Stealth mode
B. Promiscuous mode
C. Broadcast mode
D. Hub mode
Correct answer: B
Explanation: In promiscuous mode, the sniffer can read all traffic on the network segment to which the NIC is connected, irrespective of the sender and receiver.
Exam takeaway: Promiscuous mode captures ALL traffic on the segment.

Q25. Which of the following statements about routing protocols is correct based on the notes? (Select ALL correct options)
A. Circuit switching maintains a routing table at each intermediate node.
B. A datagram approach requires every packet to contain source and destination addresses.
C. Virtual circuits establish a route before packet transmission starts.
D. In packet switching, links cannot be shared.
Correct answer: B, C
Explanation: Datagrams require source/dest addresses per packet, and virtual circuits pre-establish routes. Circuit switching does not use routing tables dynamically per packet, and packet switching *does* allow link sharing.
Exam takeaway: Datagram = full addresses in each packet; Virtual Circuit = pre-established route.

Q26. Which type of attack involves flooding a host with sufficient network traffic so that it cannot respond anymore?
A. Spoofing
B. Cracking
C. Denial of Service (DoS)
D. Port Scanning
Correct answer: C
Explanation: Denial of Service (DoS) is explicitly defined as flooding a host with sufficient network traffic so that it cannot respond anymore.
Exam takeaway: DoS = Flooding traffic to prevent response.

Q27. When a hacker leaves hidden software inside downloaded programs to ensure they can get back into a system later, this is known as a:
A. Tiger box
B. Back door
C. Packet monkey
D. White box
Correct answer: B
Explanation: Back doors are often left by original developers or installed via Trojan horses so hackers can get in again.
Exam takeaway: Back doors = mechanism to re-enter a compromised system.

Q28. What is the fundamental difference between TCP and UDP regarding packet fragmentation?
A. UDP splits data into multiple packets, TCP does not.
B. TCP splits a message into packets and reassembles them, whereas UDP never splits data into multiple packets.
C. Both TCP and UDP split messages into packets.
D. Neither TCP nor UDP split messages; IP handles all splitting.
Correct answer: B
Explanation: TCP splits a message into packets and reassembles them. UDP messages must be small enough to fit in a packet because UDP never splits data into multiple packets.
Exam takeaway: TCP = splits messages; UDP = never splits data.

Q29. True or False: In a hybrid "Gray box model," the tester is given absolutely no details about the target network beforehand.
A. True
B. False
Correct answer: B
Explanation: In a Gray box model, the company gives the tester partial information. The Black box model is where the tester is given no details.
Exam takeaway: Gray box = Partial info.

Q30. If an IP packet header has a mismatch in its checksum, what action is taken by the receiving node?
A. The packet is repaired using the payload data.
B. A request is sent to the sender to retransmit the header.
C. The datagram is immediately discarded.
D. The packet is forwarded to the application layer with a warning.
Correct answer: C
Explanation: A mismatch in the header checksum causes the datagram to be discarded.
Exam takeaway: Checksum mismatch = Packet discarded.