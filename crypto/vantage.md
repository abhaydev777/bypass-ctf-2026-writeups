# VANTAGE
**Category:** Cryptography · **Points:** 200

## The challenge
`cipher.py` is the public spec of "VANTAGE," a 128-bit block cipher dressed up as a modern SPN — 10 rounds of an 8-bit S-box, an AES-style MDS (MixColumns) diffusion layer, and a round-key schedule — used in CTR mode. `output.txt` gives a nonce and a ciphertext, and tells us the plaintext begins with the 16-byte ASCII header `vantage-markets:`. The key was random and is not stored. Recover the message.

## Approach & solution
The "confusion" layer is fake. The S-box is `SBOX[x] = rotl8(gmul(x, 0x03), 1)` — multiplication by a constant in `GF(2^8)` followed by a bit-rotation, both of which are **`GF(2)`-linear**. I confirmed it outright:

```python
assert all(SBOX[a ^ b] == SBOX[a] ^ SBOX[b] for a in range(256) for b in range(256))
```

Since the S-box, the MDS layer, and the key XORs are all linear over `GF(2)`, the entire block function `E_K(·)` is **affine** in both the key and the input. In particular `E_K(x) ⊕ E_K(0)` is a fixed linear function of `x` that does not depend on `K`.

In CTR mode the keystream for block `i` is `E_K(nonce || i)`. Writing `E_K(blk) = L(blk) ⊕ E_K(0)` with `L` public and key-independent, the key only enters through the single constant `E_K(0)`. With one known-plaintext block (the header) I recover that constant and then every other keystream block for free:

- `k0 = ct[:16] ⊕ header` is the first keystream block `E_K(nonce||0)`.
- For any block `i`: `keystream_i = k0 ⊕ E_0(nonce||0) ⊕ E_0(nonce||i)`, where `E_0` is the cipher run with the **zero key** (fully computable).

```python
def attack(ct, n, hdr):
    k0 = xor(ct[:16], hdr); z = bytes(16); e0 = keystream_block(z, n, 0)
    return b"".join(xor(ct[i:i+16],
                        xor(k0, xor(e0, keystream_block(z, n, i//16))))
                    for i in range(0, len(ct), 16))
```

I verified the attack against a fresh random-key encryption, then ran it on the capture to recover the full plaintext. Only the 16-byte header and the public spec were needed — no key search.

## Flag
```
BYPASS_CTF{4ff1n3_c1ph3r_f4k3_sb0x_l1n34r_br34k_129_qu3r13s}
```
