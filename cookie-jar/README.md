---
layout: default
title: "Cookie Jar — Netanix CTF Writeup"
---

# Cookie Jar — Netanix CTF Writeup

**Category:** Web Exploitation | **Target:** `https://i79bad96ddc11.chall.netanixctf.xyz`  
**Difficulty:** Easy  
**Points:** 300  
**Flag format:** `NxCTF{...}`

## Challenge overview

A web application uses a client-side cookie to represent session information. The challenge tests whether the server can trust that information without independently protecting its integrity.

## Your investigation

Examine the session cookie's structure and the server's authorization decisions. Distinguish encoding from integrity protection, and test assumptions about client-controlled identity data.

## Suggested areas to explore

- Inspect the supplied artifacts before making assumptions.
- Record observations and preserve the original evidence.
- Follow relationships between artifacts instead of treating each file or event in isolation.
- Verify conclusions using more than one independent clue.

## Submission

Submit the flag in the required `NxCTF{...}` format.

---

*This page intentionally does not contain a solution, flag, extraction script, answer-bearing command sequence, or intermediate flag. The challenge is yours to investigate.*
