# The Brick Tax
**Category:** Steganography · **Points:** 150

## The challenge
One file: `The_Brick_Tax.png`, a large flat image of a brick wall. The pixels hide two colour planes that have been scrambled by an affine map; once you align them the wall turns into a chain of puzzles — decoding "stones", assembling a domino wall, a minimum-cost domino matching, and finally a support-bit optimisation that unseals the flag.

## Approach & solution
The image is built from 6x6 uniform cells, so I collapsed each 6x6 block to a single value and split out two planes from colour differences: `u = R - G` and `v = B - G`, each a 353x353 grid of small values. Quantising to `(x + 6) // 2` gives two base-4 fields.

The `v` plane is scrambled relative to `u` by an affine transform over GF(353). I located it by brute-forcing the linear part: fix the column mapping from two anchor point pairs, then sweep the remaining coefficients and pick the mapping that makes the joint histogram of `u` against the remapped `v` collapse to structure instead of noise. That gave the matrix and offsets:

```python
M = np.array([[303, 266], [19, 238]])            # over GF(353)
R = (M[0,0]*(I-68) + M[0,1]*(J-5) + 301) % 353
C = (M[1,0]*(I-68) + M[1,1]*(J-5) +  73) % 353
w = v[R, C]
```

XORing the aligned planes (`xor = u ^ w`) cleans everything up. Cropping the central region gives a 10x10 grid of 24x24 "stones". Each stone has a corner key telling me its orientation (one of 8 flips/rotations); I undid that, read a 4-bit-per-cell payload, and pulled out a serial, four facing costs, four Hamming-coded edge codes, and a record fragment. The edge codes decode against a small even-weight codeword set, so each edge resolves to one of a few seam IDs.

With edges and seams in hand I solved the wall as a jigsaw: place 100 stones on the 10x10 grid so north/south and east/west seam IDs agree between neighbours, and constrain the record bytes of the first part to stay printable ASCII. The matching walls were checked against the embedded `wall_sha256`; `receipt.bin`/`receipt.json` came out as a clean JSON spec (`inventory`, `minimum_cost`, `sealed`, ...).

The `inventory` block is a domino problem: tile the 10x10 brick grid with dominoes (exactly 24 vertical), each pair costing the sum of the two facing costs, with a seam-sum `mod 11 == 7` constraint and a per-pair stamp. I ran a bitmask profile DP across the grid tracking `(frontier_mask, #vertical, seam_sum mod 11, stamp mod 7)`, minimising cost and counting optima. The optimum matched `minimum_cost`, and the recovered matching (sorted record order) was fed into the usual envelope — `key = SHA256(material)`, `HMAC-SHA256` keystream, XOR, hash check. That decrypted to a zlib blob, `load.bin`.

`load.bin` is the last layer: a "support" selection problem over 50 bits. Choose exactly the stated number of `1` bits, satisfy `sum((i+1)*bit_i) mod 17 == residue`, and minimise disagreement cost against a set of `[i, j, p, w]` observations, staying under an upper bound. I solved it with a bitmask DP that only keeps bits still referenced by future observations (`keep` mask), tracking `(reduced_mask, #ones, running residue)`:

```python
key = ((b | x << t) & keep, o + x, (r + (t+1)*x) % 17)
```

The DP returned a unique optimum at cost 125, and those 50 facing bits as the envelope material decrypted the flag with a matching SHA-256.

## Flag
```
BYPASS_CTF{0n3_p3bbl3_07h3r_w4y_70_v1c70ry}
```
