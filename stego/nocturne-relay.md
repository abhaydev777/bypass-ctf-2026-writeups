# Nocturne Relay
**Category:** Steganography · **Points:** 250

## The challenge
The drop was a WAV, `n.wav`: a 52.7-second, 8 kHz stereo clip holding a custom RIFF with extra chunks. Two DTMF voices overlap in the audio, one is a jammer, and the real one carries a dispatch packet. That dispatch bootstraps a 61-link chain of encrypted puzzle records that finally yields the flag.

## Approach & solution
**RIFF chunks.** Besides `fmt`/`data`, the file carries custom chunks: `nrly` (a modem spec), `nIDX` (the chain spec) and `nARC` (the records, stored one nibble per 16-bit sample). I pulled those out first.

**Splitting the two DTMF streams.** There are two overlapping DTMF streams in the stereo signal. `(R - L)/2` is the real transmission and `(L + R)/2` is a jammer. The tones are deliberately detuned: `682 751 831 918` Hz low and `1180 1303 1443 1593` Hz high. A 16-symbol pilot at the start is the digit mapping (each of the 16 symbols once, in order 0..F).

**Recovering symbols and packets.** Symbol lengths are 480 or 600 samples at random, so I couldn't assume a fixed grid — I used dynamic programming over the Goertzel tone energies to find symbol boundaries (97 symbols for a full packet, 58 for the short one). The symbol stream reads `DABCA1` + three hex length digits + payload. The FEC is standard Hamming(7,4), column-interleaved; all CRCs passed. Indexes 1 and 4 each had a rival valid packet, and the stream CRC32 picked the correct pair. zlib-inflating the result gave the dispatch:

```
DISPATCH-8BCA4C20891185CEC89E713653528083E810976A49B54148
```

**The puzzle chain.** The `nARC` payload is 60 two-puzzle records (61 links in all). Each record is encrypted with `key = SHAKE256("NR" || seq || previous_plaintext)`, chaining each link to the one before, then zlib-compressed. I ran the chain link by link, dispatching each record to the right solver by its puzzle title (resumable from the per-link cache so I didn't redo work on reruns). A couple of the puzzle types needed fresh solvers written on the spot (a carrier/choir pair among them), but the structure held: decrypt with the derived key, solve both sub-puzzles, feed the plaintext forward as the next link's key material.

After verifying all 61 links end to end, the final plaintext carried the flag.

## Flag
```
BYPASS_CTF{nocturne_relay_155faf4e66694bf62f8d6094d2c275e6}
```
