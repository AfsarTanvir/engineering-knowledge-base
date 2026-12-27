# What a Network Is

You open `https://api.example.com/health` on your laptop and get `{"ok":true}`
back in 80 ms. Between your keyboard and that server there are at least a Wi-Fi
link, a home router, your ISP, a few other companies' networks, a cloud
provider's data centre and a load balancer. None of them know what "health" or
JSON means. Each one only knows how to move data one step closer.

This file gives you the big picture: what a network is, how small networks
join into the internet, and the one design idea — **packet switching** — that
makes the whole thing work.

> **📌 In one line:** a network is devices that agree on rules for sending data
> to each other; the internet is thousands of independent networks that agree
> on the same rules for passing data between them.

## Table of Contents

1. [The Smallest Possible Network](#the-smallest-possible-network)
2. [LAN, WAN and the Rest](#lan-wan-and-the-rest)
3. [The Internet: A Network of Networks](#the-internet-a-network-of-networks)
4. [Who Owns the Pieces: ISPs and Tiers](#who-owns-the-pieces-isps-and-tiers)
5. [Circuit Switching vs Packet Switching](#circuit-switching-vs-packet-switching)
6. [Topologies, Briefly](#topologies-briefly)
7. [Protocols and Who Writes Them](#protocols-and-who-writes-them)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## The Smallest Possible Network

Two laptops connected by one Ethernet cable are a network. To actually talk,
they need three things:

| Need | What provides it |
|---|---|
| A physical path for the signal | Copper cable, fibre, or radio (Wi-Fi) |
| A way to name each other | Addresses — MAC addresses on the local link, IP addresses beyond it |
| Agreed rules for the conversation | **Protocols** — Ethernet, IP, TCP, HTTP, … |

Everything else in this track is detail on top of those three: better paths,
more addresses, more rules.

## LAN, WAN and the Rest

Networks are named by how much ground they cover and who runs them.

| Name | Covers | Example | Who runs it |
|---|---|---|---|
| **PAN** (personal) | A few metres | Phone ↔ Bluetooth earbuds | You |
| **LAN** (local) | A home, office, one data-centre rack | Laptop, phone and TV on your Wi-Fi | You or your company |
| **MAN** (metropolitan) | A city | A university's campus links | A city or ISP |
| **WAN** (wide) | Countries, continents | A company linking its Dhaka and Berlin offices | Carriers and ISPs |

In daily backend work only two matter: **LAN** — "the same local network",
where devices reach each other directly — and everything else, where data
must pass through at least one **router**. That line is the most important
boundary in networking, and Part 3 and Part 4 are built around it.

> **💡 Tip:** a cloud **VPC** (Part 10) is a LAN-like private network that
> the provider builds for you in software. The same LAN vs routed rules apply.

## The Internet: A Network of Networks

The internet is not one network. It is around 75,000 independently owned
networks — ISPs, universities, cloud providers, big companies — that agreed to
connect and to forward each other's traffic.

```
  Your home LAN          Your ISP           Transit ISP          Cloud provider
┌──────────────┐     ┌────────────┐      ┌────────────┐      ┌────────────────┐
│ laptop ─┐    │     │            │      │            │      │  load balancer │
│ phone  ─┼─router───┤  ISP router├──────┤  backbone  ├──────┤       │        │
│ TV     ─┘    │     │            │      │  routers   │      │    app-01      │
└──────────────┘     └────────────┘      └────────────┘      └────────────────┘
   one LAN            one network          one network          one network
```

Each box is run by a different organisation with its own equipment and
policies. They only share the protocols — mainly **IP** for addressing and
forwarding, and **BGP** (Part 12) for telling each other which addresses they
can reach. Nobody runs "the internet" as a whole, which is why it survives
any single company going down.

## Who Owns the Pieces: ISPs and Tiers

| Tier | Role | Example |
|---|---|---|
| **Tier 1** | Global backbones that reach the whole internet without paying anyone | Lumen, NTT, Arelion |
| **Tier 2** | Regional/national networks; buy some transit, peer with others | Most national ISPs |
| **Tier 3 / access** | Connect homes and offices — the "last mile" | Your broadband or mobile provider |

Two words you will meet again in Part 12:

- **Transit** — you pay a bigger network to carry your traffic to the whole
  internet.
- **Peering** — two networks swap traffic between their own customers for
  free, often at an **IXP** (Internet Exchange Point), a building where
  hundreds of networks plug into shared switches.

Big content companies (Google, Cloudflare, AWS) peer directly with most ISPs.
That is one reason a request to a big cloud is often just two or three
networks away from you.

## Circuit Switching vs Packet Switching

The old telephone network used **circuit switching**: dialling reserved a
fixed path end to end for the whole call. Nobody else could use that capacity,
even during silence.

The internet uses **packet switching**: data is cut into small pieces
(**packets**), each labelled with the destination address, and every router
forwards each packet on its own, using whatever link looks best right now.

| | Circuit switching | Packet switching |
|---|---|---|
| Path | Reserved before data flows | Chosen per packet, hop by hop |
| Capacity | Wasted while idle | Shared by everyone, all the time |
| If a link breaks | Call drops | Packets go around it |
| Delay | Constant | Varies with load (**queuing**) |
| Delivery | Guaranteed while the circuit lasts | Best effort — packets can be lost, duplicated or reordered |

That last row is the price of packet switching, and it explains why **TCP**
exists (Part 5): IP gives **best-effort delivery only**, so something above it
must notice lost packets, resend them and put them back in order.

## Topologies, Briefly

**Topology** is the shape of the connections. You will see the words in
exams and old diagrams more than in daily work:

| Topology | Shape | Where you see it |
|---|---|---|
| **Star** | Every device connects to one central box | Every home and office LAN (the switch or Wi-Fi router is the centre) |
| **Mesh** | Many redundant links between nodes | Internet backbones, data-centre fabrics |
| **Bus** / **Ring** | One shared cable / a loop | Historic Ethernet and Token Ring — mostly gone |
| **Spine–leaf** | Every rack switch ("leaf") links to every core switch ("spine") | Modern data centres and clouds |

The practical lesson: a star has a single point of failure in the middle (your
router reboots, everything drops); a mesh trades cost for paths that survive
failures.

## Protocols and Who Writes Them

A **protocol** is a written agreement: message formats, what each side must
do, and what happens on errors. Different groups own different layers:

| Body | Writes | Example documents |
|---|---|---|
| **IEEE** | Physical and link layer | 802.3 (Ethernet), 802.11 (Wi-Fi) |
| **IETF** | Internet protocols, as **RFCs** | RFC 791 (IPv4), RFC 9293 (TCP), RFC 9110 (HTTP semantics) |
| **W3C / WHATWG** | Browser-side web standards | HTML, Fetch, WebSocket API |
| **IANA** | Registries of numbers | Port numbers, root DNS zone, IP address blocks |

> **💡 Tip:** when a blog post and an RFC disagree, the RFC wins. Search
> "RFC" plus the protocol name — most are readable once you know the
> vocabulary from this track.

---

## Common Mistakes

| Mistake | Why it's wrong | Instead |
|---|---|---|
| Thinking "the internet" is one system someone operates | It is thousands of independent networks that only share protocols | Ask *which* network a problem is in — yours, your ISP's, the cloud's |
| Assuming packets arrive in order and always arrive | IP is best-effort: loss, duplicates and reordering are normal | Let TCP (or your app on UDP) handle reliability |
| Treating "Wi-Fi" and "the internet" as the same thing | Wi-Fi is only the first hop to your router | "Connected to Wi-Fi, no internet" means the problem is past the router |
| Thinking a VPC is magic | It is a software LAN with routers and firewalls | Apply the same LAN vs routed rules (Part 10) |

---

## Questions to Test Yourself

1. Name the three things two devices need before they can exchange data.
2. What is the practical difference between "on the same LAN" and "on a
   different network" for two machines that want to talk?
3. Why is the internet called a "network of networks"? Who runs it as a whole?
4. What is the difference between transit and peering?
5. Give two advantages of packet switching over circuit switching, and the
   one big disadvantage. Which protocol fixes that disadvantage?
6. Your phone shows full Wi-Fi bars but no website loads. Which part of the
   path from this file is *not* the problem?
7. Who publishes the TCP specification, and in what kind of document?

---

## Related

- [02-hosts-clients-and-servers.md](./02-hosts-clients-and-servers.md) — the
  actors on a network and the addresses they use.
- [03-packets-frames-and-encapsulation.md](./03-packets-frames-and-encapsulation.md)
  — what a packet actually looks like.
- [../04-ip-addressing-and-routing/03-routing-part-1.md](../04-ip-addressing-and-routing/03-routing-part-1.md)
  — how routers pick the next hop.
- [../12-advanced-topics/01-internet-routing-and-bgp.md](../12-advanced-topics/01-internet-routing-and-bgp.md)
  — how independent networks tell each other what they can reach.
- [How the Web Works](../../backend-fundamentals/01-http-foundations/01-how-the-web-works-part-1.md)
  — the same journey from the HTTP side.
