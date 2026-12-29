# The Drawer Ledger
**Category:** Steganography · **Points:** 150

## The challenge
The file was `The_Drawer_Ledger.png`, a 2304x2304 8-bit palette PNG with no extra chunks and no trailing data. The hiding is in the palette itself, and behind that sit three more layers: a scrambled grid with calibration rails, three orthogonal Latin squares with a minimum-cost transversal, and a Reed-Muller code to correct.

## Approach & solution
**Duplicate palette entries.** The 256-colour palette only holds 64 distinct colours, each present exactly four times. Which of four identical entries a pixel uses is invisible to the eye but carries 2 bits. For every colour, one entry dominates; plotting, per pixel, whether it uses its colour's most common entry reveals text in 8x8-pixel cells — an "INVENTORY REGISTER" describing the layout (a 208x208 region at offset 78,40, a 16x16 SHA-256 anchor, `Y = R_i(C_j(X))` rails, base-4 packing, `DRWR` header, etc.).

**Aligning the inks and solving the rails.** Palette order is shuffled, so entry 0 of one colour is not the same "ink" as entry 0 of another. Since each 8x8 cell uses a single ink, colours that co-occur in a cell must share an ink; matching on co-occurrence aligned all 64 colours. Then I took the 208x208 cell grid: every cell is `Y = R_i(C_j(X))` with an unknown permutation of 4 symbols per row and per column. The 16x16 anchor has `X` known from SHA-256, so fixing `R_0 = identity` and backtracking gives a unique solution; the rail cells on every other row/column then fix its permutation, its original base-4 index, and a checksum (all 384 checks passed). Sorting by index and packing four symbols per byte produced a block starting with `DRWR` — a 4713-byte JSON spec plus 256 nine-byte records.

**Three orthogonal Latin squares.** Each record gives candidate masks for A, B, C and one relation `(3A + 5B + 7C + AB + BC + CA) mod 13`. Each 16x16 grid must be all-different in rows, columns and its own groups, and every pair of grids must be orthogonal. Plain dancing-links exact cover stalled around depth 60 of 256, so I encoded it as SAT (43,302 variables, 671,088 clauses) and Z3 solved it in about two seconds. The result matched the spec's `grid_sha256`.

Then the transversal: pick 16 cells with distinct rows, columns, symbols in all three grids and labels in all three groupings, minimising the given cost. Branch and bound found a unique optimum at **467324**, exactly the value in the spec. With `key = SHA256(compact JSON [A, B, C, transversal])` and keystream `HMAC-SHA256(key, counter)`, the decrypted JSON's hash checked out.

**Reed-Muller decoding.** That JSON describes a Boolean function of 10 variables, degree at most 4, given as three damaged copies in different orders (`x = a*j + b mod 1024`). All three share 28 flipped bits and each has 7 private errors. Reordering the copies and taking a bitwise majority removes the private errors; what's left is an RM(4,10) codeword with 28 errors (minimum distance `2^(10-4) = 64`, so correctable up to 31). Reed's majority-logic decoding recovered all 386 coefficients from degree 4 down to 0, at distance exactly 28 as stated.

Using `[[monomial_mask, coefficient], ...]` as the material in the same envelope decrypted the flag, with a matching SHA-256.

## Flag
```
BYPASS_CTF{l457_5p00n_54v3d_c1v1l1z4710n}
```
