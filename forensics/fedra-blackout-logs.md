# FEDRA Blackout Logs
**Category:** Forensics · **Points:** 150

## The challenge
We were given a disk image whose records are scrambled by a 16-bit address permutation and an XOR mask. The image hides a compressed archive, a hash-linked dispatch, and a 17-record puzzle chain. Recovering each layer in turn leads to the final record, which inflates to the flag.

## Approach & solution
**Stage 1 (`stage1.py`) — de-scramble the records.** The `BLKCAP7` header gives the header length, record count, and a JSON spec: 1,383 records of 1,040 bytes each. The organisers scrambled record addresses with a 16-bit permutation and masked the bytes with XOR, but they left calibration pairs. From those pairs I solved the permutation and the mask, then walked the record kinds by generation — `kind 5 -> 4 -> 3` — checking each link with SHA-256.

```
solver/stage1.py <img> out
```

**Stage 2 (`stage2.py`) — rebuild the archive.** The data is split into 205 extents, each missing exactly one data lane. I reconstructed the missing lane with XOR parity, joined the extents, and inflated to `out/archive.bin` (a `BLKT2` container).

**Stage 3 (`s4.py`) — follow the hash chain to the dispatch.** Starting from the header digest I followed the `HIX2` hash chain backwards. Each step has `PLF2` A/B candidate pairs; rather than fitting a clock, I just brute-forced the A/B pairs against each SHA-256 — far simpler and it resolves uniquely. The three `D` entries on the true chain join into a zlib stream, which is the dispatch text.

```
solver/s4.py $PWD/solver out/archive.bin
```

**Stage 4 (`fb.py` + `auto.py`) — the puzzle chain.** Finally, 17 `PLX4` records, each `XOR SHAKE256("BA" || seq_u32be || previous answers)` and each a pair of small puzzles. New puzzle solvers for this chain live in `new/`. Running `bash run.sh` resumes or repeats this step; record 17 inflates to the flag.

## Flag
```
BYPASS_CTF{7h3_c17y_n3v3r_w0k3}
```
