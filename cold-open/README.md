---
layout: default
title: "COLD OPEN — Netanix CTF Writeup"
---

# COLD OPEN — Netanix CTF Writeup

**Category:** Web Exploitation | **Target:** `https://i18c7517c8e13.chall.netanixctf.xyz`  
**Difficulty:** Not specified  
**Points:** Not specified  
**Flag format:** `NxCTF{...}`

## Challenge overview

A web challenge built around an application that exposes a GraphQL interface and uses token-based authentication. The investigation concerns how the application handles identity, signing material, and server-side template behavior.

## Your investigation

Inspect the web application's public behavior and exposed interfaces. Consider how authentication tokens are validated, whether trust boundaries are sound, and what server-side features may be reachable through user-controlled input.

## Suggested areas to explore

- Inspect the supplied artifacts before making assumptions.
- Record observations and preserve the original evidence.
- Follow relationships between artifacts instead of treating each file or event in isolation.
- Verify conclusions using more than one independent clue.

## Submission

Submit the flag in the required `NxCTF{...}` format.

---

*This page intentionally does not contain a solution, flag, extraction script, answer-bearing command sequence, or intermediate flag. The challenge is yours to investigate.*
