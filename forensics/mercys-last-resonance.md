# Mercy's Last Resonance
**Category:** Forensics · **Points:** 150

## The challenge
A single WAV file with a custom `MRCY` JSON chunk documenting the first layer. The signal is a stack of modulated carriers; peeling each processing layer off in turn (chirp demod, MIMO unmixing, routing, an audit, and a subset-sum) recovers successive stage files, and the last envelope holds the flag.

## Approach & solution
This one is a long DSP pipeline, run as `s1.py` through `s7.py`.

**Stage 1 (`s1.py`) — demodulate the chirps.** I read the stereo samples as complex IQ, reshaped to 980 pages x 35 x 96, and recovered the instantaneous frequency from the phase difference between adjacent samples. The symbols are a polynomial code over F257, so I interpolated each page from any 24 of 32 points (tolerating up to 4 errors) and inflated the result to `stage2.bin`:

```python
f = np.angle(S[:,:,1:]*S[:,:,:-1].conj())*24000/2/np.pi
# fit slope/mean -> symbols s, then Lagrange interpolation mod 257
o = zlib.decompress(r[:23514]); open('data/stage2.bin','wb').write(o)
```

**Stage 2 (`s2.py`) — receiver passes.** 240 receiver passes: find the wiring and lag from the sync pattern, read the bank/receiver indices, and majority-vote the calibration.

**Stage 3 (`s3.py`) — MIMO unmix.** Exact integer 3-tap MIMO unmixing of 8 sources across 24 banks.

**Stage 4 (`s4.py`) — frequency fit.** Fit the frequency polynomials (clock warp plus a denominator term) to pull out 4 edges per bank.

**Stage 5 (`s5.py`) — routing.** Route the edges by a meet-in-the-middle over two checksums to produce `stage3.bin` (SHA-256 verified).

**Stage 6 (`s6.py`) — audit.** Minimum-weight audit via dynamic programming over bank pairs (weight 48, matches the expected value) gives `stage4.bin` (SHA-256 verified).

**Stage 7 (`mitm.c` + `s7.py`) — subset sum.** The final layer is a 56-item subset-sum mod 2^64. I solved it exactly with a meet-in-the-middle in C (split 28+28, bitmap filter then sorted lookup) and fed the result back into `s7.py`:

```c
// 28+28 items, bitmap filter then sorted lookup, prints matching (m, m') pairs
```

That reconstructs the final envelope (SHA-256 verified), which contains the flag.

## Flag
```
BYPASS_CTF{7h3_r3pl4y_4w4k35_wh47_7h3_w0rld_f0r907}
```
