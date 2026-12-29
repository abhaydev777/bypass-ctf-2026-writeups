# Silver Lake Supply Run
**Category:** Miscellaneous · **Points:** 150

## The challenge
Another sealed chain of puzzles, this time framed as supply "dockets". Each stage is a small optimisation problem whose answer derives the key to the next, ending in a final record that carries the flag.

## Approach & solution
The structure mirrors the other roll-call style challenges, so I reused the same machinery.

The first part is 43 small optimisation dockets (W01–W43). Each stage's key is `SHA256` of the compact JSON of the previous answer, expanded into a BLAKE2s counter stream with a digest check to confirm correctness. I solved each docket (routing/packing/assignment style problems) and let the digest tell me when a stage was right. Page 44 produced the archive token.

Feeding that token to the unsealer opened the sealed archive into `archive.txt`, with the hash verified against the stored value. The archive contained a budgeted layered-route problem; solving it and mapping the route through the glyph table yielded the `DISPATCH-...` token (`dispatch.txt`).

That dispatch token seeds the final chain. Each record is XOR-decrypted against a keystream keyed on the `"WS"` domain and the previous answers, then `zlib`-inflated — same pattern as the sibling challenge, only the domain tag differs:

```python
# per-record keystream keyed on domain "WS" + record number + previous answer
# XOR, then zlib.decompress -> next record JSON
```

Records 1–18 are two puzzles each in domain "WS", every one solvable with the existing solvers, chained so each answer unlocks the next. Record 19 is the terminal record and holds the flag.

## Flag
```
BYPASS_CTF{0n3_m0r3_m1l3_83f0r3_d4wn}
```
