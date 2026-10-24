WEEK 3 — Routing Protocols, BGP, and IPv6

Q1. Which command is used on a Unix/Linux system to view the routing table?
A. route print
B. netstat -r
C. ipconfig /all
D. arp -a
Correct answer: B
Explanation: On Unix/Linux systems, the routing table is viewed using the `netstat -r` command, whereas Windows uses `route print`.
Exam takeaway: Unix/Linux = `netstat -r`; Windows = `route print`.

Q2. In a routing table, what does the flag 'G' indicate?
A. The router is up and running.
B. The destination is a host-specific address.
C. The destination is in another network (requires a gateway).
D. The route was modified by redirection.
Correct answer: C
Explanation: The 'G' flag indicates that the destination is in another network and the packet must be routed through a Gateway.
Exam takeaway: Routing flag 'G' = Gateway (destination in another network).

Q3. What type of packet delivery involves sending packets through one or more routers to reach the destination?
A. Direct Delivery
B. Local Delivery
C. Indirect Delivery
D. Default Delivery
Correct answer: C
Explanation: Indirect delivery occurs when a packet is routed through one or more routers. Direct delivery is strictly host-to-host or router-to-host on the same network.
Exam takeaway: Indirect delivery = passes through routers.

Q4. Which of the following is an example of a Dynamic routing protocol?
A. Next-hop routing
B. Default routing
C. CIDR
D. OSPF
Correct answer: D
Explanation: Dynamic routing tables are updated periodically depending on network conditions using protocols like RIP, OSPF, and BGP. 
Exam takeaway: RIP, OSPF, and BGP are dynamic routing protocols.

Q5. How is an Autonomous System (AS) defined in the context of internet routing?
A. A single router managing traffic for an entire city.
B. A set of routers and networks managed by a single organization.
C. A network that operates entirely without routing protocols.
D. A protocol that routes packets based exclusively on host-specific addresses.
Correct answer: B
Explanation: An Autonomous System (AS) is a set of routers and networks managed by a single organization, within which routers exchange information using a common routing protocol.
Exam takeaway: AS = Network(s) managed by a single organization.

Q6. Which of the following is an Exterior routing protocol used to pass routing information between different Autonomous Systems?
A. RIP
B. OSPF
C. BGP
D. ARP
Correct answer: C
Explanation: Border Gateway Protocol (BGP) is an exterior routing protocol. RIP and OSPF are interior routing protocols used within the same AS.
Exam takeaway: Interior = RIP, OSPF; Exterior = BGP.

Q7. Which of the following is a known drawback of the Routing Information Protocol (RIP)?
A. It calculates routes using Dijkstra's algorithm, consuming too much CPU.
B. It is highly susceptible to the "counting to infinity" problem and routing loops.
C. It only uses 128-bit addresses.
D. It relies heavily on TCP for routing updates.
Correct answer: B
Explanation: Problems with RIP include slow convergence for larger networks, routing loops taking a long time to detect, and the "counting to infinity" problem.
Exam takeaway: RIP drawbacks = Slow convergence, routing loops, counting to infinity.

Q8. Which algorithm does the Open Shortest Path First (OSPF) protocol use to compute the least-cost path to all destination networks?
A. Distance Vector Algorithm
B. Bellman-Ford Algorithm
C. Dijkstra's Algorithm
D. AES Algorithm
Correct answer: C
Explanation: In OSPF, each router maintains a database of the topology and calculates the least-cost path to all destination networks using Dijkstra's algorithm.
Exam takeaway: OSPF uses Dijkstra's algorithm.

Q9. In OSPF, how frequently are "Hello" packets typically sent to neighbors in a steady state to confirm they are alive?
A. Every 1 second
B. Every 10 seconds
C. Every 30 minutes
D. Every 40 seconds
Correct answer: B
Explanation: "Hello" packets are sent every 10 seconds (configurable) to neighbors. If no Hello packet is received for 40 seconds, it indicates a neighbor failure.
Exam takeaway: OSPF Hello = 10s; Failure threshold = 40s.

Q10. Which of the following OSPF packet types is used to explicitly acknowledge the receipt of flooded Link State Advertisements (LSAs)?
A. Database Description
B. Link State Request
C. Link State Update
D. Link State Acknowledgement
Correct answer: D
Explanation: The Link State Acknowledgement packet is used to explicitly ack flooded LSAs to ensure reliable flooding.
Exam takeaway: Link State Acknowledgement = Reliable LSA flooding.

Q11. Which transport protocol and port number does the Border Gateway Protocol (BGP) use to send routing messages?
A. UDP port 53
B. TCP port 179
C. TCP port 443
D. UDP port 161
Correct answer: B
Explanation: BGP uses TCP on port number 179 to send routing messages between BGP routers.
Exam takeaway: BGP = TCP Port 179.

Q12. Which statement accurately describes BGP's routing mechanism?
A. It is a link-state protocol that sends only hello messages.
B. It is a distance vector protocol, but unlike RIP, it contains complete routes.
C. It uses Dijkstra's algorithm to compute the shortest path.
D. It uses UDP to quickly blast routing tables to all neighbors.
Correct answer: B
Explanation: BGP is a distance vector protocol, but unlike RIP, BGP contains complete routes (not just hop counts).
Exam takeaway: BGP = Distance vector with complete routes.

Q13. In BGP, what happens after the initial exchange of the entire BGP routing table between peers?
A. The entire table is resent every 30 minutes.
B. Only keepalive messages are sent; routes are never updated.
C. Only incremental updates are sent as the routing tables change.
D. The peers disconnect to save bandwidth.
Correct answer: C
Explanation: Initially, BGP peers exchange the entire routing table. Subsequently, only incremental updates are sent as the routing tables change.
Exam takeaway: BGP updates = Initial full exchange -> Incremental updates only.

Q14. Which BGP message type is used to notify a peer about a syntax error or authentication failure?
A. Open
B. Update
C. Keepalive
D. Notification
Correct answer: D
Explanation: The Notification message is used to notify about some error condition (like a Message header error or Open message error).
Exam takeaway: BGP Notification = Error reporting.

Q15. In BGP error conditions, what does the "Cease" error indicate?
A. Authentication failure in the message header.
B. The hold timer has expired.
C. Syntax errors in the Open message.
D. The router is closing the connection in the absence of any other specific error.
Correct answer: D
Explanation: "Cease" is used by a router to close a connection with another router in the absence of any other error.
Exam takeaway: BGP Cease = Graceful connection closure without specific error.

Q16. What is the length of an IPv6 address?
A. 32 bits
B. 64 bits
C. 128 bits
D. 256 bits
Correct answer: C
Explanation: A major new feature of IPv6 is the address size, which uses 128-bit addresses (allowing $2^{128}$ total addresses).
Exam takeaway: IPv6 Address = 128 bits.

Q17. Which of the following is TRUE regarding the header format of an IPv6 datagram?
A. It has a variable-length base header.
B. It has a fixed-length base header of exactly 40 bytes.
C. It merges all extension headers into the base header.
D. It uses a 20-byte base header identical to IPv4.
Correct answer: B
Explanation: An IPv6 datagram begins with a fixed-length base header of exactly 40 bytes, followed by zero or more extension headers.
Exam takeaway: IPv6 Base Header = Fixed 40 bytes.

Q18. In IPv6, which type of address delivers a packet to exactly ONE computer out of a set of computers that share the same address prefix?
A. Unicast
B. Multicast
C. Broadcast
D. Anycast
Correct answer: D
Explanation: Anycast refers to a set of computers with the same address prefix, but a packet is delivered to exactly one of the computers in the set (useful for load balancing and service replication).
Exam takeaway: Anycast = Delivered to exactly ONE in a set.

Q19. Which IPv6 base header field is equivalent to the IPv4 "Time to Live" (TTL) field?
A. Flow Label
B. Priority
C. Hop Limit
D. Next Header
Correct answer: C
Explanation: The "Hop Limit" field (8 bits) in IPv6 is decremented by 1 at each hop and the packet is discarded when it reaches 0, serving the same function as TTL in IPv4.
Exam takeaway: IPv6 Hop Limit = IPv4 TTL.

Q20. In the IPv6 base header, what is the purpose of the 20-bit "Flow Label" field?
A. It specifies the routing priority class.
B. It identifies the type of extension header that follows.
C. It is used with applications that require performance guarantees (real-time traffic).
D. It indicates the length of the data payload.
Correct answer: C
Explanation: The Flow Label (20 bits) is used with applications that require performance guarantees, allowing a pair of stations to establish a high-quality path.
Exam takeaway: Flow Label = Performance guarantees / Real-time traffic.

Q21. What is the correct format for an "IPv4 Compatible IPv6 Address"?
A. 80 0's, followed by 16 1's, followed by a 32-bit IPv4 address.
B. 80 1's, followed by 16 0's, followed by a 32-bit IPv4 address.
C. 80 0's, followed by 16 0's, followed by a 32-bit IPv4 address.
D. 96 1's, followed by a 32-bit IPv4 address.
Correct answer: C
Explanation: An IPv4 Compatible IPv6 address is formulated with 80 0's, followed by 16 0's, followed by a 32-bit IP address. (An IPv4-*Mapped* address uses 16 1's).
Exam takeaway: Compatible = 80 0's + 16 0's + IPv4; Mapped = 80 0's + 16 1's + IPv4.

Q22. Which IPv4-to-IPv6 transition strategy involves encapsulating an entire IPv6 datagram inside an IPv4 network packet?
A. Dual stack
B. Header translation
C. Tunneling
D. Anycast translation
Correct answer: C
Explanation: Tunneling occurs when an IPv6 datagram flows through an intermediate IPv4 network by encapsulating the whole IPv6 packet as payload within an IPv4 packet.
Exam takeaway: Tunneling = IPv6 packet encapsulated as payload inside IPv4.

Q23. In an Aggregate Global Unicast Address, what does "TLA" stand for?
A. Top-Level Aggregation
B. Transmission Link Address
C. Transport Layer Authentication
D. Temporary Local Assignment
Correct answer: A
Explanation: In the structure of an Aggregate Global Unicast Address, TLA stands for Top-Level Aggregation (13 bits), followed by NLA (next-level) and SLA (site-level).
Exam takeaway: TLA = Top-Level Aggregation.

Q24. If a router uses "Network-specific routing," what does the routing table base its next-hop decision on?
A. The exact MAC address of the destination.
B. The specific host address of the destination computer.
C. The destination network address only.
D. The autonomous system number.
Correct answer: C
Explanation: In Network-specific routing, the routing table is based solely on the destination network address, simplifying the routing table size compared to host-specific routing.
Exam takeaway: Network-specific routing = Based on destination network.

Q25. Given the IP address 144.16.72.57 and the Subnet Mask 255.255.192.0, what is the resulting Network Address (after the logical AND operation)?
A. 144.16.0.0
B. 144.16.64.0
C. 144.16.72.0
D. 144.16.192.0
Correct answer: B
Explanation: The third octet of the IP is 72 (0100 1000 in binary). The mask is 192 (1100 0000 in binary). A logical AND yields 64 (0100 0000). Thus, the network address is 144.16.64.0.
Exam takeaway: IP AND Subnet Mask = Network Address.

Q26. What does Variable Length Subnet Masking (VLSM) allow network administrators to do?
A. Fix the subnet mask to natural boundaries across all networks.
B. Encrypt the host portion of an IP address dynamically.
C. Configure the same network with different masks to create subnets of different sizes.
D. Prevent any IP fragmentation from occurring.
Correct answer: C
Explanation: VLSM is the concept where the same network can be configured with different masks, allowing subnets of different sizes and better utilization of available addresses.
Exam takeaway: VLSM = Subnets of different sizes for efficient allocation.

Q27. In Classless Internet Domain Routing (CIDR), what does the "M" signify in the notation W.X.Y.Z / M?
A. The maximum number of hosts allowed in the network.
B. The number of leftmost contiguous bits used for the network mask.
C. The number of bits reserved for the host portion.
D. The metric cost to reach the network.
Correct answer: B
Explanation: In CIDR notation, M indicates the number of leftmost contiguous bits to be used for the network mask.
Exam takeaway: /M = Number of bits in the subnet mask.

Q28. An organization is allotted a CIDR block starting at 144.16.192.24/29. How many total addresses are in this block?
A. 4
B. 8
C. 16
D. 32
Correct answer: B
Explanation: The /29 prefix means 29 bits are used for the network portion. This leaves 32 - 29 = 3 bits for the host portion. Therefore, the block contains $2^3 = 8$ addresses.
Exam takeaway: Total addresses in CIDR block = $2^{(32 - \text{prefix length})}$.

Q29. Which of the following is a strict requirement for a valid CIDR address block assignment?
A. The block must contain exactly 256 addresses.
B. The beginning address of the block must be divisible by the number of addresses in the block.
C. The prefix length M must be a multiple of 8.
D. The block must be assigned a /24 prefix by default.
Correct answer: B
Explanation: In CIDR, the number of addresses must be a power of 2, and the beginning address in each block must be strictly divisible by the number of addresses in the block.
Exam takeaway: CIDR starting address must be divisible by the block size.

Q30. Which IPv6 Extension Header is used for packet integrity and authentication?
A. Routing Header
B. Fragment Header
C. Hop-by-hop Options Header
D. Authentication Header
Correct answer: D
Explanation: The Authentication Header in IPv6 extension headers is explicitly used for packet integrity and authentication.
Exam takeaway: Authentication Header = Integrity & Authentication.