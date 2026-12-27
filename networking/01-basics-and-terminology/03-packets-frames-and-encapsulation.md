# Packets, Frames and Encapsulation

Your API returns a 2 MB JSON response. It does not cross the network as one
2 MB blob. It leaves your server as about 1,400 small pieces of at most
1,500 bytes, each wrapped in several headers. Every router and switch along the
path reads only the header meant for it, and the pieces may even arrive out of
order. The browser still gets exactly the right 2 MB.

This file explains those pieces — **segments, packets, frames** — and the
wrapping process, **encapsulation**, that every later part relies on.

> **📌 In one line:** each layer wraps the data from the layer above in its own
> header; IP headers carry the end-to-end addresses and stay the same, while
> the frame around them is rebuilt for every single hop.

## Table of Contents

1. [Why Data Is Cut Into Pieces](#why-data-is-cut-into-pieces)
2. [Headers and Payload](#headers-and-payload)
3. [Packet (Layer 3)](#packet-layer-3)
4. [Frame (Layer 2)](#frame-layer-2)
5. [Segment and Datagram (Layer 4)](#segment-and-datagram-layer-4)
6. [Encapsulation: Wrapping It All](#encapsulation-wrapping-it-all)
7. [What Changes at Every Hop](#what-changes-at-every-hop)
8. [MTU: How Big a Piece Can Be](#mtu-how-big-a-piece-can-be)
9. [Packet vs Frame vs Segment](#packet-vs-frame-vs-segment)
10. [Common Mistakes](#common-mistakes)
11. [Questions to Test Yourself](#questions-to-test-yourself)
12. [Related](#related)

---

## Why Data Is Cut Into Pieces

- **Sharing.** If one 2 GB upload could hold a link for minutes, everyone
  else would wait. Small pieces let many conversations take turns on the same
  wire, fairly.
- **Errors.** If a bit flips, only one small piece is resent, not the whole
  file.
- **Hardware limits.** Network cards and links have a maximum piece size
  (the **MTU**, below). Ethernet's is 1,500 bytes of payload.
- **Routing.** Each piece carries its own address, so routers can forward it
  independently — the core idea of packet switching
  ([01-what-a-network-is.md](./01-what-a-network-is.md#circuit-switching-vs-packet-switching)).

## Headers and Payload

Every piece has the same two parts:

```
┌───────────────────┬──────────────────────────────────┐
│      Header       │             Payload              │
│ (who, where, how) │   (the data being carried)       │
└───────────────────┴──────────────────────────────────┘
```

The **header** is metadata for the network: addresses, lengths, checksums,
flags. The **payload** is whatever the layer above handed down — which itself
may be another header plus payload. That nesting is encapsulation.

## Packet (Layer 3)

A **packet** is the unit of the **network layer** — the **IP** layer. It
carries data from the source host to the destination host, across any number
of routers. The fields you will actually use from an IPv4 header:

| Field | Purpose |
|---|---|
| **Source IP** | Who sent it |
| **Destination IP** | The final destination — routers decide the next hop from this |
| **TTL** (time to live) | Lowered by 1 at every router; at 0 the packet is dropped (stops endless loops, and powers `traceroute`) |
| **Protocol** | What is inside: `6` = TCP, `17` = UDP, `1` = ICMP |
| **Total length** | Size of header + payload |
| **Identification / fragment offset** | Used only if the packet must be split (Part 4) |
| **Header checksum** | Detects a corrupted header |

```
┌──────────────────────────┬─────────────────────────────┐
│        IP header         │      Payload (e.g. TCP)     │
│ src 192.168.1.23         │                             │
│ dst 203.0.113.10  TTL 64 │                             │
└──────────────────────────┴─────────────────────────────┘
```

> **⚠️ Note:** IP has **no sequence numbers** and gives no promise of
> delivery or order. Putting data back in order and resending lost pieces is
> TCP's job, one layer up (Part 5).

## Frame (Layer 2)

A **frame** is the unit of the **data link layer** — Ethernet or Wi-Fi. It
carries a packet across **one link only**, from one device to the next device
on the same local network. It adds:

- **Destination and source MAC addresses** — of this hop, not the final
  destination. When your laptop talks to a server on the internet, the
  destination MAC is your **router's**.
- **EtherType** — what is inside (`0x0800` = IPv4, `0x86DD` = IPv6,
  `0x0806` = ARP).
- A trailer, the **FCS** (frame check sequence, a CRC), so the receiver can
  drop frames damaged on the wire.

```
┌────────────────────┬──────────────────────────────────┬───────┐
│   Ethernet header  │           IP packet              │  FCS  │
│ dst MAC  src MAC   │ (src IP, dst IP, TTL, payload)   │ (CRC) │
└────────────────────┴──────────────────────────────────┴───────┘
```

## Segment and Datagram (Layer 4)

Inside the packet is the **transport layer** piece, which adds **ports** —
which program on the host the data is for:

- A **TCP segment** adds source/destination ports, sequence and
  acknowledgement numbers, and flags (`SYN`, `ACK`, `FIN`, `RST`).
- A **UDP datagram** adds only ports, a length and a checksum.

## Encapsulation: Wrapping It All

Sending `GET /health` from your laptop wraps the data four times on the way
down. The receiver unwraps it in reverse on the way up (**decapsulation**):

```
Application   GET /health HTTP/1.1 …                             (data)
                    │ add TCP header (ports 51514 → 443)
Transport     [TCP | GET /health …]                              (segment)
                    │ add IP header (192.168.1.23 → 203.0.113.10)
Network       [IP | TCP | GET /health …]                         (packet)
                    │ add Ethernet header (laptop MAC → router MAC) + FCS
Link          [ETH | IP | TCP | GET /health … | FCS]             (frame)
                    │
Physical      101100101…  as voltage, light or radio             (bits)
```

Each layer only reads its own header and treats everything inside as opaque
payload. A switch never looks at the TCP port; TCP never knows about MAC
addresses. Part 2 covers this layering in depth.

## What Changes at Every Hop

```
 laptop ──frame 1──▶ home router ──frame 2──▶ ISP router ──frame 3──▶ app-01
 MAC: laptop→router   MAC: router→ISP         MAC: ISP→…→app-01
 IP:  192.168.1.23 → 203.0.113.10 ───────────────────────── unchanged*
```

At each router the old frame is thrown away, the IP header's TTL is lowered,
and a **new frame** is built with new MAC addresses for the next link. The IP
addresses and everything inside stay the same end to end.

\* Except where NAT rewrites them — your home router replaces
`192.168.1.23` with its public IP on the way out (Part 4).

## MTU: How Big a Piece Can Be

The **MTU** (maximum transmission unit) is the largest packet a link can carry
in one frame. On Ethernet it is **1,500 bytes**. Subtract the headers and you
get the payload per packet:

```
1500  MTU (IP packet size)
 -20  IPv4 header
 -20  TCP header (more with options)
────
1460  MSS — maximum segment size: app data per packet
```

So a 2 MB response needs about 2,000,000 / 1,460 ≈ 1,370 packets. Tunnels and
VPNs add their own headers and shrink the MTU, which causes some of the
nastiest bugs in Part 4 and Part 11.

```
$ ip link show wlp2s0 | head -1
3: wlp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP
```

## Packet vs Frame vs Segment

| | Segment / datagram | Packet | Frame |
|---|---|---|---|
| Layer | 4 — Transport (TCP/UDP) | 3 — Network (IP) | 2 — Data link (Ethernet/Wi-Fi) |
| Addresses | Ports | IP addresses | MAC addresses |
| Scope | Program to program | Host to host, end to end | One hop, one link |
| Changes en route? | No (except NAT/LB) | No (except NAT/LB); TTL drops | Rebuilt at every hop |
| Analogy | Room number on the letter | Street address on the envelope | The van's label for the next depot |

People often say "packet" for all of these. That is fine in conversation — but
when debugging, ask which layer's header you actually mean.

---

## Common Mistakes

| Mistake | Why it's wrong | Instead |
|---|---|---|
| Thinking IP reorders or resends packets | IP is best-effort; it has no sequence numbers | TCP does ordering and retransmission |
| Expecting to see the server's MAC address from your laptop | MACs only reach one hop; you see your router's | Use IPs end to end, MACs only on the LAN |
| Assuming 1,500 bytes of app data fit in one packet | Headers take 40+ bytes; tunnels take more | Think in MSS (≈1,460), not MTU |
| Saying "the packet changed" when only the frame did | Frames are rebuilt per hop by design | Compare IP headers to see real end-to-end changes |

---

## Questions to Test Yourself

1. Give three reasons data is cut into small pieces instead of sent whole.
2. Which header holds the final destination address, and which holds the
   address of the next hop only?
3. What does TTL do, and what would happen to a routing loop without it?
4. A frame leaves your laptop for `203.0.113.10`. Whose MAC address is in its
   destination field?
5. Draw the encapsulation of one HTTPS request from data down to bits, naming
   each unit.
6. Why is the MSS usually 1,460 on Ethernet? What would shrink it?
7. Which fields change as a packet crosses three routers with no NAT?

---

## Related

- [02-hosts-clients-and-servers.md](./02-hosts-clients-and-servers.md) — the
  four addresses these headers carry.
- [04-bandwidth-latency-and-throughput.md](./04-bandwidth-latency-and-throughput.md)
  — how fast these pieces actually move.
- [../02-network-models/03-tcp-ip-model-and-encapsulation.md](../02-network-models/03-tcp-ip-model-and-encapsulation.md)
  — encapsulation across the full model, with header sizes.
- [../04-ip-addressing-and-routing/04-icmp-mtu-and-fragmentation.md](../04-ip-addressing-and-routing/04-icmp-mtu-and-fragmentation.md)
  — what happens when a packet is too big.
- [../11-troubleshooting/02-tcpdump-and-wireshark-part-1.md](../11-troubleshooting/02-tcpdump-and-wireshark-part-1.md)
  — seeing these headers in real traffic.
