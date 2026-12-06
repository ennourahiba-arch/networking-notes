# Systems & Networking 2 — R6b: Delay exercises 🔥
*Maselli Exercise 1 · Bartolini exercise sheets for Slides 2 & 3 · Tutoring round R6b*

**Legend:** 🔴 = crucial for the exam · 🔵 = background

> Theory for these exercises (the four delays, caravan, La/R, traceroute) is in **`Lecture 2 and 3 notes.md`**. Store-and-forward basics are in **`lecture01.md`** (R4a).

🔴 Delay/packet-switching exercises appear in **6 of 11 past exams**, and **all three 2026 exams open with one** (a file split into packets with headers, sent over k store-and-forward links).

---

## Plan of the round

| Part | Type | Exercises | Status |
|---|---|---|---|
| **1** | Basic d_trans + d_prop | Maselli Ex. p. 2, Bartolini #4 | ✅ done |
| **2** | Where are the bits? (d_prop vs d_trans) | Maselli Ex. p. 3 ✅, bits in flight p. 6, Bartolini #7 (P6) | ⏳ in progress |
| **3** | Store-and-forward: 1 packet, then N packets over k links 🔥 | Maselli Ex. p. 4, Bartolini #1, #5, Slides 3 #2 | — |
| **4** | Comparisons & queueing | Bartolini #3, Slides 3 #1 | — |
| **5** | Circuit switching (from R4b) | Bartolini #2, #6 | — |

---

## 🔴 The method (use it on every delay exercise)

**4-step template for d_trans:**
1. **L in bits:** bytes × 8
2. **R in bits/s:** Mbps × 10⁶, Gbps × 10⁹
3. **Divide:** L / (R), with parentheses
4. **Convert at the end:** s → ms (× 1,000) or µs (× 10⁶)

**For d_prop:** d **in meters** (km × 10³) divided by s (m/s).

**Total for one link:** time until fully received = **d_trans + d_prop**.

🔴 **Sanity checks:**
- Light-speed signals cross a continent in **milliseconds**, not seconds (only satellites get near 270 ms).
- A number of bits can never exceed the size of the packet.
- Always finish with **a number and a unit**.

---

# Part 1 — Basic d_trans + d_prop ✅

## Worked example
A **1,500-byte** packet is sent over a **3,000 km** link with **s = 2 × 10⁸ m/s** and **R = 10 Mbps**. How long until it's fully received?

1. **d_trans:** L = 1,500 × 8 = 12,000 bits → 12,000 / (10 × 10⁶) = 1.2 × 10⁻³ s = **1.2 ms**
2. **d_prop:** d = 3,000 km = **3 × 10⁶ m** → 3 × 10⁶ / (2 × 10⁸) = 1.5 × 10⁻² s = **15 ms**
3. **Total:** 1.2 + 15 = **16.2 ms**

⚠️ km × 1,000 = **m**. Speed is in m/s, so the distance must be in meters.

## 🔴 Maselli Exercise p. 2 (= Bartolini #4)
> A host sends a **1,000-byte** packet over a point-to-point link: **d = 2,500 km**, **s = 2.5 × 10⁸ m/s**, **R = 2 Mbps**. Processing and queueing delays are negligible.

| Part | Calculation | Result |
|---|---|---|
| **a) d_prop** | 2,500 km = 2.5 × 10⁶ m → 2.5 × 10⁶ / (2.5 × 10⁸) | 10⁻² s = **10 ms** |
| **b) Does d_prop depend on packet length?** | — | **No** (see below) |
| **c) d_trans** | 8,000 / (2 × 10⁶) | **4 ms** |
| **d) Total** | 10 + 4 | **14 ms** |

⚠️ **Slip made in tutoring:** 2,500 km = 2,500 × **10³** m (kilo = 10³), **not** × 10⁶ (mega). Getting "10 s" over 2,500 km should look wrong immediately.

🔴 **b) Full-marks answer:** *"**No.** Propagation delay d_prop = d/s depends only on the **link length** and the **propagation speed**, not on the packet length. Packet length only affects the transmission delay L/R."*

🔴 **Trap: "packet length" vs "link length"**

| Term | Meaning | Affects |
|---|---|---|
| **Packet length L** | Number of bits in the packet | **d_trans = L/R** |
| **Link length d** | Physical distance of the cable | **d_prop = d/s** |

Exam questions often swap these two words on purpose. Read them carefully.

---

# Part 2 — Where are the bits? ⏳

## 🔴 The idea
Picture the packet being "poured" onto the link starting at t = 0:
- The **first bit** enters the link at t = 0 and **arrives** at the receiver at **t = d_prop**.
- The **last bit** enters the link at **t = d_trans** and arrives at **t = d_trans + d_prop**.

| Case | At t = d_trans (sender just finished) |
|---|---|
| **d_prop > d_trans** | The first bit is **still traveling**. The whole packet is "in flight" on the link. |
| **d_prop < d_trans** | The first bit **has already arrived**. The receiver is getting bits while the sender is still sending (caravan scenario 2). |

## 🔴 Maselli Exercise p. 3
> A host sends a **1,000-byte** packet over a link: **d = 1,200 km**, **s = 2 × 10⁸ m/s**, **R = 1 Mbps**. Processing and queueing delays are negligible. Transmission starts at **t = 0**.

| Q | Question | Calculation | Answer |
|---|---|---|---|
| 1 | Transmission delay | 8,000 / (1 × 10⁶) | **8 ms** |
| 2 | Propagation delay | 1.2 × 10⁶ m / (2 × 10⁸ m/s) | **6 ms** |
| 3 | When does the first bit start arriving? | = d_prop | **t = 6 ms** |
| 4 | When has the sender finished transmitting? | = d_trans | **t = 8 ms** |
| 5 | Does the first bit arrive before the last is sent? | d_prop (6) < d_trans (8) | **Yes** |
| 6 | Bits sent when the first bit arrives | R × d_prop = 10⁶ × 6 × 10⁻³ | **6,000 bits** |
| 7 | When is the whole packet received? | d_trans + d_prop = 8 + 6 | **t = 14 ms** |

⚠️ **Slips made in tutoring:**
- Q7: wrote **14 s** instead of **14 ms**. Right method, wrong unit = wrong answer.
- Q6: wrote 6 × 10⁹ bits. 6 ms is **6 × 10⁻³ s**, not 6 × 10³. Sanity check: the packet is only 8,000 bits, so the answer can't be billions.

🔴 **Key formula from Q6:** the number of bits that fit "on the wire" at once is

$$R \times d_{prop}$$

called the **bandwidth-delay product**. It's the core of the next exercise.

## ⏳ Next: Maselli Exercise p. 6, "Bits in flight"
> Host A sends a packet of **L = 3,000 bits** to Host B. **R = 10 Mbps**, **d_prop = 0.2 ms**. Processing and queueing delays are negligible.
>
> 1. How long does A take to transmit the entire packet onto the link?
> 2. How long from when A starts transmitting until B has received the entire packet?

*(To be solved in the tutoring chat; this section will be completed afterwards.)*

---

# Parts 3–5 — coming next
- **Part 3 🔥:** store-and-forward with N packets over k links (pipelining). This is the 2026 exam Section A type.
- **Part 4:** comparisons (wireless vs twisted pair) and queueing (N packets arriving together).
- **Part 5:** circuit switching exercises.
