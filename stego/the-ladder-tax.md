# The Ladder Tax
**Category:** Steganography · **Points:** 150

## The challenge
The drop was a single animated PNG, `The_Ladder_Tax.png`: a base frame followed by a long sequence of exposure frames. Every layer beyond the picture is buried under a stack of transforms, and the final flag only falls out after you reconstruct a 43x43 grid and solve a routing puzzle on it.

## Approach & solution
I parsed the APNG by hand, splitting it into its `fcTL`/`fdAT` frames and diffing each exposure frame against the base frame. Working in the red channel, the per-cell deltas of the first eight frames are a Hadamard-coded mix of eight binary planes, so I un-mixed them: for each candidate sign vector `(1, ±1, ...)` I checked which column is consistent with the observed value set, recovered the 8x8 mixing matrix, and solved back to the eight planes.

```python
M = np.array(cols).T
P = np.rint(np.linalg.solve(M, V.T.astype(float))).astype(int)
```

Combining four of those planes at a time with XOR, I searched for an `LDR0`/`LDR1` magic followed by a big-endian length and a SHA-256 of the payload. Two shards passed their hash checks; concatenating them gave `join.bin`, a JSON spec (`prime`, `scan`, `survey`, `envelope`, `sealed`).

The `scan` block describes a finite-field-43 Radon problem: a 43x43 matrix `M` of 6-bit values was projected along slopes, three noisy copies per slope, and four whole slope views were deleted. I rebuilt it in stages:

1. Read the registration-displacement bits per module, group into bins `(a*j + b) mod 43`, and take a per-bin majority across the three copies to clean the strict-majority damage.
2. For the labels with two ambiguous bins, use the known delay polynomials (power-sum moments fit as polynomials in the slope) to pin the true values.
3. Recover the four absent slope views as a small least-squares system, anchored by exact cells extracted from the **PNG scanline filter-type digits** of the baseline and exposure frames 201..208 (first base-5 digits give the anchor count, each 8 more give `(y*43+x)*64+value`).

That yields the full `M43` grid, which matches every projection and every anchor.

Then the `survey` puzzle: walk `M` from `(0,0)` to `(42,42)` moving right/down one cell, with "ladder" moves of three cells allowed off cells whose bit 4/5 is set, under tight constraints (exactly 10 ladders = 4 right + 6 down, exactly 22 direction changes, stamp sum `mod 11 == 5`). Minimise total primary cost (`value mod 16`, +4 per ladder) then a secondary tie-breaker. I wrote this as a layered-state DP in C++ over `(row, col, dir, #right-ladders, #down-ladders, #turns, stamp)` and read back the optimal path as the `material` array.

The `envelope` is the standard scheme used throughout: `key = SHA256(material)`, keystream `HMAC-SHA256(key, counter)`, XOR, verify the plaintext hash. Decrypting `sealed` with the route material gave `plain.bin` — a **Hidden Number Problem**: an unknown 6-vector `z mod (2^61 - 1)`, 36 noisy quantised inner products with two outliers, lower 37 bits discarded.

I attacked it with lattice reduction. Pick a subset of samples, eliminate `z` using the first six, build a CVP lattice around the observed residues, and run an integral LLL. One random subset recovered `z` cleanly (two outliers flagged, exactly as advertised):

```
z = [35900510938410147, 1710646391533624967, 737954183725865737,
     1497640478797869895, 938270050401056517, 2177549792023700243]
```

Running that `z` through the same envelope decrypted the sealed flag and the SHA-256 matched.

## Flag
```
BYPASS_CTF{gr4v17y_h45_n0_jur15d1c710n}
```
