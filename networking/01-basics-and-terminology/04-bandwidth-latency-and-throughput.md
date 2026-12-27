# Bandwidth, Latency and Throughput

Your API answers in 15 ms on the server. A customer in Singapore says the
dashboard takes 4 seconds to load. Your server is in Frankfurt. Upgrading the
server's network to 10 Gbit/s changes nothing. Moving the 20 API calls the page
makes **in sequence** into one call makes it fast.

The customer had plenty of **bandwidth**. Their problem was **latency** —
and no amount of bandwidth fixes latency. This file gives you the words and
the arithmetic to tell the two apart.

> **📌 In one line:** bandwidth is how wide the pipe is, latency is how long
> the pipe is; for the small requests most APIs make, the number of round trips
> times the latency decides the speed, not the bandwidth.

## Table of Contents

1. [Bits, Bytes and Units](#bits-bytes-and-units)
2. [Bandwidth vs Throughput](#bandwidth-vs-throughput)
3. [Latency and Where It Comes From](#latency-and-where-it-comes-from)
4. [Round-Trip Time (RTT)](#round-trip-time-rtt)
5. [Jitter and Packet Loss](#jitter-and-packet-loss)
6. [Why Round Trips Dominate](#why-round-trips-dominate)
7. [Bandwidth-Delay Product](#bandwidth-delay-product)
8. [Numbers Worth Remembering](#numbers-worth-remembering)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## Bits, Bytes and Units

Network speeds are measured in **bits** per second; file sizes in **bytes**.
One byte = 8 bits, so divide link speeds by 8:

| Link speed | In bytes | A 100 MB file takes at least |
|---|---|---|
| 10 Mbit/s | 1.25 MB/s | 80 s |
| 100 Mbit/s | 12.5 MB/s | 8 s |
| 1 Gbit/s | 125 MB/s | 0.8 s |

Lowercase **b** = bits, uppercase **B** = bytes: `Mbps` vs `MB/s`. ISPs
advertise bits because the number is 8× bigger.

## Bandwidth vs Throughput

| Term | Meaning | Analogy |
|---|---|---|
| **Bandwidth** | The maximum rate a link *can* carry | Number of lanes on a motorway |
| **Throughput** | The rate you *actually* get, end to end | Cars per minute actually arriving |
| **Goodput** | Throughput of useful app data, minus headers and resends | Passengers arriving, not cars |

Throughput is always below bandwidth, and is limited by the **slowest link on
the whole path** (the **bottleneck**) — often the customer's Wi-Fi, not your
data centre. It also drops with packet loss, TCP's window limits (below), a
busy server, and other users sharing the same links.

## Latency and Where It Comes From

**Latency** is how long one bit takes to get from sender to receiver. It has
four parts, added at every hop:

| Component | What it is | Typical size |
|---|---|---|
| **Propagation** | Signal travelling the distance. Light in fibre covers about **200 km per ms** | 5 ms per 1,000 km — the floor you cannot beat |
| **Transmission** | Pushing all the bits of a packet onto the wire | 1,500 bytes at 1 Gbit/s = 0.012 ms; at 10 Mbit/s = 1.2 ms |
| **Queuing** | Waiting in a router's buffer behind other packets | 0 ms when quiet, 100+ ms on a congested link |
| **Processing** | A router reading headers and choosing the next hop | Microseconds |

On long paths, **propagation** dominates and is set by physics. On congested
paths, **queuing** dominates — and it varies, which is where jitter comes from.

Singapore to Frankfurt is about 10,000 km in a straight line. One way that is
at least 50 ms; real cables don't run straight, so expect 80 ms or more.

## Round-Trip Time (RTT)

**RTT** is the time for a message to go there **and** for the reply to come
back. Almost every protocol waits for replies, so RTT — not one-way latency —
is what you measure and budget with. `ping` measures it:

```
$ ping -c 4 203.0.113.10
64 bytes from 203.0.113.10: icmp_seq=1 ttl=52 time=161 ms
64 bytes from 203.0.113.10: icmp_seq=2 ttl=52 time=158 ms
64 bytes from 203.0.113.10: icmp_seq=3 ttl=52 time=203 ms
64 bytes from 203.0.113.10: icmp_seq=4 ttl=52 time=159 ms

--- 203.0.113.10 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 158.1/170.2/203.4/18.9 ms
```

`min` is closest to the physical floor; the gap between `min` and `max` is
queuing. `mdev` (mean deviation) is a rough jitter figure.

## Jitter and Packet Loss

- **Jitter** is variation in latency between packets. It barely matters for an
  API call; it ruins voice and video, which play audio at a steady rate and
  must buffer to hide it.
- **Packet loss** is the share of packets that never arrive — dropped by a full
  router queue, bad Wi-Fi or a faulty cable. TCP resends lost data, but each
  loss costs at least one extra RTT and makes TCP slow down on purpose (Part
  5). Even 1% loss can cut TCP throughput by more than half on long paths.

## Why Round Trips Dominate

A fresh HTTPS request has to wait for several round trips before the first
byte of the response arrives:

```
DNS lookup            1 RTT (to your resolver; more on a cache miss)
TCP handshake         1 RTT
TLS 1.3 handshake     1 RTT
HTTP request/response 1 RTT  + server time
                    ─────────
                    ≈ 3 RTT to the server + DNS
```

| RTT | 3 round trips + 15 ms server time |
|---|---|
| 5 ms (same region) | 30 ms |
| 160 ms (Singapore → Frankfurt) | 495 ms |

Now the opening example: a page that makes 20 API calls **one after
another**, each needing at least 1 RTT on a reused connection, spends
20 × 160 ms = 3.2 s just waiting for light to travel. The fixes all reduce
**round trips** or **distance**, never bandwidth:

- Reuse connections (keep-alive, HTTP/2) so you pay TCP + TLS once.
- Batch or parallelise requests instead of chaining them.
- Move content or compute closer to users (CDN, edge, a second region).
- Use TLS 1.3 and HTTP/3, which need fewer handshake round trips (Part 7).

## Bandwidth-Delay Product

How much data can be "in flight" on the wire at once?

```
BDP = bandwidth × RTT
    = 100 Mbit/s × 0.160 s = 16 Mbit ≈ 2 MB
```

To keep a 100 Mbit/s path to Singapore full, the sender must have about 2 MB
sent but not yet acknowledged. If TCP's window only allows 64 KB in flight,
throughput is capped at 64 KB per RTT:

```
64 KB / 0.160 s ≈ 400 KB/s ≈ 3.2 Mbit/s   — on a 100 Mbit/s link
```

That is why big transfers over long distances are slow even on fast links,
and why TCP window scaling and buffer tuning exist (Parts 5 and 12).

## Numbers Worth Remembering

| Thing | Rough time |
|---|---|
| Read from RAM | 0.0001 ms (100 ns) |
| Round trip inside one data centre | 0.5 ms |
| Round trip to Redis on the same VPC | 0.3–1 ms |
| Round trip within one country | 10–30 ms |
| Round trip Europe ↔ US East | 80–100 ms |
| Round trip Europe ↔ Southeast Asia | 150–200 ms |
| Mobile 4G first hop alone | 20–50 ms |

Rule of thumb: **one cross-continent round trip costs as much as thousands of
database queries on the same VPC.** Design to minimise round trips first.

---

## Common Mistakes

| Mistake | Why it's wrong | Instead |
|---|---|---|
| Buying bandwidth to fix a slow API | Small requests are bound by RTT, not width | Count round trips; reuse connections; batch |
| Mixing up Mbps and MB/s | Off by a factor of 8 | Divide bits per second by 8 |
| Quoting one-way latency in budgets | Almost every exchange waits for a reply | Budget in RTTs |
| Trusting one `ping` | Latency varies with queuing | Look at min/avg/max over many samples (`mtr`, Part 11) |
| Making API calls in a loop on the client | Each call adds a full RTT | One batch endpoint, or parallel requests |

---

## Questions to Test Yourself

1. Your ISP sells "200 Mbps". What is the best-case download speed in MB/s?
2. Name the four components of latency. Which one can you never reduce for a
   fixed distance, and roughly how big is it per 1,000 km?
3. Why does upgrading a server to 10 Gbit/s not help a user with 160 ms RTT
   who loads a page making 20 sequential API calls?
4. List the round trips a fresh HTTPS request needs before the first response
   byte. Which ones disappear on a reused connection?
5. Compute the bandwidth-delay product for 1 Gbit/s at 80 ms RTT. What happens
   to throughput if TCP can only keep 256 KB in flight?
6. A `ping` shows `min 20 ms, max 300 ms`. What is most likely causing the
   difference?

---

## Related

- [03-packets-frames-and-encapsulation.md](./03-packets-frames-and-encapsulation.md)
  — the pieces whose travel time this file measures.
- [../05-transport-tcp-and-udp/03-tcp-reliability-and-congestion-part-1.md](../05-transport-tcp-and-udp/03-tcp-reliability-and-congestion-part-1.md)
  — windows, retransmission and how loss slows TCP down.
- [../08-end-to-end-request/01-what-happens-when-you-open-a-url-part-1.md](../08-end-to-end-request/01-what-happens-when-you-open-a-url-part-1.md)
  — every round trip of a real page load, with timings.
- [Timing a Request with `-w`](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-3.md#timing-a-request-with--w)
  — measure DNS, connect, TLS and first-byte time with `curl`.
- [CDN & Edge Caching](../../system-design/scale-patterns/cdn-and-edge-caching.md)
  — cutting distance instead of adding bandwidth.
