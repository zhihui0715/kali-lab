# Bandit Level 2 -> 3

## Goal
The password is in a file called `--spaces in this filename--`
in the home directory.

## Commands used
- `ssh bandit2@bandit.labs.overthewire.org -p 2220`
- `ls -la`
- `cat "./--spaces in this filename--"`

## Steps
1. Logged in as `bandit2` and ran `ls -la`.
2. The file is owned by `bandit3`, group `bandit2`, mode `rw-r-----`,
   so members of group `bandit2` can read it.
3. The name has two problems:
   - It starts with `--`, so `cat` treats it as an option.
   - It contains spaces, so the shell splits it into several arguments.
4. Fixed both: `./` makes it a path, and double quotes keep
   the whole name as one argument.

## Password
`********`

## What I learned
- Quote anything with spaces. In scripts, always write `"$var"`.
- `./` (or `--` to end options) stops a filename from being read as a flag.
- Tab completion fails on names starting with `--`; typing `./` first fixes it.
- Reading `ls -l` permissions tells you who can read a file. Group-readable
  secrets are a common privilege escalation finding.
- SOC: attackers use odd filenames to hide files and break admin scripts.
