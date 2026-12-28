---
layout: default
title: "Monday Mood — CTF Writeup"
---

# Monday Mood — CTF Writeup

**Category:** Miscellaneous / Steganography | **Difficulty:** Easy
**Points:** 187

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

Part of a two-challenge set (Monday Mood / Monday Mood V2) — see [monday-mood-v2](../monday-mood-v2/README.md) for the sequel.

## Challenge Overview

The challenge supplied a PNG image (`monday_mood.png`) that appeared ordinary. The goal was to inspect the image and recover information concealed in its pixel data.

## Initial Inspection

ExifTool identified a 1280 × 914, 8-bit RGB PNG. Metadata did not expose the flag, so the investigation moved to the image's pixel values.

```bash
exiftool monday_mood.png
```

## LSB Extraction

The least significant bit (LSB) of each RGB channel was extracted and packed into bytes. This is a common steganographic technique because changing a channel's lowest bit generally has little visible effect on the image.

```bash
python -c 'from PIL import Image; import numpy as np; a=np.array(Image.open("monday_mood.png")); b=np.packbits(a.reshape(-1)&1, bitorder="big").tobytes(); print(repr(b[:100]))'
```

The output began with the custom signature `NXLSB1`, followed by a four-byte big-endian payload length and the message.

| Field | Recovered value |
|---|---|
| Signature | `NXLSB1` |
| Length bytes | `00 00 00 22` |
| Payload length | 34 bytes |
| Payload | `[flag withheld]` |

## Parsing the Payload

The four bytes after the six-byte signature represent an unsigned big-endian integer. The value `0x22` is 34 in decimal. Reading the next 34 bytes returns the final payload.

```python
import struct

length = struct.unpack(">I", data[6:10])[0]
payload = data[10:10 + length]
# The final payload display is intentionally omitted.
```

## Key Takeaways

The challenge demonstrates RGB LSB steganography, byte packing, recognition of a custom data signature, and parsing a length-prefixed payload.
