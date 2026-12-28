---
layout: default
title: "Monday Mood V2 — CTF Writeup"
---

# Monday Mood V2 — CTF Writeup

**Category:** Miscellaneous / Steganography / File Carving | **Difficulty:** Medium  
**Difficulty:** Medium  
**Points:** 470  
**Flag format:** `NxCTF{...}`

## Challenge overview

A second image-forensics challenge involving a less obvious payload embedded in image data. Ordinary metadata and readable strings are not sufficient to explain the artifact.

## Your investigation

Compare file-level clues with the underlying pixel representation. Consider bit-plane or least-significant-bit techniques, and validate any recovered data rather than relying on a single heuristic.

## Suggested areas to explore

- Inspect the supplied artifacts before making assumptions.
- Record observations and preserve the original evidence.
- Follow relationships between artifacts instead of treating each file or event in isolation.
- Verify conclusions using more than one independent clue.

## Submission

Submit the flag in the required `NxCTF{...}` format.

---

*This page intentionally does not contain a solution, flag, extraction script, answer-bearing command sequence, or intermediate flag. The challenge is yours to investigate.*
