# The Vaccine Courier
**Category:** Cryptography · **Points:** 100

## The challenge
`The_Vaccine_Courier.dat` is a custom container: an 8-byte `VAC4` header followed by JSON. The payload is a set of error-correcting-code puzzles whose decoded answers unlock a chained note archive that ends in the flag.

## Approach & solution
After the `VAC4` header the file is JSON in two parts. The first part is a list of coding-theory puzzles, each record naming its own scheme and giving the received words to decode, for example:

- **Extended parity / Hamming** — `message_bits: 4`, `word_bits: 8`, single-error-correcting, with the parity layout spelled out (data at positions 3,5,6,7, even parity at 1,2,4, total parity at 8).
- **Affine Boolean code** — `message_bits: 6`, `word_bits: 32`, up to 7 errors, where word bit *x* is `parity((message AND 31) AND x) XOR message_bit_5`.
- **Binary field** codes and similar.

I decoded each received word back to its message to recover the per-stage answers. Those answers drive the second part, a chain of 22 notes where each note only decrypts if the preceding answers are correct. The chain decrypted all the way through, and since the final flag only appears when all 22 notes resolve, the flag itself is the confirmation that every stage was decoded right.

## Flag
```
BYPASS_CTF{50m3wh3r3_83y0nd_7h3_w4ll}
```
