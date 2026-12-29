# Firefly Darkroom
**Category:** Forensics · **Points:** 150

## The challenge
We got a single bitmap, `Firefly_Darkroom.bmp`. Past the pixels it has an appended blob: a length-prefixed JSON spec followed by an encrypted archive. The image itself hides a token in a set of scrambled panels, and recovering it unlocks a chain of HTML "packets", each one a pair of puzzles, ending at the flag.

## Approach & solution
The appended region starts at offset 39798. I read the 4-byte length, pulled the JSON spec, and kept the rest as ciphertext. The spec describes a row of panels; each panel has a left half `R` and a right half `G` that is the same data run through a dihedral transform (one of the 8 symmetries of the square) plus a channel permutation, a sign flip, and a per-channel byte offset. The anchors in the spec let me solve for exactly which transform was used.

For each panel I brute-forced the 8 dihedral symmetries, both signs, and all 6 channel permutations, keeping the combination where the anchor pixels line up consistently:

```python
for k in range(8):          # dihedral symmetry
    ...
    for sg in (1,-1):
        for pm in itertools.permutations(range(3)):
            Q = sg*M[:,:,pm]
            # keep it only if the per-channel offset is constant on the anchors
```

Reading the recovered difference image at the spec's readout positions gives a bit per position. Packing those bits into a token, then `SHA256(token_hex)` as the key for an HMAC-SHA256 counter keystream, XOR-decrypts and inflates the appended archive to `stage2.bmp`. The spec's stored SHA-256 confirmed the right token (there are two candidate bit-polarities, and only one inflates and matches).

From `stage2.bmp` onward it is an 18-packet chain of HTML files (`p01.html` ... `p18.html`), each holding two small combinatorial puzzles whose answers join to decrypt the next packet. The last packet, for example, is an exact polyomino packing plus a minimum-cost polygon triangulation solved with memoised DP:

```python
@lru_cache(None)
def T(i,j):   # min triangulation cost + count of ways
    ...
submit(18,[a1,a2])
```

Submitting the answers for packet 18 opens `p19.html`, which is just the flag.

## Flag
```
BYPASS_CTF{wh47_7h3_l19h7_l3f7_83h1nd}
```
