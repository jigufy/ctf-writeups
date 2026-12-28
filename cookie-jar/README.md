---
layout: default
title: "Cookie Jar — Netanix CTF Writeup"
---

# Cookie Jar — Netanix CTF Writeup

**Category:** Web | **Difficulty:** Easy
**Points:** 300
**Environment:** Garuda Linux · Fish Shell · Python 3 · cURL

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

## 1. Challenge Overview

The challenge presented a fictional cookie-ordering website called Himal Cookie Jar. The application tracked customer orders and contained a secret recipe accessible only to staff members. The objective was to investigate the authentication mechanism, identify the access-control weakness, and retrieve the protected information.

## 2. Initial Reconnaissance

The website was accessed with cURL, and its cookies were saved for inspection:

```fish
set TARGET "https://i79bad96ddc11.chall.netanixctf.xyz"
curl -isk -c cookies.txt "$TARGET/" -o response.html
```

The application used a cookie named `jar`. After decoding its Base64 value, the cookie contained:

```json
{
  "uid": 1001,
  "name": "guest",
  "role": "customer"
}
```

This suggested that identity and authorization information were stored in a client-controlled cookie.

## 3. Identifying the Vulnerability

A request to the administrative endpoint using the original cookie returned HTTP 403. The application appeared to make its authorization decision using the `role` contained in the cookie.

```fish
curl -isk "$TARGET/admin" \
  -H "Cookie: jar=<original_cookie>"
```

**Finding:** The application trusted client-controlled authorization data. If the cookie was not integrity-protected, changing its role could allow privilege escalation.

## 4. Forging the Administrative Cookie

The cookie value was Base64-encoded JSON. A replacement cookie was constructed with an administrative role:

The cookie is Base64-encoded JSON. Decode the existing value, inspect the fields that control identity and authorization, and determine whether the application verifies the cookie's integrity. Then construct a test value with a changed role and observe whether the server trusts the client-supplied data. The exact forged-cookie generator is left as an exercise.

The forged cookie represented:

```json
{
  "uid": 1,
  "name": "Bishal",
  "role": "admin"
}
```

The forged cookie was supplied to the administrative endpoint:

```fish
curl -isk "$TARGET/admin" \
  -H "Cookie: jar=$COOKIE"
```

The server returned HTTP 200, indicating that administrative access had been obtained.

## 5. Retrieving the Protected Recipe

The protected order endpoint was accessed using the forged cookie. The final request and response are omitted here because that response contains the flag directly. The important observation is that the server returned the protected Order #1337 — SECRET RECIPE after accepting the modified cookie.

**Cookie Jar — Final Flag**

```
[flag withheld]
```

## 6. Security Analysis

The application relied on a client-controlled cookie to determine user identity and authorization privileges. Because the cookie could be modified without a server-verifiable integrity check, an attacker could change the role and impersonate an administrator.

- Store authorization information on the server whenever possible.
- Use securely signed session cookies and validate their integrity.
- Validate user privileges on every protected endpoint.
- Never trust a role supplied directly by the client.
- Use appropriate session expiration and rotation mechanisms.
