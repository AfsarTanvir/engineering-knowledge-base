# The OSI Model — Part 2

Part 1 covered the layers the network handles: bits, frames, packets,
segments. Above layer 4 the data has arrived at the right program on the
right host. What is left — layers 5, 6 and 7 — is about what the data
*means*. This is where your code lives, and also where the clean OSI picture
starts to fall apart.

This part covers the top three layers, where real protocols actually sit,
and how engineers use the layer numbers every day: "L4 vs L7 load
balancer", "L7 DDoS", "L3 switch".

> **⬅️ This continues [Part 1](./02-the-osi-model-part-1.md).**

> **📌 In one line:** layers 5–7 are mostly one layer — the application — in
> real systems; the numbers you will really use are 2, 3, 4 and 7, because
> they tell you what a device can see and therefore what it can decide.

## Table of Contents

1. [Layer 5 — Session](#layer-5--session)
2. [Layer 6 — Presentation](#layer-6--presentation)
3. [Layer 7 — Application](#layer-7--application)
4. [Why 5, 6 and 7 Blur Together](#why-5-6-and-7-blur-together)
5. [Where Real Protocols Sit](#where-real-protocols-sit)
6. ["L4" vs "L7" in Daily Work](#l4-vs-l7-in-daily-work)
7. [Devices by Layer](#devices-by-layer)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Layer 5 — Session

**Job (in the model):** open, manage and close a long-running conversation
between two applications — including checkpoints, so a long transfer can
resume after a break.

In practice no common internet protocol is "the session layer". The job is
done inside applications:

- An **HTTP session** (a cookie pointing at server-side state) — layer 7
  really, but it is the session idea.
- **TLS session resumption** — reconnecting without a full handshake.
- **WebSocket** and **gRPC streams** keeping a logical conversation open.
- Resumable uploads (tus, S3 multipart) — the "checkpoint" idea.

## Layer 6 — Presentation

**Job (in the model):** make data understandable to both sides — character
encoding, data format, compression, encryption.

Real examples, all done by libraries in your app:

| Concern | Real thing |
|---|---|
| Encoding | UTF-8 text, Base64 |
| Serialisation | JSON, Protocol Buffers, MessagePack |
| Compression | gzip, Brotli (`Content-Encoding: br`) |
| Encryption | TLS (most people put it here, or "between 4 and 7") |

## Layer 7 — Application

**Job:** the protocol your program actually speaks — the meaning of the
messages.

| | |
|---|---|
| Unit | Messages: an HTTP request, a DNS query, an SMTP command |
| Addresses | Names and paths: `api.example.com/v1/users/42`, `user@example.com` |
| Protocols | HTTP, DNS, SMTP, SSH, FTP, the Postgres and Redis wire protocols, gRPC |
| Things here | Your app, browsers, nginx, L7 load balancers, API gateways, WAFs, CDNs |

"Layer 7" does **not** mean "the user interface". The browser's buttons are
not part of the network model; the HTTP the browser sends is.

## Why 5, 6 and 7 Blur Together

The TCP/IP world never split these apart. An HTTP library does session-like
things (cookies, keep-alive), presentation things (gzip, JSON, charset) and
application things (methods, status codes) all at once. So:

- The **TCP/IP model** (file 3) merges 5, 6 and 7 into one **application
  layer**.
- People still say "layer 7" for "anything that understands the
  application protocol" and almost never say "layer 5" or "layer 6".

Where does **TLS** go? It runs on top of TCP and below HTTP, encrypts
(presentation) and keeps sessions (session). There is no single correct
answer; "between layer 4 and layer 7" is the honest one. What matters is
the practical consequence: **anything below TLS sees only encrypted bytes**,
anything that terminates TLS can see the HTTP.

## Where Real Protocols Sit

Some protocols do not fit into one box. These are the usual answers:

| Protocol | Usual layer | Why it's awkward |
|---|---|---|
| Ethernet, Wi-Fi | 2 (and 1) | Define both the signal and the frame |
| ARP | 2 / 3 | Carried in frames, but its job is mapping IP (3) to MAC (2) |
| IP | 3 | — |
| ICMP | 3 | Carried inside IP packets, but is part of IP's own machinery |
| TCP, UDP | 4 | — |
| QUIC | 4 + TLS + some 7 | Runs on UDP, but does transport, encryption and streams itself |
| TLS | 5/6 | See above |
| DNS | 7 | An application protocol that other applications depend on |
| HTTP, SSH, SMTP | 7 | — |
| BGP | 7 | Runs over TCP port 179 — yet its job is layer 3 routing |

Lesson: the model describes *responsibilities*, and one protocol can carry
several.

## "L4" vs "L7" in Daily Work

The layer number tells you **what a device can see**, and that limits what
it can do:

| | Sees | Can decide on | Cannot |
|---|---|---|---|
| **L3 device** (router, cloud route table) | IPs | Where the packet goes next | Anything about ports or content |
| **L4 device** (NLB, basic firewall, NAT) | IPs + ports + TCP flags | Which backend gets this connection; allow/deny by port | See URLs, headers or cookies |
| **L7 device** (ALB, nginx, API gateway, WAF) | Full HTTP request (after TLS) | Route `/api` vs `/static`, add headers, block SQL injection patterns, rate-limit per user | Be cheap — it must parse and often decrypt every request |

Phrases you will hear:

- **"L4 load balancer"** — forwards whole TCP/UDP connections; very fast;
  keeps the client's connection end to end. AWS NLB.
- **"L7 load balancer"** — ends the client's TCP and TLS, reads the HTTP
  request, opens its own connection to a backend. AWS ALB, nginx.
- **"L3/L4 DDoS"** — floods of packets (SYN floods, UDP floods) that try to
  fill links or connection tables.
- **"L7 DDoS"** — valid-looking HTTP requests (e.g. thousands of
  `/search?q=…` per second) that try to exhaust your app or database.
- **"L3 switch"** — a switch that can also route between VLANs.

Part 9 covers L4 vs L7 load balancing on the wire.

## Devices by Layer

| Layer | Devices and software |
|---|---|
| 1 | Cables, fibre, hubs, repeaters, transceivers |
| 2 | Switches, bridges, access points, `docker0` |
| 3 | Routers, L3 switches, cloud route tables, internet/NAT gateways |
| 4 | Stateful firewalls, NAT, L4 load balancers, `ufw` rules on ports |
| 7 | Reverse proxies, L7 load balancers, API gateways, WAFs, CDNs, your app |

A device "at layer N" also handles every layer below it — a router must
receive frames (L2) before it can read packets (L3).

---

## Common Mistakes

| Mistake | Why it's wrong | Instead |
|---|---|---|
| "Layer 7 means the UI" | Layer 7 is the application *protocol* | Think "HTTP request", not "web page" |
| Expecting an L4 load balancer to route by URL path | It never sees the HTTP request | Use an L7 LB (ALB, nginx) for path/host routing |
| Expecting a firewall to see URLs inside HTTPS | Everything below TLS sees encrypted bytes | Inspect at the point that terminates TLS |
| Arguing over whether TLS is layer 5 or 6 | The model doesn't map cleanly | Ask what can see plaintext and what cannot |
| Thinking layer numbers rank importance | They describe what each part sees and does | Use them to pick the right tool and the right place to debug |

---

## Questions to Test Yourself

1. Give one real example each of session-, presentation- and application-layer
   behaviour in a normal HTTPS API call.
2. Why does the TCP/IP model merge layers 5–7?
3. A firewall in front of your server must block requests to `/admin`. Can an
   L4 firewall do it? What do you need instead?
4. Where would you place TLS in the model, and what is the practical
   consequence for devices below it?
5. Explain the difference between an L3/L4 DDoS and an L7 DDoS. Which one can
   a CDN's network absorb more easily?
6. BGP runs over TCP but does routing. Which layer is it, and why is that
   question awkward?
7. Name one device for each of layers 2, 3, 4 and 7 in a typical AWS setup.

---

## Related

- [02-the-osi-model-part-1.md](./02-the-osi-model-part-1.md) — layers 1–4.
- [03-tcp-ip-model-and-encapsulation.md](./03-tcp-ip-model-and-encapsulation.md)
  — the four-layer model the internet actually uses.
- [../09-proxies-load-balancers-and-cdns/02-load-balancers-on-the-wire-part-1.md](../09-proxies-load-balancers-and-cdns/02-load-balancers-on-the-wire-part-1.md)
  — L4 vs L7 load balancing at the packet level.
- [../07-application-protocols/03-tls-on-the-wire.md](../07-application-protocols/03-tls-on-the-wire.md)
  — what TLS looks like between TCP and HTTP.
- [Load Balancing](../../system-design/foundational/load-balancing.md) — the
  architecture view of L4 and L7 balancing.
