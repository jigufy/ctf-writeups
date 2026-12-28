---
layout: default
title: "Monday Mood V2 — CTF Writeup"
---

# Monday Mood V2 — CTF Writeup

**Category:** Miscellaneous / Steganography / File Carving | **Difficulty:** Medium
**Points:** 470

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

Sequel to [monday-mood](../monday-mood/README.md) — same investigator, same environment.

## Challenge Overview

The second challenge builds on the first. LSB extraction reveals a password clue rather than the final flag. A separate ZIP archive is appended after the PNG's normal end marker; recovering and decrypting that archive reveals the flag.

Input file: `final_final_v3.png`

## Initial Inspection

```bash
file final_final_v3.png
exiftool final_final_v3.png
strings -a final_final_v3.png
```

The file was identified as a 1280 × 914, 8-bit RGB PNG. Metadata and ordinary string inspection did not directly reveal the flag.

## Layer 1 · Recover the Password Clue

```bash
python -c 'from PIL import Image; import numpy as np;
a=np.array(Image.open("final_final_v3.png")); b=np.packbits(a.reshape(-1)&1,
bitorder="big").tobytes(); print(repr(b[:100]))'
```

The extracted bytes began with `NXLSB1`. The four-byte big-endian length field was `0x11` (17 bytes), followed by the text used as the ZIP password:

```
comedy_archive_42
```

## Layer 2 · Inspect the PNG Structure

PNG files are made of chunks. Each chunk contains a length, a four-byte chunk type, the chunk data, and a CRC. The `IEND` chunk marks the logical end of the PNG image. In this challenge, additional bytes followed `IEND`.

The appended data was 233 bytes long and began with the signature `50 4B 03 04`, identifying a ZIP local file header.

## Layer 3 · Carve the Appended ZIP

PNG files are chunk-based. Walk the chunk structure from the PNG signature, accounting for each length field, type, data, and CRC. The appended data begins immediately after the PNG's `IEND` chunk; carve that trailing region and identify its file format before proceeding. Reconstruct the parser yourself rather than relying on a supplied extraction script.

The bytes after `IEND` were written to `hidden.zip`. The archive contained `payload.txt` and was password-protected.

## Layer 4 · Decrypt the ZIP

```bash
unzip -P comedy_archive_42 hidden.zip
```

The password recovered from the LSB payload successfully unlocked the archive. The extracted text file contained the final value.

> The extracted text file contains the final value; the direct display command is omitted.

## Key Takeaways

This challenge combines LSB steganography, custom header parsing, PNG chunk analysis, ZIP signature identification, file carving, and password-protected archive extraction. The clue from one layer is necessary to complete the next.

## Challenge Comparison

| Feature | Monday Mood | Monday Mood V2 |
|---|---|---|
| Difficulty | Easy | Medium |
| Input | PNG image | PNG image |
| LSB steganography | Yes | Yes |
| `NXLSB1` header | Yes | Yes |
| Hidden payload | Final flag | ZIP password clue |
| Appended archive | No | Yes |
| File carving | No | Yes |
| ZIP decryption | No | Yes |

## Tools and Commands

| Tool | Use in the investigation |
|---|---|
| ExifTool | Inspect image metadata and file properties |
| Python | Parse binary data and automate extraction |
| Pillow | Load PNG image pixels |
| NumPy | Extract and pack RGB least significant bits |
| Binwalk | Scan files for embedded signatures (optional supporting tool) |
| Strings | Search for readable strings in binary files |
| Unzip | Extract the password-protected archive |

## Conclusion

Monday Mood introduces a straightforward LSB-based extraction where the hidden payload is the flag itself. Monday Mood V2 increases the difficulty by using the same pixel-level technique to reveal a password, then requiring PNG structure analysis and ZIP carving to recover the final message.

Together, the challenges show why digital forensic analysis should examine both a file's visible content and its underlying binary structure. A useful clue may be hidden in pixels, while another payload may be concealed beyond the file format's expected end.
