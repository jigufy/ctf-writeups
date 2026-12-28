---
layout: default
title: "The Quiet Relay — CTF Writeup"
---

# The Quiet Relay — CTF Writeup

**Category:** Forensics | **Difficulty:** Medium
**Points:** 501
**Tools:** Sleuth Kit, TShark, SQLite3, Python, cryptography

> **Public edition:** The final flag value and any single command that prints it directly are intentionally withheld. The investigation, explanations, and supporting commands are retained.

A forensic investigation tracing a suspicious export session across a workstation image, a recovered SQLite record, and DNS traffic.

## 1. Challenge Overview

"A contractor denies leaking restricted data. Examine the evidence and uncover the truth."

Three primary evidence files were provided:

- `edge-20261003.pcap` — network traffic capture.
- `workstation-root.ext4` — workstation filesystem image.
- `SHA256SUMS` — evidence integrity hashes.

The objective was to investigate the filesystem and network traffic, identify suspicious activity, recover relevant deleted or missing information, and uncover the concealed data.

## 2. Initial Filesystem Investigation

The filesystem image was examined using Sleuth Kit's `fls` utility:

```bash
fls -r workstation-root.ext4
```

The recursive listing revealed several interesting files:

- `/home/operator/.local/share/notes.txt`
- `/home/operator/.local/share/recent.db` (deleted)
- `/var/cache/.agent/metrics.db` (deleted)
- `/var/cache/.agent/pulse.db` (deleted)
- `/var/lib/systemd-state.db` (deleted)
- `/var/log/pulse/relay.log`
- `/var/log/maintenance.log`

The deleted SQLite databases were particularly interesting because they could potentially contain remnants of previous activity.

### Extracting the Relay Logs

```bash
mkdir -p extracted
sudo icat workstation-root.ext4 90 > extracted/relay.log
sudo icat workstation-root.ext4 88 > extracted/maintenance.log
```

The relay log contained entries related to an export worker and a suspicious transfer session:

```
Oct 03 02:41:18 relay pulse[1882]: export worker acquired slot ks-19b0
Oct 03 02:41:19 relay pulse[1882]: session tx-7c91e2a4 awaiting acknowledgement
Oct 03 02:41:49 relay pulse[1882]: acknowledgement deadline exceeded; local state marked stale
```

These entries indicated that an export worker had acquired a key slot named `ks-19b0` and initiated a session identified as `tx-7c91e2a4`. The session subsequently encountered an acknowledgement timeout.

- Session: `tx-7c91e2a4`
- Key slot: `ks-19b0`

## 3. Investigating the SQLite Databases

`pulse.db` was identified as an important database and its structure examined:

```bash
sqlite3 extracted/pulse.db ".tables"
```

The database contained tables including `transfers`, `vault`, `recent_hosts`, and `jobs`.

The suspicious transfer record was:

| Field | Value |
|---|---|
| Session | tx-7c91e2a4 |
| Created | 2026-10-03T02:41:19Z |
| State | ack-timeout |
| Key slot | ks-19b0 |
| Bytes sent | 0 |

The key slot `ks-19b0` did not have a corresponding entry in the normal `vault` records. This suggested that the key might have been deleted or that its database record was no longer visible through ordinary SQLite queries.

## 4. Recovering Deleted SQLite Records

A working copy was created to preserve the original evidence, then SQLite's recovery functionality was used:

```bash
cp extracted/pulse.db extracted/pulse-recovery.db
sqlite3 extracted/pulse-recovery.db ".recover" > extracted/pulse-recovered.sql
```

The recovered SQL output was searched for the missing key slot:

```bash
grep -in -C 3 'ks-19b0' extracted/pulse-recovered.sql
```

This revealed a recovered record inside the `lost_and_found` table:

```sql
INSERT INTO lost_and_found VALUES(
   10, 10, 5, 35,
   'ks-19b0',
   'AES-256-GCM',
   'd7c1549f36a8210be6f2d8934a7c1059b3e8c6415d09fa72c4e30b8617d52af9',
   'ephemeral export session',
   '2026-10-03T02:40:58Z'
);
```

**Important discovery:** the missing AES-256-GCM key associated with the suspicious export session was recovered:

```
d7c1549f36a8210be6f2d8934a7c1059b3e8c6415d09fa72c4e30b8617d52af9
```

## 5. Network Traffic Investigation

The PCAP file was investigated using TShark, searching for DNS queries containing transaction identifiers:

```bash
tshark -r edge-20261003.pcap \
  -Y 'dns.flags.response == 0 && dns.qry.name contains "tx-"' \
  -T fields \
  -e frame.number \
  -e frame.time \
  -e ip.src \
  -e dns.qry.name > dns_queries.txt
```

This produced 346 DNS query entries. The suspicious session `tx-7c91e2a4` was identified.

Unlike normal transfer sessions, which generally contained three DNS fragments, this session contained four. The fragments were:

- **Fragment 00:** `MGSJYJ7CXBID6HG2S4BKTV2LJ6T6CGABOD453X5R`
- **Fragment 01:** `OVPO2UFNF37V6WZI4QQTQLOLKMDWK26T2HPU3VQL`
- **Fragment 02:** `6YX5RDUZ4KOZ3CXWL2FOGE2PENJWQWYB4UCGWY5T`
- **Fragment 03:** `VRS6GEE6C65LW`

The DNS names followed this structure:

```
<session>.<fragment-index>.<base32-payload>.edge.invalid
```

The fragments were ordered by their numeric indexes: 00, 01, 02, and 03.

## 6. Reconstructing the Encrypted Payload

The four Base32 fragments were concatenated in the correct order and decoded. The reconstructed binary data was 83 bytes long.

- First 12 bytes: AES-GCM nonce.
- Remaining 71 bytes: ciphertext and authentication tag.
- Authentication tag: 16 bytes.
- Decrypted plaintext: 55 bytes.

The recovered database record supplied the missing encryption key, giving the necessary material to attempt decryption.

## 7. Decrypting the Payload

Python and the `cryptography` library were used to decrypt the reconstructed payload using AES-256-GCM:

The reconstructed payload uses AES-256-GCM. Separate the 12-byte nonce from the ciphertext and authentication tag, then use an authenticated-decryption implementation with the recovered key. A successful authentication check is essential; do not treat arbitrary decoded bytes as valid plaintext. The turnkey decryptor is omitted.

The decryption succeeded, including AES-GCM authentication. This confirms the reconstructed payload and recovered key are consistent; the final plaintext is withheld.

## 9. Conclusion

The investigation connected three important pieces of evidence:

- **Filesystem evidence:** The relay log recorded an export worker acquiring the ephemeral key slot `ks-19b0` and initiating session `tx-7c91e2a4`.
- **Database evidence:** The transfer record showed an acknowledgement timeout. SQLite recovery exposed the missing key associated with the suspicious session.
- **Network evidence:** The PCAP contained four Base32-encoded DNS fragments belonging to the same session. Reconstructing and decrypting the payload using the recovered AES-256-GCM key confirmed the final payload.

Successful AES-GCM authentication confirmed that the reconstructed payload and recovered key were correct.

## 10. Key Lessons Learned

- Deleted SQLite records can retain valuable forensic evidence.
- SQLite `.recover` can help recover records that ordinary SQL queries no longer reveal.
- DNS traffic can be used to carry encoded data in query names.
- Fragment ordering is essential when reconstructing network payloads.
- AES-GCM requires the correct key, nonce, ciphertext, and authentication tag.
- Correlating timestamps, session identifiers, and key identifiers across multiple evidence sources helps establish a reliable investigative timeline.

> **Evidence-handling note:** Original evidence images should remain untouched. Recovery and analysis should be performed on working copies, with hashes recorded to preserve forensic integrity.
