# Systems & Networking 2 — Lecture 1 notes
*Prof. Gaia Maselli · Lecture 1 "Introduction" (+ Prof. Bartolini Slides 1–2) · Tutoring rounds R1–R5*

**Legend:** 🔴 = crucial for the exam · 🔵 = background (good to know, mostly for the true/false and multiple-choice section)

> Delays, throughput and traceroute (Lecture 2) are in **`Lecture 2 and 3 notes.md`**. The worked delay exercises are in **`R6b-delay-exercises.md`**.

---

## Table of contents
- [R1 — What is the Internet? What is a protocol?](#r1--what-is-the-internet-what-is-a-protocol)
- [R2 — Network edge and access networks](#r2--network-edge-and-access-networks)
- [R3 — Physical media](#r3--physical-media)
- [R4a — Network core: forwarding, routing, store-and-forward, queueing](#r4a--network-core-forwarding-routing-store-and-forward-queueing)
- [R4b — Circuit switching vs packet switching](#r4b--circuit-switching-vs-packet-switching)
- [R5 — Internet structure: a "network of networks"](#r5--internet-structure-a-network-of-networks)
- [Exam traps from Lecture 1](#exam-traps-from-lecture-1)
- [Formula sheet](#formula-sheet)

---

# R1 — What is the Internet? What is a protocol?

## 1. The "nuts and bolts" view (what it's made of)

🔴 Four components:

| Component | What it is |
|---|---|
| **Hosts = end systems** | Billions of connected computing devices, **running network apps at the Internet's edge** |
| **Packet switches** | **Routers and switches**: forward packets (chunks of data) |
| **Communication links** | Fiber, copper, radio, satellite. Their transmission rate = **bandwidth** |
| **Networks** | A collection of devices, routers and links **managed by an organization** |

- 🔴 The Internet is a **"network of networks"** = **interconnected ISPs**.
- **Protocols are everywhere**: they control the sending and receiving of messages (HTTP, SMTP, TCP, IP, WiFi, 4G/5G, Ethernet).
- 🔴 **Internet standards:** **RFC** = Request for Comments · **IETF** = Internet Engineering Task Force.

## 2. The "service" view (what it does)

1. 🔵 An **infrastructure that provides services to applications**: Web, streaming video, teleconferencing, email, games, e-commerce, social media…
2. 🔵 It **provides programming interfaces ("hooks")** that let sending/receiving apps "connect" to and use the Internet's transport service.

## 3. 🔴 What is a protocol?

> **Protocols define the format and order of messages sent and received among network entities, and the actions taken on message transmission and receipt.**

Three things to name on an exam: **format · order · actions**.

| Human protocol | Network protocol |
|---|---|
| "Hi" → "Hi" → "Got the time?" → "2:00" | TCP connection request → TCP connection response → `GET http://…` → `<file>` |

🔵 The list of "fun" Internet-connected devices (smart fridge, pacemaker, toaster…) and other human protocol examples are background only.

---

# R2 — Network edge and access networks

## 1. 🔴 The three parts of the Internet structure

| Part | What's there |
|---|---|
| **Network edge** | **Hosts: clients and servers.** Servers are often in **data centers** |
| **Access networks, physical media** | **Wired and wireless communication links** connecting hosts to the first (edge) router |
| **Network core** | **Interconnected routers**, the network of networks |

## 2. Access networks

**Q: How do end systems connect to the edge router?** Three families:
- **Residential** access networks
- **Institutional** access networks (school, company)
- **Mobile** access networks (WiFi, 4G/5G)

### a) 🔴 Cable-based access (HFC)
- Uses **FDM (frequency division multiplexing)**: different channels (video, data, control) travel in **different frequency bands** on the same cable, like radio or TV stations.
- **HFC = Hybrid Fiber Coax**: a network of cable and fiber attaches homes to the ISP router.
- 🔴 **Homes *share* the access network** up to the **cable headend**. There, the **CMTS (Cable Modem Termination System)** connects them to the ISP.
- 🔴 **Asymmetric:** 40 Mbps – 1.2 Gbps **downstream**, 30–100 Mbps **upstream**.

### b) 🔴 DSL (Digital Subscriber Line)
- Uses the **existing telephone line** to the **central office**, where it ends at the **DSLAM (DSL Access Multiplexer)**.
- Voice and data travel at **different frequencies**: **data goes to the Internet, voice goes to the telephone network**.
- 🔴 **Dedicated** line (up to the central office): 24–52 Mbps downstream, 3.5–16 Mbps upstream (also asymmetric).

### 🔴 Shared vs dedicated (classic trap)

| | Cable (HFC) | DSL |
|---|---|---|
| Access line | **Shared** up to the headend (CMTS) | **Dedicated** up to the central office (DSLAM) |
| At 8 p.m. when all neighbors stream | Each user gets a **smaller share**, speed drops | Neighbors don't take your access bandwidth |

> Full-marks sentence: *"Cable is shared, so its performance depends on how many neighbors are active. DSL is dedicated, so its rate is guaranteed on the access link."*

⚠️ Don't mix up two different ideas:

| Idea | It's about |
|---|---|
| Shared vs dedicated | **Capacity**: who you split bandwidth with |
| Fiber vs copper | **Signal quality**: noise, distance, interference |

### c) 🔵 Other access networks
- **FTTH (Fiber To The Home)**: fiber all the way to the home. 🔵 Also: ADSL (copper phone line), FTTC (fiber to the cabinet, copper to the home), FWA (fixed wireless access).
- **Home network:** devices (wired and wireless) → **WiFi access point** (54, 450 Mbps) + **router, firewall, NAT** + **cable or DSL modem**, often **combined in a single box** → to the headend or central office. Wired Ethernet at 1 Gbps.
- 🔴 **Wireless access networks:** a shared wireless network connects the end system to a router **via a base station, aka "access point"**.

| | Wireless LAN (WLAN) | Wide-area cellular |
|---|---|---|
| Range | Within or around a building (**~100 ft**) | **10s of km** |
| Rate | 802.11b/g/n (WiFi): 11, 54, 450 Mbps | 10s of Mbps |
| Technology | WiFi | 4G/5G, provided by a mobile operator |

- 🔵 **Enterprise networks** (companies, universities): a mix of wired and wireless links, switches and routers. Ethernet at 100 Mbps, 1 Gbps, 10 Gbps; WiFi at 11, 54, 450 Mbps.
- 🔵 **Data center networks:** high-bandwidth links (10s to 100s of Gbps) connect hundreds to thousands of servers together and to the Internet.

🔵 You don't need every rate exactly. Learn the **order of magnitude**, which technologies are **shared vs dedicated**, and **which are asymmetric**.

## 3. 🔴 Host sending function → transmission delay

When a host sends data, it:
1. takes the **application message**,
2. breaks it into smaller chunks called **packets**, each **L bits** long,
3. transmits each packet into the access network at transmission rate **R** (the max link transmission rate, aka **link capacity**, aka **link bandwidth**).

$$d_{trans} = \frac{L \text{ (bits)}}{R \text{ (bits/sec)}}$$

### 🔴 The 4-step template (use it every time)
1. **L in bits:** bytes × **8**
2. **R in bits/s:** Mbps × 10⁶, Gbps × 10⁹
3. **Divide:** L / (R), **with parentheses**
4. **Convert units at the end:** s → ms (× 1,000) or µs (× 10⁶). Always finish with **a number and a unit**.

**Examples done in tutoring:**

| Packet | Link | Steps | d_trans |
|---|---|---|---|
| 1,500 bytes | 10 Mbps | 12,000 / (10 × 10⁶) | **1.2 ms** |
| 1,000 bytes | 2 Mbps | 8,000 / (2 × 10⁶) | **4 ms** |
| 2,000 bytes | 100 Mbps Ethernet | 16,000 / (100 × 10⁶) | **0.16 ms = 160 µs** |
| 500 bytes | 54 Mbps WiFi | 4,000 / (54 × 10⁶) | **≈ 74 µs** |

⚠️ **1 byte = 8 bits** (not 4). Tip for awkward divisors: 4,000 / 54 ≈ 74, so the result is 74 × 10⁻⁶ s. Divide the plain numbers first, then handle the powers of 10.

---

# R3 — Physical media

## 1. Vocabulary
- A **bit** propagates between **transmitter/receiver pairs**.
- The **physical link** is **what lies between the transmitter and the receiver**.

🔴 Two families:

| **Guided media** | **Unguided media** |
|---|---|
| Signals propagate in **solid media** | Signals **propagate freely** |
| Copper (twisted pair), coax, fiber | Radio |

## 2. Guided media

| Medium | Description | Key facts |
|---|---|---|
| **Twisted pair (TP)** | **Two insulated copper wires** | 🔵 **Cat 5:** 100 Mbps, 1 Gbps Ethernet · **Cat 6:** 10 Gbps Ethernet |
| **Coaxial cable** | **Two concentric copper conductors** | **Bidirectional** · **Broadband:** **multiple frequency channels**, 100s of Mbps per channel (→ that's why cable access uses FDM) |
| **Fiber optic** | **Glass fiber carrying light pulses, each pulse a bit** | **High-speed point-to-point (10s–100s of Gbps)** · 🔴 **Low error rate** because **repeaters are spaced far apart** and it's **immune to electromagnetic noise** |

⚠️ Trap: *"Fiber has a low error rate because light travels faster than electrical signals"* → **FALSE**. The reason is immunity to EM noise and repeaters far apart; speed has nothing to do with error rate. A true/false statement often pairs a **true fact** with a **wrong reason**: check both halves.

## 3. Unguided media: wireless radio
- The signal is carried in various **"bands"** of the **electromagnetic spectrum**. **No physical "wire."**
- 🔴 **Broadcast, "half-duplex"** (sender to receiver).
- 🔴 **Propagation environment effects:** **reflection** · **obstruction by objects** · **interference/noise** (use the slide's word "interference").

| Radio link type | Rate | Range / note |
|---|---|---|
| **Wireless LAN (WiFi)** | 10–100s Mbps | 10s of meters |
| **Wide-area (4G/5G)** | 10s Mbps (4G) | ~10 km |
| **Bluetooth** | Limited rates | Short distances, a **"cable replacement"** |
| **Terrestrial microwave** | 45 Mbps channels | **Point-to-point** |
| **Satellite** | Up to < 100 Mbps downlink (Starlink) | 🔴 **270 ms end-to-end delay** (geostationary) |

🔴 The **270 ms** satellite delay is **propagation delay**: a geostationary satellite is about 36,000 km up, so the signal travels a huge distance. A faster link rate does **not** reduce it.

---

# R4a — Network core: forwarding, routing, store-and-forward, queueing

## 1. 🔴 The network core
- A **mesh of interconnected routers**.
- 🔴 **Packet switching:** hosts break application-layer messages into **packets**; the network **forwards packets from one router to the next, across links on the path** from source to destination.

## 2. 🔴 Two key network-core functions

| | **Forwarding** | **Routing** |
|---|---|---|
| Scope | 🔴 **Local** action inside one router | 🔴 **Global** action |
| What it does | Moves arriving packets from the router's **input link** to the appropriate **output link** | Determines the **source-to-destination paths** taken by packets |
| How | Looks up a **header value** (e.g. `1001`) in the **local forwarding table** | **Routing algorithms** compute the paths |

🔴 Link between the two: **routing algorithms produce the forwarding table entries**, and forwarding uses that table.

Practice done in tutoring:
- A router looks up `1001` and sends the packet out on link 1 → **forwarding**
- An algorithm computes the best path from Rome to Tokyo → **routing**
- A local action inside one router → **forwarding**
- Produces the entries of the forwarding table → **routing**

## 3. 🔵 Submarine cables
- Intercontinental traffic is carried mainly by **submarine fiber-optic cables**, not satellites.
- Examples: **MAREA** (a 6,600 km transatlantic cable between Spain and Virginia), **SEA-ME-WE 6** (South-East Asia – Middle East – Western Europe).
- Just remember: **long-distance links are fiber** (ties back to R3).

## 4. 🔴 Store-and-forward
- **Packet transmission delay:** it takes **L/R seconds** to push an L-bit packet into a link at R bps.
- 🔴 **Store and forward:** the **entire packet must arrive at the router before it can be transmitted on the next link**.

**Slide example:** L = 10 Kbits, R = 100 Mbps → one-hop transmission delay = 10⁴ / 10⁸ = **0.1 ms**

**Source → router → destination (2 links of rate R):**
- At t = L/R, the router has the **whole** packet. Only then does it start sending.
- At t = 2L/R, the destination has the whole packet.

$$\text{One packet over } N \text{ links (store-and-forward):}\quad d = N \cdot \frac{L}{R}$$

*(ignoring propagation, processing and queueing delays)*

🔴🔥 This is the base of the **"file in packets over k links"** exercise, which appeared in **all three 2026 exams** (extended to many packets in a pipeline in R6b Part 3).

## 5. 🔴 Queueing and loss
Slide scenario: hosts A and B send on links at **R = 100 Mb/s**, but the router's output link is only **R = 1.5 Mb/s**.
- 🔴 **Queueing occurs when work arrives faster than it can be serviced.**
- 🔴 If the **arrival rate (bps) to the link exceeds the transmission rate (bps) for some period of time**:
  - packets **queue**, waiting to be transmitted on the output link → **delay**,
  - packets can be **dropped (lost)** if the **memory (buffer) in the router fills up** → **loss**.

**Queueing → delay. Full buffer → loss.**

---

# R4b — Circuit switching vs packet switching

## 1. 🔴 Circuit switching
Commonly used in **traditional telephone networks**.
- 🔴 **End-to-end resources are allocated to, and reserved for, a "call"** between source and destination.
- In the slide's diagram, each link has **4 circuits**; the call gets the **2nd circuit on the top link** and the **1st circuit on the right link**.
- 🔴 **Dedicated resources, no sharing** → **circuit-like (guaranteed) performance**.
- 🔴 **A circuit segment is idle if not used by the call (no sharing)** → wasted capacity.

## 2. 🔴 FDM vs TDM

| | **FDM** (Frequency Division Multiplexing) | **TDM** (Time Division Multiplexing) |
|---|---|---|
| What's divided | Optical/electromagnetic **frequencies**, into **narrow bands** | **Time**, into **slots** |
| What each call gets | **Its own band**, all the time | **Periodic slot(s)** |
| Rate | Max rate of its **narrow** band | Max rate of the **(wider) band**, but **only during its slots** |
| Picture | "Thin pipe, always on" (like radio stations) | "Big pipe, taking turns" |

🔵 Cable access (R2) is an example of FDM.

## 3. 🔴 The classic example: packet vs circuit switching
Setup: a **1 Gb/s** link; each user sends at **100 Mb/s when active** and is **active 10% of the time**.

- **Circuit switching:** 1 Gb/s ÷ 100 Mb/s = 🔴 **10 users** (each reserves 100 Mb/s **even while idle**).
- **Packet switching:** with 🔴 **35 users**, the probability that **more than 10 are active at the same time** is **less than 0.0004**.

### 🔴 Where does 0.0004 come from?
Each user is active with probability **p = 0.1**, independently → the number of active users out of n = 35 follows a **binomial distribution**:

$$P(k \text{ active}) = \binom{35}{k}(0.1)^k(0.9)^{35-k}$$

- $\binom{35}{k}$ = number of ways to choose which k users are active
- $(0.1)^k$ = probability those k are active
- $(0.9)^{35-k}$ = probability the others are idle

The link is **overloaded** when **11 or more** users are active (11 × 100 Mb/s > 1 Gb/s):

$$P(\text{overload}) = P(k > 10) = 1 - \sum_{k=0}^{10}\binom{35}{k}(0.1)^k(0.9)^{35-k} \approx 0.0004$$

🔴 **What to remember:**
1. **Binomial**, with **n = number of users**, **p = fraction of time each is active**.
2. 🔴 **Overload threshold = link rate ÷ per-user rate** (= the number of users circuit switching can support).
3. P(overload) = P(more active users than the threshold).
4. Packet switching supports **3.5× more users** (35 vs 10), overloaded only ~0.04% of the time.

🔵 You won't need to compute the whole sum by hand. Knowing the setup and the reasoning is what matters.

**Practice (new numbers):** 10 Mb/s link, users send 1 Mb/s when active, active 20% of the time, 30 users.
- Circuit switching: 10 / 1 = **10 users**
- Packet switching overload: **more than 10** active (threshold = 10 / 1 = 10; the 20% does **not** change the threshold)
- Binomial parameters: **n = 30, p = 0.2**

## 4. 🔴 Is packet switching a "slam dunk winner"?

| ✅ Pros | ❌ Cons |
|---|---|
| 🔴 **Great for "bursty" data** (sometimes data to send, sometimes not) | 🔴 **Excessive congestion possible** → **packet delay and loss due to buffer overflow** |
| **Resource sharing** | So **protocols are needed** for **reliable data transfer** and **congestion control** |
| **Simpler, no call setup** | |

- 🔴 Why better for bursty data: bursty users send only part of the time, so packet switching lets them **share** the link instead of each **reserving** capacity that sits idle → many more users (35 vs 10).
- ⚠️ Trap: *"Packet switching guarantees no delay and no loss, because there is no call setup"* → **FALSE**. "No call setup" is a true fact but a wrong reason: since nothing is reserved, congestion can happen.
- 🔵 *"How to provide circuit-like behavior with packet switching?"* → "It's complicated." The course studies techniques to make packet switching as circuit-like as possible.

---

# R5 — Internet structure: a "network of networks"

🔵 In past exams this mostly appears in the **true/false and multiple-choice section**: focus on terms and the logic of each step.

## 1. Starting point
- Hosts connect to the Internet through **access ISPs** (Internet Service Providers).
- 🔴 Access ISPs **must in turn be interconnected**, so that **any two hosts, anywhere, can send packets to each other**.
- The resulting network of networks is **very complex**.
- 🔴 Its evolution is **driven by economics and national policies** (there's no central design).

## 2. 🔴 The story, step by step

| Step | What happens | Key idea |
|---|---|---|
| 1 | Connect every access ISP **directly to every other** one? | 🔴 **Doesn't scale: O(N²) connections** |
| 2 | Connect each access ISP to **one global transit ISP** | 🔴 **Customer and provider ISPs have an economic agreement** (the customer pays for transit) |
| 3 | "If one global ISP is a viable business, **there will be competitors**" | ISP A, ISP B, ISP C |
| 4 | Competitors want to be connected | 🔴 **IXPs** and **peering links** |
| 5 | **Regional ISPs** arise to connect access nets to the larger ISPs | access ISP → regional ISP → global ISP |
| 6 | **Content provider networks** (Google, Microsoft, Akamai) run **their own network** | 🔴 To **bring services and content close to end users** |

**Why O(N²):** each ISP connects to the other N − 1, so the total number of links is

$$\frac{N(N-1)}{2} \approx \frac{N^2}{2} \Rightarrow O(N^2)$$

Example: 1,000 ISPs → about 500,000 links.

⚠️ Careful wording: each ISP needs **N − 1** links; it's the **total** number of links that grows as N².

## 3. 🔴 The final picture

```
            Tier-1 ISP ═══ Tier-1 ISP        Google (content provider)
             /    \   (IXP)   /    \          /      |       \
     Regional ISP        Regional ISP        (connects directly at IXPs,
       /    |               |     \            often bypassing tier-1)
   access access         access  access
     ISP    ISP            ISP     ISP
```

🔴 **At the "center": a small number of well-connected large networks.**
- **"Tier-1" commercial ISPs** (e.g. **Level 3, Sprint, AT&T, NTT**): **national and international coverage**.
- **Content provider networks** (e.g. **Google, Facebook**): a **private network** that connects their **data centers** to the Internet, 🔴 **often bypassing tier-1 and regional ISPs**.

## 4. 🔴 Key terms

| Term | Meaning |
|---|---|
| **Access ISP** | Connects end hosts (homes, companies) to the Internet |
| **Regional ISP** | Connects access ISPs to the larger ISPs |
| **Tier-1 ISP** | Large commercial ISP at the center, with national/international coverage |
| **IXP** (Internet Exchange Point) | A physical meeting point where **many ISPs interconnect** |
| **Peering link** | A **direct link between two ISPs** (typically at the same level) to exchange traffic with each other |
| **Customer/provider** | An economic agreement: the customer ISP pays the provider ISP |
| **Content provider network** | A private network (Google, Facebook…) that brings content close to users, often bypassing tier-1 |

True/false practice:
- *"Content provider networks like Google must always send their traffic through tier-1 ISPs"* → **FALSE**: they run their own networks close to users and often bypass tier-1.
- *"The structure of the Internet is driven mainly by economics and national policies"* → **TRUE**: it grew from business decisions (customer/provider agreements, competing ISPs, peering at IXPs to save money, content providers building their own networks), shaped by national policies.

🔵 Company names beyond one or two examples of each are background.

---

# Exam traps from Lecture 1 ⚠️

- **Always explain**, even when the answer is "true". On sections with penalties, the justification is what keeps you from guessing.
- **Answer every part** of a question (the "second half" and the final number are often worth as much as the first part).
- A statement can pair a **true fact with a wrong reason** (fiber "because light is faster", packet switching "because no call setup").
- **Cable = shared**, **DSL = dedicated** (but only up to the central office/DSLAM, not "all the way to the ISP").
- **Satellite 270 ms = propagation**, not a slow link.
- **Forwarding = local**, **routing = global**.
- **Mb** (megabits) vs **MB** (megabytes): a factor of 8. Write **Mb/s**, not "mbs".
- **1 byte = 8 bits**; **1 Mbps = 10⁶ bps**; parentheses around the denominator; finish with a **number and a unit**.

---

# Formula sheet

| Quantity | Formula |
|---|---|
| Transmission delay | d_trans = L / R |
| One packet over N links (store-and-forward) | N · L / R |
| Circuit switching: users supported | link rate ÷ per-user rate |
| Packet switching: overload threshold | link rate ÷ per-user rate (same number) |
| P(k users active) | C(n, k) · p^k · (1 − p)^(n − k) |
| P(overload) | 1 − Σ (k = 0 … threshold) C(n, k) · p^k · (1 − p)^(n − k) |
| Direct ISP interconnection | N(N − 1)/2 links → O(N²) |

Units: 1 byte = 8 bits · 1 Kbit = 10³ bits · 1 Mbps = 10⁶ bps · 1 Gbps = 10⁹ bps · 1 ms = 10⁻³ s · 1 µs = 10⁻⁶ s
