# IDS/IPS, Access Control Lists, Secure Protocols, and Network Hardening

**Week:** 5 to 6
**Topic:** Computer networks, Part 2
**Date:** December 2026

## IDS and IPS

| | IDS (detect) | IPS (prevent) |
|---|---|---|
| Role | Watches and alerts, like a burglar alarm | Watches and blocks, like an alarm plus automatic door lock |
| Placement | Off to the side, gets a copy of traffic | In line with the traffic |
| Risk | Missed attacks go unblocked | A false positive can block real users |
| Examples | Snort, Suricata, Zeek | Snort/Suricata in inline mode, NGFWs |

**Signature-based:** matches known attack patterns (accurate, misses new attacks). **Anomaly-based:** flags unusual behaviour (catches new attacks, more false alarms). **NIDS** watches the network; **HIDS** runs on a host and watches files, logs and processes.

## Access Control Lists (ACLs)

An ACL is a list of permit/deny rules read **top to bottom** by a router or firewall — the first match wins, and there's an implicit **deny all** at the end.

**Standard ACL:** filters by source IP only. **Extended ACL:** source, destination, protocol and port. **Placement rule:** extended ACLs go close to the source; standard ACLs go close to the destination.

### Worked example, fully broken down

```
ip access-list extended WEB-ONLY
 permit tcp 192.168.10.0 0.0.0.255 any eq 80
 permit tcp 192.168.10.0 0.0.0.255 any eq 443
 deny ip any any
interface GigabitEthernet0/1
 ip access-group WEB-ONLY in
```

**Goal in plain English:** only allow web traffic (ports 80/443) from the 192.168.10.0 network; block everything else.

- `ip access-list extended WEB-ONLY` — creates a named rulebook, allowed to check source, destination, protocol and port (vs. "standard," which only checks source)
- `permit tcp 192.168.10.0 0.0.0.255 any eq 80` — permit (allow) / tcp (protocol) / source network / destination "any" / port equals 80 (HTTP). Reads as: "allow TCP from 192.168.10.0, going anywhere, on port 80."
- Second `permit` line is identical but for port 443 (HTTPS)
- `deny ip any any` — the safety net, blocking everything else; must be last, since rules are checked top-to-bottom and the first match wins
- `interface GigabitEthernet0/1` / `ip access-group WEB-ONLY in` — attaches the rulebook to a physical router port, applied to incoming traffic

**Wildcard mask (`0.0.0.255`) — the trickiest new concept:** this is the mirror opposite of a normal subnet mask. A subnet mask like `255.255.255.0` means "this part must match, this part is free" with 255=must-match. A wildcard mask flips that logic: `0` = must match exactly, `255` = can be anything. So `192.168.10.0 0.0.0.255` describes the same range a `/24` subnet mask would, just written backwards.

**Why order matters:** since the first matching rule wins and the router stops checking, `deny ip any any` must always go last — if it came first, it would block everything before the `permit` rules ever got a chance.

## Secure protocols and network hardening

| Insecure | Use instead | Why |
|---|---|---|
| Telnet | SSH | Telnet sends passwords in plain text |
| HTTP | HTTPS | Encrypts web traffic |
| FTP | SFTP or FTPS | FTP is unencrypted |
| SNMP v1/v2 | SNMP v3 | Adds authentication and encryption |
| POP3/IMAP/SMTP plain | Versions with TLS | Protects email logins |

**Hardening basics:** VLANs split one physical network into separate logical ones (finance, guests, servers); network segmentation limits how far an attacker can move; turn off unused ports and services; keep firmware updated; use strong management passwords and SSH.

## Status

Theory for Computer networks Part 2 fully complete: firewalls, IDS/IPS, ACLs, wireless, cloud, secure protocols, hardening. Hands-on labs (Wireshark, Nmap, hashing/encryption) still remaining.

## Next step

Start Labs 3, 4, and 5: DNS/HTTP traffic in Wireshark, scanning the own machine with Nmap, and hashing/encrypting files with openssl — planned for Thursday or Saturday.
