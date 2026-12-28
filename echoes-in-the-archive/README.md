---
layout: default
title: "Echoes in the Archive — Netanix CTF Writeup"
---

# Echoes in the Archive — Netanix CTF Writeup

**Category:** Misc / Forensics | **Difficulty:** Medium | **Points:** 600 | **Flag format:** `NxCTF{...}`

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

## Challenge

During a routine migration, the ops team exported twelve diagnostic snapshots from the alpha node. Every snapshot says the system is healthy, yet the backup job flagged the export as anomalous and refused to delete the source. Nobody can say why. Find what the archive is holding on to.

Attachment: `echoes-in-the-archive.zip`, which contains `node_01.log` to `node_12.log`.

## TL;DR

The flag is hidden in the differences between consecutive snapshots, not in any single file. Only the `signature` and `digest` fields carry data. Diff each field across every consecutive pair, take one character per changed span, join `signature` then `digest` for each transition, and base64-decode the 44-character result.

## 1. Recon

Each log is about 35 lines of filler: INFO messages, METRIC values, worker status, peer round-trip times and uptimes. The only lines that look like data are the six `[SYNC]` records per file:

```
[SYNC] seq=40210 checkpoint=ff79379e
[SYNC] seq=40211 build=2Xjkq+vlBDeQwEHd7U3qnwpIF6
[SYNC] seq=40212 digest=s8UDqxAltkCE6sRUiS+hQngxFy5BxF
[SYNC] seq=40213 session=I+pxIlFDrXFUFUFn1zUic/CA+w
[SYNC] seq=40214 token=J5bRONWH5LplsqcWyJGFjczK
[SYNC] seq=40215 signature=s+QfgPdT1ZcCWf/XRc0J8X5xn9d2z+PM
```

Observations:

- `seq` runs unbroken from 40210 to 40281 across the twelve files.
- `checkpoint` (8 hex characters) and `token` (24 base64 characters) are completely different in every snapshot.
- `build`, `digest`, `session` and `signature` are near-copies that shift by a character or two each time.
- The collector version changes from 2.4.1 to 2.4.2 at snapshot 7, and the locale alternates between `en_GB` and `en_US` (with matching `-isation` / `-ization` spelling). These turned out to be distractions.

## 2. Dead Ends

Before finding the channel, the following were ruled out:

- `checkpoint` and `token` as payload: the tokens decode to random bytes. XOR with single bytes and keys such as `alpha`, `echo` and `NxCTF` gave nothing readable.
- Hashes: the `checkpoint` is not a CRC32, MD5, SHA-1 or SHA-2 hash of its own file, of any single field, or of another file. No hash chain was found from one snapshot's `token` or `checkpoint` to the next.
- Hidden bytes: no odd whitespace, non-ASCII bytes or line-ending tricks.
- Timing and layout: timestamp gaps (decoded as ternary and parity bits), line positions, metric values and worker active/idle patterns decoded to nothing.
- Diffing against snapshot 1: diffing every snapshot against the first one just produces a cumulative random walk that looks like noise.

The lesson: the signal is not in any one file, and not in the difference from one reference file. It is in the step-by-step changes.

## 3. The Key Observation

The challenge text points at "comparing" the files, and the hints were "don't inspect each file independently" and "only two of them carry the message, and they take turns." Diffing consecutive pairs of snapshots for each of the four drifting fields shows:

| Field | Changed spans per transition |
|---|---|
| `digest` | exactly 2, every time |
| `signature` | exactly 2, every time |
| `build` | 1 to 3, varies |
| `session` | 1 to 3, varies |

A fixed count of changes is a strong tell, so `digest` and `signature` are the carriers and `build` and `session` are decoys. "They take turns" means the order within each transition matters: `signature` first, then `digest`.

## 4. Extraction

For each of the 11 consecutive pairs, diff `signature` and then `digest`, and for each changed span take exactly one character:

- insert or replace: the new character
- delete: the old character

Taking both the old and new characters of a replace is the easy mistake and produces garbage.

That gives 4 characters per transition, 44 in total:

| Transition | signature | digest |
|---|---|---|
| 1 → 2 | Tn | hD |
| 2 → 3 | VE | Z7 |
| 3 → 4 | dG | gz |
| 4 → 5 | Xz | Nj |
| 5 → 6 | aD | Az |
| 6 → 7 | NV | 80 |
| 7 → 8 | cj | Nf |
| 8 → 9 | dG | gz |
| 9 → 10 | X3 | Mx |
| 10 → 11 | Z2 | 40 |
| 11 → 12 | bH | N9 |

Concatenated stream:

> `[reconstructed final stream withheld]`

The first characters decode to `NxCTF{`, which confirms the extraction is correct before decoding the rest.

## 5. Decoding

Standard base64 decoding of the stream gives the flag:

> The decoded final value is intentionally withheld.

## 6. Reconstructing the stream

The solution comes from comparing each consecutive snapshot rather than treating each log as an isolated file.

1. Put the supplied `node_*.log` files in sequence order. Confirm the sequence using the embedded sequence numbers rather than relying only on filenames.
2. Extract the `signature` and `digest` values from each snapshot.
3. Compare each field with its value in the next snapshot. Focus on inserted, replaced, and deleted spans; unchanged text is not part of the changing stream.
4. Record the changed characters in transition order. The two carrier fields alternate, so preserve both the file order and the field order.
5. Decode the reconstructed stream only after checking that its length and character set are consistent with the encoding suggested by the evidence.

Useful tools include `grep` or `rg` for locating the `[SYNC]` records, a text diff tool for inspecting transitions, and a small local script of your own to compare the fields. The important part is deriving the extraction rule from the repeated pattern—not running a prewritten solver.

## 7. Takeaways

- When every file looks healthy but the set is flagged anomalous, look at what changes between files, not inside them.
- A field that changes by exactly the same number of spans every time is likely a deliberate carrier; fields with irregular change counts are likely noise.
- Random-looking fields (`checkpoint`, `token`) can be pure decoys. Don't sink time into decrypting them without evidence.
- Order matters in stream extraction: the carriers alternate, so concatenation order has to match.

## Credits

The diff-per-transition approach and the one-character-per-span rule come from a published solution by Alone on Medium. The extraction was reproduced independently against the provided logs and confirmed to yield the expected final value.
