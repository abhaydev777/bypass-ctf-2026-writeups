# When the Network Went Dark
**Category:** Cryptography · **Points:** 200

## The challenge
We were given the generator `cordyceps.py` and `recovered_signal.json` — 12 captures plus a sealed flag. For each of 12 primes `qᵢ ≈ 8200` the capture publishes `b = a·Sᵢ + g·hₜ·Eᵢ (mod qᵢ)`, where `a` and `g` are public, `Sᵢ` (38×6) and `Eᵢ` (13×6) are secret, and `hₜ` is a hidden small 13-vector built from a tiny `z ∈ [−2,2]^6` (its cyclic products `zᵢ·z_{i+1}` and `z₀z₂z₄`). The *same* `hₜ` for a given slot `t` (of 144) appears across captures — each capture omits 12 slots, so every slot shows up in 11 captures. The key is `SHA256` of all `Sᵢ` plus the sign-canonicalised, sorted `z` columns, checked by an HMAC tag.

## Approach & solution
This is a **hidden-lattice / Nguyen–Stern**-style recovery of the small secret `h` vectors.

**1. Fold the captures together.** Divide each row by `g`, then CRT the 12 captures into a single system modulo `Q = ∏ qᵢ ≈ 2^157`. For a slot missing from capture `m`, multiplying its row by `qₘ` lifts it to hold mod `Q` while keeping the hidden part (`qₘ·hₜ`) small.

**2. Find the orthogonal lattice.** I built the lattice of integer combinations `u ∈ Z^144` with `u·A' ≡ u·B' ≡ 0 (mod Q)`. Because each row is `0` mod its own missing prime, no single pivot set is a unit modulo every prime, so I constructed the kernel per prime, CRT-paired the ~100 basis vectors, appended `Q·I`, and LLL-reduced the resulting 244×144 generating set (~250 s with fpylll).

**3. Isolate span(H) and pull out `z`.** The first 131 reduced vectors (log₂ norm ≈ 51, with a clear gap to ≈ 55) are exactly the ones orthogonal to `H` over `Z`. Their integer kernel, after scaling by `diag(q_missing)`, is the 13-dimensional `span(H)`. BKZ + enumeration inside that span found precisely the 6 vectors with all entries in `[−2,2]` — the `z` columns.

**4. Rebuild and decrypt.** Trying all 720 column orders to reconstruct the product terms, the consistent one lets me solve for `Sᵢ` and `Eᵢ` by Gaussian elimination mod each `qᵢ`. I then formed the key, confirmed the HMAC tag, and decrypted the sealed flag. A planted-flag instance from `gen_test.py` validated the pipeline end to end.

## Flag
```
BYPASS{the_infection_outlived_the_network_bb44fd920c4bb893a5893dbd70065310}
```
