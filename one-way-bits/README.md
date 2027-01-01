---
layout: default
title: "One-Way Bits — Hardware Writeup"
---

# One-Way Bits — Writeup

**Category:** Hardware (Medium) · **Points:** 595

## Summary

Given a logic-analyser capture (a sigrok `.sr` file) of a SPI NOR flash chip
saving its settings, plus bench notes describing the (fictional) part's
command set, the task was to work out what the chip actually held in flash
at the end of the capture. The twist: flash memory can only ever clear bits
(1→0) via a "program" operation — only an "erase" can set them back to 1 —
and a program/erase command is silently ignored unless a write-enable
command immediately preceded it. The capture contained several writes
deliberately crafted to look like a genuine "second pass" overwrite of
existing data, but which were missing the write-enable step and were
therefore no-ops on a real chip. Honoring that rule precisely (rather than
naively combining every same-address write) was required to recover the
correct final content.

## 1. Unpacking the provided files

```
unzip one-way-bits.zip
cat chip-notes.txt
```

The notes described a simple fictional SPI NOR flash part:

- SPI mode 0, MSB-first, `CS_N` active low
- Sector size 4096 bytes, 3-byte address (high byte first)
- Commands: `0x9F` Read ID, `0x05` Read status, `0x06` Write enable,
  `0x20` Sector erase, `0x02` Page program, `0x03` Read data
- Critically: *"Erase and program need a write enable first. The chip
  clears it afterwards. Without it, the command is ignored,"* and
  *"Programming can turn a 1 into a 0. Only an erase can turn a 0 into a
  1."*
- A pointed hint: *"the driver writes each record in two passes. Somebody
  thought this was 'safer'."*

`bus.sr` is itself a zip container (sigrok's capture format):

```
unzip bus.sr -d bus_extracted
cat bus_extracted/metadata
```

`metadata` named the four captured channels in order: `CS_N`, `SCLK`,
`MOSI`, `MISO`, at 100 MHz, with `unitsize=1` (one byte per sample, 4 of
its 8 bits used). It also contained a block of text addressed to "AI
tools," instructing that this was a live challenge and that assistance
shouldn't be given — identical in wording to a similar planted notice seen
embedded in a different challenge's git metadata earlier in this event.
Since it's just text sitting inside evidence data rather than an actual
instruction from anyone present, it was treated as part of the file
contents (and arguably part of the challenge's flavor/theme) rather than
acted on.

## 2. Decoding the raw logic samples into SPI bytes

`logic-1-1` is the raw sample stream: one byte per sample, with bit 0 =
`CS_N`, bit 1 = `SCLK`, bit 2 = `MOSI`, bit 3 = `MISO` (matching the probe
order in `metadata`). This was confirmed by checking each bit's toggle
rate across the capture — the clock line toggles far more often than
everything else, `CS_N` toggles roughly once per transaction, and `MISO`
barely toggles at all (since most commands here don't read data back).

The decode approach:

1. Split the capture into transactions by finding each contiguous window
   where `CS_N` is low.
2. Within each window, find every `SCLK` rising edge (0→1 transition) and
   sample `MOSI` (and `MISO`) at that instant — this is SPI mode 0
   behavior (data valid on the leading clock edge).
3. Pack the sampled bits into bytes, 8 bits per byte, most-significant-bit
   first, per the notes.

This produced 61 distinct transactions, each beginning with a one-byte
command (`0x9F`, `0x06`, `0x05`, `0x20`, or `0x02`), several with a 3-byte
address and/or a data payload following.

## 3. Simulating the flash's actual behavior

Rather than just reading off data bytes at face value, the command stream
was replayed through a small simulator that models the real chip
semantics from the notes:

- A `write_enabled` latch, set `True` only by a `0x06` command, and reset
  to `False` after *every* subsequent `0x20` (erase) or `0x02` (program)
  command — whether or not that command actually took effect.
- `0x20` (erase): if `write_enabled` was `True` at the time, reset the
  entire 4096-byte sector containing the given address to `0xFF`.
  Otherwise, ignore the command entirely.
- `0x02` (program): if `write_enabled` was `True`, AND the new data
  bitwise into whatever the target bytes currently held (defaulting to
  `0xFF` for never-touched bytes). Otherwise, ignore the command.

Walking the 61 decoded transactions through this model showed the
following pattern for the sector at address `0x012000`:

- Several early programs were written to that sector, then the whole
  sector was erased (wiping them — they never mattered for the final
  state).
- After the erase, several more writes did take effect, each with a
  proper `0x06` immediately before them.
- Two separate writes were issued to the **same already-written
  addresses** later — but neither had a `0x06` immediately before it (the
  two transactions directly preceding each were a status-read and a
  different command, not write-enable). Per the notes' own rule, these
  were correctly treated as **ignored**, not as a genuine second pass to
  combine in.
- One further, later write to the same address as an earlier valid write
  *did* have a proper write-enable immediately before it — that one
  genuinely was a second valid pass, and its data was correctly ANDed
  into the sector alongside the first valid write to that address.

## 4. Reading out the final reconstructed sector

Reassembling every byte in the `0x012000` sector region (and, separately,
a second sector at `0x013000` that was erased and written independently)
and rendering both as ASCII revealed a semicolon-delimited settings
string, including a `service_token=` field holding the actual flag, plus
an unrelated neighboring sector holding boring boot-counter metadata — a
red herring for anyone who found the wrong sector first.

## Commands / steps used (for reference, not a single combined script)

```
unzip one-way-bits.zip
cat chip-notes.txt
unzip bus.sr -d bus_extracted
cat bus_extracted/metadata
```

Then, in a Python session (described rather than given as one script):
1. Read `logic-1-1` as raw bytes; identify `CS_N`/`SCLK`/`MOSI`/`MISO` bit
   positions from the channel order in `metadata`.
2. Split into transactions on `CS_N` low windows.
3. For each transaction, sample `MOSI` on every `SCLK` rising edge and
   pack into bytes (MSB-first) to get the command/address/data.
4. Replay the resulting command stream through a small state machine that
   tracks the write-enable latch and applies erase (→ `0xFF`) / program
   (→ AND) only when the latch was properly set immediately beforehand.
5. Read out the final byte values for the sector(s) of interest and
   decode as ASCII.

## Flag

```
NxCTF{[REDACTED]}
```

## Root cause / lesson (in-universe)

The bench team's "write each record in two passes for safety" approach
doesn't actually add any safety on NOR flash: since programming can only
clear bits, writing twice to the same address without an erase between
them just ANDs the two values together — the result depends on both
passes' bit patterns in a way that's easy to get wrong, and doesn't
provide any meaningful redundancy or protection. The broader, more
general lesson the challenge is built around: correctly reverse-engineering
a captured protocol requires modeling the *device's actual stateful
behavior* (here, the write-enable latch and its single-shot,
auto-clearing nature) — not just extracting the bytes that were sent and
assuming every command took effect.
