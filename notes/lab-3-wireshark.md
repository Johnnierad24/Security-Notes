# Lab 3, Part 2: Wireshark — DNS, HTTP, and Filters

**Week:** 5 to 6
**Date:** December 2026
**Status:** Lab 3 complete

## Opening Wireshark

Wireshark comes pre-installed on Kali. Opened it from the terminal:
```bash
sudo wireshark
```
`sudo` is required because capturing live traffic needs elevated permissions — a regular user shouldn't be able to watch raw network data by default, for obvious privacy/security reasons.

## Capturing DNS traffic

In the filter bar, typed `dns` (not `dnsserver`, which is a different, more specific filter for a particular DNS server's address) and pressed Enter.

**Key step I initially got wrong:** running `nslookup example.com` needs to happen in a **second, separate terminal window** — not the same one that launched Wireshark, since that terminal is "busy" running Wireshark itself and isn't free to accept new commands.

**Correct sequence:**
1. Terminal 1: `sudo wireshark`, start capture, filter `dns`
2. Terminal 2 (new window): `nslookup example.com`
3. Back in Wireshark: the DNS query and response appear, matching the filter

Clicked through the query and response packets to read their details.

## Capturing HTTP traffic

Switched the filter to `http`, then from the terminal ran:
```bash
curl http://example.com
```
Found the GET request in Wireshark and could read it in **plain text** — a direct, visible demonstration of why HTTP is insecure and HTTPS matters.

## Reading a full conversation

Right-clicked a packet and used **Follow > TCP Stream** to read an entire exchange as one continuous conversation, rather than packet by packet.

## Useful Wireshark filters practiced

| Filter | Shows |
|---|---|
| `ip.addr == 10.0.2.15` | Traffic to or from that specific IP |
| `tcp.port == 80` | Traffic on port 80 |
| `dns` | DNS traffic only |
| `http` | Plain HTTP traffic only |
| `tcp.flags.syn == 1` | Connection starts (SYN packets — the first step of the TCP handshake) |
| `!arp` | Everything except ARP traffic |

## What I learned

- A tool running in a terminal (like Wireshark launched via `sudo wireshark`) occupies that terminal — a second window is needed to run other commands alongside it.
- Filter bar autocomplete can suggest similar-looking but different filters (`dns` vs `dnsserver`); type the intended filter deliberately rather than clicking the first suggestion.
- Seeing an HTTP request in genuinely readable plain text made the "HTTP vs HTTPS" lesson concrete rather than just theoretical.

## Status

Lab 3 (networking commands and Wireshark) complete: connectivity checks, `ss -tulpn`, and DNS/HTTP capture with filters.

## Next step

Lab 4: scanning the own machine with Nmap.
