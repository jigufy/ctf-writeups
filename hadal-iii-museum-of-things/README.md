---
layout: default
title: "Hadal III: Museum of Things — Netanix CTF Writeup"
---

# Hadal III: Museum of Things — Netanix CTF Writeup

**Category:** Forensics / Cryptography / Reverse Engineering | **Points:** 600 | **Flag format:** `NxCTF{...}`
**Files:** `hadal-iii-museum-of-things.zip`

## Summary

The challenge is a chain of eight stages. A Python `urllib.parse` bug (CVE-2023-24329) decrypts a receipt cache. Receipts, a commit history and an instrument run then combine into a cabinet key. Inside the cabinet are a spool, a custom byte-machine, a fixture puzzle, a five-layer armor and a secret-shared vault. The vault holds an intermediate flag, and that flag is the last input to the key for `register.bin`, which holds the real final flag.

**Final flag:** `NxCTF{REDACTED}`

| Flag | Role |
|---|---|
| `NxCTF{REDACTED}` | Legacy token from the five seals (key material only) |
| `NxCTF{REDACTED}` | Vault intermediate flag (decoy, input to the register key) |
| `NxCTF{REDACTED}` | **Final flag from `register.bin`** |

## Provided Files

`CVE_GATE.txt`, `HISTORY_FORMAT.txt`, `CABINET_RESTORE.txt`, `REGISTER_FORMAT.txt`, `START.txt`, `probe.url`, `routes.json`, `receiver.dat.locked`, `history.json`, `instrument.json`, `cabinet.bin`, `register.bin`.

The notes are byte-exact. All stages only need careful scripting, and everything authenticates (GCM tag, HMAC or CRC), so a wrong guess shows up immediately.

## Stage 1 — CVE-2023-24329 Gate

CVE-2023-24329: an issue in `urllib.parse` of Python before 3.11.4 allows attackers to bypass blocklisting by supplying a URL that starts with blank characters.

Before the fix, `urlparse(" https://host/path")` does not recognise the scheme, so `.hostname` is `None`. The policy desk therefore sees no host. `urlopen` strips the leading space and fetches the real URL. The gate simulates exactly this mismatch, and the key uses the literal bytes `<none>` as the policy host field.

```python
vis = open("probe.url","rb").read()[:-1]          # strip final LF
raw = b" " + vis                                  # leading SPACE
desc = "An issue in the urllib.parse component of Python before 3.11.4 "\
       "allows attackers to bypass blocklisting methods by supplying a "\
       "URL that starts with blank characters."
key = sha256(b"HADAL/III/CVE-2023-24329\0" + raw + b"\0" + b"<none>" +
             b"\0" + vis + b"\0" + sha256(desc.encode()).digest()).digest()
blob = open("receiver.dat.locked","rb").read()   # nonce12 | tag16 | ct
receipts = json.loads(AESGCM(key).decrypt(blob[:12], blob[28:]+blob[12:28],
                                          b"HADAL/III/RECEIPTS\0"))
```

The tag verifies and gives 48 route-to-hex receipt entries. The exact CVE description wording matters, because it feeds the key.

## Stage 2 — History Validation and the Durable Commit

Event IDs are `sha256(json.dumps([parents, operator, salt, clock], separators=(",",":")))`. 151 of 168 events validate. The other 17 are forgeries, copies of genuine events with `operator[0] ^= 0x49`.

State rule: start from the identity `[1,0,0,1]`, multiply each parent's state in listed order, then multiply by the event operator, all mod 65521.

Component `a` hashes the receipt values sorted by route:

```python
a = sha256(b"receiver\0" + b"".join(bytes.fromhex(receipts[r]) for r in sorted(receipts))).digest()
```

`history.json` has three commits (serials 900, 731, 999). Each has a seal `HMAC-SHA256(a, json.dumps([serial, root]))`. Only serial 731 verifies. This is a good check that stage 1 is correct, and the largest clock is not the answer.

```
Root: 7eb14ae58d68e094285d05cee2c0324b77401bb2721b20f079d453cccc5b62d2
State: [43539, 31438, 34841, 33007]
Component c = sha256(b"cabinet\0" + root_bytes + state_as_uint16_LE)
```

## Stage 3 — Instrument Controller

`instrument.json` has 57 observations (19 per run, three runs) with a 12-channel stimulus and response, plus three held responses. Each response channel is an affine function of the stimulus followed by a cube over GF(257):

```
cbrt(R_j) = sum_i A[r][j][i] * S_i + b[r][j]           (mod 257)
```

The cube root is exponent 171, since 3 × 171 = 513 ≡ 1 (mod 256). Each channel has 13 unknowns and 19 equations, so the system is overdetermined. Gaussian elimination mod 257 gives exact fits for all 36 channel fits. Inverting the held responses gives the hidden stimuli:

| Run | Stimulus (hex) |
|---|---|
| 0 | `fd519cb0444354c0735950e4` |
| 1 | `249c4228ee23e0a15f687ede` |
| 2 | `d56e9d63a97ad4ea3e982f5f` |

Run 1 is the measurement set: `component b = sha256(twelve uint16 LE words)`.

## Stage 4 — Opening the Cabinet

```python
cabinet_key = sha256(b"confluence\0" + a + b + c).digest()
hdr, env = cab[:16], cab[16:]                   # env = nonce12|tag16|ct
pt = AESGCM(cabinet_key).decrypt(env[:12], env[28:]+env[12:28], b"HADAL/3\0"+hdr)
files = json.loads(zlib.decompress(pt, -15))    # raw DEFLATE
```

The plaintext maps 20 files to hex strings: cards, ROMs, bench CSVs, `spool.bin`, `catalog.wal`, `walk.csv`, `floor.txt`, and a `vault/` folder.

## Stage 5 — Fixtures, Byte Machine, Spool, Catalog

### 5.1 Fixture puzzle and recorder

`floor.txt` gives one anchor and 14 absolute-difference constraints over 12 fixtures, each holding a distinct detent from 0 to 11. Backtracking gives a unique assignment. `walk.csv` lists the visit order, so the recorder octets are the detents in walk order:

```
Recorder: 09060001030b0a0705080402
K = sha256(recorder) = 7117433e84fca7467ee2d4fbbcb6333b857f9800579cc5841fdfe37c94803abd
```

### 5.2 Selector tables (reverse engineering)

The ROM selector table is missing. `bench.csv` has isolated single-instruction before/after rows, and testing each ALU candidate against them identifies each opcode uniquely:

| Selector | Operation |
|---|---|
| f2 | xor imm |
| a6 | add imm |
| d8 | rol imm (imm & 7) |
| 49 | swap dst, src |
| 12 | xor src |
| 34 | add src |
| d2 | mul (imm \| 1) |

The annex loom ROM uses a different table, solved the same way from `annex_loom_bench.csv`: `13`=xor imm, `27`=add imm, `3b`=rol, `4d`=swap, `56`=xor src, `68`=add src, `7a`=mul.

The keystream for block `b` initialises `R[j] = K[j] ^ ((b*(2j+1) + K[8+j]) mod 256)`, runs the ROM once, and emits `R[0..7]`.

### 5.3 Spool repair

`spool.bin` is `SPOOL2\0\0` followed by `FRM2` frames (`batch u32, id u16, next u16, role u8, len u8, reserved u16, body, crc32`). `catalog.wal` commits 40, 41 and 42 pass their CRC-32 seals. Commit 43 is unsealed, so it is not durable. The durable state for `EX-09` is `batch e14774`, head `7c3e`, length 192.

Following `next` links from the head gives `7c3e → 2bc8 → 2790 → 86ce`, with roles D0 to D3, and parity frame D4 (`f302`). Frame D2 (`2790`) fails its CRC: one body byte was struck. Parity repairs it:

```python
D2 = D0 ^ D1 ^ D3 ^ D4          # byte 19: 0xad -> 0xf7, CRC now matches
```

The 192-byte reconstruction is `C || T` with `T = HMAC-SHA256(K, C)` (verified). XORing `C` with the controller keystream gives:

```json
{"loom":"G5J8GKBPGC1OHSI5P6HL1B9DN37I50PGBKL9BM8POOEBF9QDR5G0ER9R208CSO4QM6F48HA8JQH46A0"}
```

## Stage 6 — Loom and the Five Seals

**Loom layer:** Base32hex decode gives 49 bytes. Undo the recorder-walk permutation by sorting source indices on `((17*i + recorder[i mod 12]) mod N, i)`, then XOR with the loom ROM stream (`R[j] = K[(j+5b) mod 32] ^ ((b(2j+1)+K[(16+j) mod 32]) mod 256)`). The result is the 49-character RFC 1924 armor:

```
rztFFCPV-B|cl`DTB4D<1*;#AYLfA-Mb)!#{o(EV4$yT%`Qzt
```

Five seals (outer to inner):

1. **Seal V:** rotate the alphabet back by `sum(recorder) mod 85` (= 66), then RFC 1924 Base85 decode. The last group has four digits and is padded with `u` (84), producing 39 bytes.
2. **Seal IV:** XOR with SHA-256 blocks seeded by `b"catalog-tag/" + recorder + byte(len)`.
3. **Seal III:** invert the recorder-walk permutation.
4. **Seal II:** reverse each consecutive 7-byte strip, including the short final strip.
5. **Seal I:** XOR with SHA-256 blocks seeded by `b"wheel/" + K`.

Result (legacy accession token): `NxCTF{REDACTED}`

This is **not** the final flag. It is the HMAC and key input for the vault.

## Stage 7 — The Vault

### 7.1 Generation journal

`generations.wal` has transactions 16, 17 and 18. A commit is durable only if its tag is `HMAC-SHA256(Token, body B)`. Transactions 16 and 17 verify, 18 has no commit. Generation 17 is the last durable one, and its body B (all its LF bytes) is the AEAD associated data.

### 7.2 Masked shares and error correction

For generation 17, unmask each share with `HMAC-SHA256(Token, b"museum/share/v3\0" + u32be(g) + byte(x))`. There are 11 shares, a degree-4 polynomial per byte position over GF(256) (poly `0x11b`), and exactly 3 corrupted rows.

All `C(11,3) = 165` bad-row sets were tried. For each, interpolation was done through 5 of the remaining 8 rows and checked that the other 3 agree at all 32 byte positions. Exactly one set is consistent: `x = {6, 10, 2}`. Interpolating at `x = 0` gives the secret:

```
407d277a2630183cf8855a4248c6c5fcc7bc8baa3810430b4485f9428221442a
```

### 7.3 Feistel cabinet and AEAD frame

`FK = sha256(b"museum/feistel-key/v3\0" + Token + secret)`. Each 16-byte block `(L, R)` went through 10 rounds `(L,R) → (R, L ^ F(R))` with `F = HMAC(FK, b"museum/feistel/v3\0" + u32be(b) + byte(r) + R)[:8]`. Undoing the rounds in reverse gives the frame `VLT3 || nonce12 || sealed_len u32be || sealed || NUL padding`.

ChaCha20-Poly1305 key is `sha256(b"museum/aead/v3\0" + secret + K)` with AAD `B`. The plaintext is raw DEFLATE JSON:

```json
{"accession":"EX-09","edition":"ABYSS","flag":"NxCTF{REDACTED}","message":"The museum remembers what the public index forgot."}
```

The challenge notes call this the intermediate register. Submitting this flag is the trap.

## Stage 8 — The Authenticated Register

```python
register_key = sha256(b"last-register\0" + vault_flag.encode() + cabinet_key).digest()
pt = AESGCM(register_key).decrypt(reg[:12], reg[28:]+reg[12:28], b"HADAL/3\0" + cabinet[:16])
```

The tag verifies and the plaintext (uncompressed JSON) is:

```json
{"flag":"NxCTF{REDACTED}","edition":"HADAL III","accession":"EX-09"}
```

## Final Answer

**CVE:** CVE-2023-24329

**Flag:** `NxCTF{REDACTED}`

## Key Takeaways

- **Parser differentials:** the policy check and the transport layer disagreed about a leading space. Pre-fix `urlparse` saw no hostname while `urlopen` still fetched the real URL.
- **Authenticated everything:** each stage's key was verified by a tag, so a single wrong byte fails loudly. That made the byte-exact notes easy to trust.
- **Intermediate flags are decoys:** two valid-looking `NxCTF{}` values appear before the real one, and only the register-authenticated flag is the submission.
- **Selector recovery:** with isolated bench rows, each opcode is identified by checking which ALU candidate matches all its rows.
- **Algebraic error correction:** because the three corrupted rows were the same across all 32 byte positions, a brute-force over bad-row sets is unambiguous.
