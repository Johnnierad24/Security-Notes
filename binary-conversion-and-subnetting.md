# Binary Conversion and Subnetting, Fully Understood

**Week:** 4
**Topic:** Computer networks, Part 1
**Date:** December 2026

## Why this matters

Subnetting is the skill of deciding where the line falls between "which network" and "which device" in an IP address. Every later topic — scanning, firewalls, ACLs, cloud networking — assumes this is solid.

## The 8 switches: a fixed, universal standard

Every 8-bit binary number — whether part of an IP address, a file permission, or anything else in computing — is read using this exact same row, always in this order:

```
128   64   32   16   8   4   2   1
```

Each value is simply double the one before it (powers of 2: 2^7 down to 2^0). This row never changes based on the number being converted — only which switches end up ON or OFF changes.

## Converting binary to decimal

Add up the switch values wherever there's a `1`; ignore any `0`.

Example: `11000000` → only the first two switches are ON → `128 + 64 = 192`

## Converting decimal to binary (the method that finally clicked)

Go through the switches **left to right, biggest first**. At each switch, ask: *"Can I afford this switch's value with what I have remaining?"*

- **If yes:** switch is ON, subtract that value from the remaining amount
- **If no:** switch is OFF, and — this was the key detail that took the longest to click — **the remaining amount does not change at all**. It carries forward exactly as it was into the next switch.

### Worked example: converting 192

| Switch | Remaining BEFORE | Remaining ≥ switch? | ON/OFF | Remaining AFTER |
|---|---|---|---|---|
| 128 | 192 | Yes | ON | 192−128 = 64 |
| 64 | 64 | Yes | ON | 64−64 = 0 |
| 32 | 0 | No | OFF | stays 0 |
| 16 | 0 | No | OFF | stays 0 |
| 8 | 0 | No | OFF | stays 0 |
| 4 | 0 | No | OFF | stays 0 |
| 2 | 0 | No | OFF | stays 0 |
| 1 | 0 | No | OFF | stays 0 |

Result: `11000000` = 192. Once the remaining amount hits 0, every switch after that is automatically OFF.

### Worked example: converting 1

```
128  64  32  16  8  4  2  1
 0    0   0   0  0  0  0  1
```

A small number can only "afford" the smallest switches, producing a long run of zeros before the final 1.

## Applying it to a full subnet: 192.168.1.0/24

**Step 1 — convert the whole address to binary, octet by octet:**
```
192       → 11000000
168       → 10101000
1         → 00000001
0         → 00000000
```

**Step 2 — understand what /24 means:** draw a line after the 24th bit. Since each octet is 8 bits, 24 ÷ 8 = 3 — the line falls cleanly after the first 3 octets.
```
11000000.10101000.00000001 | 00000000
└────── network (24 bits) ──────┘ └ host (8 bits) ┘
```
The first 3 octets (192.168.1) identify the network; the last octet identifies the specific device.

**Step 3 — network address:** force every host bit to 0 → `192.168.1.0`

**Step 4 — broadcast address:** force every host bit to 1 → `11111111` = 255 → `192.168.1.255`

**Step 5 — usable range:** everything between the two reserved addresses → `192.168.1.1` to `192.168.1.254`

**Step 6 — why 254, not 256:** 8 host bits give `2^8 = 256` total combinations, minus the 2 reserved ones (all-zeros network address, all-ones broadcast address) = `254`. Matches the general formula: usable hosts = `2^(32-prefix) - 2`.

## Independently solved: 10.0.0.0/24

Applying the same steps without guidance:
- Network address: `10.0.0.0`
- Broadcast address: `10.0.0.255`
- Usable range: `10.0.0.1` to `10.0.0.254`

## What finally made this click

Breaking the decimal-to-binary conversion into a strict step-by-step table (remaining before, yes/no question, ON/OFF, remaining after) made the logic concrete instead of abstract. The biggest early confusion was assuming an OFF switch changed the remaining amount somehow — realizing that OFF simply means "carry the remaining amount forward unchanged" was the turning point. Starting with a small 4-switch version (values 8, 4, 2, 1) before moving to the full 8-switch version also helped build confidence before the real thing.

## Next step

Continue Week 4: common ports and protocols, then into Part 2 (Weeks 5-6) with Wireshark and Nmap labs.
