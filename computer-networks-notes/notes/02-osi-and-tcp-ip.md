# 1.2 OSI Model and TCP/IP Model

**Summary:** Networking is complex, so it is split into layers. Each layer does one job and talks only to the layer above and below it. Two models describe this: **OSI** (7 layers, theoretical reference) and **TCP/IP** (4 layers, what the Internet really uses).

## Why layers? The courier analogy

Sending a gift abroad: you pack it, label it, hand it to a courier, who sorts it, flies it, and a local rider delivers it. Nobody does everything. If one step changes (a new airline), the other steps are unaffected. Layers work the same way.

## The OSI model (7 layers)

Memory trick, top to bottom: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing
Bottom to top: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

| # | Layer | Job | Data unit | Examples | Analogy |
|---|-------|-----|-----------|----------|---------|
| 7 | **Application** | Interface between user apps and the network | Data | HTTP, FTP, SMTP, DNS | You writing the letter |
| 6 | **Presentation** | Translation, encryption, compression | Data | TLS/SSL, JPEG, ASCII | Translating the letter into a common language, sealing it |
| 5 | **Session** | Starts, manages, and ends conversations | Data | NetBIOS, RPC | A phone call: dial, talk, hang up |
| 4 | **Transport** | End-to-end delivery, splitting data, reliability | Segment | TCP, UDP | Courier company ensuring all pages arrive in order |
| 3 | **Network** | Logical addressing and routing between networks | Packet | IP, ICMP, routers | Choosing the route using the address |
| 2 | **Data Link** | Node-to-node delivery on the same network, MAC addressing, error detection | Frame | Ethernet, Wi-Fi, switches | The local delivery rider on one street |
| 1 | **Physical** | Raw bits over the medium | Bits | Cables, fibre, radio, hubs | The road itself |

### Encapsulation and decapsulation

Sending: data goes **down** the layers, and each layer adds its own header (like putting an envelope inside a bigger envelope, inside a box).
Receiving: data goes **up**, and each layer removes its header (decapsulation).

```
Sender                         Receiver
7 Application  ------------->  7 Application
6 Presentation ------------->  6 Presentation
5 Session      ------------->  5 Session
4 Transport    ------------->  4 Transport
3 Network      ------------->  3 Network
2 Data Link    ------------->  2 Data Link
1 Physical  ===== cable/air ===  1 Physical
```

### TCP vs UDP (Transport layer)

| | TCP | UDP |
|---|-----|-----|
| Connection | Connection-oriented (handshake) | Connectionless |
| Reliability | Guarantees delivery and order | No guarantee |
| Speed | Slower | Faster |
| Analogy | Registered mail with signature | Dropping a postcard in the box |
| Used for | Web, email, file transfer | Video calls, gaming, streaming |

## The TCP/IP model (4 layers)

| TCP/IP layer | Matches OSI layers | Examples |
|--------------|--------------------|----------|
| Application | 7, 6, 5 | HTTP, HTTPS, DNS, FTP, SMTP |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IP, ICMP, ARP |
| Network Access (Link) | 2, 1 | Ethernet, Wi-Fi |

## OSI vs TCP/IP

| OSI | TCP/IP |
|-----|--------|
| 7 layers | 4 layers |
| Theoretical, a teaching and reference model | Practical, the model the Internet runs on |
| Developed by ISO | Developed by the US Department of Defense |
| Session and Presentation are separate layers | Merged into the Application layer |

## Status

Covered briefly: overview of the 7 layers and the two models. Deeper study of each layer comes next.

## Quick review questions

1. List the 7 OSI layers from bottom to top.
2. At which layer do routers work? Switches? Cables?
3. What is encapsulation?
4. Why would a video call prefer UDP over TCP?
5. Map the 4 TCP/IP layers to the OSI layers.
