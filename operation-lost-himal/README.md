---
layout: default
title: "Operation Lost Himal — Netanix CTF Writeup"
---

# Operation Lost Himal — Netanix CTF Writeup

**Category:** OSINT | **Difficulty:** Medium
**Points:** 488

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

## Challenge

Trekking blogger Sanjay Thapa went silent three weeks ago. His last public post was a photo taken from a rooftop in Boudha, and his family says he was about to meet someone. Given a photo (`operation-lost-himal.jpg`) and the handle `himal-ghost05`, find where he posted from, where he planned to meet, and the code he left behind. Flag format: `NxCTF{place1_place2_code}`.

## Summary of the Solve Path

1. The photo shows Boudhanath Stupa from a rooftop, so place 1 is a rooftop restaurant facing the stupa.
2. Username enumeration on `himal-ghost05` led to a GitHub account.
3. The `trail-notes` repo had a deleted `meeting.md` containing a Plus Code.
4. The Plus Code decoded to Hyatt Regency Kathmandu, place 2.
5. The same note referenced a gist whose content was the code.

## Step 1: The Photo

The image is a high-angle view of Boudhanath Stupa in Kathmandu at dusk: white dome, golden spire with the Buddha eyes, prayer flags, and a flat roof in the foreground. That tells us the post came from a rooftop with a stupa view.

Forensics on the file found nothing hidden. It is actually a WebP image with a `.jpg` extension; it has no EXIF, XMP or GPS metadata, nothing is appended after the image data, and the LSB bits look like ordinary noise.

```bash
file operation-lost-himal.jpg
exiftool operation-lost-himal.jpg
strings -n 6 operation-lost-himal.jpg | grep -i nxctf
binwalk operation-lost-himal.jpg
```

So the photo only gives the area, and the rest comes from the handle.

## Step 2: Finding the Account

The Wayback Machine had no Instagram snapshot, so username enumeration was run across sites:

```bash
sherlock himal-ghost05 himal_ghost05 himalghost05
maigret himal-ghost05
```

Sherlock returned many likely false positives (TikTok, Giphy and others). Maigret's two hits, GitHub and GitHub Gist, were the useful ones.

The GitHub profile `github.com/himal-ghost05` is named Sanjay Thapa, with the bio "Trekker. Trail notes. Kathmandu.", a vacation status, and an account created on Nov 25, 2026.

## Step 3: The Gist (the Code)

The account's only gist, `ledger-key.txt`, contains:

```
MDA1NQ==
```

```bash
echo MDA1NQ== | base64 -d
# 0055
```

The code is `0055`. The gist has a single commit, so it was never edited.

## Step 4: The Repo History (the Meeting Place)

The `trail-notes` repo shows only a README, but it has 11 commits. Cloning it and reading the history exposed deleted files:

```bash
git clone https://github.com/himal-ghost05/trail-notes.git
cd trail-notes
git --no-pager log --all --format='%h %s'
git --no-pager log --all --follow -p -- meeting.md
```

`travel-tips.md`, `temp-test-a.md` and `temp-test-b.md` were decoys. The important file was `meeting.md`, created, edited and then deleted in a commit titled "mistake":

```
# Meeting: permit source

Place: 7MV7P9C4+VWM
Time: 17:30
Ask for the corner table.
Ledger key: https://gist.github.com/himal-ghost05/<GIST_ID>
Do not message. Do not call.
```

Two things came out of this. The place is given as a Plus Code, and the "Ledger key" line points at the gist, which confirms `0055` is the code.

## Step 5: Decoding the Plus Code

`7MV7P9C4+VWM` is a full 11-digit Open Location Code. Decoding it gives about 27.72221°N, 85.35730°E, in Taragaon next to Boudha. Searching Google Places at that point returned Hyatt Regency Kathmandu at 27.72208°N, 85.35693°E, roughly 4 m away. That is place 2.

The decoder was checked against two known Plus Codes from nearby places before relying on it.

## Step 6: Place 1

Place 1 is the rooftop in the photo. Several Boudha restaurants have a stupa view, including Caravan Cafe & Rooftop, Caffeophilia, FiLLi Cafe and Malaya Rooftop. Based on a hint that the first place is the famous restaurant, Roadhouse Cafe, Boudha was chosen. It is the best-known cafe opposite the stupa, with about 3,850 Google reviews, and its reviews mention the stupa view.

> Note: this step was resolved by the hint and by popularity, not by matching the photo's angle to the rooftop. For a fully rigorous solve, compare the photo with Roadhouse's rooftop photos on Google Maps, or run a reverse image search.

## Lessons Learned

- File extensions lie. Run `file` before anything else.
- Deleted files stay in git history. `git log --all -p` is always worth running.
- Plus Codes are just coordinates. They can be decoded offline and matched against Maps data.
- A "mistake" commit is often where the secret is.
- Treat Sherlock hits as leads, not facts, and confirm them with a second tool such as Maigret.
