HIGH PRIORITY: Must-know questions and concepts

Question 1
In the Domain Name System (DNS), which type of resource record is used to map a hostname to a 128-bit IPv6 address?
A. A Record
B. AAAA Record
C. CNAME Record
D. NS Record
Correct answer: B
Explanation: An AAAA record is specifically used to map a domain name to a 128-bit IPv6 address. 
Why the other options are incorrect: An 'A' record maps a name to a 32-bit IPv4 address. A 'CNAME' record maps an alias to a canonical (true) domain name. An 'NS' record contains the IP address of the authoritative name server for a domain.
Important concept or formula to remember: A = IPv4 (32-bit), AAAA = IPv6 (128-bit).
One possible variation of the question: Which DNS record type is returned when a host queries for the authoritative name server of a domain? (Answer: NS Record).

Question 2
What is the primary difference between a recursive DNS query and an iterative DNS query?
A. Iterative queries require the client to contact the root server repeatedly, while recursive queries only contact the TLD server.
B. In a recursive query, the contacted DNS server takes the burden of resolving the name and returns the final answer, whereas in an iterative query, the contacted server returns the address of the next server to ask.
C. Recursive queries are used exclusively for AAAA records, while iterative queries are used for A records.
D. Iterative queries use TCP, while recursive queries use UDP.
Correct answer: B
Explanation: In a recursive query, the heavy load of resolution is placed on the contacted name server (it chases down the answer for the client). In an iterative query, if a server doesn't know the exact IP, it replies with a referral (the IP of the next DNS server in the hierarchy to contact), leaving the client/local DNS to make the next query.
Why the other options are incorrect: Both query types can resolve any record type (C) and generally use UDP (D). The definition in option A is factually incorrect.
Important concept or formula to remember: Recursive = "Find the answer for me." Iterative = "Tell me who to ask next."
One possible variation of the question: Why might root servers prefer iterative queries over recursive queries from local DNS servers? (Answer: To prevent heavy processing loads at the upper levels of the DNS hierarchy).

Question 3
In video compression, encoding a sequence of identical purple pixels within a single image frame as "purple, 100 times" rather than sending 100 individual purple pixel values is an example of what?
A. Temporal redundancy reduction
B. Spatial redundancy reduction
C. Dynamic Adaptive Streaming
D. Constant Bit Rate (CBR) encoding
Correct answer: B
Explanation: Spatial coding (redundancy reduction) exploits repetition within a single image or frame (e.g., a solid color background). 
Why the other options are incorrect: Temporal coding exploits repetition from one frame to the next over time (e.g., a static background across multiple frames of a video). DASH (C) is a streaming protocol, not a frame compression technique. CBR (D) refers to the transmission rate, not the spatial compression method.
Important concept or formula to remember: Spatial = Within the same image. Temporal = Across successive images/frames in time.
One possible variation of the question: Sending only the differences between frame i and frame i+1 instead of the complete frame i+1 is an example of what? (Answer: Temporal redundancy reduction).

Question 4
How does DASH (Dynamic Adaptive Streaming over HTTP) handle variations in client bandwidth?
A. The server monitors the client's bandwidth and actively changes the video resolution.
B. The client downloads a single massive video file but pauses the video if the network is slow.
C. The video is divided into chunks, each encoded at multiple bit rates, and the client dynamically requests the highest quality chunk its current bandwidth can support.
D. The server pushes video chunks to the client via UDP to ensure real-time delivery regardless of bandwidth.
Correct answer: C
Explanation: In DASH, the "intelligence" is at the client. The server stores multiple versions of the video (at different bit rates) in chunks, listed in a manifest file. The client measures its available bandwidth and explicitly requests the best chunk it can currently handle, adapting seamlessly as network conditions change.
Why the other options are incorrect: In DASH, the client (not the server) makes the decisions (A). The video is chunked, not downloaded as one massive file (B). DASH operates over HTTP (which uses TCP), not UDP (D).
Important concept or formula to remember: DASH = Intelligence at the client side + Manifest file + Multiple encodings of chunks.
One possible variation of the question: In a DASH streaming system, what file provides the client with the URLs for the different video chunks and their available encoding rates? (Answer: The manifest file).

Question 5
What is the primary motivation for Content Distribution Networks (CDNs) to deploy their servers "deep" into access networks or in regional POPs (Points of Presence)?
A. To legally bypass copyright laws in different countries.
B. To force clients to use peer-to-peer (P2P) streaming instead of client-server streaming.
C. To prevent DNS cache poisoning.
D. To scale content delivery by serving data from locations geographically closer to the end-users, thereby reducing latency and network congestion.
Correct answer: D
Explanation: A single "mega-server" cannot scale to millions of users due to single points of failure, network congestion, and long paths to distant clients. CDNs solve this by replicating content across distributed servers (like Akamai or Limelight) so users download from a nearby node.
Why the other options are incorrect: CDNs are a performance and scaling solution, unrelated to copyright evasion (A), P2P architectures (B), or DNS security vulnerabilities (C).
Important concept or formula to remember: CDNs overcome the limitations of a single centralized server by distributed replication (bringing content closer to the user).
One possible variation of the question: What term describes the CDN strategy of pushing server clusters into many lower-tier access networks? (Answer: "Enter deep").

Question 6
Which of the following is a fundamental characteristic of a Peer-to-Peer (P2P) network architecture?
A. It relies on a single, always-on central server to distribute all data.
B. It is self-scaling because consumers of resources also donate resources (bandwidth and storage) back to the network.
C. It operates at the physical layer of the OSI model.
D. It requires static IP addresses for all participating nodes.
Correct answer: B
Explanation: In a P2P network, peers act as both clients and servers. As more peers join the network to consume content, they also contribute their own upload bandwidth and storage, making the aggregate resources grow naturally with utilization (self-scalability).
Why the other options are incorrect: P2P eliminates the need for a central server (A). It operates as an overlay network at the Application layer (C). Peers are often intermittently connected and have dynamic IP addresses (D).
Important concept or formula to remember: P2P = Self-organizing overlay network + highly scalable (demand brings its own supply).
One possible variation of the question: What term is used to describe a P2P network that is constructed at the application layer on top of the existing IP network? (Answer: Overlay network).

Question 7
When analyzing network traffic with Wireshark, which of the following display filters will successfully isolate packets that are part of a TCP connection establishment (specifically, the server responding to the client's initial request)?
A. tcp.port == 80
B. tcp.flags.syn == 1 && tcp.flags.ack == 1
C. udp.port == 53
D. http
Correct answer: B
Explanation: The second step of the TCP 3-way handshake is the SYN-ACK packet sent from the server to the client. In Wireshark, you can filter for this specific packet state using the expression `tcp.flags.syn == 1 && tcp.flags.ack == 1`.
Why the other options are incorrect: `tcp.port == 80` filters all traffic on port 80, not just the SYN-ACK (A). `udp.port == 53` is for DNS queries (C). `http` filters application layer web traffic, not the transport layer TCP handshake flags (D).
Important concept or formula to remember: TCP 3-way handshake = SYN, SYN-ACK, ACK. Wireshark filters can target specific TCP flags.
One possible variation of the question: What Wireshark capture filter would you use to ONLY capture web traffic operating on the standard unencrypted web port? (Answer: port 80).

Question 8
What is the purpose of the 16-bit "Identification" field in the header of a DNS protocol message?
A. To identify the IP address of the root server.
B. To allow the client to match a received DNS reply to the corresponding DNS query it sent.
C. To specify whether the message is using IPv4 or IPv6.
D. To authenticate the DNS server using DNSSEC.
Correct answer: B
Explanation: Both DNS queries and replies share the same message format. The 16-bit Identification field is generated by the client in the query, and the server copies that exact number into the reply. This allows the client to pair incoming replies to its outstanding queries.
Why the other options are incorrect: It does not identify server IPs (A). IP versions are handled at the Network layer, not the DNS application payload (C). Authentication relies on digital signatures, not the 16-bit ID field (D).
Important concept or formula to remember: DNS uses a 16-bit transaction ID to pair connectionless UDP queries with their respective replies.
One possible variation of the question: How large is the Identification field in a DNS message header? (Answer: 16 bits / 2 bytes).

MEDIUM PRIORITY: Important supporting concepts

Question 9
Why do streaming video clients utilize a "playout buffer"?
A. To permanently store the video on the hard drive for offline viewing.
B. To translate IPv4 addresses to IPv6 addresses during transmission.
C. To compensate for network-added delay and delay jitter, ensuring continuous playback.
D. To reduce the spatial redundancy of the video frames.
Correct answer: C
Explanation: Network delays are variable (jitter). If a video player played frames exactly as they arrived from the network, the video would constantly freeze. A client-side playout buffer collects a small amount of video data before playback starts, absorbing the network jitter to provide smooth, continuous playout.
Why the other options are incorrect: Buffering is temporary, not permanent storage (A). Address translation is NAT, not buffering (B). Spatial redundancy reduction is a function of the video codec/compression (e.g., MPEG), not the network buffer (D).
Important concept or formula to remember: Playout delay and buffering = mitigation for network jitter.
One possible variation of the question: What term describes the variability of packet delays in a network, which buffering attempts to smooth out? (Answer: Jitter).

Question 10
In the context of DNS configuration, what is the primary purpose of a "Zone Transfer"?
A. To redirect users to a malicious website.
B. To copy all zone data from a primary DNS server to a secondary DNS server for high availability and fault tolerance.
C. To convert an iterative query into a recursive query.
D. To encrypt DNS traffic between the client and the resolver.
Correct answer: B
Explanation: When a new DNS server is added, or for redundancy, a secondary DNS server copies all the database records (the zone) from the primary DNS server. This process is called a zone transfer and provides high availability and fault tolerance.
Why the other options are incorrect: Redirecting to malicious sites is Cache Poisoning/Spoofing (A). Converting queries is a resolver function (C). Encrypting DNS is handled by protocols like DoH or DoT, and authentication by DNSSEC (D).
Important concept or formula to remember: Zone Transfers synchronize Primary and Secondary DNS servers.
One possible variation of the question: Which DNS server type has authoritative control over a specific domain and acts as the source for zone transfers? (Answer: Primary Authoritative DNS server).

Question 11
Which of the following describes the "DNS Cache Poisoning" vulnerability?
A. A DDoS attack that bombards root servers with excessive traffic.
B. An attacker physically destroying a DNS server.
C. An attacker intercepting a DNS query or racing the real nameserver to provide a forged DNS reply, causing the resolver to cache a bogus IP address.
D. A flaw in Wireshark that causes it to crash when analyzing DNS packets.
Correct answer: C
Explanation: DNS Cache Poisoning occurs when an attacker sends a forged DNS response to a caching resolver before the legitimate authoritative server responds. If the resolver accepts the forged packet (often by guessing the 16-bit ID), it caches the fake IP, redirecting all subsequent legitimate users to a malicious site.
Why the other options are incorrect: Option A describes a volumetric DDoS attack. Option B is a physical attack. Option D is irrelevant to DNS protocol vulnerabilities.
Important concept or formula to remember: Cache poisoning exploits the lack of built-in authentication in standard DNS UDP responses.
One possible variation of the question: What IETF standard was introduced (RFC 4033) to provide authentication and integrity to DNS responses, mitigating cache poisoning? (Answer: DNSSEC).

Question 12
You are using Wireshark to investigate a network issue and want to see the complete reconstructed payload of a web transaction, rather than looking at individual packets. Which Wireshark feature allows you to view the data exactly as the application layer sees it?
A. Packet List Pane
B. Capture Filters
C. Follow TCP/HTTP Stream
D. Name Resolution
Correct answer: C
Explanation: By right-clicking a packet and selecting "Follow -> TCP Stream" (or HTTP Stream), Wireshark reassembles the fragmented packets and displays the complete, continuous data stream exchanged between the client and server in a readable format.
Why the other options are incorrect: The Packet List Pane just shows individual packets sequentially (A). Capture filters only determine what packets are recorded to disk (B). Name resolution just converts IPs to hostnames (D).
Important concept or formula to remember: "Follow Stream" reassembles transport/application layer payloads from raw packets.
One possible variation of the question: Which menu in Wireshark contains the "Capture File Properties" to view the statistics of dropped packets and total elapsed time? (Answer: Statistics Menu).

Question 13
Which of the following is considered a significant limitation of using Wireshark for network analysis?
A. It cannot capture packets on an Ethernet network.
B. It cannot easily decrypt encrypted traffic (like HTTPS/TLS) without the proper session keys.
C. It only operates via a Command Line Interface (CLI).
D. It only captures the first 100 packets of any session.
Correct answer: B
Explanation: Wireshark captures packets as they appear on the wire. If the traffic is encrypted (e.g., HTTPS, SSH), Wireshark can capture the packets but cannot read the application layer payload (it just sees ciphertext) unless the user manually provides the decryption keys.
Why the other options are incorrect: It excels at Ethernet capture (A). It has both GUI and CLI (TShark) interfaces (C). It captures packets until stopped or storage fills up (D).
Important concept or formula to remember: Packet sniffers are blind to the contents of properly encrypted payloads.
One possible variation of the question: What level of operating system privileges is typically required to run Wireshark and put the NIC into promiscuous mode? (Answer: Administrator / Root privileges).

CHALLENGING: Tricky questions, numerical problems, and conceptual traps

Question 14
A network administrator notices that users are experiencing significant delays when streaming video. The network has plenty of bandwidth, but the video packets are being delayed by the router because the packets must wait for previous, unrelated large file transfers to finish being transmitted out of the router's interface. This specific delay is known as:
A. Propagation delay
B. Processing delay
C. Queuing delay
D. Transmission delay
Correct answer: C
Explanation: The scenario describes packets waiting in the router's buffer because the output link is currently busy transmitting other packets. The time spent waiting in the buffer is the queuing delay.
Why the other options are incorrect: Propagation delay is travel time over the physical wire (A). Processing delay is the router checking the header and routing table (B). Transmission delay is the time to push the bits of *that specific packet* onto the wire once it reaches the front of the queue (D).
Important concept or formula to remember: Total Nodal Delay = Processing + Queuing + Transmission + Propagation. Waiting behind other traffic = Queuing.
One possible variation of the question: If a router takes 2ms to inspect a packet's header and determine the output link, what type of delay is this? (Answer: Processing delay).

Question 15
Consider the DNS hierarchy. A client queries its local caching DNS server for "www.example.com". The local server does not have the answer in its cache. Under standard iterative resolution, what is the *first* external DNS server the local server will contact?
A. The Authoritative DNS server for "example.com"
B. The Top-Level Domain (TLD) server for ".com"
C. The Root DNS server
D. The web server hosting "www.example.com"
Correct answer: C
Explanation: In an iterative query, if the local DNS server has an empty cache, it must start at the very top of the hierarchy. It first contacts a Root DNS server, which replies with a referral to the .com TLD server. It then contacts the TLD server, which replies with a referral to the authoritative server for example.com.
Why the other options are incorrect: The local server doesn't know the IP of the TLD or Authoritative servers yet, so it must start at the Root (A, B). It never queries the web server for DNS resolution (D).
Important concept or formula to remember: DNS Resolution Path (Iterative): Local Server -> Root -> TLD -> Authoritative.
One possible variation of the question: What server is responsible for returning the final IP address mapping of a hostname back to the querying DNS server? (Answer: The Authoritative DNS server).