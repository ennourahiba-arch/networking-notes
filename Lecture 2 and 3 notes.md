# Systems & Networking 2 — Lecture 2 & Lecture 3 notes
*Prof. Gaia Maselli · Lecture 2 "Notions of network performance" · Lecture 3 "Protocol stack + HTTP"*

**Legend:** 🔴 = crucial for the exam · 🔵 = background (good to know, mostly for the true/false and multiple-choice section)

---

# LECTURE 2 — Network performance

## 1. How do packet delay and loss occur? (p. 4)

- Packets **queue in router buffers**, waiting their turn to be transmitted.
- 🔴 The **queue length grows when the arrival rate to the link (temporarily) exceeds the output link capacity**.
- 🔴 **Packet loss occurs when the memory that holds queued packets fills up.**

Inside one router:

| What you see | Which delay / event |
|---|---|
| The packet being sent out on the link | **Transmission delay** |
| Packets waiting in the buffer | **Queueing delay** |
| A packet arriving when there are no free buffers | **Dropped (loss)** |

---

## 2. 🔴 The four sources of packet delay (p. 5)

$$d_{nodal} = d_{proc} + d_{queue} + d_{trans} + d_{prop}$$

| Delay | What it is | Formula / size |
|---|---|---|
| **d_proc** (nodal processing) | The router checks the packet for bit errors and decides the output link | 🔵 Very small, usually ignored in exercises |
| **d_queue** (queueing) | Time waiting in the buffer for the output link | Depends on **congestion**, changes from packet to packet |
| **d_trans** (transmission) | Time to **push all L bits onto the link** | 🔴 **d_trans = L / R** |
| **d_prop** (propagation) | Time for **one bit to travel** the length of the link | 🔴 **d_prop = d / s** |

- **L** = packet length (bits) · **R** = link transmission rate (bits/s)
- **d** = length of the physical link (m) · **s** = propagation speed (**≈ 2 × 10⁸ m/s**)

### 🔴 d_trans vs d_prop: "very different"

| | d_trans = L/R | d_prop = d/s |
|---|---|---|
| Depends on packet size L? | ✅ yes | ❌ **no** |
| Depends on link rate R? | ✅ yes | ❌ **no** |
| Depends on distance? | ❌ **no** | ✅ yes |
| Intuition | Getting the packet **out the door** | One bit **crossing the road** |

⚠️ **Classic traps (true/false):**
- "A faster link reduces propagation delay" → **FALSE** (R only affects d_trans).
- "A bigger packet takes longer to propagate" → **FALSE** (every bit propagates in d/s).
- "Doubling L doubles d_trans" → **TRUE** (d_trans is proportional to L).
- Satellite links have about 270 ms of delay because of **propagation** (huge distance). A faster link doesn't help.

---

## 3. Transmission delay, bit by bit (p. 6)

- The transmission delay is also called **serialization delay**: the time to push all bits of a packet onto the link.
- Bits are transmitted **in the order they are generated**.
- The **first bit** transmitted is the first to appear on the link and is the one that has **travelled farthest**.
- The **last bit** is the last pushed onto the link, so right after transmission ends it is the one **closest to the sender**.

---

## 4. Caravan analogy (pp. 7–8)

| Network | Caravan |
|---|---|
| bit | car |
| packet | caravan (10 cars = 10-bit packet) |
| transmission | toll booth service |
| propagation | driving between booths |

**Scenario 1:** booth = 12 s per car, speed = 100 km/h, booths 100 km apart.
- Push the whole caravan through the booth: 12 × 10 = **120 s** (= d_trans)
- Last car drives 100 km: 100 / 100 = **1 h** (= d_prop)
- 🔴 **Answer: 62 minutes** to have the whole caravan lined up at the 2nd booth.

**Scenario 2:** booth = 1 min per car, speed = 1,000 km/h.
- The 1st car is served at 1 min, drives 6 min, and **arrives at the 2nd booth at t = 7 min**. At that moment 3 cars are still at the 1st booth.
- 🔴 **Answer: yes**, the first cars arrive before all cars are served.
- 🔴 In network terms: if **d_prop < d_trans**, the **first bits reach the receiver before the sender has finished transmitting**.

🔴 **General rule:** time until the whole packet is received = **d_trans + d_prop** (the last bit leaves at d_trans, then needs d_prop to arrive).

---

## 5. 🔴 Queueing delay: traffic intensity (p. 9)

- **a** = average packet arrival rate (packets/s)
- **L** = packet length (bits)
- **R** = link bandwidth (bits/s)

$$\text{traffic intensity} = \frac{L \cdot a}{R} = \frac{\text{arrival rate of bits}}{\text{service rate of bits}}$$

| La/R | Average queueing delay |
|---|---|
| ≈ 0 | **Small** |
| → 1 | **Large** (the curve shoots up near 1) |
| > 1 | More work arrives than can be served, so delay is **infinite** |

**Example:** L = 1,000 bits, a = 900 packets/s, R = 1 Mbps
→ La/R = 900,000 / 1,000,000 = **0.9** → close to 1, so the queueing delay is **large**.
With a = 1,200 packets/s → La/R = 1.2 > 1 → **infinite** (the queue keeps growing, packets get dropped).

🔴 The same idea comes back in the **web cache exercise** (Lecture 3): the access link's "utilization" is its traffic intensity.

---

## 6. "Real" Internet delays: traceroute (pp. 10–12)

**How it works.** For every router *i* on the path to the destination:
- send **3 packets** that will reach router *i*, using a **time-to-live (TTL) value of i**,
- **router *i* sends the packets back** to the sender,
- the sender measures the **time between transmission and reply** (the RTT).

🔴 **Output: six columns** (p. 11)
1. Hop number along the route
2. Router name
3. Router IP address
4. RTT of the 1st probe
5. RTT of the 2nd probe
6. RTT of the 3rd probe

Example: `1  cs-gw (128.119.240.254)  1 ms  1 ms  2 ms`

**What to notice in the slide's example (gaia.cs.umass.edu → www.eurecom.fr):**
- The jump from about **22 ms to about 104 ms** between hops 7 and 8 is a **trans-oceanic link**: huge distance, so huge propagation delay.
- 🔴 **"Looks like delays decrease! Why?"** A later hop can show a smaller RTT than an earlier one, because each probe is measured at a **different moment** and **queueing delay varies**.
- `* * *` means **no response** (the probe was lost or the router doesn't reply).

---

## 7. Packet loss (p. 13)

- The queue (buffer) before a link has **finite capacity**.
- 🔴 A **packet arriving to a full queue is dropped (lost)**.
- 🔴 A lost packet **may be retransmitted by the previous node, by the source end system, or not at all**.

---

## 8. 🔴 Throughput (pp. 14–16)

**Throughput:** the **rate (bits/time unit) at which bits arrive at the receiving endpoint**.
- **Instantaneous:** the rate at a given point in time
- **Average:** the rate over a longer period of time

Picture the server pushing a file of F bits through **pipes**: the server's link can carry Rs bits/s, the client's link can carry Rc bits/s.

| Case | Average end-to-end throughput |
|---|---|
| Rs < Rc | **Rs** |
| Rs > Rc | **Rc** |

🔴 **Bottleneck link:** the link on the end-to-end path that **constrains** the end-to-end throughput. In general, throughput = **min(R₁, R₂, …, Rₙ)**.

**Network scenario (p. 16):** **4 connections** fairly share a backbone bottleneck link of rate R.

$$\text{per-connection max throughput} = \min\left(R_c,\ R_s,\ \frac{R}{4}\right)$$

- 🔴 In practice, **Rc or Rs is often the bottleneck** (the backbone is usually very fast).
- 🔵 Bartolini's version of this slide uses 10 connections (R/10). The idea is identical: divide the shared link by the number of connections.

**Throughput exercise (Maselli Exercise 1):** 4 servers → 4 clients, Rs = 10 Mbps, shared middle link R = 400 Mbps, Rc = 60 Mbps.
→ per-connection throughput = min(10, 400/4, 60) = min(10, 100, 60) = **10 Mbps**, and the **bottleneck is the server link Rs**.

---

## Lecture 2 — units cheat sheet ⚠️

| Prefix | Value | Example |
|---|---|---|
| m (milli) | 10⁻³ | 6 ms = 6 × 10⁻³ s |
| µ (micro) | 10⁻⁶ | 74 µs = 74 × 10⁻⁶ s |
| k (kilo) | 10³ | 2,500 km = 2.5 × 10⁶ m |
| M (mega) | 10⁶ | 10 Mbps = 10⁷ bits/s |
| G (giga) | 10⁹ | 1 Gbps = 10⁹ bits/s |

- **bytes × 8 = bits**
- **km × 10³ = m** (speed is in m/s)
- **ms → s: × 10⁻³** (the number gets *smaller*)
- Always write the denominator in parentheses: L / (R)
- Always finish with **a number and a unit**
- **Sanity check:** a result can never contain more bits than the packet; light-speed links cross a continent in **milliseconds**, not seconds.

## Lecture 2 — key formulas 🔴

| Quantity | Formula |
|---|---|
| Transmission delay | d_trans = L / R |
| Propagation delay | d_prop = d / s |
| Nodal delay | d_nodal = d_proc + d_queue + d_trans + d_prop |
| Packet fully received (one link) | d_trans + d_prop |
| One packet over N links (store-and-forward) | N · L/R (+ propagation on each link) |
| Bits sent before the first bit arrives | R × d_prop |
| Max bits "in flight" on a link (bandwidth-delay product) | R × d_prop |
| Traffic intensity | La / R |
| End-to-end throughput | min(Rs, Rc, R/N) |

---
---

# LECTURE 3 — Protocol stack + HTTP

## Part A — Layering

### 1. Why layers? (pp. 4–5)

Networks are complex, with many "pieces": hosts, routers, links of various media, applications, protocols, hardware, software.

**Question:** how can we make this complexity manageable?
🔴 **Answer:** **organize networking functions into layers, where each layer implements a service.**
- Each layer performs a **specific set of functions**.
- 🔴 Each layer **provides a service to the layer above** and **uses the services provided by the layer below**.

**Why layering?**
- An **explicit structure** helps us identify the system's components and understand how they relate (a **layered reference model**).
- 🔴 **Modularization eases maintenance and updating** of the system: a **change in one layer's service implementation is transparent to the rest of the system**.

### 2. 🔴 The Internet protocol stack: 5 layers (p. 6)

| Layer | Job | Protocols |
|---|---|---|
| **Application** | Supporting network applications | HTTP, IMAP, SMTP, DNS |
| **Transport** | **Process-to-process** data transfer | TCP, UDP |
| **Network** | **Routing of datagrams** from source to destination | IP, routing protocols |
| **Link** | Data transfer between **neighboring** network elements | Ethernet, 802.11 (WiFi), PPP |
| **Physical** | Bits "on the wire" | — |

### 3. 🔴 Encapsulation (pp. 7–13)

At the **source**, each layer takes what comes from the layer above and **adds its own header**:

| Layer | Adds header | Unit of data (name!) |
|---|---|---|
| Application | — | **message** M |
| Transport | Hₜ | **segment** [Hₜ \| M] |
| Network | Hₙ | **datagram** [Hₙ \| Hₜ \| M] |
| Link | Hₗ | **frame** [Hₗ \| Hₙ \| Hₜ \| M] |

- The **application** exchanges messages to implement an application service, using the transport layer's services.
- The **transport** protocol transfers M (e.g. reliably) **from one process to another**, using the network layer. Hₜ is used by the transport protocol to implement its service.
- The **network** protocol transfers the segment **from one host to another**, using the link layer.
- The **link** protocol transfers the datagram **from a host to a neighboring host**, using the physical layer.

At the **destination**, the process runs in reverse: each layer **removes its header** and passes the rest up.

🔵 Picture **Matryoshka dolls** (p. 11): message inside segment inside datagram inside frame.

🔴 **End-to-end view (p. 13):** intermediate devices don't process every layer.
- A **link-layer switch** implements only **link + physical**, so it looks at the frame header (Hₗ).
- A **router** implements **network + link + physical**, so it also looks at the datagram header (Hₙ).
- Only the **end hosts** implement all 5 layers.

### 4. 🔴 ISO/OSI reference model: 7 layers (p. 14)

**application · presentation · session · transport · network · link · physical**

Two layers are **not found in the Internet stack**:
- 🔴 **Presentation:** lets applications **interpret the meaning of data**, e.g. **encryption, compression, machine-specific conventions**.
- 🔴 **Session:** **synchronization, checkpointing, recovery** of data exchange.

🔴 The Internet stack is "missing" these layers: **if those services are needed, they must be implemented in the application**.

⚠️ Trap: "The Internet stack has 7 layers" → **FALSE** (5 layers; OSI has 7).

---

## Part B — The Web and HTTP

### 5. The Web as an application (pp. 18–22) 🔵

- Evolution of Internet apps: **1970s** remote login, file transfer, e-mail → **1990s** World Wide Web (HTTP + HTML, browsers) → **2000s–today** search, CDNs, dynamic sites, cloud apps, streaming, APIs.
- The Web was created to make information easy to **publish, link, find and retrieve**.
- Three concepts to keep separate:
  - **Resource:** a file or object on a server (HTML page, image, CSS, JavaScript…)
  - **Hyperlink:** a reference from one resource to another
  - **On demand:** the browser retrieves resources when the user requests a page

🔴 **One Web page = multiple objects (p. 20):**
- The browser fetches the **base HTML file** (e.g. index.html) from a web server.
- The HTML file **references other objects**: CSS, images, JavaScript.
- 🔴 **Each object may come from a different server** (web server, CDN, image server, app server).
- Together, these objects are rendered as one Web page.

🔴 **Client–server model (p. 21):** the **browser is the client** (it asks), the **Web server responds** with resources. **HTTP doesn't draw the page**; it makes client and server interact.

### 6. What a URL tells the browser (p. 25)

`https://www.example.com/courses/networks/index.html`

| Part | Value | Question it answers |
|---|---|---|
| **Scheme / protocol** | `https` | **How** should the resource be accessed? |
| **Host / server** | `www.example.com` | **Which machine** should be contacted? |
| **Path / resource** | `/courses/networks/index.html` | **Which resource** is being requested? |

The URL says *where to go and what to ask for*, but not yet *how to formulate the request*. That's HTTP's job.

### 7. What HTTP defines (pp. 24, 26)

HTTP defines the rules of the conversation between Web client and Web server:
- **Message format** (what a request looks like)
- **Message meaning** (what does GET mean?)
- **Exchange order** (who sends first? what happens next?)
- **Possible outcomes** (success, error, redirect, not modified…)

🔴 HTTP is **independent of the language used to generate the page**.
(Notice this matches the definition of a protocol: format, order, actions.)

### 8. 🔴 HTTP runs over TCP (pp. 27–28, 38)

- **HTTP defines the messages**; **TCP carries the byte stream reliably** between the two processes.
- 🔴 The **client initiates a TCP connection** (creates a socket) to the server, **port 80**.
- The server **accepts** the TCP connection.
- HTTP messages are exchanged between the browser (HTTP client) and the Web server (HTTP server).
- The TCP connection is **closed**.

**What the browser does after you press Enter:**

| Client (browser) | Server |
|---|---|
| 1. Parse the URL (protocol, host, path) | 1. Accept the TCP connection |
| 2. Open a TCP connection to the server (host, **port 80**) | 2. Receive the HTTP request |
| 3. Send an HTTP request for the object | 3. Parse the request, identify the object |
| 4. Receive the HTTP response | 4. Retrieve or generate the object |
| 5. Close the TCP connection | 5. Send the HTTP response |
| 6. Render the page and request extra objects | 6. Close the TCP connection, if required |

### 9. 🔴 HTTP request message (pp. 29–31)

**General format:**
```
method SP URL SP version CR LF      ← request line
header-field-name: value CR LF      ← header lines
...
CR LF                               ← blank line (end of headers)
entity body                         ← body (empty for many GETs)
```

**Example:**
```
GET /courses/networks/index.html HTTP/1.1
Host: www.example.org
User-Agent: Mozilla/5.0
Accept: text/html

```
- The path says **which object** on that host; `Host:` says **which server name**.
- 🔴 HTTP messages are **ASCII text** (human-readable). Each line ends with **carriage return + line feed (CR LF)**.

### 10. 🔴 HTTP/1.1 request methods (p. 32)

| Method | Main idea | Where the data goes |
|---|---|---|
| **GET** | **Retrieve** a resource identified by the URL | Parameters may appear in the **URL query string**, e.g. `GET /search?animal=monkeys&food=banana HTTP/1.1` |
| **POST** | **Submit input** to the server, e.g. a form | Input is carried in the **request body**, e.g. `POST /login` with body `user=...&pass=...` |
| **HEAD** | Retrieve **only metadata** about a resource | **No response body** is returned |
| **PUT** | **Store or replace** a resource at the given URL | The representation is in the **request body** |

🔴 Key takeaway: **methods give semantic meaning to requests**; the same URL can be used with different actions.
⚠️ Form data can travel either in the **URL (GET)** or in the **body (POST)**.

### 11. Common HTTP request headers (p. 33)

| Header | Description |
|---|---|
| **User-Agent** | Identifies the client software making the request |
| **Accept** | Content types the client can accept |
| Accept-Charset | Character sets the client can handle |
| Accept-Encoding | Content encodings the client supports |
| **Accept-Language** | The client's preferred language(s) |
| Authorization | The client's credentials |
| 🔴 **Host** | The destination host and, if needed, the port number |
| Date | Date and time of the message |
| Upgrade | A preferred protocol for switching communication |
| 🔴 **Cookie** | Sends the cookie to the server |
| 🔴 **If-Modified-Since** | Send the document only if it's more recent than the given date |

### 12. 🔴 HTTP response message (pp. 34–35)

**General format:**
```
version SP status-code SP phrase CR LF   ← status line
header-field-name: value CR LF           ← header lines
...
CR LF                                    ← blank line
entity body                              ← the requested object, if any
```

**Example:**
```
HTTP/1.1 200 OK
Date: Tue, 28 Feb 2026 10:20:24 GMT
Server: Apache
Content-Type: text/html
Content-Length: 4939

<!DOCTYPE html> <html> ...
```
- 🔴 **Content-Type** tells the browser **how to interpret the bytes**.
- Content-Length = size of the body in bytes.

### 13. 🔴 Status codes (p. 36)

| Code | Phrase | Meaning |
|---|---|---|
| **200** | OK | The object is sent |
| **301** | Moved Permanently | The object moved; look at the **Location** header |
| **304** | Not Modified | The cached copy is still valid (conditional GET, §19) |
| **400** | Bad Request | The request wasn't understood |
| **404** | Not Found | No such object here |
| **505** | HTTP Version Not Supported | Protocol version problem |

---

## Part C — HTTP connections

### 14. 🔴 Two types of HTTP connections (p. 39)

| Non-persistent HTTP | Persistent HTTP |
|---|---|
| 1. TCP connection opened | TCP connection opened to a server |
| 2. **At most one object** sent over the connection | **Multiple objects** can be sent over a single TCP connection |
| 3. TCP connection closed | TCP connection closed |
| Downloading multiple objects needs **multiple connections** | |

### 15. Non-persistent HTTP: example (pp. 40–41)

User enters `www.someSchool.edu/someDepartment/home.index` (text + references to **10 JPEG images**).

1a. The HTTP client **initiates a TCP connection** to the HTTP server at www.someSchool.edu on **port 80**.
1b. The server, waiting at port 80, **accepts** the connection and notifies the client.
2. The client **sends an HTTP request** (containing the URL) into the TCP connection.
3. The server receives the request, forms a response containing the object, and sends it.
4. The server **closes the TCP connection**.
5. The client receives the HTML file, displays it, and **parses it, finding 10 referenced JPEG objects**.
6. **Steps 1–5 are repeated for each of the 10 JPEGs.**

### 16. 🔴 Response time (p. 42)

**RTT (definition):** the time for a **small packet** to travel **from client to server and back**.

**Non-persistent HTTP response time, per object:**
- **1 RTT** to initiate the TCP connection
- **1 RTT** for the HTTP request and the first few bytes of the response to return
- **+ the file transmission time**

$$\boxed{\text{Non-persistent HTTP response time} = 2\,RTT + \text{file transmission time}}$$

### 17. 🔴 Persistent HTTP (HTTP/1.1) (pp. 43–44)

**Non-persistent HTTP issues:**
- **2 RTTs per object**
- **OS overhead for each TCP connection**
- Browsers often open **multiple parallel TCP connections** to fetch the referenced objects

**Persistent HTTP (HTTP/1.1):**
- The server **leaves the connection open** after sending a response.
- Later HTTP messages between the same client and server go over the **open connection**.
- The client sends requests **as soon as it finds a referenced object**.
- 🔴 **As little as one RTT for all the referenced objects** (cutting the response time in half).

**Worked out from these rules** (base HTML + N small referenced objects, ignoring transmission times):

| Mode | Total time |
|---|---|
| Non-persistent, one connection at a time | 2 RTT (base) + N × 2 RTT |
| Non-persistent, parallel connections | 2 RTT (base) + 2 RTT (all objects at once) |
| Persistent, requests sent back-to-back | 2 RTT (base) + 1 RTT (all objects) |

(Add DNS lookup RTTs at the start when the exercise includes them; see the DNS lecture.)

### 18. Try HTTP yourself (p. 45) 🔵

1. Open a TCP connection to port 80: `nc -c -v gaia.cs.umass.edu 80` (Mac) or `ncat -C gaia.cs.umass.edu 80` (Windows).
2. Type a minimal GET request and press Enter twice:
   ```
   GET /kurose_ross/interactive/index.php HTTP/1.1
   Host: gaia.cs.umass.edu
   ```
3. Look at the response (or capture it with Wireshark).

🔵 Take-home message (p. 46): *a protocol is not a formula; it's a shared language for distributed applications.*

---

## Part D — Cookies

### 19. 🔴 HTTP is stateless (pp. 48–49)

- 🔴 **The server maintains no information about past client requests.** Each request can be understood independently.
- Why? **Protocols that maintain "state" are complex:**
  - past history (state) must be maintained
  - if the server or client **crashes**, their views of the state **may be inconsistent** and must be reconciled.

But Web apps **need memory** (p. 50): login (who is this user?), shopping cart, preferences (language, theme), personalization.

### 20. 🔴 Cookies: memory on top of a stateless protocol (pp. 51–53)

Basic exchange:
1. Browser → server: `GET …`
2. Server → browser: `Set-Cookie: SID=abc123` (the browser **stores** it)
3. Browser → server (later requests): `Cookie: SID=abc123` (the server uses the ID to **look up the session state in its database**)

🔴 **Four components:**
1. A **cookie header line in the HTTP response** (`Set-Cookie:`)
2. A **cookie header line in the next HTTP request** (`Cookie:`)
3. A **cookie file kept on the user's host**, managed by the browser
4. A **back-end database** at the website (server)

**Example (Susan):** Susan visits an e-commerce site for the first time. When her first request arrives, the site creates a **unique ID (the "cookie")** and an **entry in its back-end database** for that ID. Every later request from Susan carries the cookie ID, so the site can "identify" her, even **one week later**.

### 21. What cookies are used for (p. 54)

- **Authorization**
- **Shopping carts**
- **Recommendations**
- **User session state** (e.g. Web e-mail)

**How to keep state:**
- **At protocol endpoints:** sender/receiver keep state over multiple transactions
- **In messages:** cookies in HTTP messages carry the state

### 22. 🔴 Cookies and privacy: tracking (pp. 54–59)

- Cookies let sites **learn a lot about you on their site**.
- 🔴 **First-party cookie:** from the website **you chose to visit** (it provides the base HTML file).
- 🔴 **Third-party cookie:** from a website **you did not choose to visit** (e.g. an ad network like AdX, whose ad is embedded in the page).
- 🔴 **Third-party persistent cookies (tracking cookies)** let the **same identity (cookie value) be tracked across multiple websites**.

**The NY Times / AdX example:**
1. You visit nytimes.com (sports) → it sets first-party cookie **1634**.
2. The page embeds an ad from AdX.com → your browser fetches it with `Referrer: NY Times Sports` → AdX sets third-party cookie **7493** and records "7493: NY Times sports".
3. Next day you visit socks.com, which also has AdX ads → AdX receives cookie 7493 with `Referrer: socks.com` → records it.
4. Later you visit nytimes.com (arts) → AdX sees 7493 again and **returns an ad for socks!**

So cookies can:
- track behavior **on a given website** (first-party cookies)
- track behavior **across multiple websites** (third-party cookies), **without the user ever choosing to visit the tracker site**
- 🔵 tracking can be **invisible**: instead of a visible ad, an invisible link can trigger the request to the tracker.

🔵 Third-party tracking cookies are **disabled by default in Firefox and Safari**, and in Chrome **only in incognito mode** (as of the slide).

### 23. 🔴 GDPR and cookies (p. 60)

- GDPR (EU General Data Protection Regulation, recital 30, May 2018): people can be associated with **online identifiers** like **IP addresses** and **cookie identifiers**, which can be combined to **create profiles** and **identify** them.
- 🔴 **When cookies can identify an individual, they are considered personal data**, subject to GDPR.
- 🔴 The **user has explicit control** over whether cookies are allowed.

---

## Part E — Web caches (proxy servers)

### 24. 🔴 What a Web cache does (pp. 62–63)

**Goal:** satisfy client requests **without involving the origin server**.
- The user configures the browser to point to a (local) **Web cache**.
- The browser sends **all HTTP requests to the cache**:
  - **object in the cache** → the cache returns it to the client
  - **otherwise** → the cache requests it from the **origin server**, receives it, then returns it to the client

🔴 **The Web cache acts as both client and server:**
- **server** for the client that made the request
- **client** towards the origin server

The origin server tells the cache about the object's **allowable caching** in a response header.

🔴 **Why Web caching?**
- **Reduce response time** for client requests (the cache is **closer** to the client)
- **Reduce traffic on an institution's access link**
- The Internet is dense with caches, which lets **"poor" content providers deliver content more effectively**

### 25. 🔴🔥 Caching example (pp. 64–67) — exam exercise type (5 of 11 past exams)

**Scenario:**
- Access link rate: **1.54 Mbps**
- RTT from institutional router R2 to origin servers: **2 s**
- Web object size: **100 K bits**
- Average request rate from browsers to origin servers: **15 requests/s**
- → Average data rate to browsers: 15 × 100 Kb = **1.50 Mbps**
- Institutional LAN: **1 Gbps**

**Performance without changes:**
- **Access link utilization** = 1.50 / 1.54 = **0.97** → close to 1 → **large queueing delays** (minutes)
- **LAN utilization** = 1.50 Mbps / 1 Gbps = **0.0015**
- **End-to-end delay** = Internet delay + access link delay + LAN delay = **2 s + minutes + µs**

**Option 1: buy a faster access link (154 Mbps)**
- Access link utilization = 1.50 / 154 = **0.0097**
- End-to-end delay = 2 s + **ms** + µs ≈ 2 s
- Cost: **expensive!**

**Option 2: install a local web cache, hit rate 0.4**
- **40%** of requests are served by the cache, with low delay (ms)
- **60%** are satisfied at the origin
- Rate over the access link = 0.6 × 1.50 Mbps = **0.9 Mbps**
- **Access link utilization** = 0.9 / 1.54 = **0.58** → low queueing delay (~10 ms)
- **Average end-to-end delay** = 0.6 × (delay from origin) + 0.4 × (delay from cache)
  = 0.6 × 2.01 + 0.4 × (~ms) ≈ **1.2 s**
- 🔴 **Lower average delay than with the 154 Mbps link, and cheaper too!**

🔴 **Recipe for these exercises:**
1. Data rate to browsers = request rate × object size
2. Utilization = data rate / link rate (that's traffic intensity La/R). Close to 1 → huge delay.
3. With a cache of hit rate h: traffic on the access link = **(1 − h) × data rate**
4. Average delay = **(1 − h) × delay via origin + h × delay via cache**

### 26. 🔴 Conditional GET (pp. 68–69)

**Goal:** **don't send the object if the cache already has an up-to-date version**. This saves the object's transmission delay and network resources.

- **Client (the cache)** specifies the date of its cached copy in the request:
  `If-Modified-Since: <date>`
- **Server's response:**
  - object **not modified** since that date → `HTTP/1.0 304 Not Modified` (**no object** in the body)
  - object **modified** → `HTTP/1.0 200 OK` + the object

**Example:**
```
GET /page/figure.gif HTTP/1.1
Host: www.site.com
If-Modified-Since: Wed, 2 Jul 2026 09:23:24
```
→ `304 Not Modified` if still valid, otherwise `200 OK` + the object.

---

## Lecture 3 — top exam traps ⚠️

| Statement | True/False | Why |
|---|---|---|
| The Internet stack has 7 layers | **False** | 5 layers; OSI/ISO has 7 (adds presentation and session) |
| Presentation and session services can't be used on the Internet | **False** | If needed, they're implemented **in the application** |
| A router processes the transport-layer header | **False** | Routers implement network, link, physical only |
| Transport = host-to-host delivery | **False** | Transport = **process-to-process**; network = host-to-host |
| A segment is the network-layer unit | **False** | message (app) → **segment** (transport) → **datagram** (network) → **frame** (link) |
| HTTP uses UDP | **False** | HTTP uses **TCP**, port **80** |
| HTTP servers remember past requests | **False** | HTTP is **stateless**; cookies add state on top |
| Non-persistent HTTP sends several objects per connection | **False** | At most **one** object per connection |
| Non-persistent HTTP response time = 2 RTT + transmission time (per object) | **True** | 1 RTT for TCP setup + 1 RTT for request/response |
| A 304 response contains the object | **False** | 304 Not Modified = **no body** |
| HEAD returns the object's body | **False** | Metadata only, no body |
| A web cache is both a client and a server | **True** | Server to the browser, client to the origin server |
| Third-party cookies come from the site you chose to visit | **False** | That's first-party; third-party comes from a site you **didn't** choose |
| Cookies that identify a person are personal data under GDPR | **True** | Recital 30 |
