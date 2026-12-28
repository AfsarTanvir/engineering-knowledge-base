# The OSI Model — Part 1

An AWS engineer tells you "the NLB is layer 4, the ALB is layer 7". A
security vendor sells "layer 7 DDoS protection". A colleague says "it's a
layer 1 problem" and walks off to replug a cable. All of those numbers come
from one place: the **OSI model**, a seven-layer reference that the whole
industry uses as shared vocabulary — even though almost nothing runs it as
an actual protocol stack.

This part covers the model and its bottom four layers — the ones the network
itself handles. Part 2 covers the top three and how people use the numbers
in daily work.

> **➡️ Continued in [Part 2](./02-the-osi-model-part-2.md).**

> **📌 In one line:** OSI splits networking into seven layers; layers 1–4
> (physical, data link, network, transport) move bits, frames, packets and
> segments, and each has its own addresses, devices and failure symptoms.

## Table of Contents

1. [What the OSI Model Is (and Is Not)](#what-the-osi-model-is-and-is-not)
2. [The Seven Layers at a Glance](#the-seven-layers-at-a-glance)
3. [Layer 1 — Physical](#layer-1--physical)
4. [Layer 2 — Data Link](#layer-2--data-link)
5. [Layer 3 — Network](#layer-3--network)
6. [Layer 4 — Transport](#layer-4--transport)
7. [Hop-by-Hop vs End-to-End](#hop-by-hop-vs-end-to-end)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## What the OSI Model Is (and Is Not)

**OSI** (Open Systems Interconnection) was published by ISO in 1984. It came
with its own protocol suite, which lost to TCP/IP and is almost unused today.
The **model** survived because it is a clean way to talk about *where* in the
stack something happens.

- It **is** a vocabulary: "layer 2", "L7 load balancer", "L3 switch".
- It **is not** how Linux or the internet is actually built. The real stack
  is TCP/IP's four layers (file 3), and the top three OSI layers blur
  together in practice.

## The Seven Layers at a Glance

```
 #  Layer          Unit (PDU)        Addresses     Example protocols / things
 7  Application    data / message    —             HTTP, DNS, SMTP, SSH
 6  Presentation   data              —             encoding, compression, (TLS*)
 5  Session        data              —             session setup/teardown, (TLS*)
 ─────────────────────────────────────────────────────────────────────────────
 4  Transport      segment/datagram  ports         TCP, UDP, (QUIC)
 3  Network        packet            IP addresses  IP, ICMP
 2  Data link      frame             MAC addresses Ethernet, Wi-Fi (802.11), ARP*
 1  Physical       bits              —             copper, fibre, radio, hubs
```

\* TLS and ARP don't fit neatly into one layer — Part 2 explains.

A classic memory aid, bottom to top: **P**lease **D**o **N**ot **T**hrow
**S**ausage **P**izza **A**way.

Layers 1–4 are implemented by hardware and the operating system kernel.
Layers 5–7 are implemented by your application and its libraries. In code,
the line between them is the **socket API** (file 3).

## Layer 1 — Physical

**Job:** turn bits into signals on a medium, and back.

| | |
|---|---|
| Unit | Bits — voltages on copper, pulses of light in fibre, radio waves |
| Things here | Cables (Cat6, fibre), connectors, network card transceivers, Wi-Fi radios, repeaters, hubs |
| Cares about | Speed (1 Gbit/s, 10 Gbit/s), distance, signal strength, interference |
| Knows nothing about | Addresses of any kind |

Layer 1 failures look like "nothing works at all": unplugged or damaged
cable, weak Wi-Fi signal, a port that negotiated 100 Mbit/s instead of
1 Gbit/s. On Linux:

```
$ ip link show eth0
2: eth0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 state DOWN
```

`NO-CARRIER` means the interface is enabled but there is no signal on the
wire — check the cable before anything else. A working link shows
`LOWER_UP`. In the cloud you never touch layer 1; the provider does.

## Layer 2 — Data Link

**Job:** move a frame from one device to the **next device on the same
local network**, and detect damaged frames.

| | |
|---|---|
| Unit | Frame |
| Addresses | MAC addresses — 48 bits, burned into the network card (e.g. `3c:22:fb:9a:41:7e`) |
| Things here | Switches, bridges, Wi-Fi access points, network cards, Linux bridges (`docker0`) |
| Protocols | Ethernet (802.3), Wi-Fi (802.11), VLAN tagging (802.1Q) |
| Scope | One link / one LAN — never crosses a router |

Layer 2 adds the frame header and the FCS checksum
([Part 1](../01-basics-and-terminology/03-packets-frames-and-encapsulation.md#frame-layer-2)).
A switch reads only this header to decide which port a frame goes out of.

Typical layer 2 problems: two devices with the same IP fighting over ARP,
a VLAN misconfiguration putting a server in the wrong network, a switch loop
flooding the LAN. Part 3 covers this layer in depth.

## Layer 3 — Network

**Job:** move a packet from the source host to the destination host, across
any number of networks, choosing a path hop by hop.

| | |
|---|---|
| Unit | Packet |
| Addresses | IP addresses — logical, assigned by configuration or DHCP |
| Things here | Routers, layer 3 switches, the routing table on every host |
| Protocols | IPv4, IPv6, ICMP (`ping`, errors), routing protocols (OSPF, BGP) |
| Promise | Best effort only — packets may be lost, duplicated or reordered |

This is where **routing** happens: each router looks at the destination IP,
checks its routing table, and sends the packet one step closer.

```
$ ip route
default via 192.168.1.1 dev wlp2s0 proto dhcp metric 600
192.168.1.0/24 dev wlp2s0 proto kernel scope link src 192.168.1.23
```

Two lines, one decision: addresses in `192.168.1.0/24` are on my LAN —
deliver directly; anything else goes to the router `192.168.1.1`.
Layer 3 failures: no default route, wrong subnet mask, a firewall dropping
packets, no route back from the server. Part 4 covers this layer.

## Layer 4 — Transport

**Job:** deliver data to the right **program** on the host, and (for TCP)
make the delivery reliable.

| | |
|---|---|
| Unit | Segment (TCP) or datagram (UDP) |
| Addresses | Ports — 16 bits, 0–65535 |
| Things here | The OS kernel's TCP/UDP stack, firewalls that filter by port, L4 load balancers, NAT |
| Protocols | TCP (reliable, ordered stream), UDP (fire and forget), QUIC (built on UDP) |

TCP adds what IP lacks: sequence numbers, acknowledgements, retransmission,
flow control and congestion control. UDP adds only ports and a checksum.

Layer 4 failures are the ones backend developers see most:

| Symptom | Usually means |
|---|---|
| `ECONNREFUSED` | Host reachable, but nothing listening on that port (got a TCP RST) |
| `ETIMEDOUT` | No answer at all — firewall dropping packets, or host down |
| `ECONNRESET` | The other side (or a box in between) aborted an open connection |

Part 5 explains each of these in detail.

## Hop-by-Hop vs End-to-End

The most useful split in the model is between layers that act **at every
hop** and layers that act **only at the two ends**:

```
 laptop               router              router              app-01
┌──────┐                                                     ┌──────┐
│ 7..4 │ ◀═════════════ end to end: only the two hosts ═════▶│ 7..4 │
│  3   │ ◀──────▶ ┌──────┐ ◀──────▶ ┌──────┐ ◀──────▶        │  3   │
│  2   │ ◀──────▶ │ 3    │ ◀──────▶ │ 3    │ ◀──────▶        │  2   │
│  1   │ ◀──────▶ │ 2  1 │ ◀──────▶ │ 2  1 │ ◀──────▶        │  1   │
└──────┘          └──────┘          └──────┘                 └──────┘
```

- Routers unwrap up to layer 3, choose the next hop, and wrap again. They
  don't need to read TCP or HTTP.
- Layers 4–7 are only interpreted by the two hosts. That's why you can deploy
  a new transport or app protocol without upgrading any router — in theory.
  In practice, firewalls, NAT and load balancers in the middle also read
  layer 4 or 7, which is why new protocols (like QUIC) are built on top of UDP
  instead of as a new layer 4 protocol.

---

## Common Mistakes

| Mistake | Why it's wrong | Instead |
|---|---|---|
| Thinking the internet runs "the OSI stack" | It runs TCP/IP; OSI is the vocabulary | Use OSI numbers to describe, TCP/IP to explain how it works |
| Calling every unit a "packet" while debugging | Frame, packet and segment have different headers and scopes | Name the layer you mean |
| Blaming the app when `ip link` shows `NO-CARRIER` | No signal means no higher layer can work | Check layers 1–2 first, it takes seconds |
| Assuming routers read ports | Plain routers stop at layer 3 | Firewalls, NAT and LBs read ports — routers don't need to |
| Reading `ECONNREFUSED` as a network outage | A refusal proves the host is reachable | Check whether the service is listening on that port |

---

## Questions to Test Yourself

1. Recite the seven layers bottom to top, with the unit and address type for
   layers 1–4.
2. Who published the OSI model, and why does nobody run the OSI protocols?
3. `ip link` shows `NO-CARRIER`. Which layer is broken, and what do you check?
4. What is the scope of a layer 2 frame, and what device type works mainly
   at layer 2?
5. Read the two `ip route` lines above and say where a packet to
   `192.168.1.40` goes and where a packet to `203.0.113.10` goes.
6. `ECONNREFUSED` vs `ETIMEDOUT`: which one proves the host is reachable? Why?
7. Which layers does a plain router process? Why was QUIC built on top of UDP?

---

## Related

- [02-the-osi-model-part-2.md](./02-the-osi-model-part-2.md) — layers 5–7 and
  how "L4" and "L7" are used in practice.
- [01-why-networks-use-layers.md](./01-why-networks-use-layers.md) — why the
  stack is layered at all.
- [../03-link-layer-and-devices/README.md](../03-link-layer-and-devices/README.md)
  — layers 1 and 2 in depth.
- [../04-ip-addressing-and-routing/README.md](../04-ip-addressing-and-routing/README.md)
  — layer 3 in depth.
- [../05-transport-tcp-and-udp/README.md](../05-transport-tcp-and-udp/README.md)
  — layer 4 in depth.
