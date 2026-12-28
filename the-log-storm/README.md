---
layout: default
title: "The Log Storm — NxCTF Writeup"
---

# The Log Storm — NxCTF Writeup

**Category:** Forensics | **Difficulty:** Hard | **Points:** 716 | **Solves:** 25

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

## Challenge Description

A busy server dumped a storm of about 150,000 Apache combined-log lines, laced with tampered/scanner noise and a decoy "encrypted blob." Exactly one request is the real anomaly.

Provided file: `the-log-storm.zip`, containing `access.log` (about 25 MB, CRLF line endings).

## Overview

The task is to find one needle in a very large Apache access log. Two things are built to mislead you: scanner traffic (sqlmap, nikto) and a fake "encrypted" blob. The approach is to look for what is statistically rare in the log, since real traffic is repetitive and the anomaly is not.

## Step 1: Get a Feel for the Data

```bash
unzip the-log-storm.zip
wc -l access.log
head -5 access.log
```

The file has 150,004 lines in standard Apache combined format. The lines are the usual mix of GETs, POSTs and HEADs against a fake e-commerce site (`/products`, `/cart`, `/login`, ...).

## Step 2: Find What Is Rare

In a log this size, normal values repeat tens of thousands of times. The anomaly should show up as a value with a count of 1.

**Status codes:**

```bash
awk '{print $9}' access.log | sort | uniq -c | sort -rn
```

| Count | Status |
|---|---|
| 75351 | 200 |
| 12575 | 403 |
| 12502 | 302 |
| 12471 | 301 |
| 12437 | 500 |
| 12413 | 304 |
| 12254 | 404 |
| 1 | 418 |

A single `418 I'm a teapot` stands out. No normal web app returns it.

**User agents:**

```bash
awk -F'"' '{print $6}' access.log | sort | uniq -c | sort -rn
```

Seven user agents account for almost all traffic (Firefox, Chrome, Safari/iPhone, Googlebot, curl, python-requests). Three show up only a handful of times: `stormbot/1.0` (2), `sqlmap/1.7` (1) and `nikto/2.5` (1).

**Request paths:**

```bash
awk -F'"' '{split($2,a," "); sub(/\?.*/,"",a[2]); print a[2]}' access.log | sort | uniq -c | sort -rn
```

About 21 paths make up the entire log, each hit thousands of times. Only three paths appear exactly once: `/internal/export`, `/debug/teapot` and `/admin/debug`.

## Step 3: Pivot on the Suspicious IP

```bash
grep -n -E '" 418 |stormbot|sqlmap|nikto|45\.13\.37\.7' access.log
```

| Line | Request | Notes |
|---|---|---|
| 39773 | POST `/internal/export` from 45.13.37.7, status 403, UA sqlmap/1.7 | Scanner noise |
| 43384 | GET `/debug/teapot?token=NxCTF%7B...%7D`, status 418, UA stormbot/1.0 | **The anomaly** |
| 62447 | GET `/admin/debug?blob=...`, status 200, UA stormbot/1.0 | Decoy blob |
| 71751 | GET `/search?q=../../etc/passwd` from 10.0.0.66, status 404, UA nikto/2.5 | Scanner noise |

Three of the four lines come from `45.13.37.7`, which is also the only IP that appears more than twice in the whole log. Every other IP is essentially unique.

## Step 4: The Decoy

The request at line 62447 carries a URL-encoded blob:

```
%3F%40A60E9%3AD03%3D%4030%3AD020564%40J0%3C66A08C6AA%3A%3F80E960DE%40C%3E
```

URL-decoding gives:

```
?@A60E9:D03=@30:D020564@J0<66A08C6AA:?80E960DE@C>
```

The characters all sit in the printable ASCII range 33 to 126, which is the signature of ROT47:

```python
def rot47(s):
    return ''.join(chr(33 + (ord(c) - 33 + 47) % 94) if 33 <= ord(c) <= 126 else c for c in s)
```

The result is:

```
nope_this_blob_is_a_decoy_keep_grepping_the_storm
```

So the blob confirms it is a decoy and nudges you to keep grepping.

## Step 5: The Real Anomaly

The single 418 request is:

```
45.13.37.7 - - [14/Nov/2026:03:14:07 +0000] "GET /debug/teapot?token=NxCTF%7B[withheld]%7D HTTP/1.1" 418 42 "-" "stormbot/1.0"
```

The `token` parameter is URL-encoded. Decoding `%7B` as `{` and `%7D` as `}` reveals the final value; its contents are withheld:

```
[flag withheld]
```

## Takeaways

- Look for rarity, not content. In a synthetic or real log, noise is repetitive. A status code, user agent or path with a count of 1 is almost always the signal.
- Treat the "encrypted" blob with suspicion. It was labeled a decoy in the challenge text, and decoding it (ROT47) proved it.
- Remember to URL-decode. Flags in query strings are often percent-encoded, so a plain `grep NxCTF` would miss it because the braces are `%7B` and `%7D`.
- Mind the line endings. The file uses CRLF, which can break regexes anchored on `$`.
