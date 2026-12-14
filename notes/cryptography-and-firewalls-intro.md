# Cryptography, and Starting Firewalls

**Week:** 4 complete, starting 5-6
**Date:** December 2026

## Access control: closing items

Finished the remaining pieces from earlier: **Zero Trust** (never trust, always verify, even inside the network), **RADIUS and TACACS+** (centralised AAA servers for network devices), **password good practice** (long passphrases, a password manager, no reuse, MFA everywhere), and **storing passwords** (never in plain text — systems store a salted hash so even the admin can't read them).

## Cryptography

**Analogy:** encryption is a lockbox. Symmetric = one key locks and unlocks (fast, but sharing the key safely is the problem). Asymmetric = a public key locks, only the private key unlocks (solves sharing, slower).

| Type | Key idea | Examples | Used for |
|---|---|---|---|
| Symmetric | Same secret key both ways | AES (strong), 3DES (old) | Encrypting files and traffic |
| Asymmetric | Public and private key pair | RSA, ECC, Diffie-Hellman | Key exchange, signatures, certificates |
| Hashing | One-way fingerprint, can't be reversed | SHA-256 (good), MD5/SHA-1 (broken for security) | Integrity checks, password storage |
| Digital signature | Hash signed with private key, checked with public key | RSA, ECDSA | Proves sender and that data wasn't altered |

**Key points:**
- **Hash properties:** same input → same output; tiny change → totally different output; can't be reversed.
- **Salting:** adding a random value to each password before hashing, so identical passwords produce different hashes and precomputed tables fail.
- **Certificates and PKI:** a Certificate Authority (CA) vouches that a public key belongs to a website; browsers trust a built-in list of CAs.
- **TLS handshake in simple steps:** browser says hello → server shows its certificate → both agree on a shared session key using asymmetric crypto → all further data is encrypted fast using symmetric crypto.
- **Steganography:** hiding that a message exists at all (inside an image/file), different from encrypting a message whose existence is visible.
- **Golden rule:** never invent your own encryption — use proven algorithms and libraries.

## Starting firewalls (Part 2)

| Type | How it decides | Strength / weakness |
|---|---|---|
| Packet filter | Looks at IP and port only | Fast, simple; blind to content/context |
| Stateful firewall | Tracks connections, allows replies to allowed requests | Smarter; the common baseline |
| Proxy / application firewall | Understands specific applications | Deep inspection; slower |
| Next-Generation Firewall (NGFW) | Stateful + app awareness, IPS, malware filtering | Most powerful; more complex/costly |
| Host-based firewall | Runs on one computer | Last line of defense on the device |

**Key concepts covered:**
- **Default deny:** block everything, then allow only what's needed — the safe baseline posture for any firewall.
- **DMZ (demilitarized zone):** a separate zone for public-facing servers (like a website), so a breach there doesn't give direct access to the internal network.
- **NAT/PAT:** lets many private devices share one public IP address.
- **VPN:** an encrypted tunnel across an untrusted network.

## Status

Week 4 (Computer networks, Part 1) fully complete. Week 5-6 (Part 2) started: firewalls section done through default deny/DMZ/NAT/VPN.

## Next step

Continue Part 2 with IDS/IPS, then ACLs (Cisco config syntax), secure protocols and hardening, before moving into Labs 3, 4, and 5 (Wireshark, Nmap, hashing/encryption hands-on).
