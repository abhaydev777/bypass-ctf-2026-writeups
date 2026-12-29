# Emergency Interlock
**Category:** Reverse Engineering · **Points:** 100

## The challenge
`Emergency_Interlock.vcd` is a logic-analyser capture of a control bus. The bus traffic reconstructs a token that unlocks a note chain, and the notes are a run of reverse-engineering puzzles that end in the flag.

## Approach & solution
The `CONTROL4` spec describes 10 modules sending differential 9-bit words. Each module's bit order and toggle convention come from the training bytes 150, 59 and 208. Decoding the bus that way gives 90 data bytes; written as lowercase hex, those open note 1 of `NOTES4`, which uses HMAC-SHA256 with a salt.

From there it is a 20-puzzle chain, each answer feeding the next note's key. The puzzles were a mixed bag:

1. Affine instrument model with a permuted B sensor, gain and bias
2. Key/door/switch labyrinth
3. Canonical Huffman decoding with burst-error repair
4. Reversible VM with an export permutation
5. Mealy machine with noisy second outputs
6. FIR filter: recover the kernel, then invert it
7. Reversible cellular automaton (rule 176, rotation 22)
8. Packed VM
9. Projection grid, solved as a MILP with SciPy
10. GF(2) parity image
11. Quadratic ANF byte permutation

…and so on through the rest of the twenty. Solving them in order and carrying each answer forward, note 21 decrypted to the flag.

## Flag
```
BYPASS_CTF{0n3_m0r3_h34r78347}
```
