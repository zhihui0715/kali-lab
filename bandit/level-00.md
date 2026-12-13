# Bandit Level 0 -> 1

## Goal
Log in to the Bandit server over SSH, then find the password
for the next level in a file called `readme` in the home directory.

## Commands used
- `ssh bandit0@bandit.labs.overthewire.org -p 2220`
- `ls -la`
- `cat readme`

## Steps
1. Connected with SSH as `bandit0` on port 2220
   (password: `bandit0`, given on the level page).
2. Ran `ls -la` in the home directory and found `readme`.
3. Ran `cat readme` to print the password for `bandit1`.

## Password
`********`

## What I learned
- `ssh -p` connects to a non-default port. Port 22 is the
  default, so services on other ports need the flag.
- `ls -la` shows hidden files and permissions. It is the first
  command I run after getting a shell on any box.
- SOC: SSH logins show up in `/var/log/auth.log`. Repeated
  failed logins from one IP are a classic brute-force alert.
- Pentest: after gaining access, check the home directory for
  notes, configs or credentials left behind.

