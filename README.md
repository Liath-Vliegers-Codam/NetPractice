*This project has been created as part of the 42 curriculum by livliege.*

# NetPractice

![score](https://img.shields.io/badge/score-100%2F100-brightgreen)

A set of 10 networking exercises about TCP/IP addressing: configuring IP addresses, subnet masks, routers and routing tables so that small networks can talk to each other and to the internet.

## Description

NetPractice is a training website with 10 levels. Each level shows a small network diagram (computers, switches, routers and sometimes "the internet") with some settings missing or wrong. The goal is to fill in the IP addresses, masks and routes so that every connection shown in the level works. The exercises have to be solved without a calculator, and during the evaluation you solve randomly generated levels live.

This repository contains my solutions for levels 1–7 (`completed_configs/`), exported with the "get my config" button. The levels are generated from your login, so the solutions only work for my version of the exercises. The training website itself belongs to 42 and isn't included.

## The concepts

### IP addresses and subnet masks

An IPv4 address is 32 bits, written as 4 numbers from 0 to 255, for example `192.168.1.10`. The **subnet mask** says which part of the address is the **network** and which part is the **host**:

```
IP address   192.168.1.10     11000000.10101000.00000001.00001010
Mask         255.255.255.0    11111111.11111111.11111111.00000000
             └── network part (24 bits) ──────────┘└─ host ─┘
```

The mask can also be written in **CIDR** notation: `255.255.255.0` = `/24` (24 bits set to 1). Two devices can talk directly only if they are in the **same network**: their addresses are the same in the network part.

### Calculating ranges without a calculator

The size of a subnet is `256 − (last non-255 byte of the mask)`. Subnets always start at a multiple of that size.

| CIDR | Mask | Block size | Usable hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

Example: `192.168.1.70/26` → block size 64, so the subnet is `192.168.1.64`–`192.168.1.127`. The **first** address (`.64`) is the network address and the **last** (`.127`) is the broadcast address. Neither can be given to a device, so the hosts are `.65`–`.126`.

### Reserved addresses

- **Private ranges** (not reachable from the internet): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **Loopback:** `127.0.0.0/8` always means "this machine itself", so it can't be used on a network interface.

### Switches and routers

- A **switch** connects devices in the **same** network. It has no IP address and doesn't change anything: everything connected to it needs addresses in the same subnet.
- A **router** connects **different** networks. Each of its interfaces has an IP address in the network it's connected to, and the subnets on different interfaces must not overlap.

### Routing tables

A route says: "to reach this **destination** network, send the packet to this **next hop**". The next hop has to be an address that is directly reachable (in the same network as one of your own interfaces).

- `default` (or `0.0.0.0/0`) matches every destination and is used when no other route matches, for example "everything goes to the router".
- On a host, the default route usually points to the **gateway** (the router in its network).
- Packets have to be able to come **back** as well: the routers on the way back need a route to the sender's network too.
- The **internet** can only reach public addresses, and only if it has a route back to your network.

## How I solved the levels

1. Look at what has to be able to talk to what (the goals at the top of each level).
2. For each pair of interfaces that are directly connected (or through a switch), make sure they are in the same subnet with the same mask, without using the network or broadcast address.
3. Make sure subnets behind different router interfaces don't overlap.
4. Add routes: hosts get a default route to their router, and routers get routes to networks they are not directly connected to.
5. Use the "check again" button and the logs to see where packets get stuck, then fix the next problem.

## What I learned

- **IPv4 addressing:** binary, masks, CIDR notation, network and broadcast addresses.
- **Subnetting in my head:** finding the range of a subnet quickly with block sizes.
- **How networks are connected:** the difference between a switch and a router, and why each router interface needs its own subnet.
- **Routing:** default routes, gateways, next hops, and that every route needs a way back.
- **Private vs public addresses**, and why private ranges can't be reached from the internet.

## Resources

- [Subnet cheat sheet (Aelius)](https://www.aelius.com/njh/subnet_sheet.html)
- [Practical Networking on YouTube](https://www.youtube.com/@PracticalNetworking): the "Subnetting Mastery" videos
- [IPv4 subnetting explained (Cloudflare)](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
- [RFC 1918: private address ranges](https://datatracker.ietf.org/doc/html/rfc1918)
- [Routing table (Wikipedia)](https://en.wikipedia.org/wiki/Routing_table)
- [CIDR (Wikipedia)](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)

**AI usage:** this README was written with help from Claude (AI) after the project was finished.
