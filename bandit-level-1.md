# OverTheWire Bandit: Level 0 to Level 1, and Level 1 to Level 2

**Date:** November 2026
**Status:** Levels 0 and 1 solved, now on level 2

## The connection pattern

```bash
ssh -p 2220 banditX@bandit.labs.overthewire.org
```

Flags like `-p 2220` are positional-free (they can appear anywhere in the command since they're named), but `user@host` must come last.

## Level 1: a file named "-"

```bash
ls -la
```
showed a file whose name was literally a single dash:
```
-rw-r-----   1 bandit2 bandit1   33 Oct 25 13:37 -
```

**Reading the permissions (same logic as my chmod notes):** `rw-r-----` = owner `rw-`, group `r--`, others `---`. The group is `bandit1` — me — so I could read it through group permission, despite not owning it.

**Why `cat -` doesn't work:** a bare `-` has a special meaning to most Linux commands — it means "read from standard input" (wait for keyboard input), not "here's a file literally named dash."

**Solution:**
```bash
cat ./-
```
Writing it as a path (`./-`) rather than a bare argument strips away the special meaning, exactly the same reason `./hello.sh` was needed earlier to run a script instead of just `hello.sh`. This printed the password for level 2.

## The real lesson of today: always exit before connecting to the next level

After solving level 1, I tried logging into `bandit2` directly from inside my `bandit1` session:

```bash
bandit1@bandit:~$ ssh -p 2220 bandit2@bandit.labs.overthewire.org
```

This produced the same-looking "localhost" error seen earlier:
```
!!! You are trying to log into this SSH server from localhost.
```

**This time the cause was different from before.** Earlier, a leftover `/etc/hosts` entry on my own Kali VM was redirecting the domain to `127.0.0.1`. This time, `/etc/hosts` was already clean — the real problem was that I was SSH-ing **from inside the Bandit server itself**, to itself, instead of from my own Kali VM. OverTheWire blocks that on purpose, and the error message looks identical either way, which made it tricky to tell apart at first.

**The fix and the rule going forward:**
```bash
exit                # leave the current bandit session, back to my own Kali VM
whoami              # confirm it prints "kali", not "banditX"
ssh -p 2220 bandit2@bandit.labs.overthewire.org   # connect fresh, from Kali
```

**The cycle for every level, from now on:**
1. Log into `banditX`
2. Find the password for `banditX+1`
3. `exit` back to my own Kali VM
4. SSH fresh into `banditX+1` from Kali — never chain directly from inside one level to the next

## What I learned

- A bare `-` is special to commands (stdin), but `./-` treats it as a literal filename — the same `./` trick that made scripts runnable earlier applies to any oddly-named file.
- Two different root causes (a hosts-file hijack vs. SSH-chaining from inside a session) can produce the exact same-looking error message, so it's worth checking the obvious thing first (am I actually on my own machine right now?) before assuming the previous fix failed.
- Always return to the "home" machine (`exit`, confirm with `whoami`) before starting a new connection.

## Next step

Explore `bandit2`'s home directory and find the password for `bandit3`.
