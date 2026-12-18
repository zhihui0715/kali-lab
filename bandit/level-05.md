# Bandit Level 5 -> 6

## Goal
Find a file somewhere under `inhere` that is human-readable,
1033 bytes in size, and not executable.

## Commands used
- `cd inhere`
- `ls -la`
- `find . -type f`
- `find . -type f -size 1033c`
- `file ./maybehere07/.file2`
- `cat ./maybehere07/.file2`

## Steps
1. `ls -la` showed 20 directories (`maybehere00` to `maybehere19`),
   each with several files. Too many to check by hand.
2. `find . -type f` listed every file in all subdirectories.
3. Adding `-size 1033c` left only one file: `./maybehere07/.file2`.
   `c` means bytes. `b` would mean 512-byte blocks.
4. `file` confirmed it was ASCII text.
5. `cat` printed the password, followed by padding whitespace.

## Password
`********`

## What I learned
- `find` searches a directory tree and stacks conditions
  (`-type`, `-size`, `-name`, `-executable`).
- Options need a leading `-`. I typed `type` instead of `-type`
  and `find` treated it as a path to search.
- One strong filter (size) was enough here; always check how many
  results are left before adding more filters.
- SOC: `find` locates recently modified or oddly sized files
  during an investigation.
- Pentest: `find / -perm -4000 2>/dev/null` lists SUID binaries,
  a classic privilege escalation check.
