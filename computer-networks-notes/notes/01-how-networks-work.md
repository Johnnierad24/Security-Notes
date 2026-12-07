# 1.1 How Networks Work

**Summary:** A network is a group of devices connected so they can share data and resources. This note covers the key terms, each with an analogy.

## Core idea: the postal system analogy

Think of a network as a country's postal system.

| Postal world | Network world |
|--------------|---------------|
| Letter | Data / message |
| Envelope | Packet (data wrapped with addressing info) |
| House address | IP address |
| Person's name inside the house | Port number (which app gets the data) |
| Post office / sorting centre | Router |
| Roads and delivery trucks | Cables, Wi-Fi, fibre (transmission media) |
| Postal rules (how to address, stamp) | Protocols |

## Key terms

**Network:** Two or more devices connected to share data or resources (files, printers, internet).

**Node / Host:** Any device on a network: laptop, phone, server, printer.

**Protocol:** An agreed set of rules for communication. Like two people agreeing to speak the same language before talking. Examples: HTTP, TCP, IP, DNS.

**Packet:** Data is split into small chunks. Each chunk carries the sender and receiver address. Like cutting a long letter into pages and mailing each in its own envelope; they are reassembled at the destination.

**IP address:** A unique logical address for a device on a network, like a house number. Example: `192.168.1.10`.

**MAC address:** A fixed hardware address burned into the network card, like a person's national ID number. It identifies the physical device on the local network.

**Port:** A number that identifies a specific application on a device. The IP is the building; the port is the apartment door. Example: web traffic uses port 80 (HTTP) or 443 (HTTPS).

**Router:** Connects different networks and decides the best path for packets. The sorting centre that reads the address and picks the next road.

**Switch:** Connects devices inside one local network and forwards data only to the intended device. Like a receptionist who walks a letter to the right desk instead of shouting it to the whole office.

**Hub (outdated):** Sends data to every connected device. Like shouting a message in a room.

**Bandwidth:** Maximum amount of data that can move per second. The width of a road: wider road, more cars at once.

**Latency:** Delay for data to travel from source to destination. How long one car takes to arrive.

**Throughput:** The data rate actually achieved. Traffic jams can make it lower than the bandwidth.

## Types of networks by size

| Type | Meaning | Example |
|------|---------|---------|
| PAN | Personal Area Network | Phone and Bluetooth earbuds |
| LAN | Local Area Network | Computer lab, home Wi-Fi |
| MAN | Metropolitan Area Network | Network across a town or city |
| WAN | Wide Area Network | The Internet |

## Network topologies (layouts)

- **Bus:** all devices on one shared cable.
- **Star:** all devices connect to a central switch (most common today).
- **Ring:** devices form a loop.
- **Mesh:** devices connect to many others (very reliable).

## Quick review questions

1. What is the difference between an IP address and a MAC address?
2. Why are ports needed if we already have IP addresses?
3. What is the difference between a switch and a router?
4. Explain bandwidth versus latency using the road analogy.
