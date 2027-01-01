# Bandit Level 7 -> 8

## Goal
The password is in `data.txt`, next to the word `millionth`.

## Commands used
- `ls -la`
- `wc -l data.txt`
- `grep millionth data.txt`

## Steps
1. `ls -la` showed `data.txt` at about 4 MB.
2. `wc -l` counted 98,567 lines. Too many to read by eye.
3. `grep millionth data.txt` printed the one matching line,
   with the password next to the word.

## Password
`********`

## What I learned
- `grep <pattern> <file>` prints only lines that contain the pattern.
- No output from `grep` means no match, not an error.
- I first searched for `bandit8`. The clue was in the Level Goal;
  read it before starting.
- `wc -l` gives file size in lines, useful before opening a big log.
- SOC: `grep "Failed password" /var/log/auth.log` finds failed
  SSH logins in seconds.

