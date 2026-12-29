# Seattle Subway Echo
**Category:** Forensics · **Points:** 150

## The challenge
We were handed a single file, `Seattle_Subway_Echo.wav`. It plays like a wall of noise, but the RIFF container carries custom chunks (`bCFG`, `bDAT`, `ecOR`/`ecAR`) alongside the audio data. The goal was to pull a hidden archive out of the echoes and work through the puzzle chain inside it to the flag.

## Approach & solution
I started by parsing the RIFF chunks instead of the audio. The `bCFG` chunk is JSON describing a capture split into segments, each a 2-channel mix with a known 2x2 FIR channel matrix and a couple of calibration impulses. That is the whole trick for stage 1: each segment is two hidden symbol streams run through a 2x2 convolution, and because the organisers gave calibration impulses I could recover the exact impulse responses and invert the mix with rational arithmetic (no floating-point error).

For every segment I lifted the two channels, rebuilt the four FIR filters `H[m][src]` from the calibration impulses, formed the 2x2 determinant polynomial, and did exact polynomial deconvolution using `fractions.Fraction`:

```python
det = sub(mul(H[0][0],H[1][1]), mul(H[0][1],H[1][0]))
num = [sub(mul(H[1][1],y[0]), mul(H[0][1],y[1])),
       sub(mul(H[0][0],y[1]), mul(H[1][0],y[0]))]
# solve det * x = num exactly, one tap at a time
```

Reading the symbol pairs out at the configured stride gave a byte stream per segment; concatenated and hex-encoded, that is the token. The token is the key: `SHA256(hex token)` feeds an HMAC-SHA256 counter keystream that XOR-decrypts the `bDAT` chunk, and the result inflates to `work/stage2.wav`. The config even stores the expected length and SHA-256, so I knew the recovery was exact.

Stage 2 (`stage2.py`) repeats the idea on the `ecOR`/`ecAR` chunks of that recovered WAV: a pilot two-tone signal carries a Base32 dispatch that bootstraps record 1 of the puzzle chain.

From there it is a linked puzzle chain. Each record holds two small puzzles (`s01.py` through `s18.py`); the two answers joined by a newline derive the key that unlocks the next record. I walked the chain record by record, and record 19 decrypts straight to the flag.

## Flag
```
BYPASS_CTF{7h3_w4ll5_wh15p3r_84ck}
```
