# Dead Air Hymn
**Category:** Steganography · **Points:** 200

## The challenge
`Dead_Air_Hymn.wav` is presented as a damaged radio playing the last transmission from the night an evacuation failed. The audio is a cover; the real message is buried in the file and in the stereo signal.

## Approach & solution
I started by walking the WAV structure instead of just listening to it. Besides the normal audio chunks the file carried three extra, non-standard chunks:

- `nrly` — modem/tone settings
- `nIDX` — the rules for a puzzle chain
- `nARC` — an encrypted archive stored in the low 4 bits of every audio sample

The actual transmission is hidden in the stereo field. Subtracting the left channel from the right cancels the music and leaves a phone-keypad (DTMF) tone signal, deliberately off-pitch and with the key mapping scrambled. The first 16 tones are a calibration sequence that hands you the correct tone-to-digit mapping. Applying that and running error correction, all 8 packets passed their checksums and unpacked to a dispatch code beginning `DISPATCH-E02E…`.

That dispatch code is the key to the first record of the `nARC` archive. From there it is a chained puzzle: each record decrypts to the answer that forms the key for the next, 54 stages in total, every one verified against a stored digest so a wrong answer stops you dead. I solved them in order and the final record decrypted cleanly to the flag, which only happens if every earlier answer was correct.

## Flag
```
BYPASS_CTF{dead_air_hymn_1d946854842a069aa56e4dec90da72fb}
```
