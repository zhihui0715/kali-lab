# Bandit Level 4 -> 5

## Goal
Find the only human-readable file among ten files
(`-file00` to `-file09`) in the `inhere` directory.

## Commands used
- `cd inhere`
- `ls -la`
- `file ./-file00`
- `file ./-file*`
- `cat ./-file07`

## Steps
1. `ls -la` showed ten files, all 33 bytes, same permissions.
   Size and permissions could not tell them apart.
2. `file` reads the content of a file and reports its type.
   `file ./-file00` returned `data`, meaning binary junk.
3. `file ./-file*` checked all ten at once with a wildcard.
   Only `-file07` was `ASCII text`.
4. `cat ./-file07` printed the password.

## Password
`********`

## What I learned
- `file` identifies type by content (magic bytes), not by name.
- `*` expands to every matching filename before the command runs.
- Breaking a problem into one small command at a time helped me.
- SOC: attackers rename malware as `.txt` or `.jpg`; `file` shows
  what it really is.


