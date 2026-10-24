WEEK 2 — IP Addressing, Fragmentation, Subnetting, TCP/UDP

Q1. Why is IP packet fragmentation required in a network?
A. Because the IP layer is responsible for reliable transport.
B. Because each datalink layer imposes a Maximum Transfer Unit (MTU) size.
C. Because routers cannot process packets larger than 20 bytes.
D. Because it helps prevent Denial-of-Service attacks.
Correct answer: B
Explanation: Each layer imposes a maximum size of packets, called the Maximum Transfer Unit (MTU). If a large packet travels through a network whose MTU is too small, fragmentation is required.
Exam takeaway: Fragmentation is necessitated by the MTU of the underlying datalink layer.

Q2. In which type of fragmentation are packet fragments reassembled at the exit router before being forwarded to the next network?
A. Opaque fragmentation
B. Non-transparent fragmentation
C. Transparent fragmentation
D. Virtual fragmentation
Correct answer: C
Explanation: In transparent fragmentation, an oversized packet is broken into fragments, and all fragments are sent to the same exit router, which reassembles them before forwarding to the next network.
Exam takeaway: Transparent = reassembled at the exit router; Non-transparent = reassembled at the final destination.

Q3. Which of the following is a major drawback of non-transparent fragmentation?
A. All packets must be routed via the same exit router.
B. It prevents the use of multiple exit routers.
C. When a large packet is fragmented, header overhead increases for each fragment.
D. Subsequent networks are completely unaware that fragmentation occurred.
Correct answer: C
Explanation: In non-transparent fragmentation, each fragment is treated as an independent packet and requires its own header (minimum 20 bytes), which increases overhead.
Exam takeaway: IP protocol uses non-transparent fragmentation, leading to increased overhead due to duplicated headers.

Q4. In an IP datagram header, the "Fragment offset" field is 13 bits long. In what multiples is this offset specified?
A. Multiples of 2 bytes
B. Multiples of 4 bytes
C. Multiples of 8 bytes
D. Multiples of 16 bytes
Correct answer: C
Explanation: The fragment offset indicates where in the original datagram the fragment belongs and is specified in multiples of 8 bytes.
Exam takeaway: Fragment offset is always calculated in multiples of 8 bytes.

Q5. Which of the following statements about the 'M' bit (More fragments flag) in an IP datagram is correct?
A. M bit = 1 indicates that the packet should not be fragmented.
B. M bit = 1 specifies that this fragment is the last one in the original packet.
C. M bit = 1 specifies that there are more fragments coming after this one.
D. M bit = 0 specifies that the packet has been dropped by the router.
Correct answer: C
Explanation: M bit stands for "more fragment". If it is 1, it means this fragment is not the last one in the original packet. If it is 0, it means it is the last fragment (or the only fragment).
Exam takeaway: M=1 means more fragments follow; M=0 means last fragment.

Q6. Which IP address class is designated by the first few bits "110"?
A. Class A
B. Class B
C. Class C
D. Class D
Correct answer: C
Explanation: Class C addresses are identified by the first three bits being "110". Class A is "0", Class B is "10", and Class D is "1110".
Exam takeaway: Class C starts with 110 and allows for 2,097,151 networks and 254 hosts per network.

Q7. What is the address range for Class D (Multicast) IP addresses?
A. 128.0.0.0 to 191.255.255.255
B. 192.0.0.0 to 223.255.255.255
C. 224.0.0.0 to 239.255.255.255
D. 240.0.0.0 to 255.255.255.255
Correct answer: C
Explanation: Class D is reserved for multicast addresses and ranges from 224.0.0.0 to 239.255.255.255.
Exam takeaway: Class D = 224.0.0.0 to 239.255.255.255 = Multicast.

Q8. Which of the following address ranges is reserved specifically for Loopback/local addresses?
A. 10.0.0.0 - 10.255.255.255
B. 127.0.0.0 - 127.255.255.255
C. 172.16.0.0 - 172.31.255.255
D. 192.168.0.0 - 192.168.255.255
Correct answer: B
Explanation: The 127.0.0.0 to 127.255.255.255 range is reserved for loopback/local address testing. The others are reserved for private use.
Exam takeaway: 127.x.x.x is exclusively for loopback.

Q9. In any classful IP network, what does the very last address of the network represent?
A. The loopback address
B. The network number
C. The default gateway
D. The directed broadcast address
Correct answer: D
Explanation: Within a particular network, the first address represents the network number, and the last address represents the directed broadcast address of the network.
Exam takeaway: First address = Network ID; Last address = Directed Broadcast.

Q10. Select ALL correct options regarding the features of the Transmission Control Protocol (TCP).
A. Process-to-process communication
B. Connectionless, unreliable service
C. Stream delivery service
D. Full-duplex communication
Correct answer: A, C, D
Explanation: TCP provides process-to-process communication, stream delivery service, full-duplex communication, multiplexing, and connection-oriented reliable service. UDP provides connectionless and unreliable service.
Exam takeaway: TCP = connection-oriented, reliable, stream, full-duplex.

Q11. Which two features are provided by UDP that are NOT present in the underlying IP layer?
A. Checksum and Sequencing
B. Checksum and Port numbers
C. Positive acknowledgements and Timeouts
D. Port numbers and Windowing
Correct answer: B
Explanation: UDP provides two features not there in IP: a checksum to verify the integrity of the UDP packet, and port numbers to identify the processes at the two ends.
Exam takeaway: UDP adds Port Numbers and Checksum on top of IP.

Q12. What is an "Association" in the context of TCP/IP?
A. A 32-bit value identifying the host process
B. A 3-way handshake established between a client and a server
C. A set of five values that describe a unique process-to-process connection
D. A set of routing table rules defining the default gateway
Correct answer: C
Explanation: An association is a set of five values: Protocol (TCP/UDP), Local host IP, Local port number, Remote host IP, and Remote port number.
Exam takeaway: Association = 5-tuple uniquely identifying a connection.

Q13. What is the length of the Sequence Number field in a TCP header?
A. 8 bits
B. 16 bits
C. 32 bits
D. 64 bits
Correct answer: C
Explanation: The Sequence Number field in the TCP header is 32 bits long and is used for the reliable delivery of messages.
Exam takeaway: TCP Sequence Number = 32 bits.

Q14. In a TCP header, which flag is sent by the client during the very first step of connection establishment?
A. SYN=0, ACK=1
B. SYN=1, ACK=0
C. SYN=1, ACK=1
D. FIN=1, ACK=0
Correct answer: B
Explanation: A connection request is sent by making SYN=1 and ACK=0. The server confirms by sending SYN=1 and ACK=1.
Exam takeaway: Initial TCP handshake message = SYN 1, ACK 0.

Q15. The TCP Checksum applies to the entire segment and a pseudo-header. Select ALL correct fields that are included in this pseudo-header.
A. Source IP address
B. Destination IP address
C. Window size
D. Protocol
Correct answer: A, B, D
Explanation: The pseudo-header contains the Source IP address, Destination IP address, protocol, and segment length. It does not include the TCP Window size.
Exam takeaway: TCP pseudo-header protects against misdelivery by checking IP-level source/dest and protocol.

Q16. What is the role of the Window field (16 bits) in the TCP header?
A. It holds the number of the next byte expected to be received.
B. It specifies how many bytes may be sent beyond the byte acknowledged.
C. It defines the maximum MTU of the underlying datalink layer.
D. It indicates the length of the TCP header in 32-bit words.
Correct answer: B
Explanation: The Window field specifies how many bytes may be sent beyond the byte acknowledged. This is called window advertisement and handles flow control.
Exam takeaway: TCP Window = Flow control (bytes allowed to be sent).

Q17. A client process requests an unused port number from its local TCP/UDP module to send a message. What are these temporary port numbers called?
A. Well-known port numbers
B. Ephemeral port numbers
C. Natural masks
D. Default ports
Correct answer: B
Explanation: Temporary port numbers requested from the local host are called ephemeral port numbers.
Exam takeaway: Ephemeral ports = Temporary ports for client processes.

Q18. What is the exact size of the UDP segment header?
A. 4 bytes
B. 8 bytes
C. 20 bytes
D. 60 bytes
Correct answer: B
Explanation: The format of a UDP segment has exactly an 8-byte header, comprising Source Port, Dest Port, Message Length, and Checksum (each 16 bits).
Exam takeaway: UDP Header = 8 bytes.

Q19. An attacker creates thousands of TCP connection requests to a target server with spoofed source IPs but never replies to the server's SYN-ACK. What attack is this?
A. ICMP Ping of Death
B. SYN Flooding Attack (Half-open connection)
C. Port Scanning
D. UDP Starvation
Correct answer: B
Explanation: In a SYN flood, the attacker creates many half-open (incomplete) connections. The target waits for the final ACK, filling up its connection table and resulting in a Denial of Service.
Exam takeaway: Half-open connections = SYN Flood DoS.

Q20. Which of the following correctly describes a "Default routing" method?
A. Routing tables are based exclusively on the next hop without network details.
B. It specifies the exact address of a host rather than a network.
C. It follows a default path if no match is found in the routing table.
D. It relies entirely on CIDR blocks to function.
Correct answer: C
Explanation: Default routing dictates that the router will follow a predefined default path if no exact match is found in its routing table.
Exam takeaway: Default routing = Fallback path when no match exists.

Q21. What does the term "Natural Mask" refer to in IP addressing?
A. A variable length mask used exclusively in CIDR.
B. The fixed division of network and host portions for Class A, B, and C addresses.
C. An IPv6 addressing mechanism.
D. A mask that dynamically changes based on network traffic.
Correct answer: B
Explanation: Class A, B, and C addresses have a fixed division of network and host portions. Masks expressing this inherent division (like 255.0.0.0 for Class A) are called natural masks.
Exam takeaway: Natural mask = Default classful mask (A=255.0.0.0, B=255.255.0.0, C=255.255.255.0).

Q22. What is the primary advantage of Variable Length Subnet Masks (VLSM)?
A. It forces all subnets to have exactly the same size.
B. It allows the same network to be configured with different masks, enabling subnets of different sizes.
C. It removes the concept of subnetting entirely.
D. It automatically encrypts the subnet portion of the IP address.
Correct answer: B
Explanation: VLSM allows the same network to be configured with different masks, creating subnets of different sizes and allowing better utilization of available addresses.
Exam takeaway: VLSM = Subnets of different sizes = better address utilization.

Q23. In Classless Internet Domain Routing (CIDR), an organization is allotted a block: 144.16.192.24/29. How many total addresses are in this block?
A. 8
B. 16
C. 29
D. 32
Correct answer: A
Explanation: A /29 prefix means 29 bits are used for the network mask. The remaining 32 - 29 = 3 bits are used for hosts. 2^3 = 8 addresses.
Exam takeaway: CIDR addresses = 2^(32 - prefix).

Q24. According to CIDR rules, which of the following is TRUE for assigning an address block?
A. The number of addresses in the block must be a multiple of 10.
B. The beginning address in each block must be divisible by the number of addresses in the block.
C. The block size must always be exactly 256.
D. The prefix M must always be less than 24.
Correct answer: B
Explanation: In CIDR, two strict rules apply: The number of addresses must be a power of 2, and the beginning address must be divisible by the number of addresses in the block.
Exam takeaway: CIDR starting address must be divisible by block size.

Q25. If an attacker wants to terminate a TCP connection aggressively or reject a connection attempt, which TCP flag will they set to 1?
A. URG
B. PSH
C. RST
D. FIN
Correct answer: C
Explanation: The RST (Reset) bit is used to reset a connection and also to reject a connection attempt. FIN is for normal termination when there is no more data.
Exam takeaway: RST = Abnormal termination/Rejection; FIN = Normal close.

Q26. Which routing method specifies the exact address of a destination computer rather than just the network it belongs to?
A. Next-hop routing
B. Network-specific routing
C. Host-specific routing
D. Default routing
Correct answer: C
Explanation: Host-specific routing specifies the address of a specific host in the routing table, rather than just the network portion.
Exam takeaway: Host-specific routing = Exact full IP matched in routing table.

Q27. In a TCP connection termination, what is the normal state change for the client immediately after it sends the first FIN packet?
A. ESTABLISHED to FIN-WAIT-1
B. FIN-WAIT-1 to FIN-WAIT-2
C. CLOSE-WAIT to LAST-ACK
D. TIME-WAIT to CLOSED
Correct answer: A
Explanation: When the client is ESTABLISHED and receives a close signal from the app, it sends a FIN and changes its state to FIN-WAIT-1.
Exam takeaway: Initial close -> Sends FIN -> Enters FIN-WAIT-1.

Q28. A router needs to fragment a 1000-byte data payload because the next network's MTU is 620 bytes. Assuming a 20-byte IP header, what will be the data payload size of the FIRST fragment?
A. 620 bytes
B. 600 bytes
C. 500 bytes
D. 380 bytes
Correct answer: B
Explanation: The MTU is 620 bytes. The IP header takes 20 bytes, leaving exactly 600 bytes for the data payload in the first fragment.
Exam takeaway: MTU = IP Header (20 bytes) + Data payload.

Q29. In the context of routing tables, which of the following describes a "Dynamic" routing table?
A. Information is inserted manually and does not change with time.
B. It updates periodically depending on network conditions using protocols like RIP or OSPF.
C. It completely avoids using IP addresses and relies only on MAC addresses.
D. It relies exclusively on default routing.
Correct answer: B
Explanation: Dynamic routing tables are updated periodically depending on network conditions using protocols like RIP, OSPF, BGP, etc. Static tables are inserted manually.
Exam takeaway: Dynamic routing = Updates automatically (RIP, OSPF, BGP).

Q30. Consider the IP header Checksum. What happens if the Checksum field is not used in a UDP header?
A. The packet is dropped immediately by the switch.
B. It is set to zero if not used.
C. It is replaced by the TCP checksum.
D. The port number acts as the checksum.
Correct answer: B
Explanation: Unlike IP and TCP, the 16-bit Checksum in the UDP header is optional. If it is not used, it is simply set to zero.
Exam takeaway: UDP Checksum is OPTIONAL and set to 0 if unused.