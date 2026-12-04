# OverTheWire Bandit: Levels 6 to 10

**Date:** December 2026
**Status:** Levels 6 through 10 solved — Bandit 0-10 complete

## A clarification first: two different meanings of "."

Before these levels, revisited a detail from level 5. `cd maybehere07; cat .file2` works, but the `.` in `.file2` is **not** the same as the `.` meaning "current folder" (as in `find .`). In `.file2`, the dot is simply the **first literal character of the filename itself** — the file is not called `file2`, it is actually called `.file2`, and that leading dot is also what makes it hidden from a plain `ls`. Running `cat file2` (no dot) would fail with "No such file or directory," since that name doesn't exist. Two different dots, two different jobs: one is a standalone symbol meaning "here," the other is just part of a name.

## Level 6: searching the entire filesystem by ownership and size

Instructions: password owned by user `bandit7`, group `bandit6`, 33 bytes, located "somewhere on the server" (not just the home folder).

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

New pieces beyond level 5's `find`:
- `find /` searches from the filesystem root — everything, not just one folder
- `-user` and `-group` filter by ownership
- `2>/dev/null` discards error messages. `2>` redirects specifically the **error** stream (as opposed to normal output), and `/dev/null` is a special location that discards anything sent to it. Searching the whole filesystem as a low-privilege user produces hundreds of "Permission denied" lines; this hides them and leaves only the real result.

Result: `/var/lib/dpkg/info/bandit7.password` — hidden inside a legitimate-looking system package-manager folder rather than an obvious personal directory, a small real-world lesson in hiding things in plain sight.

## Level 7: find a word in a file

Instructions: password is next to the word "millionth" in `data.txt`.

```bash
grep millionth data.txt
```

Straightforward use of `grep` to search file contents rather than a pipe's output.

## Level 8: find the one line that occurs only once

Instructions: password is the only line in `data.txt` that occurs exactly once.

```bash
sort data.txt | uniq -u
```

Direct extension of the Week 2 `sort | uniq` lesson: `sort` groups identical lines together (required first, since `uniq` only compares neighbors), and `uniq -u` (new flag) prints only lines with **no** duplicate neighbor — the opposite job of `uniq -c`, which counts duplicates instead of finding unique ones.

## Level 9: extract readable text from a mostly-binary file

Instructions: password is one of the few human-readable strings in `data.txt`, preceded by several `=` characters.

```bash
strings data.txt | grep "="
```

New tool: `strings` scans a file — even one full of unreadable binary data — and pulls out only the sequences that look like genuine text. Piped into `grep "="` to narrow down to the line matching the "several `=` characters" clue.

## Level 10: decode Base64

Instructions: `data.txt` contains Base64-encoded data.

```bash
base64 -d data.txt
```

Same concept as the Hack the Cookie write-up, done via terminal instead of CyberChef: `-d` decodes. Base64 is a reversible encoding, not encryption, so anyone with the right tool can reverse it instantly.

## Pattern across levels 6 to 10

Each level introduced one new tool for a specific kind of "filter the noise, find the signal" task: `find` for filesystem-wide search by attributes, `grep` for text search, `uniq -u` for uniqueness, `strings` for extracting readable text from binary, and `base64 -d` for reversing an encoding. All five are now part of the standing toolkit for log analysis and investigation work later in the plan (SOC, forensics, CTFs).

## Status

Linux fundamentals (Week 2 to 3) complete: Labs 1 and 2 done, OverTheWire Bandit 0 through 10 solved, full command/permissions/pipes notes written up.

## Next step

Move into Week 4: Computer networks, Part 1 (OSI/TCP-IP models, IP addressing, subnetting, ports).
