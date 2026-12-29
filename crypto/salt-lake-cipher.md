# Salt Lake Cipher
**Category:** Cryptography · **Points:** 150

## The challenge
`Salt_Lake_Cipher.json` is a layered archive. An outer chain of 44 self-describing puzzle "pages" leads to an archive token; the token unseals an inner archive; that archive hides a `DISPATCH` code behind a noisy algebraic stage; and the DISPATCH seeds an inner chain of 18 two-puzzle records, the last of which (record 19) is the flag.

## Approach & solution

**1. Outer chain (44 pages).** Each page is a small crypto/reversing puzzle. The `SHA-256` of its compact-JSON answer is the key that decrypts the next page, and every page came with its expected `SHA-256` digest so I could confirm each step. I solved pages 1–44 with the solver scripts `s1.py`..`s44.py` (helpers `lib.py`, `la.py`); page 45 is the archive token. The keystream is HMAC-SHA256 in counter mode:

```python
def ks(key, nonce, n):
    o = b''; i = 0
    while len(o) < n:
        o += hmac.new(key, nonce + struct.pack('>I', i), hashlib.sha256).digest(); i += 1
    return o[:n]
```

**2. Open the sealed inner archive (`arch.py`).** Same HMAC-SHA256 stream + zlib; both the declared size and `SHA-256` matched after inflating.

**3. Recover the DISPATCH (`gate.py`).** The bench rows satisfy `a·b + c ≡ r (mod p)`, so pairwise `gcd`s of `a·b + c − r` reveal `p = 65539`. Each stream then gives noisy points of a secret sum (degree `n`) and product (degree `2n`) polynomial seen through two affine relabelings. I undid the affine maps, error-corrected sum and product with **Berlekamp–Welch**, split `A` and `B` via a **polynomial square root** of `(A+B)^2 − 4AB`, packed the coefficients as `u16be`, and let a **CRC32** check select the correct ordering — deframing to the `DISPATCH` code.

**4. Inner chain (18 records → flag).** Each record is keyed by `SHAKE256("AC" || seq || previous answers)`. `auto2.py` matches each of the two puzzles per record (by title or text) to a solver from the shared bank — `old/` (reused from the reversing-chains set) or `new/` — runs them, and feeds the joined answers forward. Record 19 decrypted to the flag.

## Flag
```
BYPASS_CTF{7h3_7ru7h_5urv1v35_7h3_f1r3}
```
