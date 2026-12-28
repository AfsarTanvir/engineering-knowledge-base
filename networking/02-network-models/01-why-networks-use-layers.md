# Why Networks Use Layers

Your `saas-api` calls `fetch("https://api.stripe.com/v1/charges")`. That one
line works the same whether the server is on Wi-Fi, Ethernet, a 5G phone
hotspot or a satellite link, over IPv4 or IPv6, through two routers or
twenty. Your code never mentions radio frequencies, MAC addresses or which
router to use. It doesn't need to.

That is only possible because the network is built in **layers**: each one
solves one problem and hides the details below it. This file explains the
idea before the next two files name the actual layers.

> **📌 In one line:** each layer does one job, uses the layer below as a
> service and offers a simpler service to the layer above — so you can change
> one layer (Wi-Fi → fibre, HTTP/1.1 → HTTP/2) without touching the others.

## Table of Contents

1. [The Problem Without Layers](#the-problem-without-layers)
2. [The Postal Analogy](#the-postal-analogy)
3. [You Already Know This Pattern](#you-already-know-this-pattern)
4. [Two Directions: Service and Peer](#two-directions-service-and-peer)
5. [What Layering Buys You](#what-layering-buys-you)
6. [The Hourglass: IP as the Narrow Waist](#the-hourglass-ip-as-the-narrow-waist)
7. [Where Layering Leaks](#where-layering-leaks)
8. [How This Helps You Debug](#how-this-helps-you-debug)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## The Problem Without Layers

Imagine one giant program that does everything: turns bits into radio waves,
finds the next device, picks a route across the world, resends lost data, and
speaks HTTP. Now:

- Wi-Fi 7 comes out → rewrite every app.
- A new routing method is invented → rewrite every app.
- You want to add HTTP/3 → you also have to know about radio hardware.

Every change touches everything. With `N` kinds of applications and `M` kinds
of physical links you'd need `N × M` implementations. With a layer in between
you need `N + M`: every app talks to the middle layer, and every link type
carries the middle layer.

## The Postal Analogy

Sending a letter abroad works the same way:

| You (application) | Write the letter. You don't care about planes. |
|---|---|
| Envelope (transport) | Name of the person in the building — "Room 3000, Accounts". |
| Address (network) | Street, city, country — enough for any post office to forward it. |
| Truck / plane (link) | Moves the bag to the next sorting centre only. |
| Roads, air (physical) | The actual medium the vehicle travels on. |

Each worker reads only the part meant for them. The truck driver never opens
the envelope; the sorting office never reads the letter. If the post switches
from trucks to drones, you still write letters the same way.

## You Already Know This Pattern

A backend app is layered the same way:

```
Controller   — HTTP in/out          ┐
Service      — business rules       │  each layer calls only the one below,
Repository   — SQL queries          │  and can be swapped without changing
Database driver — wire protocol     ┘  the layers above
```

Swap Postgres for MySQL and, ideally, only the repository changes. Network
layers are the same idea, applied to moving bytes.

## Two Directions: Service and Peer

Each layer has two relationships:

```
   Host A                                     Host B
┌───────────┐   "logical" conversation    ┌───────────┐
│ App (HTTP)│ ◀ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─▶ │ App (HTTP)│
├───────────┤                             ├───────────┤
│ Transport │ ◀ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─▶ │ Transport │
├───────────┤                             ├───────────┤
│ Network   │ ◀ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─▶ │ Network   │
├───────────┤                             ├───────────┤
│ Link      │ ═══════ actual bits ═══════ │ Link      │
└───────────┘                             └───────────┘
      ▲ ▼ vertical: service to the layer above
```

- **Vertical — service.** Each layer gives the one above a simple promise.
  IP promises "I'll try to deliver this to that address". TCP, using IP,
  promises "a reliable, ordered stream of bytes to that program".
- **Horizontal — peer protocol.** Each layer talks to the *same* layer on the
  other machine, using its own header. TCP on host A writes a sequence number
  that only TCP on host B reads. That header is how the two peers "talk".

Only the bottom layer really sends anything. Every other conversation is
**virtual**, carried inside the layers below — which is exactly the
encapsulation you saw in
[Part 1](../01-basics-and-terminology/03-packets-frames-and-encapsulation.md#encapsulation-wrapping-it-all).

## What Layering Buys You

| Benefit | Real example |
|---|---|
| **Swap one layer freely** | Your laptop moves from Wi-Fi to Ethernet; open SSH sessions keep working |
| **Upgrade without breaking others** | HTTP/2 replaced HTTP/1.1 without changing TCP or IP |
| **Specialised devices** | A switch only needs to understand layer 2; it costs a fraction of a router |
| **Separate teams and standards** | IEEE owns Ethernet, IETF owns IP and TCP — they rarely need to coordinate |
| **Debug in pieces** | "The link is up, IP works, the port is closed" — each answer rules out a layer |

## The Hourglass: IP as the Narrow Waist

```
        HTTP  gRPC  SSH  DNS  SMTP  WebSocket  …     many applications
              TCP        UDP       QUIC              a few transports
                          IP                          ONE network layer
        Ethernet  Wi-Fi  5G  fibre  DSL  satellite …  many link types
```

Everything above IP only has to work over IP, and everything below IP only
has to carry IP. That single shared layer in the middle is why a brand-new
app protocol runs on a 30-year-old link, and a brand-new radio technology
runs every existing app on day one. It is also why replacing IP itself
(IPv4 → IPv6) has taken decades: the waist is the one thing everyone shares.

## Where Layering Leaks

Real networks bend the rules, and many hard bugs live exactly here:

- **NAT** (Part 4) is a layer-3 device that rewrites layer-4 ports. That's why
  it breaks protocols that put addresses inside their own data.
- **Load balancers and proxies** read layer 7 to make routing choices
  (Part 9) — a "network device" that understands HTTP.
- **MTU** is a layer-2 limit that TCP at layer 4 must know about. When the
  signal that carries it (ICMP) is blocked, big transfers hang (Part 4).
- **Performance leaks upward.** TCP assumes loss means congestion; on bad
  Wi-Fi it slows down for no reason.

Layers are a model for thinking, not a law. Expect real devices to read and
change more than "their" layer.

## How This Helps You Debug

When something fails, walk the layers instead of guessing:

| Question | Layer | Quick check |
|---|---|---|
| Is the cable/Wi-Fi connected? | Physical / link | `ip link` shows `UP`, `LOWER_UP` |
| Do I have an address and a route? | Network | `ip addr`, `ip route` |
| Can I reach the host at all? | Network | `ping 203.0.113.10` |
| Is the port open? | Transport | `nc -vz 203.0.113.10 443` |
| Does the protocol work? | Application | `curl -v https://api.example.com/health` |

The first "no" tells you where to look. Part 11 turns this into a full
method; the Linux track has the
[troubleshooting ladder](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-2.md#the-troubleshooting-ladder)
version for servers.

---

## Common Mistakes

| Mistake | Why it's wrong | Instead |
|---|---|---|
| Treating the layer model as exact truth | Real devices (NAT, LBs, firewalls) cross layers | Use it to ask good questions, not to predict every device |
| Debugging at the top first ("must be the code") | An unplugged link and a code bug can look the same | Rule out lower layers quickly, then move up |
| Thinking layers talk directly across the network | Only the bottom layer sends bits; others ride inside | Picture the headers nested inside each other |
| Assuming a change in one layer can't affect others | MTU, NAT and loss all leak upward | Ask "what does this change look like from one layer up?" |

---

## Questions to Test Yourself

1. Without layers, how many implementations would 5 apps × 4 link types
   need? With a common middle layer?
2. Explain the difference between a layer's *service* (vertical) and its
   *peer protocol* (horizontal), using TCP as the example.
3. Why is IP called the "narrow waist"? What is good and bad about that?
4. Your laptop switches from Wi-Fi to Ethernet. Which layers changed, and
   which did not notice?
5. Give two real examples where a device acts on more than "its" layer.
6. A request fails. List the order of checks you'd run, and which layer each
   rules out.

---

## Related

- [02-the-osi-model-part-1.md](./02-the-osi-model-part-1.md) — the seven
  named layers, starting from the bottom.
- [03-tcp-ip-model-and-encapsulation.md](./03-tcp-ip-model-and-encapsulation.md)
  — the four layers the internet actually runs on.
- [../01-basics-and-terminology/03-packets-frames-and-encapsulation.md](../01-basics-and-terminology/03-packets-frames-and-encapsulation.md)
  — the headers each layer adds.
- [../11-troubleshooting/01-a-layered-debugging-method.md](../11-troubleshooting/01-a-layered-debugging-method.md)
  — debugging layer by layer, in full.
