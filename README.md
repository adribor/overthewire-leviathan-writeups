# OverTheWire Leviathan Writeups (Levels 0–7)

[![OverTheWire](https://img.shields.io/badge/OverTheWire-Leviathan-purple?style=flat-square)](https://overthewire.org/wargames/leviathan/)
[![Status](https://img.shields.io/badge/status-completed-brightgreen?style=flat-square)](#)
[![Focus](https://img.shields.io/badge/focus-Linux_security-blue?style=flat-square)](#)

Personal solutions and notes for the [OverTheWire Leviathan](https://overthewire.org/wargames/leviathan/) wargame, covering levels 0 through 7.

Each level has a separate text file describing the commands and reasoning used to obtain the next level's password. Password values are replaced with `[REDACTED]` so the writeups do not publish credentials.

> **Spoiler warning:** This repository contains solutions and hints for every level. Try solving each level yourself before reading the corresponding writeup.

## Skills and Concepts Covered

- Hidden files and directory enumeration
- Reading binary strings and tracing library calls
- Using debugging tools such as `ltrace`
- Identifying and exploiting SUID binaries
- Abusing insecure `PATH` and environment configurations
- Creating symbolic links
- Working with command substitution and shell behavior
- Automating brute-force attempts in a Bash loop

## Repository Structure

```text
overthewire-leviathan-writeups/
├── README.md
├── Leviathan 0 -> 1.txt
├── Leviathan 1 -> 2.txt
├── Leviathan 2 -> 3.txt
├── Leviathan 3 -> 4.txt
├── Leviathan 4 -> 5.txt
├── Leviathan 5 -> 6.txt
└── Leviathan 6 -> 7.txt
```

Level files are named according to the starting and destination levels.

## Useful Commands

| Command | Purpose |
|---|---|
| `ltrace ./binary` | Trace calls made to shared libraries |
| `strings ./binary` | Extract readable strings from a binary |
| `ln -s /target /tmp/link` | Create a symbolic link |
| `for i in {0000..9999}; do ./binary "$i"; done` | Test PIN values with a Bash loop |
| `find . -type f -ls` | List files in a directory with detailed metadata |

## Disclaimer

These notes are for educational purposes. Apply the techniques only to systems and challenges for which you are authorized.

## Resources

- [OverTheWire: Leviathan](https://overthewire.org/wargames/leviathan/)
