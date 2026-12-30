# Quarantine Ward Six
**Category:** Forensics · **Points:** 100

## The challenge
The challenge ships a SQLite database (`Quarantine_Ward_Six.sqlite`) that models a hospital ward's records as a tamper-evident, hash-chained ledger. A `commits` table stores patch records that build up each patient's state, and a set of 22 "pages" each encode a different puzzle whose answers have to be reconstructed before the final token can be assembled. The flag is derived from the fully recovered, verified ward state.

## Approach & solution
The database is organised like a little version-control system: each patient ID has a chain of patch records in `commits`, ending in a terminal hash. To rebuild the true state I walked **backwards from the terminal hash** for each patient, keeping only patch records whose CRC validated, and then replayed the surviving patches **forward** so every intermediate hash could be checked. Every hash along every chain had to match or the record was discarded as tampered.

Each of the 22 pages is a self-contained reconstruction puzzle, and each one is checked by its own digest/CRC so there is no guessing. Working through them in order:

1. Payment/clearing reconciliation (clock-offset correction, de-duplication, ordered matching, refunds) — 11 bad balances corrected.
2. Journal fragments and a hash chain, with duplicate headers de-duplicated.
3. Codec reversal: run-length → move-to-front → BWT with an unknown primary row, verified by CRC.
4. Prefix-code dictionary inference.
5. Chronology with precedence and group-position sums.
6. Inscription reconstruction by edit distance + CRC.
7. Job-shop scheduling with a lexicographic tie-break.
8. Seating/constraint satisfaction.
9. Exact (rational) arithmetic decoding.
10. Homography via RANSAC over exact fractions.
11. Quadratic clock fits.
12. Offset ordering.
13. Rotated cyclic fragments.
14. XOR-parity stripe rebuild.
15. Journal replay.
16. Lane permutation with masks.
17. XOR-chained frames.
18. Affine byte cipher with feedback.
19. Scan-record digest chain.
20. Polynomial interpolation over GF(257) (calibration read as lane→x, coefficients low→high).
21–22. Final chain/record consolidation.

With all 22 pages solved, the **token** is the SHA-256 of the compact JSON `[[id, cells], ...]` sorted by patient ID. That token resolves to the flag.

## Flag
```
BYPASS_CTF{7h3_d00r5_cl053d_47_d4wn}
```
