---
layout: default
title: "The Clockwork Exfiltration — NxCTF Writeup"
---

# The Clockwork Exfiltration

**Category:** Forensics | **Difficulty:** Hard | **Points:** 748 | **Solves:** 19  
**Difficulty:** Not specified  
**Points:** Not specified  
**Flag format:** `NxCTF{...}`

## Challenge overview

A network-forensics challenge involving a packet capture with decoy flag-like strings, multiple protocols, and a concealed transfer. The intended evidence must be correlated across traffic types.

## Your investigation

Build a traffic timeline and group conversations by host and protocol. Treat plaintext flag-shaped strings as possible decoys; correlate DNS activity with the relevant data stream before testing a decryption hypothesis.

## Suggested areas to explore

- Inspect the supplied artifacts before making assumptions.
- Record observations and preserve the original evidence.
- Follow relationships between artifacts instead of treating each file or event in isolation.
- Verify conclusions using more than one independent clue.

## Submission

Submit the flag in the required `NxCTF{...}` format.

---

*This page intentionally does not contain a solution, flag, extraction script, answer-bearing command sequence, or intermediate flag. The challenge is yours to investigate.*
