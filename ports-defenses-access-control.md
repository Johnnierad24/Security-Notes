# Ports, Protocols, Core Defenses, and Access Control

**Week:** 4
**Topic:** Computer networks, Part 1 (continued)
**Date:** December 2026

## Common ports and protocols

A port is the "door number" a service listens on at a given IP address — `host:port` (e.g. `192.168.1.10:443`) means "this specific door on this specific address."

| Port | Protocol | Purpose | Secure? |
|---|---|---|---|
| 22 | SSH | Secure remote login | Yes |
| 23 | Telnet | Remote login | No (plain text) |
| 53 | DNS | Name lookups | Can be attacked |
| 80 | HTTP | Web | No |
| 443 | HTTPS | Secure web | Yes (TLS) |
| 445 | SMB | Windows file sharing | Often attacked |
| 3389 | RDP | Windows remote desktop | Often attacked |

The four to know cold, since they appear constantly in logs and scans: **22, 53, 80, 443**.

**Other protocols:**
- **ARP** maps IP to MAC on a local network; has no authentication, so it can be poisoned.
- **ICMP** is used by `ping` and error messages; often filtered by firewalls.
- **DNS** record types: A (IPv4), AAAA (IPv6), MX (mail), CNAME (alias), TXT (text).
- **HTTP** methods: GET, POST, PUT, DELETE. Status codes: 200 OK, 301 redirect, 403 forbidden, 404 not found, 500 server error.
- **TLS** encrypts traffic and proves a website's identity using certificates — the padlock in the browser.

## Core defenses

- **Patch management:** update quickly — most breaches exploit old, known flaws.
- **MFA:** a password alone isn't enough; prefer an authenticator app over SMS.
- **Backups, 3-2-1 rule:** 3 copies, 2 different media, 1 offsite or offline. Test restores.
- **Least privilege and segmentation:** limit what each account and network zone can reach.
- **Security awareness training:** cheapest, most effective control.
- **Hardening:** remove unneeded services, change defaults, close unused ports.
- **Logging and monitoring:** can't defend what can't be seen.

## Access control

**Identification** = claiming who you are (username). **Authentication** = proving it. **Authorization** = what you're allowed to do.

**Authentication factors:** something you **know** (password), **have** (phone, token), **are** (fingerprint). **MFA** combines two or more different types. **Federated identity / SSO** = one login used across many services.

### Access control models

| Model | How it works | Example |
|---|---|---|
| DAC (Discretionary) | The owner decides who gets access | Sharing a file in Google Drive |
| MAC (Mandatory) | System-enforced labels and clearances | Military: Secret, Top Secret |
| RBAC (Role-based) | Access depends on job role | "Teller" role vs "Manager" role |
| ABAC (Attribute-based) | Rules use attributes like time, device, location | Allow only from company laptops in office hours |

**Zero Trust:** never trust, always verify, even inside the network.

**RADIUS and TACACS+:** servers that handle centralised AAA for network devices.

**Password good practice:** long passphrases (14+ characters), a password manager, no reuse, MFA everywhere. **Storing passwords:** never in plain text — systems store a salted hash so even the admin can't read passwords.

## Status

Week 4 nearly complete: common ports/protocols, core defenses, and access control all covered. Cryptography (hashing, encryption types, TLS handshake, PKI) still pending to fully close out Week 4.

## Next step

Finish the cryptography section, then move into Week 5-6: Computer networks Part 2 (firewalls, IDS/IPS, ACLs, secure protocols, plus the Wireshark and Nmap labs).
