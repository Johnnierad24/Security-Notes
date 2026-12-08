# Computer Networks: TCP vs UDP and IP Addressing Basics

**Week:** 4
**Topic:** Computer networks, Part 1
**Date:** December 2026

## Why this matters

Every attack and every defense happens on top of networks. Understanding how devices are addressed and how data travels is the foundation for everything from scanning to firewalls to log analysis later in the plan.

## TCP vs UDP

| | TCP | UDP |
|---|---|---|
| Style | Reliable, connection-based (like a phone call) | Fast, no guarantee (like shouting across a field) |
| Used for | Web, email, file transfer, SSH | DNS, video calls, streaming, gaming |
| Setup | Three-way handshake: SYN, SYN-ACK, ACK | None |

**Core idea:** TCP checks that data actually arrived and resends anything lost, which makes it slower but reliable. UDP just sends data without checking, which makes it fast but occasionally lossy — acceptable for things like video calls where a missing fraction of a second doesn't matter much.

## IP addresses: the building-and-apartment analogy

An IP address identifies a device on a network. Think of a large estate with many apartment buildings: part of the address says "which building" (the network), and part says "which specific apartment" (the device). Where exactly that line falls between "building" and "apartment" is what subnetting is about.

**Private IP ranges** (not routable on the public internet): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
**Loopback:** `127.0.0.1` always means "this same machine talking to itself."

## IP addresses are binary underneath

An IPv4 address like `192.168.1.10` is written as 4 decimal numbers (octets), but each octet is really an 8-bit binary number. Each of the 8 bit positions has a fixed value, same logic as `chmod`'s r=4/w=2/x=1, just with more positions:

```
128  64  32  16  8  4  2  1
```

Because there are 8 positions, each capable of being on or off, the maximum any single octet can reach is `128+64+32+16+8+4+2+1 = 255` — this is why no IP octet is ever written above 255.

## Status

Covered the concepts above solidly. The hands-on binary-conversion mechanics (converting decimal to binary bit by bit) and the full subnetting worked example (`192.168.1.0/24` — network address, broadcast address, usable host range) are still in progress. Planning to revisit this specific part with a clearer mind before moving on to ports and protocols.

## Next step

Return to binary conversion practice and the `/24` subnetting worked example, then continue into common ports and protocols.
