# Bandit Level 3 -> 4

## Goal
The password is in a hidden file inside the `inhere` directory.

## Commands used
- `ssh bandit3@bandit.labs.overthewire.org -p 2220`
- `cd inhere`
- `ls` (showed nothing)
- `ls -la`
- `cat ...Hiding-From-You`

## Steps
1. Logged in as `bandit3` and found a directory called `inhere`.
2. `cd inhere` then `ls` printed nothing.
3. `ls -la` revealed `...Hiding-From-You`. Files starting
   with `.` are hidden from plain `ls`.
4. The name has no spaces and no leading `-`, so plain `cat` worked.

## Password
`********`

## What I learned
- Plain `ls` hides dotfiles. Always use `ls -la` on an unknown system.
- A name like `...` blends in next to `.` and `..`, so read the list carefully.
- SOC: malware often hides in dotfiles or dot-directories in `/tmp`,
  `/dev/shm` or home folders.
- Pentest: check hidden files in home directories for SSH keys,
  history files and saved credentials.
