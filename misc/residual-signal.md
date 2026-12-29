# Residual Signal
**Category:** Miscellaneous · **Points:** 250

## The challenge
A multi-layer stego chain starting from a single image, `streak.png`. The pixel data hides a bitstream that unpacks, stage by stage, into an audio file whose spectrogram spells out the flag.

## Approach & solution
The image splits into two zones with two different encodings.

**Stage 1 — top band (rows 0–127).** The payload lives in the low 2 bits of the blue channel. I packed each run of four 2-bit values into a byte:

```python
b = a[:128,:,2] & 3
v = b.reshape(-1,4)
d = (v[:,0]<<6 | v[:,1]<<4 | v[:,2]<<2 | v[:,3]).astype('uint8').tobytes()
```

**Stage 2 — lower rows (128+).** Here the data is scanned in a serpentine order whose start offset per row comes from the alpha-channel sum mod 32, and the direction flips every other row, reading 2 bits from a rotating R/G/B channel. The recovered bytes are a delta stream, so I undid the differencing (`diff` mod 256) and then walked a running CRC32 until it hit the target `0x4E82E224`, which marked the exact end of the clear payload:

```python
p = np.diff(np.concatenate([[73], w.astype(int)])) % 256
# running crc32 until it equals 0x4E82E224 -> clear.bin
```

**Stage 3 — reassemble the audio.** `clear.bin` is a 44-byte WAV header plus a tape body that had been cut into 16 interleaved strips with a known permutation `[7,2,13,5,0,11,4,15,8,1,12,3,14,6,9,10]`, with the odd-indexed strips reversed. I de-interleaved and un-reversed the strips, verified the restored CRC32 against the stored target, and wrote out `choir.wav`.

Finally I rendered the spectrogram of that audio (STFT, Hann window, dB scale). The flag is drawn in the frequency content as readable text, next to the Firefly/butterfly emblem:

```python
f = np.abs(np.fft.rfft(windowed_frames))
# 20*log10 -> clip -> image
```

## Flag
```
BYPASS_CTF{DUSK_F4LLS_TW1CE}
```
