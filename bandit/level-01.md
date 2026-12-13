# Bandit Level 1 -> 2

## Goal
The password for the next level is stored in a file
called `-` in the home directory.

## Commands used
- `ssh bandit1@bandit.labs.overthewire.org -p 2220`
- `ls -la`
- `cat ./-`

## Steps
1. Logged in as `bandit1` with the password from Level 0.
2. Ran `ls -la` and saw a file named `-`.
3. `cat -` did not work. It just waited for keyboard input,
   because many commands treat `-` as "read from stdin".
4. Ran `cat ./-` instead. The `./` prefix makes it a path to
   a file in the current directory, so `cat` reads the file.
   (Another way: `cat < -`, which redirects the file into stdin.)

## Password
`********`

## What I learned
- `-` is a special argument meaning stdin for many tools.
  Prefixing with `./` forces the shell to treat it as a filename.
- Odd filenames (dashes, spaces, hidden dots) can break scripts
  or hide files from a quick look.
- SOC: attackers name files `-`, ` ` or `...` to avoid notice.
  Seeing strange filenames in `/tmp` during an investigation is a red flag.
- Pentest: the same tricks matter when a script runs commands
  on filenames I control (argument injection).
