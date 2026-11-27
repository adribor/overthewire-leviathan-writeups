# 🐉 OverTheWire: Leviathan Wargame Writeups (Levels 0 – 7)

![Wargame](https://img.shields.io/badge/OverTheWire-Leviathan-purple?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Linux_Security-blue?style=flat-square)

Personal walkthroughs and notes for the **OverTheWire Leviathan** wargame, covering basic binary analysis, SUID privilege escalation, and command injection. Passwords are redacted (`[REDACTED]`) to respect wargame guidelines.

---

## 🎯 Skills Covered

* **Enumeration:** Inspecting hidden directories and filtering files.
* **Binary Analysis:** Tracing calls with `ltrace` and extracting text with `strings`.
* **Privilege Escalation:** Exploiting SUID binaries and insecure paths.
* **Injection & Automation:** Using symbolic links and Bash loops for brute-forcing.

---

## 📁 Repository Structure

```text
overthewire-leviathan-writeups/
├── README.md
├── Leviathan 0 -> 1.txt
... (see repository for full level-by-level walkthroughs)
```

---

## 🛠️ Quick Cheatsheet

| Command | Purpose |
| :--- | :--- |
| `ltrace ./binary` | Trace shared library calls |
| `strings ./binary` | Extract readable ASCII strings |
| `ln -s /target /tmp/link` | Create symbolic links |
| `for i in {0000..9999}; do ...; done` | Brute-force PINs via Bash loop |

---

## 🔗 Resources

* [OverTheWire: Leviathan Official Page](https://overthewire.org/wargames/leviathan/)
