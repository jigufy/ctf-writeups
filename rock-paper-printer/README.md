---
layout: default
title: "Rock, Paper, Printer — NxCTF Writeup"
---

# Rock, Paper, Printer — NxCTF Writeup

**Category:** Reverse Engineering | **Difficulty:** Medium | **Points:** 532 | **Solves:** 18

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

## Challenge Description

The Softwarica lab printer has eaten your assignment, and now it's refusing to cooperate. Instead of printing your report, it challenges you to a game of Rock, Paper, Scissors. Earn 100 points for every victory and collect 500 points to claim your flag. But something about this printer feels suspicious. Is it really playing fair, or is there more going on behind the scenes?

Provided file: `rock-paper-printer.zip`, containing `printer-rps`.

## Overview

`printer-rps` is a tiny (about 4.4 KB) statically linked, non-stripped x86-64 ELF that looks hand-written in assembly (the symbol table even mentions `printer-rps.asm`). The game can never legitimately pay out 500 points, because the scoring code only works for the first two wins. The fix is to find the flag that gates the "bonus" scoring path and turn it on.

## Step 1: Recon

```bash
file printer-rps
nm printer-rps | sort
strings -n 4 printer-rps
```

The symbols give away the structure of the program:

| Symbol | Meaning |
|---|---|
| `award_points` | Called on a win |
| `award_bonus_points` | A second scoring path, which is suspicious |
| `bonus_enabled` (`.data`) | A flag byte |
| `flag_bytes`, `flag_len`, `main.decode` | The encoded flag and its decoder |
| `cpu_move`, `wins`, `points` | Game state |

## Step 2: Play It Normally

Playing the game by hand shows three things:

- Input is one character. Words like `rock` or `quit` are silently ignored. Only the digits 1 to 6 do anything.
- The printer is predictable. Its moves always go Rock, Paper, Scissors, Rock, ... in a fixed cycle.
- Points stop at 200. The first two wins give 100 points each, and every win after that gives nothing.

## Step 3: Read the Code

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=award_points printer-rps
```

```asm
award_points:
  cmp BYTE PTR [wins], 0x2
  jb first_wins            ; wins < 2 -> normal credit
  jmp award_bonus_points   ; wins >= 2 -> bonus path
first_wins:
  inc BYTE PTR [wins]
  add DWORD PTR [points], 0x64    ; +100
  ...
```

So the first two wins pay 100 points each and everything after that is handled by `award_bonus_points`:

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=award_bonus_points printer-rps
```

```asm
award_bonus_points:
  cmp BYTE PTR [bonus_enabled], 0x0         ; 0x2025d4
  jne credit
  mov eax, DWORD PTR [points]
  ret                                       ; no credit
credit:
  add DWORD PTR [points], 0x64              ; +100
  ...
```

The bonus path only credits points when `bonus_enabled` is non-zero.

## Step 4: Who Sets `bonus_enabled`?

```bash
objdump -d -M intel --no-show-raw-insn printer-rps > rps.asm
grep -n "bonus_enabled" rps.asm
```

There is exactly one hit, the `cmp` in `award_bonus_points`. Nothing in the program ever writes the byte, and the first byte of `.data` is `00`:

```bash
objdump -s -j .data printer-rps
```

The game is rigged: no sequence of inputs can ever reach 500 points, because only two wins are ever credited. The only way past it is to change the program itself, which is the intended "beat the system" part of the challenge.

## Step 5: Understand the Input and the Printer

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=main.read printer-rps
objdump -d -M intel --no-show-raw-insn --disassemble=main.choose printer-rps
```

- `main.read` counts characters up to the newline and only accepts a line with exactly one character. That explains why `rock` did nothing.
- `main.choose` compares the byte against `'4'`, `'5'` and `'6'` for claim, quit and balance, and treats `'1'` to `'3'` as moves.
- The printer's move is computed as `cpu_move = (cpu_move + 1) mod 3`, so there is no randomness at all. The cycle is Rock, Paper, Scissors. Playing `2` (Paper) every time gives a win on Rock, a tie on Paper and a loss on Scissors, so one win in every three rounds.

## Step 6: The Decoder

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=main.decode printer-rps
```

```asm
main.decode:
  xor BYTE PTR [rsi+rcx], 0x23         ; XOR each byte with 0x23
  inc ecx
  cmp ecx, 0x2c                        ; 44 bytes
  jb main.decode
  ...print...
```

`flag_bytes` (44 bytes at `0x2025d5`) is the flag XORed with `0x23`, decoded and printed only when you claim. It can also be recovered statically:

> The static one-line decoder is omitted because it prints the complete flag directly.

## Step 7: Patch and Play

`bonus_enabled` is at virtual address `0x2025d4`, which is file offset `0x5d4` (1492 decimal). Setting that single byte to `01` turns the bonus path on:

```bash
cp printer-rps patched
printf '\x01' | dd of=patched bs=1 seek=1492 conv=notrunc
chmod +x patched
./patched
```

Then play with `2` every round. Every third round is a win and every win now pays 100 points. After enough wins to pass 500 points, the claim action prints the decoded flag; that direct output is intentionally omitted.

An equivalent route in gdb is to break on `award_bonus_points`, set the byte at `0x2025d4` to 1, and continue.

## Takeaways

- A flag that is only read and never written is a switch someone forgot to flip. Looking for who writes a variable (and finding nobody) is a fast way to understand "fair play" challenges.
- Non-random games are patchable by pattern. The printer's moves cycle, so no luck is involved.
- Static and dynamic routes should agree. The static and dynamic approaches should agree on the same decoded value.
- Check which shell you're typing into. Pasting `(gdb)` lines into fish fails, so start gdb first.
