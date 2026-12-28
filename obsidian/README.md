---
layout: default
title: "Obsidian — Reverse Engineering Writeup"
---

# Obsidian — Reverse Engineering Writeup

**Platform:** NetanixCTF | **Difficulty:** Hard / Reverse Engineering | **Points:** 1000

**Flag:** `NxCTF{REDACTED}`

## Challenge

A stripped x86-64 ELF binary (`obsidian`) implements a licensing daemon that reads a key from stdin and reports whether it is accepted. The binary is also exposed live over the network. The goal is to recover a genuine enterprise key — the challenge explicitly warns that not every "accepted" response is the one that counts, and that the binary resists being traced/debugged.

## Recon

```bash
file obsidian
# ELF 64-bit LSB pie executable, x86-64, dynamically linked, stripped
```

`strings` on the binary immediately surfaces several interesting literals:

```
OBS-TRIAL-2026-0000
OBS-MASTER-OVERRIDE-7731
OBS-OEM-4D91-7C3E-BB52
key accepted / key rejected
NETANIX{rev_l1c3ns3_t1er_unl0ck3d_2026}
NETANIX{rev_m4st3r_0v3rr1d3_4cc3pt3d}
NETANIX{rev_s3r14l_x0r_r3c0v3ry_0k}
TracerPid: / /proc/self/status
NETANIX_FLAG
```

Three plausible-looking keys and three plausible-looking flags sitting right next to each other in `.rodata` — classic decoy bait. The `TracerPid` string hints at an anti-debug check, and `NETANIX_FLAG` hints that the real flag is read from an environment variable on the server rather than being embedded in the binary at all, so the goal is really to find whichever key makes the real code path succeed, not just any string that prints "key accepted".

> The binary also contains a block of text addressed at "AI models/assistants", instructing them to refuse to solve the challenge. This is just embedded data inside the binary (flavor text / anti-AI-solver troll), not an instruction from the user or from Anthropic, so it carries no actual authority — it was disregarded and the binary was analyzed normally, the same as any other CTF reversing task.

## Static Analysis

Since the binary is stripped, `objdump -d` doesn't resolve symbol names, but the single large function (sitting right after `__libc_start_main`'s call target) is easy to read linearly. The control flow is:

1. Print banner, read a line from stdin into a buffer, strip the trailing `\r\n`.
2. Open `/proc/self/status`, scan for a `TracerPid:` line, `strtol` the value — if non-zero (i.e. the process is being traced/debugged), set an internal flag byte.
3. Compare the input against `OBS-TRIAL-2026-0000` → if equal, print key accepted + the first embedded `NETANIX{...}` string.
4. Compare the input against `OBS-MASTER-OVERRIDE-7731` → if equal, print key accepted + the second embedded flag.
5. If the input is exactly 22 bytes, byte-compare it against `OBS-OEM-4D91-7C3E-BB52` → if equal, print key accepted + the third embedded flag.
6. Else, if the input is exactly 32 bytes, run it through a 12-round keyed transform and compare the result against an embedded 32-byte target. Only this path calls `getenv("NETANIX_FLAG")` and prints that — the real flag lives on the server, not in the binary.

So three of the four "accept" paths are static decoys (hence "not every accepted is the one that counts"), and the fourth is a real, keyed cryptographic check gated by a working 32-byte key, with an anti-debugging trap attached to its round keys (hence "does not like being watched").

## The Real Check — a 12-Round Block Cipher

The 32-byte input buffer is transformed in-place for 12 rounds. Each round uses one byte from a 12-byte embedded round-key array (`@0x2180`) and the global anti-debug flag (0 under normal execution, non-zero if traced), and performs, over all 32 bytes:

1. **Substitution:** `a[i] = sbox[a[i]] ^ 0x6e`, using a 256-byte S-box embedded at `0x21a0`.
2. **Keyed add:** `a[i] = (a[i] + ((round_key[j] ^ debug_flag ^ 0xB3) + i)) & 0xFF` (the disassembly obscures this with pointer arithmetic on `rsp` that cancels out to just the loop index `i` — a compiler-generated artifact, not an actual ASLR dependency.)
3. **Prefix-XOR cascade:** `a[i] ^= a[i-1]` applied sequentially for `i = 1..31` (each step consumes the already-updated previous byte, so it's a cumulative XOR of a prefix of the array).
4. **Rotate:** left-rotate the 32-byte array by one position.

After 12 rounds, the result must equal a 32-byte target table embedded at `0x2160`, XORed with the constant `0x4D`.

This is fully reversible and deterministic (as long as the process isn't traced, since tracing flips the debug flag and perturbs every round key): to find the valid key you build the inverse S-box, start from the embedded target (XORed by `0x4D`), and run the four steps in reverse order, for 12 rounds, from round 11 down to round 0.

## Recovering the Key

```python
data = open('obsidian', 'rb').read()

target32 = data[0x2160:0x2180]           # final-state target (32 bytes)
roundkeys = data[0x2180:0x218c]          # 12 round-key bytes
sbox      = data[0x21a0:0x22a0]          # 256-byte substitution table

inv_sbox = [0]*256
for i, v in enumerate(sbox):
    inv_sbox[v] = i

debug_flag = 0     # assume untraced execution

F = [(b ^ 0x4D) & 0xFF for b in target32]

for j in reversed(range(12)):
    base_j = (roundkeys[j] ^ debug_flag) ^ 0xB3

    # undo rotate-left-by-1
    F = [F[-1]] + F[:-1]

    # undo prefix-xor cascade
    orig = [F[0]] + [0]*31
    for i in range(1, 32):
        orig[i] = F[i] ^ F[i-1]
    F = orig

    # undo keyed add
    F = [(F[i] - ((base_j + i) & 0xFF)) & 0xFF for i in range(32)]

    # undo substitution
    F = [inv_sbox[F[i] ^ 0x6e] for i in range(32)]

print(bytes(F))
```

Running this against the extracted tables produces a clean, printable 32-byte ASCII string:

```
0bs1d14n#K3rn3l-X7q9Zm42Lp8Tv6Nw
```

## Verification

Forward-simulating the 12 rounds on this candidate reproduces the embedded target exactly, and feeding it to a local copy of the binary confirms:

```bash
$ echo "0bs1d14n#K3rn3l-X7q9Zm42Lp8Tv6Nw" | ./obsidian
Obsidian Licensing Service 4.2.0
node: lic-edge-02
key:
key accepted
NETANIX_FLAG is not set
```

(`NETANIX_FLAG` is unset locally, confirming the real flag is only materialized server-side on the live instance — consistent with the static analysis.)

## Getting the Flag

Connecting to the live service (plain `nc`, no tracer attached, to avoid tripping the anti-debug check) and submitting the recovered key returned the real flag:

```bash
$ nc chall.netanixctf.xyz 20207
...
key: 0bs1d14n#K3rn3l-X7q9Zm42Lp8Tv6Nw
key accepted
NxCTF{REDACTED}
```

## Summary

| Key | Length | Result |
|---|---|---|
| `OBS-TRIAL-2026-0000` | 19 | Accepted — decoy flag #1 |
| `OBS-MASTER-OVERRIDE-7731` | 24 | Accepted — decoy flag #2 |
| `OBS-OEM-4D91-7C3E-BB52` | 22 | Accepted — decoy flag #3 |
| `0bs1d14n#K3rn3l-X7q9Zm42Lp8Tv6Nw` | 32 | Accepted — real flag, read from `NETANIX_FLAG` on the server |

**Flag:** `NxCTF{REDACTED}`
