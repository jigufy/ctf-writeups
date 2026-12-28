---
layout: default
title: "The Silent Wheels — NxCTF Writeup"
---

# The Silent Wheels — NxCTF Writeup

**Category:** Hard Cryptography | **Points:** 950 | **Flag format:** `NxCTF{...}`

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

## 1. Challenge Summary

The challenge gives one file, `the-silent-wheels.txt`, containing intercepted radio traffic for three days. Each day has 10 messages. Each line has two 3-letter groups followed by a 160-letter ciphertext, for example:

```
WZA   YDH   GFIRP DXZPE EJGBW ...
```

The story hints point at an Enigma machine:

| Hint in the story | Meaning |
|---|---|
| "interchangeable wheels" | Rotors that can be swapped and reordered |
| "a panel where letters were paired together" | Plugboard (Steckerbrett) |
| "same letter never returns to itself" | Enigma never encrypts a letter to itself (reflector property) |
| "daily configuration rebuilt at midnight" | New rotors, rings and plugs each day |
| "settings for the following day concealed in an earlier message" | Each day's last message contains the next day's key |

Notes: `X` is a word separator in decoded text, and the decoded flag looks like `NXCTFX...` and must be reformatted to `NxCTF{...}`.

## 2. Initial Analysis

- 10 messages per day, 160 letters each.
- The index of coincidence (IC) per day is about 0.039, which is consistent with Enigma output and not with a simple substitution or Vigenère cipher.
- The two 3-letter groups change per message while the day key is shared, which suggests an indicator system: a clear start position plus an encrypted per-message key. This matches the post-1938 Wehrmacht procedure (Grundstellung in the clear, Spruchschlüssel encrypted under it).

The unknowns for day 1 were: rotor selection and order, ring settings, plugboard, and reflector. Without a plugboard, an IC scan is a standard ciphertext-only attack. With about 10 plugs the IC signal disappears, so the first step was to test the no-plug case.

## 3. Breaking Day 1

### 3.1 Rotor scan with unknown start positions

An Enigma implementation was written in C and used to scan a single message across:

- all ordered triples of rotors I–V (60 orders),
- ring settings for the middle and right rotors (the left ring can be absorbed into the start position),
- all 17,576 start positions,
- reflector B.

The score was the IC of the decrypted text. Random noise gave a maximum of about 0.054. The top result was 0.11, with: left II, middle IV, right I, reflector B, and a right ring of about 11.

Repeating the scan on other messages with the order fixed gave IC values of 0.11 to 0.18 and a consistent right ring near 11, so the rotor identification was real.

### 3.2 Why the output looked wrong

The best decrypts were mostly the letter `H`, with garbage elsewhere:

```
...AZGHHHHHHPHHHHHHILHHHIHHHWXACHBHHHHJHHHHHHHHBHHHHHHWHHHCHRHBWH
```

The explanation is that the plaintext is padded with `X` (the separator) to fill 160 letters, and the plugboard swaps `X` with `H`. For ciphertext letters that are not plugged, decrypting without the plugboard gives `P(plain)`, which is `H` wherever the plaintext is `X`. The padding decrypted cleanly while the English part, scrambled by the remaining plugs, did not.

### 3.3 Plugboard hill-climb

Quadgram statistics from English text (spaces mapped to `X`) were built, and the plugboard was hill-climbed on message 2 using the rotor state from the scan. The input-side plugboard is what matters, since output-side plugs do not change the IC. The climb converged to:

```
AM CV FR HX JP TZ
```

and produced readable plaintext:

```
SUPPLIESARRIVEATFOURTEENHUNDREDHOLDPOSITIONUNTILFURTHERORDERSRADIOSILENCEXXXXXX...
```

### 3.4 Recovering the exact rings and the indicator scheme

The scan could not pin down the ring settings because many (ring, start) combinations are equivalent over part of a message. The indicator gave the missing constraint. For each ring triple, the encrypted key was decrypted under the clear start and compared with the message start found by the scan:

- Group 1 is the clear start position (Grundstellung).
- Group 2 is the message key encrypted at that start.
- The message body is decrypted starting from the decrypted key.

Only a handful of ring triples were consistent, and one matched the scan's right ring of 11: rings B-Q-L (offsets 1, 16, 11).

### 3.5 Day 1 Key

| Item | Value |
|---|---|
| Rotors (left, middle, right) | II, IV, I |
| Reflector | B |
| Rings | B Q L (1, 16, 11) |
| Plugboard | AM CV FR HX JP TZ |

With this key all 10 messages decrypt to ordinary radio traffic. Message 10 contains the next key:

```
NEXT SET WHEELS FEATURES V THREE II X DAY TWO RINGS ARE D M T X PLUGS ARE BQ EK GU IP OS WY ZN
THE SECONDARY ARCHIVE BEGINS IMMEDIATELY
```

## 4. Day 2

Key read from day 1, message 10:

| Item | Value |
|---|---|
| Rotors | V, III, II |
| Reflector | B (C produced garbage) |
| Rings | DMT |
| Plugboard | BQ EK GU IP OS WY ZN |

All 10 messages decrypt. Message 10 holds the day-3 key:

```
NEXT SET WHEELS FEATURES I FIVE III X DAY THREE RINGS ARE R C F X PLUGS ARE AD GL HM NP QS UV WX
THE FINAL ARCHIVE FOLLOWS
```

## 5. Day 3 and the Flag

| Item | Value |
|---|---|
| Rotors | I, V, III |
| Reflector | B |
| Rings | RCF |
| Plugboard | AD GL HM NP QS UV WX |

The last message decodes to:

```
CONGRATULATIONS X THE FLAG IS NXCTF X [final flag material withheld]
```

Removing the `X` separators and reformatting `NXCTF` to the required format gives:

```
[flag withheld]
```

> The decoded text does not preserve letter case. The final flag material is withheld in this public edition.

## 6. Method Summary

1. Identify Enigma from the story hints and the flat IC.
2. Run a ciphertext-only scan (rotor order, rings, start positions) on one message and take the IC outlier.
3. Notice that the padding letter `X` is plugboard-swapped to `H`. This explained the strange H-heavy output and confirmed the rotors.
4. Hill-climb the plugboard with quadgram scoring to get readable plaintext.
5. Use the indicator relation (clear start, encrypted key) to fix the exact ring settings, then decrypt every message.
6. Read each day's last message for the next day's key, and repeat for days 2 and 3.

## 7. Lessons Learned

- A very high but "wrong-looking" IC can mean the machine is right and only the plugboard is wrong.
- Repeated padding is a free crib: it reveals the plug partner of the padding letter and shows which parts of the key state are correct.
- The indicator is a second, independent constraint and is the best way to resolve ring-setting ambiguity.
- Three days chained by hidden keys mean one early mistake blocks everything, so verify each day on all 10 messages before moving on.

## Appendix: Tools

- A C scanner (`scan.c`) for rotor order, rings and start positions with an IC score.
- A Python Enigma (`enig.py`) for decryption with rings, starts and plugboard.
- A Python quadgram plugboard hill-climber (`climb.py`) using English statistics with spaces mapped to `X`.
