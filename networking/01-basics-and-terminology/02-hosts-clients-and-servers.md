# Hosts, Clients and Servers

Your laptop runs `npm run dev` on port 3000 and your phone, on the same Wi-Fi,
opens the site. Right now your laptop is a **server** to your phone. A second
later it fetches a package from `registry.npmjs.org`, and now it is a
**client**. Same machine, two roles, at the same time.

This file pins down the actors on a network, and the four kinds of address
every conversation uses. Everything in the rest of the track builds on these.

> **📌 In one line:** a host is any device with a network address; "client"
> and "server" are roles in one conversation, not kinds of machine — the
> client starts the conversation, the server waits for it.

## Table of Contents

1. [Host](#host)
2. [Client](#client)
3. [Server](#server)
4. [The Client-Server Model](#the-client-server-model)
5. [Peer-to-Peer](#peer-to-peer)
6. [The Four Addresses](#the-four-addresses)
7. [Seeing Them on Your Machine](#seeing-them-on-your-machine)
8. [Interfaces: One Host, Several Addresses](#interfaces-one-host-several-addresses)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## Host

A **host** is any device on a network that can send or receive data: a laptop,
phone, server, printer, smart TV, a container, a virtual machine.

- To be reachable, a host needs an address — an **IP address** — that is unique
  on the network it lives on.
- Routers and switches move other hosts' traffic. They are usually called
  **network devices** or **nodes**, not hosts (Part 3).

## Client

A **client** is the side that **starts** a conversation. Your browser asking
for a page, your Node app calling Stripe, `curl`, `psql` connecting to
Postgres — all clients in that exchange.

- A client picks a random temporary port for itself (an **ephemeral port**,
  Part 5); nobody needs to know it in advance.
- Clients usually sit behind NAT or firewalls and cannot be reached from the
  outside. They don't need to be — they only open connections outward.

## Server

A **server** is the side that **listens** on a known address and port and
**responds**.

- "Server" means the program and its role, not special hardware. A $5 VPS
  running nginx is a web server; your laptop running Vite is a dev server.
- One machine can run many servers at once, told apart by **port**: nginx on
  443, your API on 3000, Postgres on 5432, Redis on 6379.
- A server must be **reachable**: a known IP (or a DNS name that points to
  it), a port that is listening, and no firewall dropping the traffic. Most
  "can't connect" problems are one of those three
  ([the troubleshooting ladder](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-2.md#the-troubleshooting-ladder)).

## The Client-Server Model

```
 CLIENT                                    SERVER
┌──────────┐   1. Request  GET /health   ┌──────────┐
│ browser  │ ──────────────────────────▶ │ saas-api │  listening on
│ (random  │                             │ :3000    │  a known port
│  port)   │ ◀────────────────────────── │          │
└──────────┘   2. Response {"ok":true}   └──────────┘
```

Request/response is the shape of HTTP, database protocols, DNS, SSH and most
of what a backend does. Note that it is **one-directional in who starts**: the
server cannot open a conversation with a browser that hasn't connected first.
That is why "push to the browser" needs WebSockets or SSE (Part 7), where the
client opens a long-lived connection and the server writes to it later.

Servers are often clients too: `saas-api` is a server to browsers and a client
of Postgres, Redis and Stripe.

## Peer-to-Peer

In **peer-to-peer (P2P)** every host is both client and server to the others.
BitTorrent, WebRTC video calls and some blockchain networks work this way.

| | Client-server | Peer-to-peer |
|---|---|---|
| Who listens | Only the server | Every peer |
| Reachability | Server needs a public address | Peers behind NAT need tricks (STUN/TURN, hole punching) |
| Control | Central — easy to secure and update | Spread out — harder to control, no single point of failure |
| Typical backend use | Almost everything | Video calls, file sharing |

As a backend developer you will build client-server almost always; P2P shows
up when you add video calls and meet NAT traversal (Part 4).

## The Four Addresses

A single request carries four kinds of identifier, each for a different
layer. This table is the most useful one in the whole track:

| Address | Example | Identifies | Scope | Changes along the path? |
|---|---|---|---|---|
| **MAC address** | `3c:22:fb:9a:41:7e` | A network card | One link (one hop) | **Yes**, at every router |
| **IP address** | `203.0.113.10` | A host (an interface) | Whole internet or a private network | No* — same from source to destination |
| **Port** | `443` | A program on that host | One host | No* |
| **Hostname** | `api.example.com` | A name for humans | Global (DNS) | Not sent in packets at all — turned into an IP first |

\* NAT (Part 4) and load balancers (Part 9) deliberately rewrite IPs and ports.

Think of a letter to an office worker: the **hostname** is "Acme Ltd", which
you look up to get the street **IP address**; the **port** is the room number
inside the building; the **MAC address** is the label on the delivery van for
the current leg only.

## Seeing Them on Your Machine

```
$ hostname
dev-laptop

$ ip -brief address
lo        UNKNOWN   127.0.0.1/8 ::1/128
wlp2s0    UP        192.168.1.23/24 fe80::3e22:fbff:fe9a:417e/64

$ ip -brief link
lo        UNKNOWN   00:00:00:00:00:00
wlp2s0    UP        3c:22:fb:9a:41:7e

$ getent hosts api.example.com
203.0.113.10    api.example.com
```

- `wlp2s0` is the Wi-Fi interface: private IP `192.168.1.23`, MAC
  `3c:22:fb:9a:41:7e`.
- `lo` is the **loopback** interface — `127.0.0.1` always means "this
  machine".
- `getent hosts` asks the system resolver to turn a name into an IP, the same
  way your apps do (Part 6).

> **💡 macOS:** use `ifconfig` (or `ipconfig getifaddr en0`) instead of `ip`.

## Interfaces: One Host, Several Addresses

An IP address belongs to an **interface**, not to a machine. A typical cloud
server has at least:

| Interface | Address | Reachable from |
|---|---|---|
| `lo` | `127.0.0.1` | Only the server itself |
| `eth0` | `10.0.1.15` (private) | Other machines in the VPC |
| — (NAT) | `203.0.113.10` (public) | The internet; the cloud maps it to `10.0.1.15` |
| `docker0` | `172.17.0.1` | Containers on that host |

This is why "which address does the server listen on?" matters so much. A
process bound to `127.0.0.1:3000` is invisible to the rest of the world; one
bound to `0.0.0.0:3000` listens on every interface. The Linux track covers
this in [`localhost` vs `0.0.0.0` vs a Public IP](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-1.md#localhost-vs-0000-vs-a-public-ip).

---

## Common Mistakes

| Mistake | Why it's wrong | Instead |
|---|---|---|
| "My laptop is a client, so it can't be a server" | Roles belong to conversations, not machines | Ask who *starts* this connection |
| Expecting the server to call the browser | Servers can only answer connections clients opened | Use WebSockets/SSE, or polling |
| Thinking the hostname travels in the IP packet | DNS turns it into an IP first; packets only carry IPs | Debug DNS separately from connectivity (`dig` vs `nc`) |
| Assuming a host has one IP address | Addresses belong to interfaces; servers have several | Check `ip -brief address` and which one the app binds to |
| Thinking the MAC address identifies you on the internet | It never leaves your local link | Your public IP (often your router's) is what servers see |

---

## Questions to Test Yourself

1. Your API server calls Postgres. In that conversation, which side is the
   client? Which side listens, and on what port?
2. Why can't a web server send a message to a browser that has not
   connected to it? Name two ways real apps work around that.
3. Fill in from memory: the four addresses, what each identifies, and which
   one changes at every hop.
4. You run `ip -brief address` on a cloud VM and see only `10.0.1.15`, yet the
   server is reachable at `203.0.113.10`. How?
5. Your app listens on `127.0.0.1:3000`. Can your phone on the same Wi-Fi
   reach it? Why or why not?
6. Where would a P2P video call struggle that a client-server API would not?

---

## Related

- [01-what-a-network-is.md](./01-what-a-network-is.md) — networks, the
  internet, and packet switching.
- [03-packets-frames-and-encapsulation.md](./03-packets-frames-and-encapsulation.md)
  — how these addresses are written into headers.
- [../03-link-layer-and-devices/01-ethernet-and-mac-addresses.md](../03-link-layer-and-devices/01-ethernet-and-mac-addresses.md)
  — MAC addresses in depth.
- [../05-transport-tcp-and-udp/01-ports-and-sockets.md](../05-transport-tcp-and-udp/01-ports-and-sockets.md)
  — ports, ephemeral ports and sockets.
- [../06-dns/01-how-dns-resolution-works-part-1.md](../06-dns/01-how-dns-resolution-works-part-1.md)
  — how a hostname becomes an IP.
