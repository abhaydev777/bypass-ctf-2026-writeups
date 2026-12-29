# Obsidian Lattice
**Category:** Cryptography · **Points:** 200

## The challenge
`Obsidian_Lattice.json` is a sealed archive with the same structure as *Ferrite Cathedral*: a noisy algebraic `dispatch` stage, then a chain of 55 XOR-encrypted records where each one is keyed by the answers to the previous record. Record 55 is the flag.

## Approach & solution

**Stage 1 — recover the DISPATCH (`stage1/s2.py`).** First I needed the field prime. The bench rows satisfy `a·b + c ≡ r (mod p)` for 15 of 18 rows (3 are faulty), so `a·b + c − r` is a multiple of `p` on the good rows — taking pairwise `gcd`s of those values and keeping the common large factor gives `p = 65539`.

Each stream then carries noisy points of two secret polynomials seen through two affine relabelings calibrated by (some faulty) rows: the sum `A+B` (degree 9) and the product `A*B` (degree 18). For each stream I:

1. Fit and invert the two affine maps (`x→tag`, `y→export`).
2. Ran **Berlekamp–Welch** to correct errors (7 of 44 samples) on the sum and the product.
3. Split `A` and `B` with a **polynomial square root** of `(A+B)^2 − 4·A·B = (A−B)^2`.

Packing stream 0's pair and then stream 1's as `u16be` — the order fixed by a **CRC32** check across the few candidate arrangements — deframes to the `DISPATCH-...` code.

**Stage 2 — the record chain (`ol.py`).** Each record decodes as `zlib.decompress(ciphertext XOR keystream)` with

```python
key = shake_256(b'OL' + struct.pack('>I', seq) + previous.encode()).digest(len(ct))
```

`previous` for record 1 is the DISPATCH string; afterwards it's the joined answers of the record just solved.

**Stage 3 — 54 records of puzzles (`auto.py` + `am.py` via `run.sh`).** Records 1–54 each hold two puzzles. I drove them with the shared solver bank from the earlier challenges in the series: `auto.py` matches each puzzle to a known solver by title or observation signature, runs it, joins the answers, and feeds them back through `ol.py` to unlock the next record. Record 55 then decrypted to the flag.

## Flag
```
BYPASS_CTF{obsidian_lattice_585116ffe1087faf5185db9c00b2f23a}
```
