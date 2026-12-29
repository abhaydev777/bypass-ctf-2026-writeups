# Forbidden Signal
**Category:** Cryptography · **Points:** 150

## The challenge
We were given a small JSON capture of AES-GCM traffic: two single-block ciphertexts (`ct1`/`ct2`) with their tags (`tag1`/`tag2`), both encrypted under the *same nonce*, plus a target `aad` and `ct` for which we need to produce a valid authentication tag. No AAD was used on the two known messages. The flag is the forged tag.

## Approach & solution
Reusing a nonce in AES-GCM is fatal — this is the classic "forbidden attack." GCM's tag is `T = GHASH_H(A, C) ⊕ E_K(nonce||0)`, where `H = E_K(0)` is the authentication key and the mask `E_K(nonce||0)` is fixed for a given nonce. Because both known messages share the nonce, the mask cancels when we XOR their tags, leaving an equation purely in `H` over `GF(2^128)`.

For two single-block, no-AAD messages the GHASH reduces to `T = C·H^2 ⊕ len_block·H ⊕ mask`. XORing the two tag equations kills the mask and the (identical) length block, giving:

```
T1 ⊕ T2 = (C1 ⊕ C2) · H^2
```

So `H^2 = (T1 ⊕ T2) / (C1 ⊕ C2)` in the field, and `H` is the unique square root (squaring is a bijection in `GF(2^128)` of odd characteristic... here it's the Frobenius map, so `sqrt(x) = x^(2^127)`).

I implemented GCM's bit-reversed field arithmetic directly — multiply, inverse via `x^(2^128-2)`, and square root via 127 squarings:

```python
def forge(c1, t1, c2, t2, a, c):
    h = sqrt(mul(I(t1) ^ I(t2), inv(I(c1) ^ I(c2))))
    s = I(t1) ^ ghash(h, b"", c1)            # recover the mask
    assert s ^ ghash(h, b"", c2) == I(t2)    # consistency check on the 2nd msg
    return (s ^ ghash(h, a, c)).to_bytes(16, "big")
```

Once `H` is known I recover the nonce mask `s = T1 ⊕ GHASH_H("", C1)` (and confirm it against message 2), then forge a tag for the target by computing `s ⊕ GHASH_H(target_aad, target_ct)`. I sanity-checked the whole routine against real pycryptodome AES-GCM with five random keys and nonces — all five forgeries matched the genuine tags and verified under `decrypt_and_verify`. Running it on the real capture produced the forged tag, which is the flag.

## Flag
```
BYPASS_CTF{053407e2800721e405e47803e978b8a6}
```
