---
layout: default
title: "Flag Graveyard — NxCTF Writeup"
---

# Flag Graveyard — NxCTF Writeup

**Category:** Reverse Engineering | **Difficulty:** Medium | **Points:** 527 | **Solves:** 20

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

## Challenge Description

A small ELF prints 60 flag-shaped decoys. The one real flag is built inside a function that `main` never calls. Open it in Ghidra/IDA and find it.

Provided file: `flag-graveyard.zip`, containing `flag_graveyard`.

## Overview

`flag_graveyard` is a small, dynamically linked x86-64 ELF, not stripped and built with debug info, so function names survive. Its visible behaviour is just printing 60 fake flags. The real flag is produced by a function that exists in the binary but is never called, so it can only be found by reading the code. The 40 flag bytes are built on the stack from immediate values, so tools like `strings` and a dump of `.data` miss them.

## Step 1: Recon

```bash
file flag_graveyard
./flag_graveyard | head -70
./flag_graveyard | wc -l
nm flag_graveyard | sort
```

Running it prints 63 lines: two header lines, 60 decoys (`NxCTF{fake_flag_01_keep_searching}` through `_60_`) and a closing line. The symbol table has the interesting names:

| Symbol | Address | Meaning |
|---|---|---|
| `main` | 0x40122d | Prints the decoys |
| `decoys` | 0x404040 | Table of 60 pointers to the decoy strings |
| `decode_real_flag` | 0x401176 | Not called from `main` |

## Step 2: Confirm `main` Never Calls It

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=main flag_graveyard
```

`main` makes two `puts` calls for the header, loops from 0 to 0x3b (60 entries) printing `decoys[i]` with `puts`, then prints a closing line and returns. There is no call to `decode_real_flag`. Searching the whole disassembly agrees:

```bash
objdump -d -M intel --no-show-raw-insn flag_graveyard | grep -n "decode_real_flag"
```

The only hits are its own definition and internal jumps, so nothing references it from outside.

## Step 3: Read the Hidden Function

```bash
objdump -d -M intel --no-show-raw-insn --disassemble=decode_real_flag flag_graveyard
```

The function has three parts.

**1. The data is built on the stack with five 8-byte immediates:**

```asm
movabs rax, 0x5f704c7163744f79       ; mov [rbp-0x30], rax
movabs rdx, 0x045f636803455306       ; mov [rbp-0x28], rdx
movabs rax, 0x766844045c037168       ; mov [rbp-0x20], rax
movabs rdx, 0x6853590671685359       ; mov [rbp-0x18], rdx
movabs rax, 0x4a04590768045f63       ; mov [rbp-0x10], rax
```

Five qwords stored one after another is 40 contiguous bytes. (The disassembler prints the second constant without its leading zero as `0x45f636803455306`, which is why it looks like 15 digits. It is still a full 8-byte value.)

**2. A single-byte key:**

```asm
mov BYTE PTR [rbp-0x39], 0x37
```

**3. A loop that XORs and prints each byte:**

```asm
mov QWORD PTR [rbp-0x38], 0              ; i = 0
jmp check
loop:
  movzx eax, BYTE PTR [buf + i]
  xor   al, BYTE PTR [rbp-0x39]    ; ^ 0x37
  movzx eax, al
  mov   edi, eax
  call putchar
  add   QWORD PTR [rbp-0x38], 1
check:
  cmp   QWORD PTR [rbp-0x38], 0x27 ; i <= 39
  jbe   loop
  ; then putchar('\n')
```

So the real flag is the 40 stack bytes XORed with `0x37`.

## Step 4: The Endianness Trap

x86 is little-endian, so each `movabs` constant is stored with its bytes reversed. The first byte in the buffer is the last pair of hex digits of the first constant (`79`), not the first (`5f`). Decoding the constants as written gives nonsense. Convert each qword to 8 bytes in little-endian order and concatenate them in stack order (lowest address first).

## Step 5: Decode Statically

The constants are stored as 64-bit words, so account for little-endian byte order when reconstructing the buffer. The loop applies a single-byte XOR key to each byte. Rebuild the byte sequence from the disassembly, apply the operation independently, and check that the resulting length matches the loop bound.

The first line prints `40`, and the second line is the real flag.

## Step 6: Cross-check Dynamically

Start gdb on its own, then type each command separately inside it:

```bash
gdb -q ./flag_graveyard
```

```gdb
break main
run
call (void) decode_real_flag()
call (int) fflush(0)
```

Because the function prints with `putchar`, the output appears when stdout is flushed. It matches the static result.

## Step 7: Verify It Is Not a Decoy

```bash
./flag_graveyard | grep -F -c "<the flag you decoded>"
```

The count is `0`: the real flag never appears in the program's normal output. It also reads as a sentence, unlike the decoys, which all end with `keep_searching`.

## Takeaways

- Dead code is a clue. When a program prints obvious decoys, check for functions that nothing calls. `nm` plus a grep for the function name shows this in seconds.
- `.data` and `strings` can miss stack-built data. Constants moved with `movabs` never exist as a string in the file, so read the disassembly or use a decompiler.
- Mind the endianness. Little-endian reversal is the most common reason a hand-decoded constant looks like garbage.
- Placeholders are not code. The Python template with `0x...` failed with a syntax error until the real constants were filled in, and gdb commands must be typed inside gdb, not pasted into the shell.
- Two routes should agree. Static decoding and calling the function in gdb gave the same string.
