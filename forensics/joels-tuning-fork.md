# Joel's Tuning Fork
**Category:** Forensics · **Points:** 100

## The challenge
We get a single mono 16 kHz WAV, `Joels_Tuning_Fork.wav`, described as a recorder full of "short tones" and "calibration sounds" that carries a message rather than music, whose "timing and channels no longer sound as expected." Players are nudged toward DTMF/stereo tricks, but that framing is a decoy. The whole payload is hidden behind a lie in the WAV header, and the real work is a long chain of signal-processing and coding puzzles.

## Approach & solution
**1. The header lies about its length.** `ffprobe` reports 0.819 s (13104 samples), but the file is ~397 KB. The `data` chunk size field says `0x6660` (26208 bytes) while there are actually 397314 bytes of data. That truncated length is the "timing no longer as expected." Reading past it, the bytes after the first 13104 samples are printable ASCII — a large JSON spec beginning `{"format":"mono signed 16-bit PCM","calibration":...}`.

**2. The real audio is a filtered symbol transmission.** The first 13104 samples are an FIR-filtered burst stream. The spec says sample 0 is a calibration impulse of amplitude 100, so the 5-tap filter is read straight off: `h = [y[0],..,y[4]]/100 = [4,0,-1,0,2]`. Six bursts follow, each a different modulation (two-tone, phase, chirp, position, amplitude, parallel) with a known template per symbol. For each burst I matched-filtered each symbol against the 16 candidate waveforms (reconstructing the source, convolving with `h`, least-squares against the observed audio). Each burst carries an affine label map `k=(a·x+b) mod 16` with the first three original nibbles pinned to `[1,4,10]`; those three let me solve `a,b` and invert the rest. Dropping the 3-nibble known prefix per burst and writing the remaining nibbles as hex gives the native token:
`320f4b276528613953d8a6f4e8dd1b69a866d29fc01c840e24f1b6bacaeefd10cf3a8e4231bdbe262bddca1a0f8779b3`

**3. The sealed notebook.** The JSON's `notebook` is a 19-record chain. For record *n*: `key = SHA256(prev_answer || salt)`, keystream `= HMAC-SHA256(key, u16be(n) || u32be(counter))`, XOR the base64 body, zlib-inflate, check SHA-256. The first `prev_answer` is the audio token; thereafter it's the *solved* canonical answer of the previous note. So each note is its own mini-puzzle whose answer unlocks the next. Working through all 19:

1. Overlapping DSSS frames — despread with a pilot (base 3, extra sample every 19th chip), Hamming(7,4) de-interleave, CRC32 picks the genuine frame. 2. 9-tap FIR + bias via RANSAC over noisy calibration, then invert a circularly-rotated capture. 3. Dual-tone codebook from a training WAV + time calibration, decode 64 symbols. 4. Hamming(7,4) serializer (unknown permutation + polarity) recovered from calibration, bit-plane de-interleave. 5. Affine model with one interaction term, 14 outliers, RANSAC. 6. Convolutional code — recover masks/polarities, Viterbi decode. 7–8. Affine / circular-convolution maps over F257, solved and inverted. 9. Block substitution + positional permutation. 10. 32-bit permutation + XOR mask. 11–12. Lane/byte reconstruction and permuted-alphabet base32, verified by archive SHA-256. 13. Differential QPSK with permuted phase increments. 14. Chirp-slope bijection (symbol length 89). 15. Fragment chain reconstruction across two header revisions. 16. Canonical Huffman with unknown lengths + two bit-bursts. 17. Reed–Solomon stripes over F257 (degree 7, 2 corrupt shards/group). 18. PPM "film" with nibble-coded red channel and per-row cyclic shifts.

Every stage self-validates (CRC32 or SHA-256), so each canonical answer feeds the next key cleanly. Record 19 inflates directly to the flag.

Key insight: ignore the DTMF red herring — the `data` chunk size is truncated, and everything interesting lives in the bytes the player's audio tool refuses to read.

## Flag
```
BYPASS_CTF{qu137_57r1n95_571ll_51n9}
```
