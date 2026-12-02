# OverTheWire Bandit: Levels 2 to 5

**Date:** November 2026
**Status:** Levels 2, 3, and 4 solved, working through level 5

## Level 2: filename with leading dashes and spaces

Filename: `--spaces in this filename--`

**Two problems stacked in one name:**
- A leading `--` is normally read by commands as "everything after this is a flag"
- Spaces normally mean "this argument has ended"

**Quoting alone wasn't enough:**
```bash
cat "--spaces in this filename--"
```
This fixed the spaces problem, but `cat` still tried to read the leading `--` as flags, producing an error that itself suggested the fix:
```
tip: to pass '--spaces in this filename--' as a value, use '-- --spaces in this filename--'
```

**The real fix:** a standalone `--` tells any command "stop interpreting anything after this as a flag, no matter what it looks like."
```bash
cat -- "--spaces in this filename--"
```

## Level 3: hidden dotfile

Inside `inhere`, the only file was:
```
...Hiding-From-You
```

A filename starting with even a single `.` is hidden by default — exactly why `ls -la`'s `-a` flag matters. No special escaping needed here since it doesn't start with dashes, just quotes for safety:
```bash
cat "...Hiding-From-You"
```
(First attempt forgot the `cat` command itself and just ran the quoted filename directly, which Bash tried to execute as a program — "command not found." Lesson: every command still needs `command argument`, even when the argument itself is tricky.)

## Level 4: ten look-alike files, only one readable

```
-file00 through -file09
```
All identical in size, all starting with a dash. Used a new tool, `file`, which reports a file's **type** rather than its contents:
```bash
file ./-file*
```
The `*` wildcard matched all ten files in one command (same wildcard concept as `for f in *.txt` from the Bash scripting notes). Most reported `data` (random/binary noise); a few stood out:
- `-file02`: non-ISO extended-ASCII with escape sequences
- `-file07`: plain **ASCII text** — the strongest candidate
- `-file09`: non-ISO extended-ASCII, no line terminators

`-file07` was correct:
```bash
cat ./-file07
```

## Level 5: searching 20 folders by file properties

20 folders named `maybehere00` to `maybehere19`. Instructions specified the target file was human-readable, exactly 1033 bytes, and not executable.

Used `find`, a tool that searches an entire folder tree and filters by criteria, rather than `ls`, which only lists one folder at a time:

```bash
find . -size 1033c -not -executable
```

**Reading this:** `.` means "search starting from the folder I'm currently in" (first attempt mistakenly used `./inhere` while already standing inside `inhere`, producing "No such file or directory" — same folder, wrong path). `-size 1033c` means exactly 1033 bytes (`c` = count in bytes). `-not -executable` excludes anything with the execute permission bit set.

Result: exactly one match, `./maybehere07/.file2` — itself a hidden dotfile.

**Path vs. `cd` clarification:** reading a file doesn't require physically moving into its folder with `cd` first. A full path like `./maybehere07/.file2` works identically whether typed from the current location or after `cd`-ing in — `cat` only needs *some* valid path, not physical proximity.

## Recurring lesson across all these levels

Linux commands treat certain characters specially by default: `-` and `--` can look like flags, spaces split arguments, and a leading `.` hides a file. Each level trained a different way to work around that: quoting, the `--` separator, `./` or a full path, and the `-a` flag to reveal hidden files.

## Next step

Read `./maybehere07/.file2` to get the level 5 password, then `exit` back to Kali and connect fresh to `bandit6`.
