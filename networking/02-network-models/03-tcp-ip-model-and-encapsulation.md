# The TCP/IP Model and Encapsulation

You call `socket.write("GET /health …")` in Node. About 60 bytes of your data
leave the server wrapped in roughly 60 more bytes of headers, written by
three different parts of the system you never call directly. On the other
side, those headers are peeled off one by one and each is used to decide
where the rest goes next.

OSI gave you the vocabulary. This file covers the model the internet
actually runs on — **TCP/IP** — and follows one request down and back up the
stack, byte by byte.

> **📌 In one line:** TCP/IP has four layers — link, internet, transport,
> application; the kernel handles the bottom three, your app the top one,
> and the socket API is the line between them.

## Table of Contents

1. [The Four Layers](#the-four-layers)
2. [Mapping TCP/IP to OSI](#mapping-tcpip-to-osi)
3. [Why TCP/IP Won](#why-tcpip-won)
4. [Who Implements Each Layer](#who-implements-each-layer)
5. [Encapsulation, Byte by Byte](#encapsulation-byte-by-byte)
6. [Demultiplexing: How the Receiver Unwraps](#demultiplexing-how-the-receiver-unwraps)
7. [Header Overhead](#header-overhead)
8. [Seeing the Layers in a Capture](#seeing-the-layers-in-a-capture)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## The Four Layers

| # | Layer | Job | Protocols | Unit |
|---|---|---|---|---|
| 4 | **Application** | What the data means | HTTP, DNS, TLS, SSH, SMTP | Message |
| 3 | **Transport** | Program-to-program delivery, reliability | TCP, UDP | Segment / datagram |
| 2 | **Internet** | Host-to-host delivery across networks | IP, ICMP | Packet |
| 1 | **Link** | Delivery across one local link | Ethernet, Wi-Fi, ARP | Frame |

Some books show five layers by splitting **physical** out of link. The idea
is the same. Watch the numbering: in TCP/IP "layer 3" is transport, but when
engineers say "layer 3" they almost always mean **OSI** layer 3 (network).
Use OSI numbers in conversation.

## Mapping TCP/IP to OSI

```
          OSI                          TCP/IP
 ┌────────────────────┐        ┌────────────────────┐
 │ 7 Application      │        │                    │
 │ 6 Presentation     │ ─────▶ │ Application        │  your app + libraries
 │ 5 Session          │        │                    │
 ├────────────────────┤        ├────────────────────┤
 │ 4 Transport        │ ─────▶ │ Transport          │  ┐
 ├────────────────────┤        ├────────────────────┤  │ OS kernel
 │ 3 Network          │ ─────▶ │ Internet           │  │
 ├────────────────────┤        ├────────────────────┤  │
 │ 2 Data link        │ ─────▶ │ Link               │  ┘ + network card
 │ 1 Physical         │        │                    │
 └────────────────────┘        └────────────────────┘
```

## Why TCP/IP Won

| | OSI | TCP/IP |
|---|---|---|
| Approach | Design the full model in committees, then build | Build working code, then write it down as RFCs |
| Timing | Protocols arrived late and were complex | Already running on ARPANET and in BSD Unix in the early 1980s |
| Cost | Expensive implementations | Free, shipped with Unix |
| Result | Model kept as vocabulary | Runs the whole internet |

The IETF motto describes the TCP/IP style: *"rough consensus and running
code."*

## Who Implements Each Layer

This is the most useful view for a backend developer:

```
┌──────────────────────────────────────────────┐
│ Your app: saas-api (Node), nginx, curl       │  Application
│   HTTP, JSON, TLS (OpenSSL/BoringSSL)        │  — user space
├────────────── socket API ────────────────────┤  connect() write() read()
│ Linux kernel: TCP / UDP                      │  Transport   ┐
│ Linux kernel: IP, routing table, netfilter   │  Internet    │ kernel space
│ Driver + network card: Ethernet / Wi-Fi      │  Link        ┘
└──────────────────────────────────────────────┘
```

- Your code never builds a TCP or IP header. It calls `connect()` with an IP
  and port and `write()` with bytes; the kernel does the rest.
- So **ports, retransmissions, TIME_WAIT and routing are kernel behaviour**.
  You tune them with `sysctl`, not in Node.
- **TLS is in user space** — in your app or in nginx. That's why TLS errors
  show up in application logs, while "connection refused" comes from the
  kernel.

## Encapsulation, Byte by Byte

Follow one small HTTPS request, `GET /health`, from `192.168.1.23` to
`api.example.com` (`203.0.113.10`) on Wi-Fi/Ethernet:

```
Application  "GET /health HTTP/1.1\r\nHost: api.example.com\r\n…"     ~70 B
     │ TLS encrypts it: 5 B record header + data + 16 B auth tag
     ▼
             [TLS 5 | encrypted HTTP ~70 | tag 16]                  ~91 B
     │ kernel TCP adds ports 51514 → 443, seq/ack, flags
     ▼
Transport    [TCP 32 | TLS record ~91]                              ~123 B
     │ kernel IP adds 192.168.1.23 → 203.0.113.10, TTL 64, proto 6
     ▼
Internet     [IP 20 | TCP 32 | TLS ~91]                             ~143 B
     │ driver adds dst MAC (router), src MAC (laptop), type 0x0800
     ▼
Link         [ETH 14 | IP 20 | TCP 32 | TLS ~91 | FCS 4]            ~161 B
```

(TCP is 32 bytes here, not 20, because Linux adds the 12-byte timestamp
option to every segment by default.)

## Demultiplexing: How the Receiver Unwraps

Each header contains a field that says **who to hand the payload to next**.
That's how the receiver knows which part of the stack gets the rest:

| Header | Field | Example value | Hands payload to |
|---|---|---|---|
| Ethernet | EtherType | `0x0800` | IPv4 (`0x86DD` = IPv6, `0x0806` = ARP) |
| IP | Protocol | `6` | TCP (`17` = UDP, `1` = ICMP) |
| TCP | Destination port | `443` | The socket listening on 443 — nginx |
| TLS | Content type | `23` (application data) | Decrypt, then give to the HTTP parser |
| HTTP | `Host` header, path | `api.example.com`, `/health` | The right virtual host and route |

This handing-off at each layer is called **demultiplexing**: one network
card, one IP, many programs — and the headers sort it out.

## Header Overhead

| Header | Size |
|---|---|
| Ethernet header + FCS | 14 + 4 bytes (+ 4 with a VLAN tag) |
| IPv4 | 20 bytes (up to 60 with options — rare) |
| IPv6 | 40 bytes (fixed) |
| TCP | 20 bytes minimum; usually 32 with timestamps; up to 60 |
| UDP | 8 bytes |
| TLS record | 5 bytes + 16-byte tag (AES-GCM / ChaCha20) |

For a full-size packet (1,500 bytes) the overhead is under 5%. For tiny
messages — chat events, metrics, a `PING` to Redis — headers can be
**larger than the data**. That's one reason batching small writes is
cheaper than sending them one at a time.

## Seeing the Layers in a Capture

`tcpdump -e` prints the link layer too. One line, one frame:

```
$ sudo tcpdump -e -n -i wlp2s0 -c 1 'tcp port 443'
14:02:11.481203 3c:22:fb:9a:41:7e > a4:91:b1:0c:22:01, ethertype IPv4 (0x0800),
  length 157: 192.168.1.23.51514 > 203.0.113.10.443: Flags [P.], seq 1:92,
  ack 1, win 502, length 91
```

Read it left to right as the stack, bottom up:

| Part | Layer |
|---|---|
| `3c:22:…:7e > a4:91:…:01, ethertype IPv4` | Link: laptop MAC → router MAC |
| `length 157` | Whole frame as captured — the 161 bytes above minus the 4-byte FCS |
| `192.168.1.23.51514 > 203.0.113.10.443` | Internet + transport: IPs and ports |
| `Flags [P.], seq, ack, win` | Transport: TCP push + ACK, sequence numbers, window |
| `length 91` | Transport payload: the TLS record (encrypted HTTP) |

Part 11 teaches `tcpdump` properly.

---

## Common Mistakes

| Mistake | Why it's wrong | Instead |
|---|---|---|
| Saying "layer 3" and meaning TCP/IP's transport | Everyone else means OSI's network layer | Use OSI numbers when talking |
| Trying to tune TCP retransmission from Node code | TCP lives in the kernel | Use `sysctl` and socket options |
| Expecting TLS errors in the kernel or a firewall log | TLS runs in user space | Look in app, nginx or client logs |
| Ignoring header overhead for tiny messages | 60+ bytes of headers per send | Batch small writes where possible |
| Thinking the HTTP `Host` header picks the server machine | DNS + IP picked the machine; `Host` picks the site on it | Debug DNS/IP and virtual hosts separately |

---

## Questions to Test Yourself

1. Name the four TCP/IP layers and the OSI layers each one covers.
2. Which layers live in the kernel and which in user space? Where does TLS
   live, and why does that matter for debugging?
3. List the field in each header that tells the receiver where to hand the
   payload next, from Ethernet up to HTTP.
4. Add up the headers for a 1-byte payload over TCP/IPv4/Ethernet with
   timestamps. What is the overhead percentage?
5. In the `tcpdump -e` line above, which addresses would change at the next
   router, and which would stay the same?
6. Why did TCP/IP beat the OSI protocol suite?

---

## Related

- [02-the-osi-model-part-1.md](./02-the-osi-model-part-1.md) and
  [part 2](./02-the-osi-model-part-2.md) — the seven-layer vocabulary.
- [../01-basics-and-terminology/03-packets-frames-and-encapsulation.md](../01-basics-and-terminology/03-packets-frames-and-encapsulation.md)
  — the first look at headers and MTU.
- [../05-transport-tcp-and-udp/01-ports-and-sockets.md](../05-transport-tcp-and-udp/01-ports-and-sockets.md)
  — the socket API, the line between your app and the kernel.
- [../11-troubleshooting/02-tcpdump-and-wireshark-part-1.md](../11-troubleshooting/02-tcpdump-and-wireshark-part-1.md)
  — capturing and reading these headers yourself.
