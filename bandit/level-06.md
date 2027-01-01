# Bandit Level 6 -> 7

## Goal
Find a file somewhere on the server owned by user `bandit7`,
group `bandit6`, and 33 bytes in size.

## Commands used
- `find .` (home directory was empty)
- `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null`
- `cat /var/lib/dpkg/info/bandit7.password`

## Steps
1. `find .` showed only dotfiles, so the file was elsewhere.
2. Searched from `/` (the root of the filesystem) with three filters:
   owner, group and size.
3. The output was flooded with `Permission denied`.
   Adding `2>/dev/null` sent errors to the "black hole",
   leaving one result.
4. The file was hidden in `/var/lib/dpkg/info/`, among
   thousands of package files.

## Password
`********`

## What I learned
- `find` syntax is always: `find <start> <conditions...>`.
  I first typed `/ find .`, and the shell tried to run `/`.
- Every option needs its value: `-group` alone gives
  `missing argument`.
- stdout is channel 1, stderr is channel 2. `2>/dev/null`
  hides errors.
- Double-check values: I reused `1033c` from the last level and
  typed `bandit6` instead of `bandit7`, which found my own
  password file in `/etc/bandit_pass/`.
- Pentest: `find / ... 2>/dev/null` is the standard way to
  enumerate a box for privilege escalation.
- SOC: attackers hide files inside system directories. Searching by
  owner, group and size beats searching by name.
