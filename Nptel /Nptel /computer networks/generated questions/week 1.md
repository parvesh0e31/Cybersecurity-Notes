I can confirm that I have access to your uploaded notes for Week 1 of the NPTEL Computer Networks course.The available files cover:

  

- **Lecture 1a & 1b:** Introduction, ARPANET History, Protocols, RFCs, and OSI Reference Model.
    
      
    
- **Lecture 2a & 2b:** Internet Access, Network Topologies (Bus, Ring, Star, Mesh), and Physical Media.
    
      
    
- **Lecture 3a & 3b:** Performance Measurement, Transmission Delay, Multiplexing, Queuing, and Circuit vs.Packet Switching.
    
      
    

Here are the 30 high-probability questions for Week 1 based strictly on your notes.

  

WEEK 1 — Introduction, Network Topologies, and Performance

  

Q1. What was the first ever message sent over the ARPANET in October 1969? A. hello B. login C. connect D.start Correct answer: B Explanation: The first ARPANET connection was established between UCLA and SRI on October 29, 1969, and the first message sent over the internet was "login". Exam takeaway: "login" was the first message sent over ARPANET.

  

Q2. Which organization was tasked with designing the interfacing processors for ARPANET in 1968? A. IBM B.Digital Equipment Corporation C. Bolt Beranek and Newman (BBN) D. Xerox Correct answer: C Explanation:In 1968, Bolt Beranek and Newman (BBN) was tasked to design the interfacing processors for ARPANET.Exam takeaway: BBN designed the ARPANET interfacing processors.

  

Q3. What year was the ARPANET officially decommissioned? A. 1983 B. 1986 C. 1990 D. 1995 Correct answer: C Explanation: NSFNET began to supersede ARPANET in 1986, and ARPANET was officially decommissioned on February 28, 1990. Exam takeaway: ARPANET decommissioned in 1990; transitioned to TCP/IP earlier in 1983.

  

Q4. Which protocol did ARPANET use before switching to TCP/IP in 1983? A. DECnet B. Systems Network Architecture (SNA) C. Network Control Protocol (NCP) D. Xerox Network Systems (XNS) Correct answer: C Explanation: ARPANET originally used Network Control Protocol (NCP), which was more monolithic, before transitioning to TCP/IP in 1983. Exam takeaway: NCP was the predecessor to TCP/IP on ARPANET.

  

Q5. Which of the following is NOT a defined category of Request for Comments (RFCs)? A. Standards B.Experimental C. Informational D. Confidential Correct answer: D Explanation: The types of RFCs include Standards, Experimental, Informational, and Historical. Confidential is not a category of RFC. Exam takeaway:RFC types are Standards, Experimental, Informational, and Historical.

  

Q6. In the 7-layer OSI Reference Model (standardized in 1984), which layer sits immediately below the Transport layer? A. Session B. Network C. Data Link D. Presentation Correct answer: B Explanation: The OSI model layers from bottom to top are: Physical, Data Link, Network, Transport, Session, Presentation,Application. Exam takeaway: Network layer is directly below the Transport layer.

  

Q7. In a Digital Subscriber Line (DSL) connection, what frequency range is allocated for downstream data? A.0 - 4 KHz B. 4 - 50 KHz C. 50 KHz - 1 MHz D. 1 MHz - 10 MHz Correct answer: C Explanation: Existing phone lines use 0-4 KHz for phone, 4-50 KHz for upstream data, and 50 KHz-1 MHz for downstream data. Exam takeaway: DSL downstream data uses the 50 KHz - 1 MHz frequency band.

  

Q8. Which of the following devices is located at the central office in a DSL access network? A. Cable Modem Termination System (CMTS) B. Digital Subscriber Line Access Multiplexer (DSLAM) C. Optical Line Terminator (OLT) D. Optical Network Terminal (ONT) Correct answer: B Explanation: In a DSL network, the DSLAM (Digital Subscriber Line Access Multiplexer) is placed at the central office to connect user lines to the Internet and telephone network. Exam takeaway: DSL uses DSLAM at the central office.

  

Q9. In a Fiber To The Home (FTTH) network, what component is installed at the customer's premises? A. OLT B. CMTS C. ONT D. DSLAM Correct answer: C Explanation: The Optical Network Terminal (ONT) or Optical Modem is placed at the home/termination point, while the Optical Line Terminator (OLT) is at the central office.Exam takeaway: ONT is at the user's home; OLT is at the central office.

  

Q10. Select ALL correct options regarding physical transmission media. A. Coaxial cable is an unguided medium. B. Twisted pair cables can be unshielded or shielded. C. Terrestrial radio channels are an example of guided media. D. Fiber optic cables use light to transmit data. Correct answer: B, D Explanation: Twisted pair (UTP/STP), coaxial, and fiber optics are guided media. Radio channels are unguided. Exam takeaway: Guided media = wires/cables; Unguided media = wireless/radio.

  

Q11. Which network topology limits scaling because it relies on 1 expensive link and N cheap links, resulting in inefficient bandwidth use? A. Ring B. Mesh C. Star D. Bus Correct answer: D Explanation: The Bus architecture consists of 1 expensive link and N cheap links, relying on broadcast and MAC, which makes it inefficient in bandwidth use as N increases. Exam takeaway: Bus topology scaling is limited by inefficient bandwidth sharing on a single common link.

  

Q12. Which topology is highly inefficient in terms of the number of links required, needing N(N-1)/2 links for N users? A. Mesh B. Star C. Ring D. Direct Point-to-Point (Fully connected) Correct answer: A, D Explanation:Direct connectivity (a full mesh) between N users requires N(N-1)/2 links, which does not scale efficiently.(Both A and D are technically correct based on the concepts, but "Mesh" is the standard term). Exam takeaway: Full mesh requires N(N-1)/2 links.

  

Q13. In a packet-switched network, when multiple packets arrive at a router for the same output link and the link is already busy, what happens? A. The router drops the packets immediately. B. The router queues the packets in a buffer. C. The router sends them back to the source. D. The router increases the transmission rate. Correct answer: B Explanation: Due to statistical multiplexing, packets are held in a queue if the output link is currently transmitting another packet. If the queue becomes completely full, packets are then dropped.Exam takeaway: Packets queue up at routers before transmission; dropping only occurs when the queue is full.

  

Q14. What is the correct formula for calculating the transmission delay ($d_{trans}$) for a single packet of length L over a link with transmission rate R? A. R / L B. L / R C. L * R D. N * (L / R) Correct answer: B Explanation: The transmission delay for a single packet over a single link is simply Length (bits) divided by Rate (bits per second), or L/R. Exam takeaway: Transmission delay = L / R.

  

Q15. If a single packet is transmitted across N consecutive links (i.e., N hops) and each link has a transmission rate R, what is the total transmission delay? A. (N-1) * (L / R) B. N * (L / R) C. (N+1) * (L / R) D. (L / R)^N Correct answer: B Explanation: For one packet across N links, the total transmission delay is N * (L/R),assuming zero propagation, processing, or queuing delays. Exam takeaway: 1 packet over N hops takes N * (L/R).

  

Q16. What is the total transmission delay for P packets traveling over N hops, assuming all links have the same rate R and packet size L? A. (N * P) * (L / R) B. (N + P - 1) * (L / R) C. (N + P) * (L / R) D. P * (N - 1) * (L / R) Correct answer: B Explanation: When sending multiple packets, they are pipelined. The first packet takes N*(L/R) to arrive, and each subsequent (P-1) packet arrives every (L/R) seconds. Total time = N*(L/R) + (P-1)*(L/R) = (N + P - 1) * (L/R). Exam takeaway: Pipelined packet delay formula is $d_{total\_trans} = (N + P - 1) \times \frac{L}{R}$.

  

Q17. Suppose 10 packets are transmitted across 3 hops. Each packet takes 1 ms to transmit over a link ($L/R = 1$ ms). What is the total transmission delay? A. 13 ms B. 12 ms C. 30 ms D. 10 ms Correct answer: B Explanation: Using the formula $(N + P - 1) \times (L / R)$, we get $(3 + 10 - 1) \times 1 \text{ ms} = 12 \text{ ms}$. Exam takeaway: Apply the pipelining formula directly to save time on calculation questions.

  

Q18. A file of 640,000 bits must be transmitted over a circuit-switched network. The network uses Time Division Multiplexing (TDM) with 24 slots, and the total link rate is 1.536 Mbps. If the connection setup time is 500 msec, how long does it take to completely send the file? A. 10 seconds B. 10.5 seconds C. 5.5 seconds D.11 seconds Correct answer: B Explanation: The rate per user is $1.536 \text{ Mbps} / 24 = 64,000 \text{ bps}$.Transmission time for the data is $L / R = 640,000 / 64,000 = 10 \text{ seconds}$. Total time = Setup Time + Transmission Time = $0.5 \text{ s} + 10 \text{ s} = 10.5 \text{ seconds}$. Exam takeaway: For circuit switching,don't forget to add the connection setup time to the data transmission time!

  

Q19. In a packet-switching scenario, a 100 Mbps link is shared by users who each require 25 Mbps when active, but they only transmit 10% of the time. Which formula correctly represents the probability that exactly ONE specific user out of 30 total users is transmitting while the other 29 are not? A. $0.1 \times (0.9)^{30}$ B.$0.1 \times (0.9)^{29}$ C. $0.9 \times (0.1)^{29}$ D. $(0.1)^{30}$ Correct answer: B Explanation: The probability that a specific user is transmitting is $p=0.1$. The probability that the other $N-1$ users are NOT transmitting is $(1-p)^{N-1} = (0.9)^{29}$. Therefore, the probability is $0.1 \times (0.9)^{29}$. Exam takeaway:The probability of exactly one specific user transmitting is $p \times (1-p)^{N-1}$.

  

Q20. Consider a 100 Mbps circuit-switched link. If each user requires a dedicated 25 Mbps, what is the absolute maximum number of users that can be supported simultaneously? A. 4 users B. 5 users C. 25 users D. 100 users Correct answer: A Explanation: Circuit switching reserves bandwidth statically. $N_{cs} = C / r = 100 \text{ Mbps} / 25 \text{ Mbps} = 4 \text{ users}$. Exam takeaway: Circuit switching cannot oversubscribe bandwidth; capacity strictly equals Link Rate / User Rate.

  

Q21. Which private networking architecture was introduced by Digital Equipment Corporation in 1975? A. SNA B. DECnet C. XNS D. BITNET Correct answer: B Explanation: DECnet was introduced by Digital Equipment Corporation in 1975, while SNA was by IBM in 1974, and XNS by Xerox in 1977. Exam takeaway: DECnet = Digital Equipment Corporation (1975).

  

Q22. Select ALL statements that are true regarding Packet Switching. A. It eliminates the need for connection setup before sending data. B. It allocates dedicated frequency bands to individual users. C. It allows more users to share a network if users are "bursty" (idle most of the time). D. It relies on routing tables/forwarding tables to direct packets. Correct answer: A, C, D Explanation: Packet switching does not require connection setup, allows statistical multiplexing for bursty users, and uses forwarding tables. Allocating dedicated frequency bands (FDM) is a characteristic of Circuit Switching. Exam takeaway: Packet switching handles bursty traffic better than circuit switching by eliminating dedicated resource allocation.

  

Q23. Which multiplexing technique divides the transmission capacity of a link into distinct frequency bands,assigning each band to a different circuit? A. Time Division Multiplexing (TDM) B. Frequency Division Multiplexing (FDM) C. Statistical Multiplexing D. Code Division Multiplexing Correct answer: B Explanation:Frequency Division Multiplexing (FDM) divides the link by frequencies, giving each circuit its own band. Exam takeaway: FDM separates signals by frequency; TDM separates them by time slots.

  

Q24. In the context of a network protocol, what is its primary purpose? A. To physically connect two hardware devices. B. To define the format, order of messages sent and received, and actions taken on message transmission or receipt. C. To prevent all packet collisions on a bus topology. D. To convert analog signals to digital signals. Correct answer: B Explanation: A protocol dictates the rules of communication, including message formats, sequencing, and the actions taken upon sending or receiving data (as shown in the Human vs. Computer Interaction Protocol examples). Exam takeaway: Protocols standardize the format and order of messages exchanged between entities.

  

Q25. What is the fundamental difference between an Enterprise Network and a Home Network based on the provided topological diagrams? A. Enterprise networks solely rely on DSL modems. B. Enterprise networks typically utilize institutional routers and ethernet switches with high-speed local links (e.g., 1 Gbps) before connecting to an ISP. C. Home networks require national ISPs, while enterprise networks bypass ISPs entirely.D. Enterprise networks only use wireless connections. Correct answer: B Explanation: The notes show enterprise networks connecting numerous clients to an ethernet switch at 1 Gbps, which connects to an institutional router, and then to an ISP. Home networks typically connect directly to a local ISP via a modem (Cable/DSL). Exam takeaway: Enterprise networks use internal institutional routers and switches to aggregate high-speed local traffic.

  

Q26. Which routing component holds the mapping between destination IP addresses and the appropriate outgoing interfaces? A. DSLAM B. Forwarding Table C. Optical Splitter D. MAC Table Correct answer: B Explanation: In packet switching, routers use a "Forwarding Table" that maps Destination IPs to the correct Outgoing Interface. Exam takeaway: Routers direct packets using Forwarding Tables.

  

Q27. True or False: In a purely point-to-point direct connection between exactly two computers, complex addressing and routing protocols are strictly necessary. A. True B. False Correct answer: B Explanation: As stated in the notes, in a direct Point-to-Point configuration between two devices, "we do not need addressing,routing, protocol, etc. Physical layer: coding, modulation, etc." Exam takeaway: Point-to-point links between just two devices do not require addressing or routing.

  

Q28. What does "BITNET", the private network launched in 1981, stand for? A. Basic Internet Transfer Network B. Because It's Time Network C. Broadband Interconnected Technology Network D. Binary Integrated Transmission Network Correct answer: B Explanation: BITNET stands for "Because It's Time Network" (1981).Exam takeaway: BITNET = Because It's Time Network.

  

Q29. What is the transmission speed of an OC-12 backbone link? A. 51.84 Mbit/s B. 155.52 Mbit/s C. 622.08 Mbit/s D. 2488.32 Mbit/s Correct answer: C Explanation: According to the backbone speed table, OC-1 is 51.84 Mbps, OC-3 is 155.52 Mbps, and OC-12 is 622.08 Mbps. Exam takeaway: OC-12 speed is 622.08 Mbit/s.

  

Q30. Why is the "Mesh" topology considered inefficient for a large number of hosts? A. It relies on a single central switch, creating a single point of failure. B. It causes massive packet collisions. C. It requires an excessive number of physical links to connect all nodes directly to each other. D. It forces all packets to travel in a circle, increasing delay. Correct answer: C Explanation: A full mesh requires every computer to connect directly to every other computer, leading to an inefficient $N(N-1)/2$ number of links, making it unscalable.Exam takeaway: Mesh topology scales poorly due to wiring complexity/link count.

  

Please let me know when you are ready, and simply type **"NEXT WEEK"** to proceed with Week 2!