---
layout: default
title: "The Clockwork Exfiltration — NxCTF Writeup"
---

# The Clockwork Exfiltration — NxCTF Writeup

**Category:** Forensics | **Difficulty:** Hard | **Points:** 748 | **Solves:** 19

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

## Challenge Description

A real Ethernet capture full of ARP/DNS/HTTP noise, decoy streams, and plaintext fake flags, plus one negotiated session followed by a separate encrypted TCP stream. Correlate the protocols, recover the key, decrypt the stream.

Provided file: `the-clockwork-exfiltration.zip`, containing `capture.pcap` (758 packets, about 78 KB, roughly 320 seconds of traffic).

## Overview

The key, the IV and the ciphertext are each carried by a different protocol (DNS, HTTP and raw TCP), and a shared identifier ties them together. The capture is padded with plaintext fake flags and a decoy key to waste time. The solution is to correlate the three pieces, rebuild the key, and pick the right cipher mode.

| Piece | Where it hides | Tie-in |
|---|---|---|
| IV | `X-Session-IV` header in an HTTP request on port 8080 | `X-Trace-ID: cw-7f91` |
| Key | DNS TXT records, split into 5 chunks | label `cw-7f91` |
| Ciphertext | Raw TCP stream on port 4444 | Same client host, `10.10.7.23` |

## Step 1: Triage the Capture

```bash
capinfos capture.pcap
tshark -r capture.pcap -q -z io,phs
tshark -r capture.pcap -q -z conv,tcp
tshark -r capture.pcap -q -z conv,udp
```

The protocol hierarchy is mostly ARP (175 frames), HTTP (220), DNS (254) and a small amount of raw TCP data. The TCP conversation list is dominated by one-packet HTTP flows to `10.10.7.50:80` and SYN-only scan flows to ports 22, 80, 443 and 3306. Three conversations do not fit that pattern:

| Time (s) | Flow | Why it stands out |
|---|---|---|
| 103–106 | `10.10.7.23` to `:80`, five larger requests | Likely decoy file or JSON traffic |
| 220–226 | `10.10.7.23` and `10.10.7.44` DNS, larger packets | Unusual DNS names |
| 300.1 | `10.10.7.23:45123` to `:8080` | The handshake |
| 301.0 | `10.10.7.23:45124` to `:4444` | The encrypted stream |

The same host, `10.10.7.23`, appears in all of the interesting traffic.

## Step 2: Dismiss the Decoys

```bash
tshark -r capture.pcap -Y http -T fields -e ip.src -e http.request.uri -e http.file_data | head -50
strings -n 8 capture.pcap | grep -i -E 'flag|nxctf'
```

Every plaintext flag in the capture is a decoy:

- `NxCTF{HttP_D3c0y_00}` through `_85` (HTTP bodies, some hex-encoded as `notice=...`)
- `NxCTF{File_D3c0y_01}`
- `NxCTF{J5ON_D3c0y_02}` (a JSON response)
- `NxCTF{Tcp_D3c0y_00}` through `_27` (raw TCP noise)

None of these is the answer. The `/health` and `/robots.txt` hex bodies are just `notice=NxCTF{HttP_D3c0y_..}` encoded as hex.

## Step 3: The Handshake Gives the IV

```bash
tshark -r capture.pcap -Y "tcp.port==8080" -O http
```

The request is:

```
POST /telemetry/handshake HTTP/1.1
Host: updates-cache.internal
User-Agent: sync-agent/4.7
X-Trace-ID: cw-7f91
X-Session-IV: 7b1d9f4a22c0e81366a95d10b8f402ce
```

Two values matter:

- `X-Session-IV` is 16 bytes of hex, which fits an AES IV or nonce.
- `X-Trace-ID: cw-7f91` is the correlation token. The server echoes it back in its 204 response.

## Step 4: The DNS Queries Give the Key

```bash
tshark -r capture.pcap -Y "dns && ip.addr==10.10.7.23 && frame.time_relative>215 && frame.time_relative<230" \
  -T fields -e frame.time_relative -e dns.qry.type -e dns.qry.name -e dns.txt

tshark -r capture.pcap -Y "dns && ip.addr==10.10.7.44" -T fields -e frame.time_relative -e dns.qry.name -e dns.txt
```

Two sets of TXT queries show up:

| Label | Source | Content |
|---|---|---|
| `k01` to `k05.cw-7f91.sync-catalog.example.net` | `10.10.7.23` | Base64 fragments |
| `k01` and `k02.decoy.sync-catalog.example.net` | `10.10.7.44` | Base64 that decodes to `fake_key_` and `not_real` |

The real set carries the trace ID `cw-7f91` from the handshake, and the decoy set does not. Reassemble the real fragments in order of `k01` to `k05`:

```bash
tshark -r capture.pcap -Y 'dns.flags.response==1 && dns.qry.name contains "cw-7f91"' \
  -T fields -e dns.qry.name -e dns.txt | sort | cut -f2 | tr -d '\n' > key.b64
base64 -d key.b64 > key.bin
xxd key.bin
```

The result is exactly 32 bytes of readable ASCII, so it is a raw AES-256 key and needs no hashing:

```
Clockwork_K3y__R3construct_M3!!!
```

## Step 5: Extract the Ciphertext

```bash
tshark -r capture.pcap -Y "tcp.port==4444" -T fields \
  -e frame.number -e tcp.flags.str -e tcp.len -e tcp.payload
```

The stream (client `10.10.7.23:45124` to `10.10.7.50:4444`) has a handshake, five data segments (23, 23, 23, 23 and 20 bytes) and a FIN. Concatenating the payloads gives exactly 112 bytes, which is 7 AES blocks:

```bash
tshark -r capture.pcap -Y "tcp.port==4444 && tcp.len>0" -T fields -e tcp.payload | tr -d '\n:' > cipher.hex
xxd -r -p cipher.hex > cipher.bin
ls -l cipher.bin   # 112 bytes
```

## Step 6: Decrypt (and the CBC Trap)

The obvious choice is AES-256-CBC, with the key and IV we recovered:

```bash
KEY=$(xxd -p -c 256 key.bin)
IV=7b1d9f4a22c0e81366a95d10b8f402ce
openssl enc -d -aes-256-cbc -K $KEY -iv $IV -in cipher.bin
```

This fails with `bad decrypt`, and even with `-nopad` the output is garbage. The key and IV are right, but the mode is wrong. The stream is a counter or stream mode, which needs no padding and works at any length. Trying the other modes with the same key and IV, AES-256-CTR gives readable output:

> The direct decryption command is omitted because it prints the final plaintext (and flag) to the terminal.

The successful mode produces the final plaintext; its direct output is withheld.

## Reconstructing the traffic

Work through the capture in separate stages instead of using a single command that extracts and decrypts everything.

1. **Correlate the handshake.** Find the HTTP handshake request and note the session identifier and IV header.
2. **Find the matching DNS records.** Filter DNS responses for the same trace identifier. Separate the relevant fragments from unrelated lookalike records, then inspect their ordering and encoding.
3. **Identify the data stream.** Follow the TCP conversation associated with the challenge's transfer port. Reassemble the payload from packet data and verify that the byte count is plausible.
4. **Establish the cipher parameters.** Use the evidence from the handshake and DNS exchange to determine the key material, IV, and mode. Do not assume that a plausible-looking key automatically proves the mode.
5. **Validate the result.** Decrypt locally with a tool such as `openssl`, then check the output against the capture context. Treat any plaintext flag-like strings found elsewhere in the packet capture as untrusted until independently corroborated.

Useful tools: Wireshark or `tshark` for protocol filtering and stream inspection, `xxd` for examining byte sequences, and `openssl` for testing a justified decryption hypothesis. Build the extraction steps yourself from the evidence; this writeup intentionally does not include a turnkey extraction-and-decryption script.

## Takeaways

- Follow the shared identifier. The trace ID `cw-7f91` links the HTTP handshake to the DNS key fragments and separates them from the decoys. Correlation across protocols is the whole challenge.
- Plaintext flags in a pcap are decoys. A challenge that says "decoy streams and plaintext fake flags" means every `NxCTF{...}` you can grep is wrong.
- A valid key and IV with garbage output means wrong mode. `bad decrypt` plus random-looking `-nopad` output points to the mode, not the key. Try CTR, CFB and OFB before assuming the key is wrong.
- Check the length. 112 bytes is a multiple of 16, so it fits any AES mode, which is why length alone cannot rule CBC in or out.
- Mind your shell. `KEY=$(...)` syntax fails in fish. Use `set KEY (...)` there.
