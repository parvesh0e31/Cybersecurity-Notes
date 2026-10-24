HIGH PRIORITY: Must-know questions and concepts

Question 1
What was the first ever message sent over the ARPANET in October 1969?
A. hello
B. login
C. init
D. start
Correct answer: B
Explanation: The first message ever transmitted over the ARPANET was "login", sent from UCLA to the Stanford Research Institute (SRI) on October 29, 1969.
Why the other options are incorrect: Options A, C, and D are historically incorrect placeholder words. "login" is explicitly documented in the lecture notes as the first message.
Important concept or formula to remember: ARPANET's first connection was between UCLA and SRI in 1969.
One possible variation of the question: Which two institutions formed the first ARPANET connection? (Answer: UCLA and SRI).

Question 2
In the context of ADSL (Asymmetric Digital Subscriber Line), which frequency band is allocated for upstream data?
A. 0 - 4 KHz
B. 4 KHz - 50 KHz
C. 50 KHz - 1 MHz
D. 1 MHz - 10 MHz
Correct answer: B
Explanation: In ADSL, the existing phone line frequency is divided into three bands: 0-4 KHz for standard telephone voice, 4-50 KHz for upstream data, and 50 KHz-1 MHz for downstream data.
Why the other options are incorrect: Option A is for traditional voice/phone. Option C is for downstream data. Option D is beyond the standard ADSL frequency bands discussed in the lecture.
Important concept or formula to remember: ADSL is asymmetric, meaning it allocates a much wider frequency band (50 KHz to 1 MHz) for downstream data compared to upstream data (4 KHz to 50 KHz) because users typically download more than they upload.
One possible variation of the question: What frequency range is reserved for traditional voice calls on an ADSL line? (Answer: 0 to 4 KHz).

Question 3
Which piece of equipment is located at the central office of the telephone network to separate voice and data signals for DSL users?
A. CMTS
B. Splitter
C. DSLAM
D. ONT
Correct answer: C
Explanation: The DSLAM (Digital Subscriber Line Access Multiplexer) is located at the telephone company's central office. It aggregates multiple DSL subscriber lines and separates the voice and data traffic.
Why the other options are incorrect: A Splitter is typically located at the user's home. CMTS is used in Cable internet, not DSL. ONT is used in Fiber-to-the-Home (FTTH) networks.
Important concept or formula to remember: DSLAM connects DSL users to the wider Internet at the ISP's central office.
One possible variation of the question: Where is the DSLAM located in a DSL network architecture? (Answer: Central Office).

Question 4
What is the formula for the total transmission delay when sending P packets over a path with N hops (routers), assuming all packets have length L and all links have transmission rate R?
A. N * (L / R)
B. (N + P) * (L / R)
C. (N + P - 1) * (L / R)
D. (N * P) * (L / R)
Correct answer: C
Explanation: In a store-and-forward packet-switched network, the first packet takes N * (L/R) time to reach the destination. The remaining (P - 1) packets follow right behind it, arriving one after another, each adding (L/R) time. Thus, the total time is N*(L/R) + (P-1)*(L/R) = (N + P - 1) * (L / R).
Why the other options are incorrect: Option A is the delay for a single packet (P=1). Option B incorrectly adds an extra packet delay. Option D incorrectly assumes packets cannot be pipelined and must be sent strictly sequentially after the previous one arrives.
Important concept or formula to remember: Total Transmission Delay = (N + P - 1) * (L / R).
One possible variation of the question: What is the transmission delay for a single packet traversing N hops? (Answer: N * (L/R)).

Question 5
If a network has 3 hops (N=3), you are sending 10 packets (P=10), and each packet takes 1 ms to transmit (L/R = 1 ms), what is the total transmission delay?
A. 10 ms
B. 12 ms
C. 13 ms
D. 30 ms
Correct answer: B
Explanation: Using the pipelining transmission delay formula: d_total = (N + P - 1) * (L / R). Substituting the given values: d_total = (3 + 10 - 1) * 1 ms = 12 * 1 ms = 12 ms.
Why the other options are incorrect: 10 ms would be the time to transmit 10 packets over a single hop. 13 ms incorrectly skips subtracting 1. 30 ms incorrectly assumes no pipelining (10 packets taking 3 ms each sequentially).
Important concept or formula to remember: Packet switching allows pipelining. While the first packet is on link 2, the second packet can be on link 1.
One possible variation of the question: Calculate the total delay for 5 hops and 5 packets where L/R = 2 ms. (Answer: (5+5-1)*2 = 18 ms).

Question 6
In the context of Fiber-to-the-Home (FTTH) networks, what does OLT stand for?
A. Optical Line Terminator
B. Optical Link Transmitter
C. Optical Local Translator
D. Optical Line Transmitter
Correct answer: A
Explanation: OLT stands for Optical Line Terminator. It is the endpoint hardware located at the central office in a passive optical network (PON).
Why the other options are incorrect: Options B, C, and D are fabricated distractors that sound plausible but are technically incorrect.
Important concept or formula to remember: In FTTH, the OLT sits at the central office, while the ONT (Optical Network Terminal) sits at the user's home.
One possible variation of the question: What device is placed at the user's home in an FTTH architecture? (Answer: ONT).

Question 7
According to the provided lecture slides, what is the data rate (speed) of an OC-1 optical cable link?
A. 1.544 Mbit/s
B. 51.84 Mbit/s
C. 155.52 Mbit/s
D. 622.08 Mbit/s
Correct answer: B
Explanation: The lecture clearly specifies that the base speed for an Optical Carrier (OC-1) link is 51.84 Mbit/s.
Why the other options are incorrect: 1.544 Mbps is the speed of a T1 line. 155.52 Mbps is OC-3. 622.08 Mbps is OC-12.
Important concept or formula to remember: Optical Carrier (OC) speeds are multiples of the base OC-1 speed (51.84 Mbps). For example, OC-3 is 3 * 51.84 = 155.52 Mbps.
One possible variation of the question: What is the speed of an OC-3 link? (Answer: 155.52 Mbit/s).

Question 8
What was the primary reason ARPANET switched its core protocols in 1983?
A. The original Network Control Protocol (NCP) could not handle wireless networks.
B. NCP was too monolithic and could not support a uniform inter-network structure.
C. The National Science Foundation mandated a switch to Ethernet.
D. The military required a proprietary protocol for encryption.
Correct answer: B
Explanation: ARPANET originally used Network Control Protocol (NCP), which was monolithic and handled file transfers and connections together. It was inefficient for a diverse "network of networks." In 1983, ARPANET officially switched to TCP/IP to support uniform network intercommunication.
Why the other options are incorrect: Wireless handling (A), NSF mandates (C), and military encryption (D) were not the fundamental architectural reasons for moving from NCP to the layered TCP/IP model.
Important concept or formula to remember: ARPANET switched from NCP to TCP/IP on January 1, 1983, to allow for scalable inter-networking.
One possible variation of the question: Which protocol did ARPANET use before switching to TCP/IP? (Answer: Network Control Protocol / NCP).

Question 9
In an enterprise network architecture, what device typically connects the internal Ethernet switch to the external Internet Service Provider (ISP)?
A. Digital Subscriber Line Access Multiplexer
B. Institutional router
C. Optical Network Terminal
D. Cable Modem Termination System
Correct answer: B
Explanation: In an enterprise network, local machines connect to an Ethernet switch, which then connects to an Institutional Router. This router handles routing packets between the internal enterprise network and the external ISP.
Why the other options are incorrect: DSLAM is for DSL. ONT is for FTTH. CMTS is for Cable internet.
Important concept or formula to remember: The institutional router acts as the gateway between the local enterprise network (LAN) and the wide area network (WAN/ISP).
One possible variation of the question: What device aggregates local host connections within an enterprise network before sending them to the router? (Answer: Ethernet switch).

Question 10
Which of the following describes the "Store-and-Forward" mechanism used in packet-switched networks?
A. A router must receive the entire packet before it can begin transmitting it to the next link.
B. A router splits the packet into smaller bits and forwards them instantly.
C. A router stores the packet permanently in a database before routing.
D. A router establishes a dedicated path before storing and forwarding the data.
Correct answer: A
Explanation: In packet switching, the store-and-forward mechanism means that an intermediate router must receive all the bits of a packet (store it) before it can begin transmitting the first bit onto the outbound link (forward it).
Why the other options are incorrect: Option B describes cut-through switching. Option C is incorrect because storage is temporary in RAM/buffers, not a permanent database. Option D describes circuit switching, not packet switching.
Important concept or formula to remember: Store-and-forward causes a transmission delay of L/R at every router.
One possible variation of the question: Why does packet switching introduce queuing delays? (Answer: Because packets must be stored in a buffer while waiting for the output link to become available).

MEDIUM PRIORITY: Important supporting concepts

Question 11
What is the primary function of a forwarding table in a packet-switched network?
A. To convert analog voice signals into digital packets.
B. To map a packet's destination IP address to the appropriate outgoing interface.
C. To reserve a dedicated circuit between the source and destination.
D. To resolve domain names into IP addresses.
Correct answer: B
Explanation: A forwarding table in a router looks at the destination IP address of an incoming packet and uses it to determine which outgoing interface (or link) the packet should be sent on to reach its destination.
Why the other options are incorrect: Option A describes a modem/codec. Option C describes circuit switching. Option D describes the Domain Name System (DNS).
Important concept or formula to remember: Routers use destination IPs and forwarding tables to independently route packets in a connectionless network.
One possible variation of the question: How does a router determine where to send an incoming packet? (Answer: By consulting its forwarding table).

Question 12
Which topology is described as having one expensive link and N cheap links, but is inefficient in bandwidth use due to collisions and broadcast nature?
A. Star Topology
B. Ring Topology
C. Mesh Topology
D. Bus Topology
Correct answer: D
Explanation: A Bus topology uses a single shared communication link (the "expensive" backbone) connected to multiple devices via cheap links. It is inefficient because it relies on broadcasting, and if multiple devices transmit simultaneously, collisions occur, wasting bandwidth.
Why the other options are incorrect: Star topology relies on a central switch. Mesh topology uses many expensive links (O(N^2)). Ring topology passes data sequentially, not via a single shared broadcast bus.
Important concept or formula to remember: Bus topologies suffer from collision domains and do not scale well as the number of nodes increases.
One possible variation of the question: Which topology requires O(N^2) links to directly connect N computers? (Answer: Mesh Topology).

Question 13
Which organization published the first Request for Comments (RFC 1) titled "Host Software" in 1969?
A. IEEE
B. IETF
C. Network Working Group
D. ISO
Correct answer: C
Explanation: The first RFC, titled "Host Software," was authored by Steve Crocker on behalf of the Network Working Group in April 1969.
Why the other options are incorrect: While the IETF manages RFCs today, in 1969 it was the Network Working Group. IEEE and ISO are separate standards organizations.
Important concept or formula to remember: RFCs are the foundational documents of the Internet, originating from early ARPANET researchers.
One possible variation of the question: Who authored the first RFC in 1969? (Answer: Steve Crocker).

Question 14
Which of the following is NOT one of the four categories of RFCs mentioned in the lectures?
A. Standards
B. Experimental
C. Informational
D. Proprietary
Correct answer: D
Explanation: The lecture explicitly lists the types of RFCs as: Standards, Experimental, Informational, and Historical. "Proprietary" is not a recognized category of RFCs.
Why the other options are incorrect: Options A, B, and C are true categories of RFCs.
Important concept or formula to remember: RFCs are open documents; they do not standardize closed, proprietary systems.
One possible variation of the question: Which RFC category is used to document obsolete or historical protocols? (Answer: Historical).

Question 15
In a circuit-switched network, multiplexing is primarily achieved using which of the following techniques?
Select ALL correct options.
A. CSMA/CD (Carrier Sense Multiple Access with Collision Detection)
B. FDM (Frequency Division Multiplexing)
C. TDM (Time Division Multiplexing)
D. Store-and-Forward Multiplexing
Correct answer: B, C
Explanation: Circuit switching allows multiple connections to share a single physical link using either Frequency Division Multiplexing (FDM), where the link's spectrum is divided into frequency bands, or Time Division Multiplexing (TDM), where time is divided into frames and slots.
Why the other options are incorrect: CSMA/CD is used in shared medium packet networks (like early Ethernet). Store-and-forward is a packet-switching concept.
Important concept or formula to remember: Circuit switching guarantees bandwidth by reserving physical resources (time slots or frequency bands) for the duration of the connection.
One possible variation of the question: In which multiplexing technique is the link's bandwidth divided into distinct frequency bands? (Answer: FDM).

Question 16
What causes packet loss at an intermediate router in a packet-switched network?
A. When the transmission rate of the router exceeds the speed of light.
B. When the router's forwarding table becomes corrupted.
C. When the arrival rate of packets exceeds the outgoing link capacity and the router's buffer queue becomes full.
D. When the packets are too small for the Maximum Transmission Unit (MTU).
Correct answer: C
Explanation: If multiple packets arrive at a router simultaneously and need to be forwarded over the same output link, they are placed in a queue (buffer). If the queue becomes completely full, any newly arriving packets will be dropped, resulting in packet loss.
Why the other options are incorrect: The speed of light dictates propagation delay, not loss. Forwarding table corruption causes misrouting, not typical congestion loss. Small packets do not cause drops (oversized packets might require fragmentation).
Important concept or formula to remember: Packet loss and queuing delay occur when Arrival Rate > Transmission Rate over a sustained period, filling the buffer.
One possible variation of the question: What happens when a router's buffer is full and a new packet arrives? (Answer: The packet is dropped).

Question 17
Which of the following is considered an "Unguided" transmission medium?
A. Twisted Pair Cable
B. Coaxial Cable
C. Terrestrial Radio Channels
D. Fiber Optic Cable
Correct answer: C
Explanation: Transmission media are broadly classified into Guided (wires/cables that physically guide the signal) and Unguided (wireless transmission through the air/vacuum). Terrestrial radio channels transmit electromagnetically through the air, making them unguided.
Why the other options are incorrect: Twisted pair, Coaxial, and Fiber Optic cables physically constrain and guide the signal, so they are Guided media.
Important concept or formula to remember: Guided = Cables/Wires. Unguided = Wireless/Radio.
One possible variation of the question: Provide an example of a guided transmission medium. (Answer: Twisted Pair, Coaxial, or Fiber).

Question 18
According to the OSI Reference Model, which layer is positioned directly above the Transport layer?
A. Network
B. Session
C. Data Link
D. Application
Correct answer: B
Explanation: The OSI model consists of 7 layers in order from bottom to top: Physical, Data Link, Network, Transport, Session, Presentation, Application. The layer directly above Transport is the Session layer.
Why the other options are incorrect: Network is below Transport. Data Link is below Network. Application is at the very top, above Presentation.
Important concept or formula to remember: Please Do Not Throw Sausage Pizza Away (Physical, Data Link, Network, Transport, Session, Presentation, Application).
One possible variation of the question: In the OSI model, how many layers are defined? (Answer: 7).

Question 19
When connecting N computers directly to each other in a full mesh topology, what is the primary factor that limits its scalability?
A. It causes too many data collisions.
B. It is inefficient in terms of the number of links required.
C. It requires a highly complex central router.
D. It relies entirely on broadcast communication.
Correct answer: B
Explanation: A full mesh topology requires every computer to have a direct link to every other computer. The number of links required is N(N-1)/2. As N grows, the number of links grows quadratically, making it incredibly expensive and physically inefficient to scale.
Why the other options are incorrect: Mesh prevents collisions because links are dedicated. It does not use a central router (that's a Star topology). It relies on point-to-point, not broadcast communication.
Important concept or formula to remember: Direct full-mesh connectivity requires O(N^2) links and does not scale for large networks.
One possible variation of the question: What topology uses a central node (like a switch) to connect all computers indirectly? (Answer: Star Topology).

Question 20
Which private network architecture was introduced by IBM in 1974?
A. DECnet
B. XNS
C. BITNET
D. SNA
Correct answer: D
Explanation: The lecture notes detail the history of private networks, specifically mentioning that SNA (Systems Network Architecture) was introduced by IBM in 1974.
Why the other options are incorrect: DECnet was introduced by Digital Equipment Corporation in 1975. XNS was Xerox Network Systems (1977). BITNET was introduced in 1981.
Important concept or formula to remember: Before TCP/IP became the universal standard, companies created proprietary networking architectures (like IBM's SNA).
One possible variation of the question: Which networking architecture was introduced by Digital Equipment Corporation in 1975? (Answer: DECnet).

CHALLENGING: Tricky questions, numerical problems, and conceptual traps

Question 21
A file of 640,000 bits must be transmitted from Host A to Host B over a circuit-switched network. All links use TDM with 24 slots and have a total link bit rate of 1.536 Mbps. It takes 500 msec to establish the end-to-end circuit before transmission begins. How long does it take to send the entire file?
A. 10.0 seconds
B. 10.5 seconds
C. 10.9 seconds
D. 12.5 seconds
Correct answer: B
Explanation: 
Step 1: Calculate the transmission rate per circuit (r). 
Total rate R = 1.536 Mbps = 1,536,000 bps. 
Since TDM divides this into 24 slots, the rate per user r = 1,536,000 / 24 = 64,000 bps (64 kbps).
Step 2: Calculate transmission time (d_trans). 
File size L = 640,000 bits. 
d_trans = L / r = 640,000 / 64,000 = 10 seconds.
Step 3: Calculate total time. 
T_total = Setup Time + d_trans = 0.5 s + 10 s = 10.5 seconds.
Why the other options are incorrect: 10.0 seconds forgets to add the 500 ms connection setup time. The other options result from math errors.
Important concept or formula to remember: In circuit switching, T_total = Setup Time + (Data Size / Rate per Circuit).
One possible variation of the question: If the TDM frame had 32 slots instead of 24 on a 2.048 Mbps link, what would the rate per user be? (Answer: 64 kbps).

Question 22
A network link has a capacity of 100 Mbps. Users on this network require 25 Mbps when transmitting. How many maximum users can be supported simultaneously if the network uses strictly Circuit Switching?
A. 4 users
B. 5 users
C. 10 users
D. Unlimited users
Correct answer: A
Explanation: In circuit switching, bandwidth is strictly reserved for the duration of the connection, whether the user is actively transmitting data or not. 
Formula: N_cs = C / r 
N_cs = 100 Mbps / 25 Mbps = 4 users.
Why the other options are incorrect: Even if users only transmit 10% of the time, circuit switching requires a hard reservation of 25 Mbps per user. Therefore, it cannot support more than 4 users.
Important concept or formula to remember: Circuit switching limits the number of users to exactly Total Capacity / Required Bandwidth per User.
One possible variation of the question: How does packet switching differ in this scenario? (Answer: Packet switching allows more than 4 users to share the link through statistical multiplexing, assuming they do not all transmit at once).

Question 23
Suppose there are N=30 users sharing a link in a packet-switched network. Each user transmits data only 10% of the time (p = 0.1). What is the probability that exactly ONE specific given user is transmitting, and the other 29 users are NOT transmitting?
A. 0.1
B. 0.1 * (0.9)^30
C. 0.1 * (0.9)^29
D. 30 * (0.1) * (0.9)^29
Correct answer: C
Explanation: The probability of a specific user transmitting is p = 0.1. The probability of a user NOT transmitting is (1-p) = 0.9. 
Because we are looking at ONE specific user transmitting and the OTHER 29 users not transmitting, the formula is: P = p * (1-p)^(N-1). 
Substituting the values: P = 0.1 * (0.9)^29.
Why the other options are incorrect: Option A ignores the state of the other 29 users. Option B uses ^30 instead of ^29. Option D calculates the probability that ANY ONE user (out of the 30) is transmitting (using the binomial coefficient), but the question specifically asked for "a given (specific) user".
Important concept or formula to remember: The probability of a specific user transmitting and the rest being silent is p * (1-p)^(N-1). 
One possible variation of the question: What is the probability that NONE of the 30 users are transmitting? (Answer: (0.9)^30).

Question 24
Which of the following best describes the difference in how connection state is managed between circuit switching and packet switching?
A. Packet switching maintains dedicated connection state across all routers; circuit switching is stateless.
B. Circuit switching requires a dedicated connection setup phase before data transfer; packet switching routes packets independently without prior connection setup.
C. Circuit switching uses IP addresses for routing; packet switching uses MAC addresses.
D. Both methods require a dedicated setup phase, but packet switching requires less bandwidth.
Correct answer: B
Explanation: Circuit switching requires a dedicated path to be established (setup time) before any data is sent. Packet switching is connectionless at the network layer; it routes each packet independently based on destination addresses without any prior setup.
Why the other options are incorrect: Option A is reversed. Option C is false (packet switching uses IP addresses). Option D is false because packet switching does not require a dedicated setup phase at the network level.
Important concept or formula to remember: Circuit switching = Connection-oriented (Setup required). Packet switching = Connectionless (Packets routed independently).
One possible variation of the question: Which switching method guarantees a constant bit rate and zero queuing delays once the connection is established? (Answer: Circuit Switching).

Question 25
In the context of the OSI model and early network development, what specific problem did the layered architecture approach aim to solve?
A. The need for faster transmission speeds over copper wires.
B. The limitation of having only 4 nodes on the ARPANET.
C. The monolithic nature of early protocols like NCP, which made handling diverse uniform network structures difficult.
D. The inability to send wireless signals over long distances.
Correct answer: C
Explanation: Early ARPANET used the Network Control Protocol (NCP), which was monolithic (handling everything from file transfer to connections). As networks grew, this diversity became an issue. Layering (standardized by ISO starting in 1977 and realized via TCP/IP in 1983) broke network functionalities into modular layers, making the system scalable and easier to manage.
Why the other options are incorrect: Layering is an architectural software/protocol design concept, not a solution for physical wire speeds (A), wireless transmission (D), or the strict physical limit of ARPANET nodes (B).
Important concept or formula to remember: Layered architecture provides modularity, allowing independent updates to specific network functions without redesigning the whole system.
One possible variation of the question: Which protocol replaced NCP in ARPANET to provide a better layered structure? (Answer: TCP/IP).

Question 26
If a router in a packet-switched network has 3 incoming links each transmitting at 10 Mbps, and 1 outgoing link transmitting at 20 Mbps. If data arrives at maximum capacity from all 3 incoming links simultaneously, what will happen?
A. The router will increase the outgoing link speed to 30 Mbps.
B. The router will multiplex the data seamlessly without delay.
C. Packets will be queued in a buffer, and eventually dropped if the buffer fills up.
D. The router will compress the packets to fit the 20 Mbps link.
Correct answer: C
Explanation: The total incoming rate is 3 * 10 Mbps = 30 Mbps. The outgoing rate is 20 Mbps. Since the arrival rate (30 Mbps) exceeds the transmission rate (20 Mbps), the router must store the excess packets in a queue. Once the queue is full, subsequent packets will be dropped (packet loss).
Why the other options are incorrect: Routers cannot magically increase physical link speeds (A). Data cannot be multiplexed seamlessly if input > output (B). Routers do not compress network layer packets to solve congestion natively (D).
Important concept or formula to remember: Queuing delay and packet loss occur when the cumulative arrival rate exceeds the outgoing link capacity.
One possible variation of the question: What is the term for the temporary storage of packets inside a router when the outgoing link is busy? (Answer: Buffering / Queuing).

Question 27
An enterprise network utilizes 1 Gbps Ethernet links to connect end-user computers to a central Ethernet switch. The switch connects to an Institutional router, which in turn connects to the ISP. What represents the "Network Edge" in this scenario?
A. The Institutional router and the ISP's routers.
B. The Ethernet switch only.
C. The end-user computers (hosts) generating the application data.
D. The physical fiber optic cables connecting the enterprise to the ISP.
Correct answer: C
Explanation: In computer networking, the "Network Edge" consists of the end systems (hosts, PCs, servers, smart devices) that run the applications. The routers and switches make up the "Network Core".
Why the other options are incorrect: Routers and switches (A, B) form the network core. Cables (D) are the physical media connecting the elements.
Important concept or formula to remember: Network Edge = End systems/Hosts. Network Core = Interconnected routers/switches.
One possible variation of the question: Which of the following devices operates in the Network Core? (Answer: Routers / Switches).

Question 28
Which of the following statements about Cable Internet Access (HFC) is TRUE based on the provided lecture notes?
A. It utilizes dedicated twisted-pair copper wires for each individual house to connect to the central office.
B. It provides symmetric upload and download speeds.
C. It utilizes a combination of coaxial cable and fiber optic cable, shared among hundreds of homes.
D. It relies entirely on unguided transmission media.
Correct answer: C
Explanation: Cable internet uses a Hybrid Fiber Coax (HFC) architecture. A fiber node connects to the Cable Modem Termination System (CMTS) via fiber, and then coaxial cable is used to connect from the node to hundreds of shared homes.
Why the other options are incorrect: DSL uses dedicated twisted-pair copper (A). Cable is typically asymmetric (B). Cable uses guided media (C), not unguided (wireless) media (D).
Important concept or formula to remember: Cable Internet is a shared broadcast medium, meaning bandwidth is shared among neighborhood users, unlike DSL which has a dedicated line to the central office.
One possible variation of the question: What does HFC stand for in the context of Cable Internet? (Answer: Hybrid Fiber Coax).

Question 29
A student observes that their web browsing (HTTP) and email (SMTP) traffic can be transported over the same physical network simultaneously. This is possible because:
A. The network uses circuit switching with separate frequencies for HTTP and SMTP.
B. The network uses packet switching, where packets from different applications are multiplexed and routed independently.
C. The network allocates dedicated physical copper wires for each application.
D. The router drops SMTP packets when HTTP is running.
Correct answer: B
Explanation: Packet switching allows statistical multiplexing. Packets from different applications (and different users) share the same physical links on demand, interleaved with one another, without requiring dedicated circuits.
Why the other options are incorrect: The Internet primarily uses packet switching, not circuit switching (A). Physical wires are not dedicated per application (C). Routers do not arbitrarily drop SMTP for HTTP under normal conditions (D).
Important concept or formula to remember: Packet switching enables efficient resource sharing (statistical multiplexing) among diverse applications.
One possible variation of the question: What networking concept allows multiple users' packets to be interleaved over a single shared link? (Answer: Statistical Multiplexing).

Question 30
If you are designing an Internet of Things (IoT) application to send small, infrequent temperature updates from a sensor to a server, which characteristic of packet switching makes it highly suitable for this task?
A. It provides a guaranteed, constant bit rate.
B. It requires a lengthy connection setup phase, ensuring security.
C. It does not require dedicated connection setup or reserved bandwidth, making it efficient for bursty or infrequent data.
D. It guarantees that packets will never be dropped.
Correct answer: C
Explanation: Packet switching is ideal for bursty, intermittent, or infrequent data transmission because it does not waste resources reserving a dedicated circuit. It just sends the packets into the network when data is ready.
Why the other options are incorrect: Circuit switching (not packet switching) provides guaranteed bit rates (A). Packet switching is connectionless at the network layer, so it has no setup phase (B). Packet switching does not guarantee delivery; packets can be dropped if queues fill up (D).
Important concept or formula to remember: Packet switching is highly efficient for "bursty" traffic compared to circuit switching, which wastes reserved bandwidth during idle periods.
One possible variation of the question: Why might circuit switching be inefficient for web browsing? (Answer: Because web browsing is bursty, and circuit switching wastes bandwidth when the user is reading a page and not transmitting data).