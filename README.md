# OverTheWire Leviathan Writeups (Levels 0–7)

[![OverTheWire](https://img.shields.io/badge/OverTheWire-Leviathan-purple?style=flat-square)](https://overthewire.org/wargames/leviathan/)
[![Status](https://img.shields.io/badge/status-completed-brightgreen?style=flat-square)](#)
[![Focus](https://img.shields.io/badge/focus-Linux%20security-blue?style=flat-square)](#)

Personal solutions and learning notes for the [OverTheWire Leviathan](https://overthewire.org/wargames/leviathan/) wargame, covering the transitions from level 0 to level 7 (0 → 1 through 6 → 7).

> **Spoiler warning:** These notes contain hints and solutions for all levels. Try each challenge yourself before opening its writeup.

## What I Practiced

- Finding hidden files and enumerating challenge directories
- Inspecting binaries with `strings` and tracing library calls with `ltrace`
- Understanding how SUID programs behave in the challenge environment
- Recognizing unsafe `PATH` and environment assumptions
- Using symbolic links and reasoning about file paths
- Exploring shell behavior and command substitution
- Automating a bounded challenge task with a Bash loop

## Writeups

Each file documents one transition. Open only the level you are currently working on if you want to avoid spoilers.

| Transition | Writeup |
|---|---|
| 0 → 1 | [Leviathan 0 → 1](Leviathan%200%20-%3E%201.txt) |
| 1 → 2 | [Leviathan 1 → 2](Leviathan%201%20-%3E%202.txt) |
| 2 → 3 | [Leviathan 2 → 3](Leviathan%202%20-%3E%203.txt) |
| 3 → 4 | [Leviathan 3 → 4](Leviathan%203%20-%3E%204.txt) |
| 4 → 5 | [Leviathan 4 → 5](Leviathan%204%20-%3E%205.txt) |
| 5 → 6 | [Leviathan 5 → 6](Leviathan%205%20-%3E%206.txt) |
| 6 → 7 | [Leviathan 6 → 7](Leviathan%206%20-%3E%207.txt) |

## Useful Commands

| Command | Purpose |
|---|---|
| `find . -type f -ls` | List files and metadata in the current challenge directory |
| `strings <binary>` | Extract readable strings from a binary for inspection |
| `ltrace <program>` | Observe calls a program makes to shared libraries in the lab |
| `ln -s <target> <link>` | Create a symbolic link |
| `for i in {0000..9999}; do <program> "$i"; done` | Automate a bounded input test in the challenge environment |

## Passwords and Sensitive Data

Challenge passwords are intentionally omitted or redacted. Do not publish credentials or private keys.

## Disclaimer

This repository is for learning and documentation. Use these techniques only within OverTheWire or other environments where you have explicit authorization. Follow the platform's rules.

## Resources

- [OverTheWire Leviathan](https://overthewire.org/wargames/leviathan/)
