# Seraphite Headcount
**Category:** Miscellaneous · **Points:** 100

## The challenge
A chained set of "census records". A control row defines the token as the SHA256 of the compact JSON array of all record answers, and each solved record unseals the next. The records are a mix of combinatorial and constraint puzzles; the last one holds the flag.

## Approach & solution
The data lives in `h.csv`: a control row plus a run of `census` records, each a JSON blob with a `type`, the puzzle data, and a `rule`. Answers are chained — the running token advances as each record is solved — so every record has to be correct and in order (I kept the per-record answers in `a0.txt`, `a1.txt`, … and the decoded records as `n1.json`, `n2.json`, …).

The record types each needed a different solver:

- **Latin-square / "bunkroom table"** — a 5x5 Latin square reconstructed from pairwise cell sums.
- **"Procession line"** — order 8 residents from relative offset constraints (`b is d positions after a`).
- **"Witness groups"** — assign a boolean to each witness so that each group has exactly the stated number of true members; a straightforward SAT/constraint solve.
- **Star-plate matching** (`n1.json`) — align two telescope plates related by rotation, scale, translation and a possible reflection, match five unlabelled fiducials to candidate catalog stars, then fit the affine transform and recover the 42 genuine star detections by iterated least-squares:

```python
for conj in (0,1):                 # try the reflection
    zz = z.conj() if conj else z
    # pick two fiducials, solve the complex affine a*z+b, score inliers,
    # then refine a,b with lstsq over matched detections
```

I ran the matching solvers (`scripts/s1.py` … `s20.py`, with `smt.py` for the constraint ones), let each advance the chain, and record 21 (`n21.json`) decoded directly to the flag.

## Flag
```
BYPASS_CTF{n0_0n3_15_ju57_4_num83r}
```
