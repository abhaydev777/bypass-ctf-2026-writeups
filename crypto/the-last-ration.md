# The Last Ration
**Category:** Cryptography · **Points:** 200

## The challenge
We were given the generator `salt_lake.py` and a `quarantine_receipts.json` capture. Three dispatchers each publish 72 shuffled "ticket" labels (64 shared values plus 8 local ones per dispatcher), each ticket pushed through that dispatcher's own Möbius map modulo `2^31 − 1`. They also publish 26 receipts each — linear combinations `(salt + Σ cᵢ·balᵢ) mod q` over a 61-bit prime `q`, but with the low 16–20 bits truncated. The key is `SHA256` of the core ticket bytes in dispatcher-0's alias order, guarded by an HMAC tag; recover it and decrypt the flag.

## Approach & solution
Two sub-problems: re-identify which published labels are the same underlying value, then solve for the secret bytes despite the truncation.

**1. Match the shared tickets by cross-ratio.** A Möbius (fractional-linear) map is fixed by 3 points, and the cross-ratio of 4 points is invariant under it. So I matched the 64 shared tickets across dispatchers by cross-ratio: three points fix a candidate map and a fourth filters the false matches. That aligned all 64 shared tickets in about 2 seconds, giving the 128 "core" bytes as unknowns (two bytes per shared value).

**2. One big lattice over all receipts.** The balances are read from each 2-byte value in three different ways (little-endian, big-endian, and `w0 + 256·(255 − w1)`). Keeping the bytes as separate unknowns makes all three byte-orders *linear*, so every one of the 78 receipts (26 × 3 dispatchers) becomes a linear equation in 128 byte-unknowns plus 24 local balances — with each receipt's truncated low bits as a small q-ary error coordinate. I centered everything and weighted the error coordinates to `2^20`, built a single lattice of dimension 231, and ran plain LLL. With all three dispatchers the target vector sits about `2^7` below the Gaussian heuristic (comfortable); with only two it would be about `2^3.5` (marginal). LLL finished in ~11 minutes and recovered the bytes.

```
matched 64 / 64; core = 64
lattice dim 231, vars 152, receipts 78
LLL done
TAG OK: BYPASS{the_last_ration_off_western_avenue_...}
```

**3. Rebuild and decrypt.** I reassembled the ledger, confirmed it against the `"receipt"` HMAC, and decrypted. I also validated the whole pipeline on a planted-flag self-test instance generated straight from `salt_lake.py`, which passed.

## Flag
```
BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}
```
