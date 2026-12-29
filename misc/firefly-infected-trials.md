# Firefly Infected Trials
**Category:** Miscellaneous · **Points:** 150

## The challenge
`Firefly_Infected_Trials.json` is a chained puzzle file: a sequence of encrypted pages where the answer to each page is the key that unlocks the next, framed as a series of lab trials.

## Approach & solution
The JSON is a chain where every answer, hashed with SHA-256, becomes the decryption key for the following page, and each page carries a stored digest so a correct answer is confirmed before moving on. Stage one alone is 34 notebook pages, and the puzzles across the whole chain are a tour of logic and circuit problems:

- locating the faulty gates in a noisy circuit
- reversing a sequence of reversible gates
- building a reduced ordered binary decision diagram (ROBDD)
- minimising a sum-of-products expression
- SAT solving and model counting
- running a gate-delay waveform simulation
- inverting a Walsh spectrum

In total it chained 54 puzzles, each one checked against a digest, CRC or zlib integrity check, so there was no way to fudge an answer and keep going. I solved them in order, carrying each confirmed answer into the next key, and the final page decrypted to the flag.

## Flag
```
BYPASS_CTF{7h3_1mp05518l3_m4ch1n3_dr34m3d}
```
