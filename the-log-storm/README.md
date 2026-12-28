---
layout: default
title: "The Log Storm — NxCTF Writeup"
---

# The Log Storm

**Category:** Forensics | **Difficulty:** Hard | **Points:** 716 | **Solves:** 25  
**Difficulty:** Not specified  
**Points:** Not specified  
**Flag format:** `NxCTF{...}`

## Challenge overview

A log-analysis challenge in which routine traffic obscures a small number of unusual requests. The important event is identifiable through behavioral anomalies and careful parsing.

## Your investigation

Establish a baseline for normal traffic, then compare rare user agents, unusual status codes, source addresses, and request parameters. Decode suspicious values only after identifying the anomalous event.

## Suggested areas to explore

- Inspect the supplied artifacts before making assumptions.
- Record observations and preserve the original evidence.
- Follow relationships between artifacts instead of treating each file or event in isolation.
- Verify conclusions using more than one independent clue.

## Submission

Submit the flag in the required `NxCTF{...}` format.

---

*This page intentionally does not contain a solution, flag, extraction script, answer-bearing command sequence, or intermediate flag. The challenge is yours to investigate.*
