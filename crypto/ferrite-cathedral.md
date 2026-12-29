# Ferrite Cathedral
**Category:** Cryptography · **Points:** 250

## The challenge
`Ferrite_Cathedral.json` is a sealed archive: a `dispatch` stage hidden in noisy algebraic "streams," followed by a chain of 61 XOR-encrypted records where each record is unlocked by the answer to the previous one. It's the same construction as *Obsidian Lattice*, just with a different key domain, tokens and record count. The goal is to walk the whole chain; record 61 holds the flag.

## Approach & solution

**Stage 1 — recover the DISPATCH code (`stage1/s2.py`).** Each stream publishes noisy evaluation points of two secret polynomials: their sum `A+B` (degree 9) and product `A*B` (degree 18), but read through two unknown affine (Möbius) relabelings calibrated by a handful of rows (some faulty). Working over `p = 65539`, I:

1. Fit the affine maps `x→tag` and `y→export` from the calibration rows, inverting them to get clean points.
2. Ran **Berlekamp–Welch** on the sum points (deg 9) and the product points (deg 18) to error-correct through the faulty samples.
3. Split `A` and `B` by a **polynomial square root**: `(A−B)^2 = (A+B)^2 − 4AB`, take `sqrt`, then `A,B = ((A+B) ± (A−B)) / 2`.
4. Packed the recovered coefficients as `u16be`, trying the few plausible orderings/interleavings, and let **CRC32** pick the valid one — which deframes to the `DISPATCH-...` string.

**Stage 2 — the record chain (`fc.py`).** Each record is `zlib.decompress(ciphertext XOR keystream)`, with

```python
key = shake_256(b'FC' + struct.pack('>I', seq) + previous.encode()).digest(len(ct))
```

where `previous` for record 1 is the DISPATCH string, and for every later record it's the concatenated answers to the record just solved.

**Stage 3 — solving 60 records of puzzles (`auto.py` + `am.py`, driven by `run.sh`).** Records 1–60 each contain two small crypto/forensics puzzles. Rather than hand-solve all 120, I reused the solver library already built for the earlier challenges in this series (the `old/` and `new/` solver banks shared with Salt Lake Cipher et al.): `auto.py` matches each puzzle by its title or observation signature to the right solver, runs it, concatenates the answers, and feeds them back into `fc.py` to peel the next record. (The one "HASH MISMATCH" warning from `q_carry.py` on *Circular Multiplication* is harmless — the next solver, `q_affp.py`, answers it correctly.) Running `bash run.sh 570` chewed through records 1→60 automatically, and record 61 decrypted to the flag text.

## Flag
```
BYPASS_CTF{ferrite_cathedral_37dce52831380bc71f42511bdab8c12c}
```
