---
layout: default
title: "Obsidian — Reverse Engineering Writeup"
---

# Obsidian — Reverse Engineering Writeup

**Category:** CTF Challenge  
**Difficulty:** Hard  
**Points:** 1000  
**Flag format:** `NxCTF{...}`

## Challenge overview

A reverse-engineering challenge where the intended analysis path involves inspecting a program's behavior and recovering a value needed to interact with a remote service. Anti-debugging behavior makes the environment part of the puzzle.

## Your investigation

Start with static inspection, then compare behavior under different execution conditions. Pay attention to integrity checks and distinguish the local analysis artifact from the remote validation step.

## Suggested areas to explore

- Inspect the supplied artifacts before making assumptions.
- Record observations and preserve the original evidence.
- Follow relationships between artifacts instead of treating each file or event in isolation.
- Verify conclusions using more than one independent clue.

## Submission

Submit the flag in the required `NxCTF{...}` format.

---

*This page intentionally does not contain a solution, flag, extraction script, answer-bearing command sequence, or intermediate flag. The challenge is yours to investigate.*
