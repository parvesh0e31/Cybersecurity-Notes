

# Computer Networks — Lecture 1a: Introduction

### ⭐ 1. What is a Network?

**Network = Interconnection of computer systems to transfer data between applications running on these systems.**

**Key idea:**  
`Computer/System A ↔ Network ↔ Computer/System B`

---

### ⭐ 2. What Does a Network Do?

A network enables **data/information transfer** between systems.

**Basic flow:**  
`Sender → Network → Receiver`

**Tricky point:**  
A network is **not just computers connected together**; its purpose is **communication/data transfer between applications**.

---

### ⭐ 3. Why Study Networking?

Networking is the foundation of many applications:

- 🌐 Web browsing
    
- 📧 Email
    
- 🎥 Video conferencing
    
- 📞 VoIP / Audio calls
    
- 🖥️ Remote Desktop
    
- 📱 IoT devices
    
- 🚗 Connected cars
    
- 📷 Security cameras
    
- 🎮 Gaming
    
- ⌚ Wearable devices
    
- 🏠 Smart/Internet appliances
    
- 🩺 Medical devices such as pacemakers & monitors
    

**Cybersecurity connection:**  
Almost every modern cyberattack involves **network communication** at some stage.

---

# ⭐ 4. How Do Computer Networks Look?

A network can contain:

**End systems/hosts + communication links + networking devices**

Typical abstraction:

```text
Host A ─── Router ─── Router ─── Host B
             │
           Network
```

**Important:** Don't think of a network as only two directly connected computers. Communication may pass through **multiple intermediate devices**.

---

# ⭐ 5. History of Networking

### ARPA → ARPANET → Modern Internet

| Year             | Important Event                                        |
| ---------------- | ------------------------------------------------------ |
| **1959**         | ARPA established                                       |
| **1960–1966**    | Theoretical networking research                        |
| **1966**         | ARPANET formally proposed as a practical network       |
| **1968**         | BBN tasked with designing Interface Message Processors |
| **Oct 29, 1969** | First ARPANET connection: **UCLA ↔ SRI**               |

### ⭐ ARPANET Growth

|Year|Approx. Nodes|
|---|--:|
|1969|**4**|
|1970|**13**|
|1971|**18**|
|1972|**23**|
|1973|First international connection → **Norway & UK**|

### 🧠 Trick

**1969 = First ARPANET connection**  
**4 = Initial nodes**

Initial 4:  
**UCLA, SRI, UCSB, Utah**

---

# ⭐ 6. Private Network Development

|Year|Network|Organization|
|---|---|---|
|**1974**|SNA|IBM|
|**1975**|DECnet|Digital Equipment Corporation|
|**1975**|Telenet|BBN|
|**1977**|XNS|Xerox|
|**1981**|BITNET|—|

**Remember sequence:**

`SNA → DECnet/Telenet → XNS → BITNET`

---

# 🎯 Must Remember for Exam/Viva

1. **Definition of computer network**
    
2. Purpose of a network → **data transfer**
    
3. Major applications of networking
    
4. **1959 → ARPA**
    
5. **1966 → ARPANET proposed**
    
6. **1968 → BBN**
    
7. **1969 → first ARPANET connection**
    
8. First connection → **UCLA–SRI**
    
9. Initial ARPANET nodes → **4**
    
10. **1973 → first international connection**
    
11. Private networks: **SNA, DECnet, Telenet, XNS, BITNET**
    

### 🔥 Tricky Viva Questions

**Q1. Is a network simply an interconnection of computers?**  
→ No. Its purpose is to **transfer data between applications running on systems**.

**Q2. What happened in 1969?**  
→ First ARPANET connection between **UCLA and SRI**.

**Q3. How many ARPANET nodes existed initially?**  
→ **4**.

**Q4. Which organization was tasked with designing interfacing processors?**  
→ **BBN (Bolt Beranek and Newman)**.

**Q5. When did ARPANET get its first international connection?**  
→ **1973**, with Norway and the UK.

**Q6. ARPA vs ARPANET?**  
→ **ARPA = organization/research agency; ARPANET = network project.**













# Computer Networks — Lecture 1b

## Protocols, OSI, TCP/IP & RFCs

### ⭐ 1. Protocol

**Protocol = Set of rules that defines how communication takes place between communicating entities.**

Human example:

```text
Person A: Hi
Person B: Hi
→ Rules of interaction
```

Computer example:

```text
Computer A ←→ Protocol ←→ Computer B
```

**Protocol defines:**  
**what is communicated + when + how**

---

# ⭐ 2. Why Study Protocols?

Networks contain many different systems. Protocols provide **common rules** so different systems can communicate.

**Key idea:**

`Different systems → Common protocols → Communication`

---

# ⭐ 3. Standardization of Network Functions

### ISO

- **1977** → ISO started the standardization process.
    
- **1984** → First standard of **layering architecture** released.
    
- Result → **OSI Reference Model**
    

### OSI 7 Layers

```text
7  Application
6  Presentation
5  Session
4  Transport
3  Network
2  Data Link
1  Physical
```

### 🧠 Trick

**A P S T N D P**

> **All People Seem To Need Data Processing**

---

# ⭐ 4. ARPANET → TCP/IP

Initially ARPANET used:

### **NCP — Network Control Protocol**

Problems:

- More **monolithic**
    
- Handled functions such as file transfer and connection establishment
    
- Designed around a relatively **uniform network structure**
    
- Increasing network diversity created problems
    

### Evolution

**1973**  
→ Vint Cerf + Bob Kahn (BBN/UCLA) proposed a new protocol and published  
**“A Protocol for Packet Network Intercommunication”**

**1978**  
→ Split into two protocols:

- **TCP**
    
- **IP**
    

**1983**  
→ ARPANET switched to **TCP/IP**

### 🔥 Timeline

```text
NCP
 ↓
1973 → Cerf + Kahn
 ↓
1978 → TCP + IP
 ↓
1983 → ARPANET adopts TCP/IP
```

---

# ⭐ 5. ARPANET Closure

### 1986

**NSFNET** launched.

- High-speed academic backbone
    
- Created by **National Science Foundation**
    
- Started superseding ARPANET as the core research network
    

### February 28, 1990

**ARPANET officially decommissioned.**

Then:  
→ NSFNET + commercial ISPs + other networks took over.

---

# ⭐ 6. Interconnectivity Issues

When many hosts/networks are interconnected, important questions arise:

```text
H1 ── H2 ── H3 ── H4 ── H5
```

### Important questions:

1. How does **H3 know H5 is still connected** and reachable?
    
2. How does H3 know the **message was actually delivered**?
    
3. Did the message reach **exactly as H3 sent it**?
    

These problems motivate different **network protocols and layers**.

### 🔥 Think in 3 words

**Reachability → Delivery → Correctness**

---

# ⭐ 7. RFC

**RFC = Request for Comments**

RFCs are documents used to publish specifications, standards, technical information, and other Internet-related material.

### First RFC

**“Host Software”**

Published by **Steve Crocker**.

### Types of RFCs

1. **Standards**
    
2. **Experimental**
    
3. **Informational**
    
4. **Historical**
    

---

# 🎯 Must Remember

| Topic                       | Key Fact                                           |
| --------------------------- | -------------------------------------------------- |
| Protocol                    | Rules of communication                             |
| ISO standardization         | **1977**                                           |
| First OSI layering standard | **1984**                                           |
| OSI                         | **7 layers**                                       |
| ARPANET original protocol   | **NCP**                                            |
| Cerf + Kahn proposal        | **1973**                                           |
| TCP/IP split                | **1978**                                           |
| ARPANET TCP/IP              | **1983**                                           |
| NSFNET                      | **1986**                                           |
| ARPANET closed              | **Feb 28, 1990**                                   |
| First RFC                   | **Host Software**                                  |
| First RFC author            | **Steve Crocker**                                  |
| RFC types                   | Standards, Experimental, Informational, Historical |

### 🔥 Tricky Viva

**Q1. Why are protocols necessary?**  
→ To establish common communication rules between systems.

**Q2. Which protocol did ARPANET initially use?**  
→ **NCP.**

**Q3. Why was NCP insufficient?**  
→ It was relatively monolithic and designed for a more uniform network; increasing network diversity became an issue.

**Q4. When did ARPANET switch to TCP/IP?**  
→ **1983.**

**Q5. Who proposed the new inter-networking protocol in 1973?**  
→ **Vint Cerf and Bob Kahn.**

**Q6. What does RFC stand for?**  
→ **Request for Comments.**

**Q7. Is every RFC an Internet standard?**  
→ **No.** RFCs can be standards, experimental, informational, or historical.







# Computer Networks — Lecture 2a

## Internet Access & Network Topologies

### ⭐ 1. Lecture Outline

- **Network Edge**
    
- **Internet Access**
    
- **Physical Media**
    
- **Network Core**
    
- **Network Design**
    
- **Topologies**
    

---

# ⭐ 2. Internet Access / Access Network

**Access network:** Network that connects an **end user/device to the Internet**.

### Major access methods

|Access Type|Important Components / Point|
|---|---|
|**DSL / ADSL**|Uses telephone line|
|**Cable Internet**|Uses cable network|
|**FTTH**|Fiber To The Home|
|**Enterprise Access**|Used by organizations|

### 🔥 DSL / ADSL

**DSL = Digital Subscriber Line**

Uses existing telephone infrastructure.

**ADSL = Asymmetric DSL**

> **Downstream speed > Upstream speed**

Given example:

- Downstream = **52 Mbps**
    
- Upstream = **3.5 Mbps**
    

**Trick:** _Asymmetric_ → upload and download speeds are **not equal**.

---

# ⭐ 3. Cable Internet Access

Uses a **cable network** for Internet access.

Important device:

**CMTS = Cable Modem Termination System**

```text
User → Cable Modem → Cable Network → CMTS → Internet
```

---

# ⭐ 4. FTTH

**FTTH = Fiber To The Home**

Uses **optical fiber** to provide Internet directly to the home.

Important components:

- **OLT** → Optical Line Terminal
    
- **ONT** → Optical Network Terminal
    

```text
Internet
   ↓
OLT
   ↓
Optical Fiber
   ↓
ONT
   ↓
Home/User
```

### 🔥 Remember

**FTTH → Fiber → OLT + ONT**

---

# ⭐ 5. Physical Media

**Physical medium:** The path through which signals/data travel.

Two major categories:

```text
Physical Media
├── Guided
└── Unguided
```

### Guided

Signal travels through a **physical cable**.

Examples:

- Twisted Pair
    
- Coaxial Cable
    
- Fiber Optic
    

### Unguided

Signal travels **without a physical cable**.

Example:

- Radio
    

---

# ⭐ 6. Internet Core

The Internet backbone/core primarily uses **optical cables (fiber optics)**.

### Backbone speeds

|Optical Carrier|Speed|
|---|--:|
|OC-1|51.84 Mbps|
|OC-3|155.52 Mbps|
|OC-12|622.08 Mbps|
|OC-48|2.488 Gbps|
|OC-192|9.953 Gbps|
|OC-768|39.813 Gbps|
|OC-1536|79.626 Gbps|
|OC-3072|159.252 Gbps|
|OC-12288|**639 Gbps**|

### 🧠 Trick

As **OC number increases → link speed increases**.

---

# ⭐ 7. Twisted Pair Cable

Two types:

### UTP

**Unshielded Twisted Pair**

### STP

**Shielded Twisted Pair**

```text
Twisted Pair
├── UTP
└── STP
```

**Trick:**  
**S**TP → **S**hielded  
U**TP → **U**nshielded

---

# ⭐ 8. Coaxial Cable

Structure broadly consists of:

```text
Conductor
   ↓
Insulation
   ↓
Shield
   ↓
Outer covering
```

Used as a **guided transmission medium**.

---

# ⭐ 9. Fiber Optic Cable

Uses **light signals** for communication.

```text
Electrical data → Light → Fiber → Light → Electrical data
```

**Key point:** Fiber is a major medium for **high-speed Internet backbone/core**.

---

# ⭐ 10. Terrestrial Radio Channels

A **wireless/unguided** transmission medium.

Data is transmitted using **radio signals through air**.

---

# 🎯 Must Remember

**Access Networks**  
→ DSL/ADSL, Cable, FTTH, Enterprise

**FTTH**  
→ OLT + Fiber + ONT

**Physical Media**  
→ Guided + Unguided

**Guided**  
→ Twisted Pair + Coaxial + Fiber

**Unguided**  
→ Radio

**Internet Core**  
→ Optical/Fiber cables

**ADSL**  
→ Downstream > Upstream

**UTP**  
→ Unshielded

**STP**  
→ Shielded

---

### 🔥 Tricky Viva Questions

**Q1. Why is ADSL called asymmetric?**  
→ Because downstream and upstream speeds are different.

**Q2. Which is greater in ADSL: downstream or upstream?**  
→ **Downstream.**

**Q3. What does FTTH mean?**  
→ Fiber To The Home.

**Q4. What are OLT and ONT associated with?**  
→ **FTTH.**

**Q5. Is fiber guided or unguided?**  
→ **Guided.**

**Q6. Is terrestrial radio guided or unguided?**  
→ **Unguided.**

**Q7. What is the major medium used in the Internet core/backbone?**  
→ **Optical fiber/cables.**

**Q8. Difference between UTP and STP?**  
→ UTP is **unshielded**; STP has **shielding**.








# Computer Networks — Lecture 2b

## Network Topologies & Scalability

### ⭐ 1. Network Topology

**Topology = Arrangement/connection pattern of computers (nodes) and links in a network.**

Two broad approaches:

```text
Connecting computers
├── Directly
└── Indirectly
```

---

# ⭐ 2. Point-to-Point Connectivity

**Point-to-point:** A direct link between **two users/devices**.

```text
A ───────── B
```

For a simple point-to-point connection, we don't need:

* Addressing
* Routing
* Complex protocols

But the **Physical Layer** still handles things such as:

* Coding
* Modulation

### 🔥 Tricky

**No routing ≠ no communication rules.**
Physical-layer operations are still required.

---

# ⭐ 3. Directly Connecting N Users

## A. Full Mesh

Every computer has a **direct link to every other computer**.

```text
    A────B
    |\  /|
    | \/ |
    | /\ |
    |/  \|
    C────D
```

### Problem

Number of links grows rapidly.

For **N computers**:

$$
\boxed{L=\frac{N(N-1)}{2}}
$$

So scalability becomes poor.

---

## B. Bus Topology

All computers share **one common link/bus**.

```text
A    B    C    D
|    |    |    |
================
       Bus
```

### Problems

* **Broadcast:** data can be seen by multiple nodes.
* **Collisions:** multiple users transmitting simultaneously can interfere.
* Requires **Media Access Control (MAC)**.
* Addressing is needed when only the intended receiver should consume the data.

### 🔥 Key idea

**One expensive shared link + N cheaper connections → poor bandwidth utilization as users increase.**

---

# ⭐ 4. Why Direct Connectivity Does NOT Scale?

As the number of computers **N increases**:

**Number of connections/inefficiency ↑**

Therefore:

> **Direct connectivity → inefficient → poor scalability**

### Mesh

Problem → **too many links**

$$
L=\frac{N(N-1)}2
$$

### Bus

Problem → **shared bandwidth + collisions + inefficient use**

---

# ⭐ 5. Indirect Connectivity

Instead of directly connecting every computer to every other computer, use an **intermediate device**.

---

## A. Star Topology ⭐

All computers connect to a **central device**.

```text
       A
       |
B ──── S ──── C
       |
       D
```

**S = central switch/device**

### Advantage

Adding a new computer requires mainly **one additional link** to the central device.

→ Better scalability than full mesh.

---

## B. Ring Topology

Each computer connects to **two neighboring computers**, forming a closed loop.

```text
    A ─── B
   /       \
  D ─────── C
```

Data can travel around the ring.

---

# ⭐ 6. Inter-Networks

Networks can themselves be connected to other networks.

> **Inter-network = Network of networks**

```text
Network A ──┐
            │
         Inter-network
            │
Network B ──┤
            │
Network C ──┘
```

The **Internet** is essentially a **network of interconnected networks**.

---

# 🎯 Must Remember

| Concept             | Key Point                         |
| ------------------- | --------------------------------- |
| Point-to-point      | Direct connection between 2 nodes |
| Full mesh           | Every node ↔ every other node     |
| Mesh links          | \(N(N-1)/2\)                      |
| Bus                 | Shared common link                |
| Bus issue           | Broadcast + collisions            |
| MAC                 | Controls access to shared medium  |
| Star                | Central device                    |
| Ring                | Closed loop                       |
| Direct connectivity | Doesn't scale efficiently         |
| Internet            | Network of networks               |

### 🔥 Tricky Viva

**Q1. Why doesn't full mesh scale?**
→ Number of links grows as **\(N(N-1)/2\)**.

**Q2. What is the main problem with a bus?**
→ Shared bandwidth and **collisions**.

**Q3. Why is addressing needed in a bus?**
→ Because multiple nodes share the same medium, so the intended receiver must be identified.

**Q4. What is the main idea behind indirect connectivity?**
→ Use intermediate/central devices instead of connecting every pair directly.

**Q5. What is an inter-network?**
→ A **network of networks**.














# Computer Networks — Lecture 3a

## Performance Measurement, Transmission Delay & Queuing

### ⭐ 1. Transmission Delay

**Transmission delay = Time required to push/put all bits of a packet onto the link.**

dtrans=LR\boxed{d_{trans}=\frac{L}{R}}

Where:

- **L** = packet length in bits
    
- **R** = transmission rate in bits/sec
    

### 🔥 Trick

**Large packet → ↑ delay**  
**Higher link rate → ↓ delay**

---

# ⭐ 2. One Packet + One Intermediate Router

```text
Sender ──R──> Router ──R──> Receiver
             P1
```

If both links have rate **R**:

d=LR+LRd=\frac LR+\frac LR d=2LR\boxed{d=\frac{2L}{R}}

---

# ⭐ 3. Multiple Packets + One Router

```text
P1 ──→ Router ──→
P2 ──→ Router ──→
P3 ──→ Router ──→
```

Packets can be **pipelined**.

Once P1 moves to the second link, P2 can use the first link.

### 🔥 Key idea

**Packets overlap in transmission → pipeline effect.**

---

# ⭐ 4. One Packet + Multiple Hops

For **N hops**, if every link has rate R:

T=NLR\boxed{T=N\frac LR}

Example:

**3 hops, L/R=1msL/R=1ms**

T=3(1)=3msT=3(1)=\boxed{3ms}

---

# ⭐ 5. Multiple Packets + Multiple Hops ⭐⭐⭐

For:

- **N = number of hops**
    
- **P = number of packets**
    
- Each packet transmission time = L/RL/R
    

With equal link rates:

T=(N+P−1)LR\boxed{T=(N+P-1)\frac LR}

### Example from lecture

Given:

- N=3N=3 hops
    
- P=10P=10 packets
    
- L/R=1msL/R=1ms
    

T=(3+10−1)(1)T=(3+10-1)(1) T=12ms\boxed{T=12ms}

### 🧠 Very important trick

❌ Don't calculate:

N×P×L/RN\times P\times L/R

because **pipelining** allows overlapping transmission.

---

# ⭐ 6. Disparity in Transmission Rates

Suppose:

```text
R1 ───── Router ───── R2
```

and:

R1≠R2R_1\neq R_2

If incoming rate is higher than outgoing rate:

Rin>RoutR_{in}>R_{out}

packets accumulate → **queue builds up**.

### 🔥 Bottleneck

The slower link becomes the **bottleneck**.

```text
Fast link ──→ Router ──→ Slow link
  R1                  R2
                    ↓
                 Queue ↑
```

---

# ⭐ 7. Multiplexing

**Multiplexing = Multiple data streams/users share a common link.**

```text
P1 ──┐
P2 ──┼──→ Shared Link
P3 ──┘
```

Instead of providing a separate physical link for every flow, resources are **shared**.

---

# ⭐ 8. Queuing

When packets arrive faster than they can leave:

Arrival Rate>Service RateArrival\ Rate > Service\ Rate

packets wait in a **queue/buffer**.

```text
P1 ─┐
P2 ─┤
P3 ─┤ → [QUEUE] → Output link
P4 ─┘
```

### Queue delay

Time a packet spends **waiting before transmission**.

---

# ⭐ 9. Packet Loss ⭐⭐⭐

If the queue/buffer becomes full:

```text
Queue:
[P1][P2][P3][P4][P5]  ← FULL

P6 → ❌ DROPPED
```

Therefore:

Buffer overflow→Packet loss\boxed{\text{Buffer overflow} \rightarrow \text{Packet loss}}

### 🔥 Important distinction

**Queueing ≠ packet loss**

- Queue has space → packet **waits**
    
- Queue full → packet may be **dropped**
    

---

# ⭐ 10. Queuing at Output Link

Multiple input links may send packets toward **one output link**.

```text
R1 ──P1──┐
R2 ──P2──┼──→ [Queue] → R
R3 ──P3──┘
```

If packets arrive simultaneously:

**Multiple inputs → same output → queue**

This is a major cause of **congestion and packet loss**.

---

# 🎯 Must Remember

|Concept|Formula / Key Point|
|---|---|
|Transmission delay|L/RL/R|
|1 packet, N hops|NL/RN L/R|
|P packets, N hops|(N+P−1)L/R(N+P-1)L/R|
|Pipeline|Packets overlap across links|
|Bottleneck|Slowest link|
|Multiplexing|Shared link/resources|
|Queue|Packets waiting for transmission|
|Queue full|Packet may be dropped|
|Multiple inputs → one output|Output-link queuing|

### 🔥 Tricky Viva

**Q1. What determines transmission delay?**  
→ Packet size **L** and transmission rate **R**.

**Q2. If R doubles, what happens to L/RL/R?**  
→ Transmission delay becomes **half**.

**Q3. Why isn't total time N×P×L/RN\times P\times L/R?**  
→ Because packets are **pipelined**.

**Q4. What causes a queue to build?**  
→ Incoming traffic exceeds the outgoing link's ability to transmit.

**Q5. What happens when the buffer becomes full?**  
→ Newly arriving packets may be **dropped**.

**Q6. What is the bottleneck?**  
→ The **slowest transmission link** limiting the flow.

**Q7. Where does output-link queuing occur?**  
→ When **multiple input links compete for the same output link**.








# Computer Networks — Lecture 3b

## Circuit Switching vs Packet Switching

### ⭐ 1. Circuit Switching

**Circuit switching:** A dedicated communication path/resources are established **before data transmission**.

```text
Host A → R1 → R2 → R3 → R4 → Host B
          ← Dedicated Circuit →
```

Resources are **reserved** for the user during the connection.

---

# ⭐ 2. Multiplexing in Circuit Switching

## FDM — Frequency Division Multiplexing

The link bandwidth is divided into **frequency bands**.

```text
Total Bandwidth
┌────────┬────────┬────────┐
│   f1   │   f2   │   f3   │
│ User 1 │ User 2 │ User 3 │
└────────┴────────┴────────┘
```

**FDM → different frequencies simultaneously**

---

## TDM — Time Division Multiplexing

The link is divided into **time slots**.

```text
Time →
┌────┬────┬────┬────┬────┐
│ P1 │ P2 │ P3 │ P1 │ P2 │
└────┴────┴────┴────┴────┘
```

**TDM → same link, different time slots**

### 🔥 Trick

**FDM → Frequency**  
**TDM → Time**

---

# ⭐ 3. Supporting Multiple Users

If each user requires **10 kbps**:

3×10=30 kbps3\times10=30\text{ kbps}

Therefore, 3 users require a **30 kbps** link if their dedicated rates must be simultaneously supported.

---

# ⭐ 4. Circuit Switching Numerical ⭐⭐⭐

### Given:

- File size = **640,000 bits**
    
- Link rate = **1.536 Mbps**
    
- TDM slots = **24**
    
- Circuit setup time = **500 ms**
    

### Step 1: Rate per circuit

R=1.536×10624R=\frac{1.536\times10^6}{24} R=64,000 bps=64 kbps\boxed{R=64,000\ bps=64\ kbps}

### Step 2: Transmission time

T=LRT=\frac LR T=64000064000T=\frac{640000}{64000} T=10s\boxed{T=10s}

### Step 3: Add setup time

Ttotal=10+0.5T_{total}=10+0.5 Ttotal=10.5s\boxed{T_{total}=10.5s}

### 🔥 Exam Trick

**Total time = Setup time + Transmission time**

---

# ⭐ 5. Problem with Circuit Switching

Suppose a user transmits only **20% of the time**.

Then:

100%−20%=80%100\%-20\%=80\%

So **80% of the reserved bandwidth is unused** for that user.

### Problems

- Reserved bandwidth may remain idle.
    
- Other users cannot freely use the unused reserved capacity.
    
- Connection setup creates overhead.
    

---

# ⭐ 6. Packet Switching

In packet switching, data is divided into **packets**.

Resources are **not permanently reserved**.

```text
Data
 ↓
P1  P2  P3  P4
 ↓
Network
 ↓
Destination
```

Multiple users **share network resources dynamically**.

### 🔥 Core difference

**Circuit switching → reserve first, then transmit**

**Packet switching → transmit when needed, share resources**

---

# ⭐ 7. Forwarding Tables ⭐⭐⭐

Routers use a **forwarding table** to determine where to send a packet.

Basic structure:

|Destination IP|Outgoing Interface|
|---|---|
|10.0.0.1|O1|
|10.0.0.2|O2|

More detailed table:

|Destination IP|Next Hop|Interface|
|---|---|---|
|10.0.0.1|R2|eth1|
|10.0.0.2|R4|eth2|

### Packet forwarding

```text
Destination IP
      ↓
Forwarding Table
      ↓
Next Hop / Interface
      ↓
Packet forwarded
```

### 🔥 Important

A router does **not randomly choose** the outgoing link. It uses its **forwarding information/table**.

---

# ⭐ 8. Circuit Switching vs Packet Switching

|Circuit Switching|Packet Switching|
|---|---|
|Dedicated resources|Shared resources|
|Setup required|No dedicated circuit setup|
|Fixed/guaranteed allocation|Dynamic allocation|
|Idle capacity can be wasted|Resources can be statistically shared|
|Less suitable for bursty traffic|Efficient for bursty traffic|

---

# ⭐ 9. Circuit Switching Capacity Numerical ⭐⭐⭐

Given:

- Link capacity = **100 Mbps**
    
- Each user requires = **25 Mbps**
    

Maximum circuit-switched users:

Ncs=10025N_{cs}=\frac{100}{25} Ncs=4\boxed{N_{cs}=4}

### If there are 30 users?

30×25=750 Mbps30\times25=750\ Mbps

But available capacity = **100 Mbps**

Therefore, **30 users cannot all be supported simultaneously in circuit switching**.

---

# ⭐ 10. Packet Switching & Statistical Multiplexing ⭐⭐⭐

Given:

- Link capacity = **100 Mbps**
    
- Each user needs **25 Mbps when transmitting**
    
- Each user transmits only **10% of the time**
    

A user does **not continuously occupy 25 Mbps**.

Therefore, many users can potentially share the same 100 Mbps link, depending on how often users transmit simultaneously.

### 🔥 Key concept

Packet switching exploits statistical multiplexing\boxed{\text{Packet switching exploits statistical multiplexing}}

It takes advantage of users being **inactive at different times**.

---



![[Screenshot From 2026-10-03 15-14-42.png]]
---

### 🔥 Tricky Viva

**Q1. Why can circuit switching waste bandwidth?**  
→ Resources remain reserved even when the user is not transmitting.

**Q2. What is the main difference between FDM and TDM?**  
→ FDM divides **frequency**; TDM divides **time**.

**Q3. Why can packet switching support more users?**  
→ Users share resources dynamically and usually transmit only intermittently.

**Q4. What does a forwarding table tell a router?**  
→ Which **outgoing interface/next hop** should be used for a destination.

**Q5. If link = 100 Mbps and user = 25 Mbps, how many circuit-switched users?**  
→ **4**.

**Q6. What happens if 30 such users are connected using circuit switching?**  
→ They cannot all be simultaneously supported because required capacity is **750 Mbps > 100 Mbps**.

**Q7. What is statistical multiplexing?**  
→ Dynamically sharing network capacity among users according to their traffic activity.
