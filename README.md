# CTF Writeups — @jigufy

A collection of writeups from boxes and challenges I've solved, mostly on [Netanix CTF](https://netanixctf.xyz).

> Flags are redacted throughout (`NxCTF{REDACTED}`) so these are safe to keep public — the methodology is the point, not the answer.

> These are investigation notes, not turnkey solvers. They explain the evidence, reasoning, and tools, while leaving the reader to reproduce the extraction and solve the challenge.

## Index

| Challenge | Category | Difficulty / Points |
|---|---|---|
| [Operation Lost Himal](./operation-lost-himal/README.md) | OSINT | — |
| [The Log Storm](./the-log-storm/README.md) | Forensics | Hard · 716 pts |
| [Flag Graveyard](./flag-graveyard/README.md) | Reverse Engineering | Medium · 527 pts |
| [Rock, Paper, Printer](./rock-paper-printer/README.md) | Reverse Engineering | Medium · 532 pts |
| [Obsidian](./obsidian/README.md) | Reverse Engineering | Hard · 1000 pts |
| [Monday Mood](./monday-mood/README.md) | Misc / Steganography | Easy |
| [Monday Mood V2](./monday-mood-v2/README.md) | Misc / Steganography / File Carving | Medium |
| [The Clockwork Exfiltration](./the-clockwork-exfiltration/README.md) | Forensics | Hard · 748 pts |
| [Echoes in the Archive](./echoes-in-the-archive/README.md) | Misc / Forensics | Medium · 600 pts |
| [NetaCloud](./netacloud/README.md) | Web / PHP Exploitation | — |
| [The Silent Wheels](./the-silent-wheels/README.md) | Cryptography | Hard · 950 pts |
| [The Quiet Relay](./the-quiet-relay/README.md) | Digital Forensics / Network Forensics | — |
| [Hadal III: Museum of Things](./hadal-iii-museum-of-things/README.md) | Forensics / Crypto / RE | 600 pts |
| [Cookie Jar](./cookie-jar/README.md) | Web Exploitation | — |
| [COLD OPEN](./cold-open/README.md) | Web Exploitation | — |

<!-- Add a new row above for each new writeup, newest first -->

## Structure

Each challenge gets its own folder:

```
ctf-writeups/
├── README.md              <- this index
├── operation-lost-himal/
│   └── README.md
├── the-log-storm/
│   └── README.md
└── <next-challenge>/
    └── README.md
```

## Adding a new writeup

1. Create a folder: `mkdir <challenge-name>`
2. Drop a `README.md` inside with the writeup
3. Add a row to the index table above
4. Commit and push

---

*Writeups cover authorized lab environments and CTF platforms only.*
