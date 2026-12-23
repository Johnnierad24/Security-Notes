# Lab 3, Part 1: Networking Commands

**Week:** 5 to 6
**Date:** December 2026
**Status:** In progress

## What I did

Started Lab 3 (networking commands and Wireshark), covering the basic connectivity-check commands before moving into packet capture.

```bash
ip a
ping -c 4 8.8.8.8
nslookup example.com
```

| Command | What it does |
|---|---|
| `ip a` | Shows all network interfaces on the machine and their IP addresses |
| `ping -c 4 8.8.8.8` | Sends 4 test messages to Google's public DNS server to check basic internet connectivity; `-c 4` limits it to 4 pings instead of running forever |
| `nslookup example.com` | Tests DNS by asking what IP address a domain name resolves to |

## Checking listening ports

```bash
sudo ss -tulpn
```

`ss` (socket statistics) shows active network connections and listening services. The combined flags work the same way as `ls -la`:

| Flag | Meaning |
|---|---|
| `-t` | TCP connections |
| `-u` | UDP connections |
| `-l` | Only listening sockets |
| `-p` | Show the process using each port (needs `sudo`) |
| `-n` | Show port numbers instead of looking up service names |

**Result:** the header row printed with no data rows underneath — meaning nothing is currently listening for incoming connections on this Kali VM. Confirmed this is expected and correct: a fresh system with nothing extra started has few or no listening services, which is actually a good security posture (smaller attack surface, fewer open doors). This will change later in Lab 4 once a test web server is started on port 8080, which should then appear in this same command's output.

## Why this matters

Ties directly to the hardening principle from Week 5-6's notes: closing unused ports and services reduces attack surface. `ss -tulpn` is exactly the command used in practice to audit what's actually exposed on a machine.

## Next step

Continue Lab 3 with the Wireshark packet capture steps.
