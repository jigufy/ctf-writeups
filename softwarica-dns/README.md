---
layout: default
title: "The Image Knows — Softwarica DNS CTF Writeup"
---

# The Image Knows: Softwarica DNS CTF

jigufy · 1 January 2027

## Summary

A mixed challenge that chains image metadata, web source inspection,
Base64, hidden document text and a custom Python decoder. Despite the
repository name, this solve path needed no DNS queries. The flag, and
every value that would reveal it directly, is redacted.

**Flag:** softwarica{\[REDACTED\]}

## 1. Image metadata

The starting file was the-image-knows.jpg, a “TRY HARD” graphic. A JPEG
comment segment near the start of the file held a URL:

https://acegod1234.github.io/softwarica-dns-ctf

It can be read with `strings the-image-knows.jpg | head` or `exiftool the-image-knows.jpg`.

## 2. Web source

The page showed a long story telling the reader to look deeper. Two HTML
comments at the bottom pointed to /youfinallygothere and /script.py.

The shell was fish, so the variable is set with set, not base=:

```
set base https://acegod1234.github.io/softwarica-dns-ctf
curl -iL $base/youfinallygothere
curl -iL $base/script.py
```

## 3. Base64

The first file was Base64 text:

```
curl -sL $base/youfinallygothere | base64 -d
```

It decoded to a Google Docs link wrapped in the flag format. This was a
pointer to the next stage, not the flag. Link: \[REDACTED\]

## 4. Hidden document text

The document visibly contained only the line “YOU HAVE ZERO BALL
KNOWLEDGE”. The PDF export showed nothing else, so the next step was to
download the .docx and unpack it:

```
unzip -o *ZERO*.docx -d ball
cat (find ball -name '*.xml') | sed 's/<[^>]*>/\n/g' | grep -v '^\s*$'
```

word/header1.xml contained an encoded string formatted as hidden text
(\<w:vanish/\>). Encoded value: \[REDACTED\]

## 5. Custom decoder

script.py reverses a four-step encoding:

1.  Reverse the string.

2.  Undo a character substitution over the URL-safe Base64 alphabet.

3.  Base64-decode the result.

4.  Decompress it with zlib.

Running python script.py and entering the hidden string printed the
flag: softwarica{\[REDACTED\]}

## Takeaways

- Check file metadata and comment segments, not just what an image
  shows.

- Read page source and the raw response, not only the rendered page.

- An exported PDF can drop hidden content, so inspect the original file.

- Read an unfamiliar script before running it.
