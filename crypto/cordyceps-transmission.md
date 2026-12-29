# Cordyceps Transmission
**Category:** Cryptography · **Points:** 150

## The challenge
`data/Cordyceps_Transmission.dat` is a framed blob: the magic `SPC9`, a little-endian `u32` header length, a JSON header, then ciphertext. The header hides a token behind a stack of error-correcting-code puzzles; the token unseals a second-stage archive; that archive hides a dispatch behind an `F257` coding stage; and the dispatch seeds a 19-record chain whose final record is the flag.

## Approach & solution

**Stage 1 — decode 11 ECC records to the token (`solve1.py`).** The header's `records` are each a different classic error-correcting code; decoding each one yields bytes, and the concatenation is a hex token. The decoders I implemented, one per `mode`:

- Hamming(8,4), two `clmul`-generator linear codes, and Reed–Muller — nearest-codeword by minimum Hamming distance.
- A convolutional code solved by Viterbi (trellis min-cost path).
- Reed–Solomon over `GF(257)` via random 14-sample Lagrange fits, accepting the polynomial that agrees with all but ≤5 rows.
- Quaternary majority-vote, 2-D product-code single-error correction (row/column parity), canonical (prefix) code decoding, and a parity-mask "puncture" lookup.

```python
key = hashlib.sha256(token_hex).digest()
ks  = b''.join(hmac.new(key, nonce + struct.pack('>I', i), hashlib.sha256).digest()
               for i in range(len(ct)//32 + 1))
out = zlib.decompress(bytes(x ^ y for x, y in zip(ct, ks)))   # -> data/stage2.dat
```

The inflated stage-2 matched the header's declared size and `SHA-256`.

**Stage 2 — the dispatch (`run1.py` + `s2.py`).** Stage 2 carries an `F257` table with erasures and errors; decoding it produces a 57-byte dispatch string, validated by its CRC32.

**Stage 3 — the 19-record chain (`r1.py` .. `r19.py`, `show.py`).** Each record holds two puzzles; the joined answers key the next record via `SHAKE256 + zlib` (record 1 keyed by the dispatch). I solved each record's puzzles, saved the answers to `answers.json`, and `show.py N` decrypts record N from the running key. `show.py 20` printed the flag.

## Flag
```
BYPASS_CTF{4_wh15p3r_5urv1v3d_7h3_5p0r35}
```
