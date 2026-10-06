# Systems & Networking 2 — Study Sheet

> Beginner-friendly notes based only on the lessons we covered together.

## Table of Contents

- [1) Big Picture: What this course is about](#1-big-picture-what-this-course-is-about)
- [2) Internet basics](#2-internet-basics)
  - [2.1 What is the Internet?](#21-what-is-the-internet)
  - [2.2 What is a protocol?](#22-what-is-a-protocol)
- [3) Internet structure](#3-internet-structure)
  - [3.1 Network edge](#31-network-edge)
  - [3.2 Access networks](#32-access-networks)
  - [3.3 Network core](#33-network-core)
- [4) Physical media](#4-physical-media)
- [5) Packet switching fundamentals](#5-packet-switching-fundamentals)
  - [5.1 Store-and-forward](#51-store-and-forward)
  - [5.2 Queueing and packet loss](#52-queueing-and-packet-loss)
- [6) Delay model (must-know)](#6-delay-model-must-know)
  - [6.1 Four delay components](#61-four-delay-components)
  - [6.2 Transmission vs propagation](#62-transmission-vs-propagation)
- [7) Traffic intensity and queueing behavior](#7-traffic-intensity-and-queueing-behavior)
- [8) Throughput and bottlenecks](#8-throughput-and-bottlenecks)
- [9) Traceroute](#9-traceroute)
- [10) Packet switching vs circuit switching](#10-packet-switching-vs-circuit-switching)
  - [10.1 FDM and TDM](#101-fdm-and-tdm)
- [11) Internet as a network of networks](#11-internet-as-a-network-of-networks)
- [12) Submarine cables](#12-submarine-cables)
- [13) Mini formula sheet](#13-mini-formula-sheet)
- [14) Exam-focused checklist](#14-exam-focused-checklist)

---

## 1) Big Picture: What this course is about

This course explains what happens when you use a network application (like opening a website), from the application level down to packets, links, bits, and signals.

Focus areas from the lectures:
- Edge, access, core
- Packet/circuit switching
- Delay, loss, throughput
- Protocol layers and service view

---

## 2) Internet basics

### 2.1 What is the Internet?

A global system of interconnected networks:
- Hosts (end systems) run applications at the edge.
- Communication links connect devices.
- Routers/switches forward packets.
- ISPs interconnect networks (“network of networks”).

### 2.2 What is a protocol?

A protocol defines:
1. Message format
2. Message order
3. Actions taken on send/receive events

Examples from lecture context: HTTP, TCP, IP, Wi-Fi, Ethernet.

---

## 3) Internet structure

### 3.1 Network edge

- Hosts (clients and servers)
- Servers are often in data centers

### 3.2 Access networks

How end systems connect to edge routers:
- Residential (cable/DSL/FTTH)
- Institutional (enterprise/university)
- Mobile (Wi-Fi, 4G/5G)

### 3.3 Network core

- Interconnected routers
- Forward packets hop-by-hop across networks

---

## 4) Physical media

Two categories:

1. **Guided media** (signal in solid medium)
   - Twisted pair
   - Coaxial cable
   - Fiber optic cable

2. **Unguided media** (wireless radio propagation)

---

## 5) Packet switching fundamentals

### 5.1 Store-and-forward

A router must receive the full packet before forwarding it on the next link.

If packet length is `L` bits and link rate is `R` bps, transmission delay on that link is:

`dtrans = L / R`

### 5.2 Queueing and packet loss

- Packets wait in router buffers (queue) when arrival is faster than service.
- If buffer is full, arriving packets are dropped (loss).

---

## 6) Delay model (must-know)

### 6.1 Four delay components

At one node:

`dnodal = dproc + dqueue + dtrans + dprop`

- `dproc`: processing delay
- `dqueue`: queueing delay
- `dtrans`: transmission delay
- `dprop`: propagation delay

### 6.2 Transmission vs propagation

- `dtrans = L / R`
  - Depends on packet size and link rate
- `dprop = d / s`
  - Depends on distance and propagation speed

Where:
- `d` = link length
- `s` ≈ `2 x 10^8 m/s` (typical lecture value)

---

## 7) Traffic intensity and queueing behavior

Traffic intensity:

`(L * a) / R`

Where:
- `L` = bits/packet
- `a` = packets/sec arrival rate
- `R` = bits/sec service rate

Interpretation:
- Near `0` → small average queueing delay
- Approaching `1` → large queueing delay
- If `L*a > R` → queue grows heavily (unstable behavior)

---

## 8) Throughput and bottlenecks

Throughput = rate at which bits reach destination.

- Instantaneous throughput: at a given moment
- Average throughput: over a time interval

Two-link path:
- End-to-end throughput = `min(Rs, Rc)`

Shared backbone example (4 equal flows over `R`):
- Per-flow max throughput = `min(Rs, Rc, R/4)`

General principle: throughput is limited by the **bottleneck link**.

---

## 9) Traceroute

Traceroute reveals hop-by-hop path and delays.

For each hop `i`, typically 3 probes are sent and RTTs are shown.

Output columns usually include:
1. Hop number
2. Router name
3. Router IP
4. RTT probe 1
5. RTT probe 2
6. RTT probe 3

`* * *` means no reply for that probe (timeout/filter/loss/no ICMP response).

---

## 10) Packet switching vs circuit switching

### Packet switching
- No reservation
- Efficient for bursty traffic
- Can have queueing delay and loss under congestion

### Circuit switching
- End-to-end resources reserved for call
- Predictable reserved capacity
- Idle reserved resources are not shared

### 10.1 FDM and TDM

- **FDM**: divide frequency into bands, one per circuit
- **TDM**: divide time into slots, one periodic slot set per circuit

---

## 11) Internet as a network of networks

- Direct all-to-all ISP interconnection does not scale (`O(N^2)`).
- Real Internet structure includes:
  - Access ISPs
  - Regional ISPs
  - Tier/global transit networks
  - Peering links
  - IXPs
  - Content provider networks

---

## 12) Submarine cables

Intercontinental traffic is mainly carried by submarine fiber-optic cables (not satellites), with very high capacity links.

---

## 13) Mini formula sheet

- `dtrans = L / R`
- `dprop = d / s`
- `dnodal = dproc + dqueue + dtrans + dprop`
- `traffic intensity = (L * a) / R`
- `throughput (2-link) = min(Rs, Rc)`
- `shared-core case (4 flows) = min(Rs, Rc, R/4)`

Unit reminders:
- `1 byte = 8 bits`
- `1 km = 1000 m`
- `1 Mbps = 10^6 bps`

---

## 14) Exam-focused checklist

Before exam, verify you can do all of these without notes:

- Explain host, protocol, edge/access/core
- Explain store-and-forward in one sentence
- Distinguish transmission vs propagation delay
- Compute `dtrans`, `dprop`, and simple nodal delay
- Explain queueing delay growth using `(L*a)/R`
- Identify when packet loss occurs
- Compute throughput with bottleneck rule
- Interpret basic traceroute output
- Compare packet switching vs circuit switching
- Explain role of peering/IXP in Internet structure
