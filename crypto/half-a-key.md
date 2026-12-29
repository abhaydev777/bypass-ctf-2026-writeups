# Half a Key
**Category:** Cryptography · **Points:** 150

## The challenge
`leak.json` gives an RSA-1024 modulus `N`, public exponent `e = 65537`, the **top bits of one prime `p`** (`p_high_bits_known`, with the bottom 200 bits zeroed out), the number of unknown bits (`unknown_bits = 200`), and `flag_ciphertext`. With roughly the top 312 bits of a 512-bit prime leaked, the task is to recover `p`, factor `N`, and decrypt the flag.

## Approach & solution
When you know a high enough fraction of a factor's bits, Coppersmith's method (via the Howgrave-Graham lattice) recovers the rest. Here `p = p_high + x` with `0 ≤ x < 2^200`, and `p` divides `N`. For a 512-bit prime, knowing the top 312 bits (≈ 61%) is comfortably past the `N^{1/4}` bound, so a small-ish lattice works.

I built the standard Coppersmith lattice for the monic polynomial `f(x) = p_high + x mod p`, using shifts `N^{m-i}·f(x)^i` and extra `x^j·f(x)^m` rows, scaled by `X = 2^200`. After LLL reduction the short vectors give a polynomial with the true root over the integers; I factor it with sympy, take the degree-1 factor, and read off `x`, then confirm with `gcd(p_high - x, N)`:

```python
M = IntegerMatrix.from_matrix([[ (r[c] if c < len(r) else 0) * X**c
                                 for c in range(n)] for r in rows])
LLL.reduction(M)
# read reduced rows back as polynomials, factor, take the linear root
g = gcd(ph - b // a, N)
if 1 < g < N: return g           # a nontrivial factor of N
```

A lattice parameter around `m = 4–6` was enough to produce the factor. That gives `p` (and `q = N // p`, both verified prime).

Decryption is the small twist: the flag isn't RSA-encrypted. It's **AES-128-CTR** keyed directly with the **first 16 raw bytes of `p`** (big-endian, no hashing), and the first 16 bytes of the ciphertext are used as the initial counter value:

```python
pb = p.to_bytes(64, "big")
AES.new(pb[:16], AES.MODE_CTR, nonce=b"", initial_value=ct[:16]).decrypt(ct[16:])
```

That yields clean ASCII starting with `BYPASS_CTF{`.

## Flag
```
BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}
```
