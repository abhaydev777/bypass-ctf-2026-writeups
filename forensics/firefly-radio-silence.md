# Firefly Radio Silence
**Category:** Forensics · **Points:** 150

## The challenge
The file `Firefly_Radio_Silence.wav` looks like a short, noisy stereo clip, but it carries a deeply nested, self-checking puzzle. A `bCFG` RIFF chunk holds a JSON spec and a `bDAT` chunk holds an encrypted archive. Every stage validates the next with a digest, CRC or SHA, so the whole thing is a chain that ends in the literal flag — nothing is submitted until the final record decrypts cleanly.

## Approach & solution
**Stage 1 — demodulate the carrier to a token.**
The two stereo channels are a 2×2 integer mix of a source signal and interference. The 96-frame calibration block lets you least-squares fit the mix matrix `M = [[3,1],[-2,4]]`; inverting it recovers the source. The source is 16 bursts across 8 modulations (FSK, QAM, WALSH, PPM, MULTI, PWM, PSK, CHIRP), each decoded by minimum-distance template matching. Each burst carries an affine label map (`a` odd, `b` mod 16) solved from the four training labels `[0,3,5,10]`, which turns matched symbols into nibbles → bytes. The hex of those decoded bytes is the **token**.

**Stage 1 decrypt.** `key = SHA256(token)`, keystream = `HMAC-SHA256(key, nonce || counter)`, XOR against `bDAT`, then zlib-inflate. The SHA-256 matched and produced an inner WAV.

**Stage 2 — the inner WAV (DTMF layer).**
The inner data chunk is DTMF-like but time-scaled by 41/40. Each symbol is a strong *decoy* tone plus a weak *data* tone; the pilot sequence `0123456789ABCDEF` gives the weak-key mapping. Packets use sync `DABCA1`, column-interleaved Hamming(7,4), each with a CRC; duplicate packet indices are resolved using the stream CRC. zlib-inflating the result yields the dispatch string:
`DISPATCH-6BF8878E29E77858F898C3F0A5BF922B5544684FA871AB5C`.

**Stage 3 — the `nARC` notebook (17 records).**
The final payload is a chain of 17 records. Each record is XORed with `SHAKE256("QB" || seq_u32be || previous_record_answers_joined_by_LF)` and then inflated. The key detail is that only the **immediately previous** record's answers feed the next record's keystream (not a running concatenation of all prior answers), with record 1 seeded by the decoded dispatch. Each record is itself a puzzle — prefix-free code inference, serpentine film, GF(2) affine RANSAC, permuted base32, Viterbi with lexicographic ties, mod-251 feedback cipher, canonical Huffman, DSSS, Reed–Solomon over F257, circular convolution over F257, BWT/MTF codec recovery, and more — and every record decrypting correctly confirms the previous record's answers. **Record 17 decrypts directly to the flag.**

## Flag
```
BYPASS_CTF{7h3_57471c_l34rn3d_70_51n9}
```
