Yes. I’ve corrected **all LaTeX/formula formatting** below while keeping your content essentially the same. You can copy this directly into Obsidian.

# 📘 WEEK 2 — LECTURE 4a

## Delays in Network and Throughput

### ⭐ 1. Types of Network Delay

Total network delay can involve:

**Transmission + Propagation + Processing + Queuing**

|Delay|Meaning|Key idea|
|---|---|---|
|⭐ Transmission|Time to put all packet bits onto the link|Depends on packet size & bandwidth|
|⭐ Propagation|Time for bits to travel through the medium|Depends on distance & signal speed|
|⭐ Processing|Time router takes to process packet|Routing/forwarding decision|
|⭐ Queuing|Time packet waits in router buffer|Depends on network congestion|

---

## ⭐ 2. Propagation Delay

**Definition:** Time taken by the bits to **travel/flow from one end of the link to the other**.

### Formula

```text
t_prop = d / s
```

Where:

- `d` = distance between sender and receiver (m)
    
- `s` = propagation speed of signal (m/s)
    

### 🔥 Important

**Propagation delay depends on:**

- Distance
    
- Signal propagation speed
    

**It does NOT directly depend on packet size or bandwidth.**

---

## ⭐ 3. Transmission Delay

Time required to **push all bits of a packet onto the link**.

### Formula

```text
t_trans = L / R
```

Where:

- `L` = packet length in bits
    
- `R` = transmission rate in bits/sec
    

### 🔥 Difference

**Transmission:** putting bits onto the link  
**Propagation:** moving those bits across the link

```text
Sender                         Receiver
  |                              |
  |---- bits being transmitted ->|
  |                              |
       <--- propagation --->
```

---

# ⭐ 4. Example — Transmission + Propagation

### Given

- Packet = **100 bytes**
    
- Link capacity = **500 kbps**
    
- Distance = **1000 km**
    
- Propagation speed = `2.8 × 10⁸ m/s`
    

### Step 1: Convert units

```text
L = 100 × 8
  = 800 bits

R = 500 kbps
  = 500,000 bits/s

d = 1000 km
  = 1,000,000 m
```

### Step 2: Transmission delay

```text
t_trans = L / R

        = 800 / 500,000

        = 0.0016 s
        = 1.6 ms
```

### Step 3: Propagation delay

```text
t_prop = d / s

       = 1,000,000 / (2.8 × 10⁸)

       ≈ 0.00357 s
       = 3.57 ms
```

### Step 4: Total

```text
t_total = t_trans + t_prop

        = 1.6 + 3.57

        ≈ 5.17 ms
```

---

# ⭐ 5. Processing Delay

**Processing delay = time taken by a router to process a packet.**

Router performs tasks such as:

1. ⭐ Examine destination IP
    
2. ⭐ Consult forwarding/routing table
    
3. ⭐ Determine next hop
    
4. ⭐ Select outgoing interface
    
5. Forward packet
    

### Example

```text
             Router R1
                |
                ↓
          Destination IP
                |
                ↓
       Forwarding Table
                |
        ┌───────┼───────┐
        ↓       ↓       ↓
       R3      R4      R5
      eth2    eth3    eth4
```

Example forwarding table:

|Destination IP|Next Hop|Interface|
|---|---|---|
|10.0.0.2|R3|eth2|
|10.0.0.3|R4|eth3|
|10.0.0.4|R5|eth4|

🔥 **Processing delay occurs at routers because the packet must be examined and a forwarding decision made.**

---

# ⭐ 6. Queuing Delay

**Queuing delay = time a packet waits in the router's buffer before transmission.**

```text
Incoming packets
 P1  P2  P3  P4
 ↓   ↓   ↓   ↓
 ┌──────────────┐
 │ Router Buffer│
 └──────┬───────┘
        ↓
     Output Link
```

### 🔥 Why does it occur?

When packets arrive **faster than they can be transmitted** on the outgoing link:

```text
Arrival Rate > Service Rate
```

→ packets wait in the queue.

### Important

- Low traffic → small queuing delay
    
- High traffic/congestion → large queuing delay
    
- Buffer becomes full → **packet loss/drop**
    

---

# 🎯 MUST REMEMBER

### Four delays

```text
Network Delay
     │
 ┌───┼───────────────┐
 ↓   ↓       ↓       ↓
 Tx  Prop  Processing Queue
```

### ⭐ Formulas

```text
t_trans = L / R

t_prop = d / s
```

### 🔥 Most important difference

|Transmission|Propagation|
|---|---|
|Push bits onto link|Move bits through link|
|`L / R`|`d / s`|
|Depends on L and R|Depends on d and s|
|Packet size matters|Distance matters|

---

# 🔥 TRICKY VIVA

**Q1. Does propagation delay depend on packet size?**  
❌ No.

**Q2. Does transmission delay depend on distance?**  
❌ No, not directly.

**Q3. What causes queuing delay?**  
⭐ Packets waiting in a buffer because the outgoing link cannot transmit them immediately.

**Q4. Where does processing delay mainly occur?**  
⭐ At routers/network devices processing packets.

**Q5. When does packet loss occur?**  
⭐ When the buffer/queue becomes full.

**Q6. If packet size increases, which delay definitely increases?**  
⭐ Transmission delay.

**Q7. If distance increases, which delay increases?**  
⭐ Propagation delay.

---

# 📘 WEEK 2 — LECTURE 4b

## End-to-End Delay & Throughput

---

## ⭐ 1. End-to-End Delay

**End-to-end delay = total time taken by a packet to travel from source to destination.**

It includes:

```text
d_end-end = d_trans + d_prop + d_proc + d_queue
```

For multiple routers:

```text
d_total = Σ(d_trans + d_prop + d_proc + d_queue)
```

Or simply remember:

```text
Total Delay = Sum of all delays along the path
```

### Four components

|Delay|Meaning|
|---|---|
|⭐ Transmission|Time to place packet bits on the wire|
|⭐ Processing|Inspect header, forwarding-table lookup, error detection|
|⭐ Queuing|Time packet waits in queue|
|⭐ Propagation|Time bits travel through the wire|

---

## ⭐ 2. Overall Delay

At each network node:

**Delay = Fixed + Variable**

- **Fixed delay:** processing, propagation etc.
    
- **Variable delay:** mainly queuing delay because it changes with congestion.
    

If network is **free of congestion**, queuing delay is small/negligible.

🔥 With multiple routers:

```text
Host A → R1 → R2 → R3 → Host B
          ↓    ↓    ↓
        Delay Delay Delay
```

Total delay increases as the packet crosses more routers/links.

---

# ⭐ 3. Numerical — End-to-End Delay

### Given

- File = **2 MB**
    
- Transmission rate = **4 Mbps**
    
- Distance A–B = **2000 km**
    
- Propagation speed = `2 × 10⁸ m/s`
    
- Processing delay/router = **2 ms**
    
- Routers = **1**
    
- Queuing delay/router = **5 ms**
    
- Packet size = **1000 bytes**
    
- Links = **2**: A → Router → B
    

### 1️⃣ Transmission delay per packet

```text
L = 1000 × 8
  = 8000 bits

R = 4 × 10⁶ bits/s

d_trans = 8000 / (4 × 10⁶)

        = 2 ms
```

### 2️⃣ Propagation delay per link

Total distance = 2000 km.

Two links:

```text
2000 / 2 = 1000 km

d = 1,000,000 m
```

```text
d_prop = 1,000,000 / (2 × 10⁸)

       = 5 ms
```

Since there are **2 links**:

```text
Total propagation = 2 × 5
                  = 10 ms
```

### 3️⃣ Processing delay

One router:

```text
d_proc = 2 ms
```

### 4️⃣ Queuing delay

One router:

```text
d_queue = 5 ms
```

### 5️⃣ End-to-End delay of first packet

```text
d = 2(2 ms) + 2(5 ms) + 5 ms + 2 ms

  = 4 + 10 + 5 + 2

  = 21 ms
```

🔥 **Answer: First packet takes 21 ms.**

---

### 6️⃣ Entire file transfer

Number of packets:

```text
Number of packets = 2 MB / 1000 B
```

Using:

```text
2 MB = 2,000,000 B
```

Therefore:

```text
Number of packets = 2,000,000 / 1000
                  = 2000 packets
```

Because of **pipeline effect**:

- First packet → takes **21 ms**
    
- Remaining packets → sent every **2 ms**
    

```text
T ≈ 21 + (2000 - 1)(2 ms)

  = 21 + 3998

  = 4019 ms

  ≈ 4.019 s
```

### ⭐ Key idea

**Don't multiply 21 ms × 2000.**

Packets are transmitted continuously/pipelined.

---

# ⭐ 4. Throughput

**Throughput = rate at which bits are successfully sent from sender to receiver.**

```text
Throughput = Data transferred / Time
```

### Types

**Instantaneous throughput:**  
Rate at a particular moment.

**Average throughput:**  
Rate over a longer period.

---

# ⭐ 5. Bottleneck Link

The **bottleneck link** is the link that **limits/constrains the end-to-end throughput**.

```text
Sender
  │
  │ Rs
  ↓
[Link]
  │
  │ R
  ↓
[Link]
  │
  │ Rc
  ↓
Receiver
```

For a simple path:

```text
Throughput = min(Rs, Rc, R)
```

Where:

- `Rs` = sender rate
    
- `Rc` = receiver rate
    
- `R` = network bottleneck capacity
    

### 🔥 Example

If:

- Sender = 10 Mbps
    
- Link = 4 Mbps
    
- Receiver = 20 Mbps
    

```text
Throughput = min(10, 4, 20)

           = 4 Mbps
```

**The slowest limiting rate wins.**

---

# ⭐ 6. Multiple Connections Sharing a Bottleneck

If **10 connections fairly share** a backbone link of capacity `R`:

```text
Throughput per connection = min(Rs, Rc, R / 10)
```

🔥 Each connection gets approximately:

```text
R / 10
```

if the backbone is the bottleneck.

---

# ⭐ 7. Throughput Numerical

Given:

```text
R1 = 500 kbps
R2 = 2 Mbps
R3 = 1 Mbps
```

### a) Throughput

```text
Throughput = min(500 kbps, 2 Mbps, 1 Mbps)

           = 500 kbps
```

Because **R1 is the bottleneck**.

### b) File transfer time

File = 4 million bytes

```text
4,000,000 × 8
= 32,000,000 bits
```

```text
T = 32,000,000 / 500,000

  = 64 s
```

---

# 🎯 MUST REMEMBER

### ⭐ End-to-End Delay

```text
d = d_trans + d_prop + d_proc + d_queue
```

### ⭐ Throughput

```text
Throughput = Data / Time
```

### ⭐ Multiple links

```text
Throughput = min(R1, R2, ..., Rn)
```

### ⭐ Bottleneck

**Slowest limiting link → determines throughput.**

### ⭐ Pipeline

For multiple packets:

**First packet experiences full path delay; subsequent packets can follow continuously.**

---

# 🔥 TRICKY VIVA

**Q1. Is throughput always equal to link capacity?**  
❌ No. It is limited by the bottleneck and sender/receiver rates.

**Q2. What is a bottleneck link?**  
⭐ The link that constrains end-to-end throughput.

**Q3. Why don't we multiply first-packet delay by the number of packets?**  
⭐ Because packets are pipelined/continuously transmitted.

**Q4. Which delay is usually variable with congestion?**  
⭐ Queuing delay.

**Q5. If link rates are 10 Mbps, 2 Mbps and 5 Mbps, throughput?**

```text
Throughput = 2 Mbps
```

**Q6. What happens if sender is slower than the network?**  
⭐ Sender rate can become the bottleneck.

**Q7. 10 connections fairly share a 100 Mbps bottleneck. Each gets?**

```text
100 / 10 = 10 Mbps
```

---

# 📘 WEEK 2 — LECTURE 5a

## Layering, Encapsulation & Service Models

---

# ⭐ 1. Why Layering?

Computer networks are complex because they contain:

- Hosts
    
- Routers
    
- Links/media
    
- Applications
    
- Protocols
    
- Hardware + software
    

⭐ **Layering = organizing a complex network into separate layers.**

### Airline analogy ✈️

```text
Passenger travel
      ↓
Ticket service
      ↓
Baggage service
      ↓
Gate service
      ↓
Runway service
      ↓
Routing service
```

Each layer:

- Provides a **service**
    
- Performs its own internal tasks
    
- Uses the service of the layer below
    

---

# ⭐ 2. Advantages of Layering

### ⭐ 1. Organization

Makes complex systems easier to understand.

### ⭐ 2. Modularity

Each layer has a specific responsibility.

### ⭐ 3. Easy maintenance

Changes can be made to one layer without redesigning everything.

### ⭐ 4. Transparency

If the implementation of one layer changes, other layers generally don't need to know.

🔥 **Example:** Changing airport gate procedures doesn't change the ticketing or aircraft-routing system.

---

# ⭐ 3. Why Networking Needed Layering?

Early networking had:

- ❌ Proprietary systems
    
- ❌ No common standards
    
- ❌ Different vendors using different protocols
    
- ❌ Poor interoperability
    

Therefore:

```text
Need for a universal framework
```

---

# ⭐ 4. OSI Reference Model

```text
7  Application
6  Presentation
5  Session
4  Transport
3  Network
2  Data Link
1  Physical
```

### 🧠 Mnemonic

**A P S T N D P**

> **All People Seem To Need Data Processing**

---

# ⭐ 5. OSI Layer Functions

|Layer|Main Function|Important Terms|
|---|---|---|
|⭐ 7 Application|Interface for applications|HTTP, FTP, SMTP|
|⭐ 6 Presentation|Formatting, translation, encryption, compression|Data representation|
|⭐ 5 Session|Establish/manage/terminate sessions|Synchronization|
|⭐ 4 Transport|End-to-end communication|Reliability, flow control, segmentation|
|⭐ 3 Network|Routing and path selection|IP, logical addressing|
|⭐ 2 Data Link|Node-to-node delivery|Frames, MAC, error detection|
|⭐ 1 Physical|Transmit raw bits|Signals, cables, connectors|

---

# 🔥 6. Important OSI Layer Differences

### Physical vs Data Link

**Physical:**  
→ Sends **raw bits**

**Data Link:**  
→ Sends **frames** between neighboring nodes.

---

### Data Link vs Network

**Data Link:**  
→ **Node-to-node** delivery

**Network:**  
→ **Source-to-destination** routing

---

### Network vs Transport

**Network:**  
→ Host-to-host routing

**Transport:**  
→ **Process-to-process** communication

🔥 This distinction is very important.

---

# ⭐ 7. TCP/IP Model

The lecture presents the TCP/IP stack as:

```text
Application
Transport
Network
Link
Physical
```

### Functions

|Layer|Function|Examples|
|---|---|---|
|⭐ Application|Network applications|HTTP, IMAP, SMTP, DNS|
|⭐ Transport|Process-to-process transfer|TCP, UDP|
|⭐ Network|Routing datagrams source → destination|IP, routing protocols|
|⭐ Link|Transfer between neighboring network elements|Ethernet, 802.11, PPP|
|⭐ Physical|Bits on the wire|Signals/media|

---

# ⭐ 8. OSI vs TCP/IP

```text
OSI                    TCP/IP

Application  ┐
Presentation │
Session      ┘ ───→   Application

Transport    ─────→   Transport

Network      ─────→   Network

Data Link    ┐
Physical     ┘ ───→   Link + Physical
```

🔥 **Tricky point:**  
OSI has **7 layers**, while the TCP/IP stack shown here has **5 layers**.

---

# ⭐ 9. Service Model

A layer provides a **service to the layer above it**.

```text
        Layer N
           ↑
     uses service
           ↑
      Layer N-1
```

Each layer:

**uses the layer below → provides service to layer above**

### Airline analogy

```text
Routing service
      ↓
Runway service
      ↓
Gate service
      ↓
Baggage service
      ↓
Ticketing service
```

---

# 🎯 MUST REMEMBER

### ⭐ Why layering?

**Complexity → Organization → Modularity → Easy maintenance**

### ⭐ OSI

```text
7 Layers
```

**Application → Presentation → Session → Transport → Network → Data Link → Physical**

### ⭐ TCP/IP

```text
5 Layers
```

**Application → Transport → Network → Link → Physical**

### ⭐ Key distinction

```text
Physical     → Bits
Data Link    → Frames / Node-to-node
Network      → Routing / IP
Transport    → Process-to-process
Application  → Network applications
```

---

# 🔥 TRICKY VIVA

**Q1. Why do we use layering?**  
⭐ To organize complex networking systems and provide modularity.

**Q2. What does a layer provide to the layer above?**  
⭐ A service.

**Q3. Which OSI layer handles routing?**  
⭐ Network layer.

**Q4. Which layer uses MAC addressing?**  
⭐ Data Link layer.

**Q5. Which layer uses IP addressing?**  
⭐ Network layer.

**Q6. Which layer provides process-to-process communication?**  
⭐ Transport layer.

**Q7. Which OSI layer handles encryption/decryption?**  
⭐ Presentation layer _(as described in this lecture)_.

**Q8. Which layer transmits raw bits?**  
⭐ Physical layer.

**Q9. How many layers in OSI?**  
⭐ 7.

**Q10. How many layers in the TCP/IP stack shown here?**  
⭐ 5.

---

# 📘 WEEK 2 — LECTURE 5b

## Protocol Implementations, Services, Encapsulation & Network Security

---

# ⭐ 1. Protocol Implementations

**Protocol implementations = building blocks of a network architecture.**

Each protocol object has **2 interfaces**:

### ⭐ 1. Service Interface

Defines the **operations/services provided by the protocol**.

### ⭐ 2. Peer-to-Peer Interface

Defines the **messages exchanged with the same protocol at the other end**.

```text
        Layer i+1
           ↑
    Service Interface
           ↑
        Layer i
           ↕
   Peer-to-Peer Interface
           ↕
      Same Layer
       at peer
```

🔥 **Tricky:**

**Service interface → what service is provided**  
**Peer interface → what messages are exchanged between peers**

---

# ⭐ 2. Encapsulation

**Encapsulation = each lower layer adds its own header to the data received from the layer above.**

Suppose application creates message:

```text
M
```

### Step 1 — Application

```text
M
```

### Step 2 — Transport Layer

Adds transport header `Ht`:

```text
[Ht | M]
```

= **Segment**

---

### Step 3 — Network Layer

Adds network header `Hn`:

```text
[Hn | Ht | M]
```

= **Datagram**

---

### Step 4 — Link Layer

Adds link header `Hl`:

```text
[Hl | Hn | Ht | M]
```

= **Frame**

---

## ⭐ Encapsulation Diagram

```text
Application
     │
     │ M
     ↓
Transport
     │
     │ Ht | M
     ↓
Network
     │
     │ Hn | Ht | M
     ↓
Link
     │
     │ Hl | Hn | Ht | M
     ↓
Physical
```

### 🔥 PDU Names

|Layer|Data Unit|
|---|---|
|⭐ Application|Message|
|⭐ Transport|Segment|
|⭐ Network|Datagram|
|⭐ Link|Frame|
|⭐ Physical|Bits|

---

# ⭐ 3. Decapsulation

At the destination, the reverse process occurs.

```text
Frame
  ↓ remove Hl
Datagram
  ↓ remove Hn
Segment
  ↓ remove Ht
Message
```

So:

```text
Encapsulation → Source
Decapsulation → Destination
```

---

# ⭐ 4. End-to-End View

```text
SOURCE                                      DESTINATION

Message M ───────────────────────────────→ Message M
   ↓                                           ↑
Segment [Ht|M] ─────────────────────────→ [Ht|M]
   ↓                                           ↑
Datagram [Hn|Ht|M] ────────────────────→ [Hn|Ht|M]
   ↓                                           ↑
Frame [Hl|Hn|Ht|M] ───────────────────→ [Hl|Hn|Ht|M]
```

### Through network devices

```text
Host A → Switch → Router → Switch → Host B
```

🔥 **Important:**

- **Switch:** mainly works with **Link layer**
    
- **Router:** works with **Network layer**
    
- Transport/application information is carried inside the packet.
    

---

# ⭐ 5. Why Headers Are Added?

Each layer adds information needed to implement its service.

### Transport header (Ht)

Used by transport protocol.

### Network header (Hn)

Used for network-layer delivery/routing.

### Link header (Hl)

Used for link-layer delivery between neighboring devices.

---

# 🔐 6. Network Security

The original Internet was **not designed with much security in mind**.

Original assumption:

> Users were largely mutually trusting.

Therefore security had to be added/evolved later.

### ⭐ Security must be considered at **all layers**.

---

# 🔥 7. Major Network Attacks

## ⭐ A. Packet Sniffing

**Packet sniffing = capturing/recording network packets passing through a network.**

A promiscuous interface can read packets on shared media.

```text
A ─────────────── B
       ↑
       C
   captures packets
```

Tools such as **Wireshark** can be used to inspect network traffic.

🔥 Risk: Sensitive information such as passwords may be exposed if traffic is not properly protected.

---

## ⭐ B. IP Spoofing

**IP spoofing = sending a packet with a false source IP address.**

```text
Actual sender: C

C ──→ Target
     src = B  ❌
```

The packet pretends to come from another host.

### Key point

```text
False source IP address
```

---

# ⭐ C. Denial of Service (DoS)

**DoS = making a resource unavailable to legitimate users by overwhelming it with bogus traffic.**

Basic process:

```text
Attackers
   ↓
Compromised hosts
   ↓
Large amount of traffic
   ↓
Target
   ↓
Resource unavailable
```

Lecture sequence:

1. Select target
    
2. Compromise hosts around network
    
3. Send packets toward target
    

🔥 A collection of compromised hosts can form a **botnet**.

---

# ⭐ 8. Lines of Defense

|Defense|Purpose|
|---|---|
|⭐ Authentication|Prove who you are|
|⭐ Encryption|Provide confidentiality|
|⭐ Digital signatures|Detect/prevent tampering & provide integrity/authentication properties|
|⭐ Access restrictions|Control who can access resources|
|⭐ Firewalls|Filter/control network traffic|

### Authentication

```text
"Who are you?"
```

Example: username/password, certificates, hardware identity.

### Confidentiality

```text
"Can others read the data?"
```

⭐ Achieved using **encryption**.

### Integrity

```text
"Was the data changed?"
```

⭐ Digital signatures can detect tampering and authenticate the signer.

### Access Restrictions

Restrict unauthorized users/services.

Example from lecture:

**Password-protected VPN**

### Firewalls

Firewalls are specialized **middleboxes** that control network traffic.

Can:

- ⭐ Filter incoming packets
    
- ⭐ Restrict senders/receivers/applications
    
- ⭐ Operate with an **off-by-default** policy
    
- ⭐ Detect/react to DoS attacks
    

---

# 🎯 MUST REMEMBER

### ⭐ Encapsulation

```text
Application:
M

↓ Transport adds Ht

[Ht | M]

↓ Network adds Hn

[Hn | Ht | M]

↓ Link adds Hl

[Hl | Hn | Ht | M]
```

**Message → Segment → Datagram → Frame**

### ⭐ Interfaces

**Service interface** → services/operations provided

**Peer interface** → messages exchanged between peer protocols

### ⭐ Security attacks

```text
Packet Sniffing → Interception
IP Spoofing     → Fake identity
DoS             → Resource unavailable
```

### ⭐ Security defenses

```text
Authentication    → Identity
Encryption        → Confidentiality
Digital Signatures → Integrity
Access Control    → Restriction
Firewall           → Traffic filtering
```

---

# 🔥 TRICKY VIVA

**Q1. What is encapsulation?**  
⭐ Adding headers as data moves down the protocol stack.

**Q2. What is decapsulation?**  
⭐ Removing headers as data moves up the stack at the destination.

**Q3. Transport layer data unit?**  
⭐ Segment.

**Q4. Network layer data unit?**  
⭐ Datagram.

**Q5. Link layer data unit?**  
⭐ Frame.

**Q6. What does Ht represent?**  
⭐ Transport-layer header.

**Q7. What does Hn represent?**  
⭐ Network-layer header.

**Q8. What does Hl represent?**  
⭐ Link-layer header.

**Q9. Packet sniffing vs IP spoofing?**

**Sniffing →** capturing traffic.  
**Spoofing →** falsifying source identity.

**Q10. What is the main purpose of encryption?**  
⭐ Confidentiality.

**Q11. What is the main purpose of authentication?**  
⭐ Proving identity.

**Q12. What does DoS attack?**  
⭐ Availability of a resource/service.

---

# 📘 WEEK 2 — LECTURE 6a

## Application Layer Protocols

---

# ⭐ 1. What is a Network Application?

A **network application** is an application that runs on end systems and communicates with another application over a network.

Examples:

- Web browser ↔ Web server
    
- Email client ↔ Mail server
    
- File-sharing applications
    

🔥 Applications run on **end systems**, not on core network devices.

---

# ⭐ 2. Application Layer Protocol

**Application-layer protocol = rules that allow two applications to exchange data over a network.**

It defines:

- ⭐ How data is sent
    
- ⭐ How received data is interpreted
    

```text
Application A
     │
     │ Application protocol
     ↓
   Network
     ↓
Application B
```

---

# ⭐ 3. Types of Programs

|Type|Purpose|
|---|---|
|⭐ Application program|Used/interacted with by end user|
|⭐ System program|Manages hardware/resources and supports applications|
|⭐ Utility program|System configuration and maintenance|

---

# ⭐ 4. Creating Network Applications

Network applications are programs that:

1. Run on **different end systems**
    
2. Communicate over a network
    

Example:

```text
Browser                    Web Server
   │                           │
   │ ←── Application protocol ─→│
   │                           │
```

### 🔥 Important

Developers generally **do not need to write application software for routers/core network devices**.

Why?

⭐ Network-core devices primarily forward packets, while applications run on end systems.

---

# ⭐ 5. Client–Server Architecture

```text
       ┌──────────────┐
       │    SERVER    │
       │  Always-on   │
       │ Permanent IP │
       └──────┬───────┘
          ↑   ↑   ↑
          │   │   │
       Client Client Client
```

### Server

- ⭐ Always-on host
    
- ⭐ Permanent/stable IP address
    
- Often located in **data centers**
    
- Designed to serve many clients
    

### Clients

- Contact and communicate with server
    
- May be intermittently connected
    
- May have dynamic IP addresses
    
- ❌ Normally don't communicate directly with each other
    

### Examples

- ⭐ HTTP
    
- ⭐ IMAP
    
- ⭐ FTP
    

---

# ⭐ 6. Peer-to-Peer (P2P) Architecture

There is **no always-on central server**.

```text
       Peer A
       ↕   ↕
     Peer B ↔ Peer C
       ↕
     Peer D
```

Each peer can:

- ⭐ Request service
    
- ⭐ Provide service to other peers
    

### Characteristics

- No always-on server
    
- End systems communicate directly
    
- Peers can be intermittently connected
    
- IP addresses can change
    
- ⭐ Self-scalability
    
- ❌ More complex management
    

### Example

**BitTorrent** → P2P file sharing.

---

# ⭐ 7. Self-Scalability in P2P

This is an important concept.

When a new peer joins:

```text
New peer
   ↓
adds demand
   +
adds service capacity
```

So each new peer can both:

- **request resources**
    
- **provide resources**
    

Hence:

```text
P2P → Self-scalability
```

---

# ⭐ 8. Client-Server vs P2P

|Feature|Client-Server|P2P|
|---|---|---|
|Central server|⭐ Yes|❌ No|
|Always-on server|⭐ Usually|❌ No|
|Communication|Client ↔ Server|Peer ↔ Peer|
|IP|Server generally stable|Peers may change|
|Scalability|Server must handle demand|⭐ New peers add capacity|
|Management|Easier|❌ More complex|
|Example|HTTP, FTP, IMAP|BitTorrent|

---

# ⭐ 9. Application Protocol Types

The lecture introduces two broad types:

### Text-based

Data represented in a human-readable text form.

### Binary

Data represented in binary/compact machine-oriented form.

🔥 Remember:

```text
Application protocols → Text-based or Binary
```

---

# ⭐ 10. 2026 Traffic Context

The lecture describes:

### Client–Server

**Massive majority (~95%+)** in the lecture's stated 2026 estimate.

Examples mentioned:

- Video/cloud streaming
    
- AI inference traffic
    
- Automated/bot traffic
    

### P2P

**Strategic niche (~3–5%)** in the lecture's stated estimate.

Examples:

- Hybrid P2P CDNs
    
- P2P payments/finance
    

⚠️ These percentages are **lecture-provided estimates**, not a general networking law.

---

# 🎯 MUST REMEMBER

### ⭐ Network Application

**Application running on end systems + communicating over network.**

### ⭐ Application Protocol

**Rules for exchanging and interpreting application data.**

### ⭐ Client-Server

```text
Client → Server

Centralized service.
```

### ⭐ P2P

```text
Peer ↔ Peer

Peers both request and provide services.
```

### ⭐ Most Important P2P Property

```text
Self-scalability

New peers add both:
→ Demand
→ Service capacity
```

---

# 🔥 TRICKY VIVA

**Q1. Where do network applications run?**  
⭐ On end systems.

**Q2. Do routers normally run user network applications?**  
❌ No.

**Q3. Main difference between client-server and P2P?**  
⭐ Client-server uses a central server; P2P allows peers to directly provide/request services.

**Q4. Why is P2P called self-scalable?**  
⭐ New peers add service capacity while also creating demand.

**Q5. Can P2P peers have changing IP addresses?**  
⭐ Yes.

**Q6. Give a P2P example.**  
⭐ BitTorrent.

**Q7. What is the role of an application-layer protocol?**  
⭐ It defines how applications exchange and interpret data.

**Q8. What are the two protocol representation types mentioned?**  
⭐ Text-based and binary.

---

# 📘 WEEK 2 — LECTURE 6b

## Processes, Application Protocol Types & Text vs Binary

---

# ⭐ 1. Process

**Process = a program currently running within a host.**

```text
Host
 ├── Process A
 ├── Process B
 └── Process C
```

### Communication

**Same host:**

```text
Process ↔ Process via IPC
```

IPC = **Inter-Process Communication**, provided/defined by the OS.

**Different hosts:**

```text
Process → Messages → Process
```

---

# ⭐ 2. Client & Server Processes

### Client process

**Initiates communication**

### Server process

**Waits to be contacted**

```text
Client Process  ───── request ────→  Server Process
Client Process  ←──── response ───── Server Process
```

🔥 **Important:**  
A process can act as a **client and server** in P2P architecture.

---

# ⭐ 3. Text-Based Protocols

**Text-based protocols exchange data in a human-readable format.**

Usually use character encoding such as:

- ASCII
    
- UTF-8
    

### Examples from lecture

- ⭐ HTTP/1.1
    
- ⭐ DHCP
    

Example:

```text
GET /hello.txt HTTP/1.1
Host: www.example.com
Accept-Language: en
```

A person can understand this using a simple text editor.

---

# ⭐ 4. Advantages of Text-Based Protocols

### 1. Transparency

Network traffic can be inspected and understood relatively easily.

### 2. Easy debugging

Developers can manually send commands using tools such as Telnet.

### 3. Extensibility

New headers/commands can be added easily.

🔥 **Key idea:**

```text
Human-readable → Easy debugging
```

---

# ⭐ 5. Binary Protocols

**Binary protocols exchange data as bytes according to a predefined structure.**

Data is organized into fixed/defined fields or frames.

Example concept:

```text
| Version | Length | Type | Data |
|---------|--------|------|------|
```

Humans generally cannot understand the raw data without a decoder/parser.

### Examples from lecture

- ⭐ HTTP/2
    
- ⭐ HTTP/3
    
- ⭐ DNS
    
- ⭐ MQTT
    

---

# ⭐ 6. Advantages of Binary Protocols

### ⭐ Efficiency

Less bandwidth because data is represented compactly.

### ⭐ Speed

Machines can parse structured binary data efficiently.

### ⭐ Robustness

Strict structure reduces ambiguity during parsing.

Binary:

```text
Compact + Efficient + Machine-friendly
```

---

# ⭐ 7. Why the Shift Toward Binary?

Modern Internet systems need to handle **huge numbers of concurrent devices and connections**.

### Main reasons

**1. Reduced protocol overhead**

Text headers can be repetitive and bulky.

**2. Performance optimization**

Binary framing can support techniques such as:

- Header compression
    
- Multiplexing
    

**3. Lower latency**

Less data transmitted → potentially faster communication.

**4. Machine-first efficiency**

Less string processing can reduce processing overhead.

**5. Robustness**

Strict structures reduce ambiguity and parsing errors.

---

# ⭐ 8. Text vs Binary

|Feature|Text-based|Binary|
|---|---|---|
|Human readable|⭐ Yes|❌ Usually no|
|Size|Generally larger|⭐ More compact|
|Debugging|⭐ Easier|More difficult|
|Parsing|Text processing|⭐ Structured parsing|
|Extensibility|⭐ Easier|More rigid|
|Efficiency|Lower|⭐ Higher|
|Examples|HTTP/1.1, DHCP|HTTP/2, HTTP/3, DNS, MQTT|

---

# 🔥 9. Important Cybersecurity Connection

### Text protocols

Because they are human-readable, traffic can be easier to inspect during debugging/network analysis.

### Binary protocols

Because raw traffic isn't human-readable, analysts often need:

- Protocol decoders
    
- Packet analyzers
    
- Protocol specifications
    

🔥 **Important:**

```text
Binary ≠ automatically secure
```

**Binary/text describes data representation, not security.**

---

# 🎯 MUST REMEMBER

### ⭐ Process

```text
Process = running program
```

### ⭐ Communication

Same host:

```text
IPC
```

Different hosts:

```text
Message exchange
```

### ⭐ Client vs Server

```text
Client → initiates
Server → waits
```

### ⭐ Protocol types

```text
Text-based vs Binary
```

### ⭐ Text

```text
Human-readable → Easy debugging
```

### ⭐ Binary

```text
Compact → Efficient → Machine-oriented
```

---

# 🔥 TRICKY VIVA

**Q1. What is a process?**  
⭐ A program running within a host.

**Q2. How do processes on the same host communicate?**  
⭐ Through IPC provided by the operating system.

**Q3. What does a client process do?**  
⭐ Initiates communication.

**Q4. What does a server process do?**  
⭐ Waits to be contacted.

**Q5. Can a P2P application have both client and server processes?**  
⭐ Yes.

**Q6. Is binary protocol necessarily more secure than text protocol?**  
❌ No. Binary is about representation/efficiency, not security.

**Q7. Why are text protocols easy to debug?**  
⭐ Their messages are human-readable.

**Q8. Why can binary protocols reduce bandwidth?**  
⭐ Data can be represented using compact binary fields instead of verbose text.

**Q9. Give two text-based protocols from the lecture.**  
⭐ HTTP/1.1, DHCP.

**Q10. Give binary protocol examples.**  
⭐ HTTP/2, HTTP/3, DNS, MQTT.