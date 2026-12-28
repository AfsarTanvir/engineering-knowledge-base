# Part 2 — Network Models

Part 1 showed data being wrapped in headers. This part names the wrappers.
Networking is built in **layers**, and two models describe them: the
seven-layer **OSI model**, which the industry uses as vocabulary ("L4 load
balancer", "layer 2 problem"), and the four-layer **TCP/IP model**, which is
what the internet and the Linux kernel actually run.

Every later part is organised by layer, so this is the map for the rest of
the track.

> **📌 The whole part in one line:** each layer does one job and adds one
> header; the layer number tells you what a device can see — and so what it
> can decide and where to look when it fails.

## Files

1. [Why Networks Use Layers](01-why-networks-use-layers.md) — the problem
   layering solves, service vs peer protocols, IP as the "narrow waist",
   where layering leaks (NAT, MTU, load balancers), and debugging layer by
   layer.
2. [The OSI Model — Part 1](02-the-osi-model-part-1.md) — what OSI is and
   isn't, the seven layers at a glance, then physical, data link, network and
   transport in detail, and hop-by-hop vs end-to-end layers.
3. [The OSI Model — Part 2](02-the-osi-model-part-2.md) — session,
   presentation and application, why they blur, where awkward protocols
   (ARP, TLS, QUIC, BGP) sit, and what "L4 vs L7" means in daily work.
4. [The TCP/IP Model and Encapsulation](03-tcp-ip-model-and-encapsulation.md)
   — the four real layers, kernel vs user space and the socket API, one
   request wrapped byte by byte, demultiplexing, header overhead, and the
   layers in a `tcpdump -e` line.

## Read in this order

1 → 4. If you only have time for one file, read file 4 — the "who implements
each layer" diagram explains why some errors come from the kernel
(`ECONNREFUSED`) and others from your app (TLS errors).

## What you should be able to do after this part

- Explain why the network is layered, and give two places where real devices
  break the layering.
- List the seven OSI layers with each one's unit, addresses and typical
  devices.
- Say which layers a router processes and which only the two end hosts do.
- Explain what an L4 device can and cannot decide compared with an L7 device,
  and pick the right one for path-based routing.
- Map TCP/IP's four layers onto OSI, and say which run in the kernel.
- Name the header field that hands data to the next layer up, from
  EtherType to the HTTP `Host` header.

## Where this connects

- **The headers themselves:**
  [Packets, Frames and Encapsulation](../01-basics-and-terminology/03-packets-frames-and-encapsulation.md).
- **L4 vs L7 load balancing as architecture:**
  [Load Balancing](../../system-design/foundational/load-balancing.md),
  [Reverse Proxy](../../system-design/foundational/reverse-proxy.md).
- **Layer-by-layer checks on a real server:**
  [Networking, Ports and Firewalls — Part 2](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-2.md).

## Next

Part 3 — [Link Layer and Devices](../03-link-layer-and-devices/) starts at
the bottom of the stack: Ethernet, MAC addresses, switches and ARP.
