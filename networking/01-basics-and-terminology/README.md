# Part 1 — Basics and Terminology

The vocabulary networking is built on. Every later part — layers, IP, TCP,
DNS, load balancers, VPCs — puts more precise rules around the same actors
(hosts, clients, servers), the same pieces of data (frames, packets, segments)
and the same two measures of speed (bandwidth and latency).

If a word in a later file feels vague, the definition is probably here.

> **📌 The whole part in one line:** hosts exchange data cut into small,
> addressed, wrapped pieces; how fast that feels depends far more on round
> trips and distance than on bandwidth.

## Files

1. [What a Network Is](01-what-a-network-is.md) — LAN vs WAN, the internet as
   a network of networks, ISPs, transit and peering, circuit vs packet
   switching, topologies, and who writes the protocols.
2. [Hosts, Clients and Servers](02-hosts-clients-and-servers.md) — roles vs
   machines, client-server vs peer-to-peer, the four addresses (MAC, IP, port,
   hostname), and reading them with `ip -brief address`.
3. [Packets, Frames and Encapsulation](03-packets-frames-and-encapsulation.md)
   — headers and payload, packet vs frame vs segment, what changes at every
   hop, and MTU vs MSS.
4. [Bandwidth, Latency and Throughput](04-bandwidth-latency-and-throughput.md)
   — bits vs bytes, the four parts of latency, RTT, jitter and loss, why round
   trips dominate, and the bandwidth-delay product.

## Read in this order

1 → 4. File 2's "four addresses" table and file 3's "what changes at every
hop" diagram are the two ideas the rest of the track leans on hardest — make
sure you can redraw both from memory. File 4 is the one you will use most in
performance work.

## What you should be able to do after this part

- Explain why the internet has no single owner and what transit and peering
  mean.
- Say which side is the client and which the server in any connection your
  backend makes.
- Name the four addresses in a request, what each identifies, and which one
  changes at every hop.
- Draw a frame containing a packet containing a TCP segment, and say which
  device reads which header.
- Explain why a 2 MB response becomes about 1,400 packets.
- Estimate how long a fresh HTTPS request takes from its RTT, and say why
  bandwidth upgrades do not fix it.

## Where this connects

- **Same ideas from the HTTP side:**
  [How the Web Works](../../backend-fundamentals/01-http-foundations/01-how-the-web-works-part-1.md).
- **Commands on a real server:**
  [Networking, Ports and Firewalls — Part 1](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-1.md).

## Next

Part 2 — [Network Models](../02-network-models/) turns the wrapping you saw
in file 3 into the full layered model: OSI and TCP/IP.
