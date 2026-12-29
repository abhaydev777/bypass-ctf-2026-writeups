# number station
**Category:** Cryptography · **Points:** 200

## The challenge
A Diffie-Hellman style capture: a prime `p`, generator `g`, a public value `A = g^x mod p`, and a `flag_ciphertext`. The secret exponent `x` is the private key; recover it, derive the symmetric key from it, and decrypt the flag.

## Approach & solution
The weakness is the group order. Factoring `p − 1` showed it to be **smooth** — a product of small prime powers, each small enough (≤ 44 bits) to attack directly — which makes the discrete log solvable by **Pohlig–Hellman**.

The plan:

1. Factor `p − 1 = ∏ qᵢ^eᵢ`.
2. For each prime power `n = qᵢ^eᵢ`, project `g` and `A` into the order-`n` subgroup (`G = g^{(p−1)/n}`, `H = A^{(p−1)/n}`) and solve the small discrete log with **baby-step/giant-step**, lifting digit by digit through the `eᵢ` levels.
3. **CRT** the per-subgroup residues back together to get `x` mod `(p−1)`, verifying `g^x ≡ A (mod p)`.

```python
for q, e in factorint(p - 1).items():
    n = q**e; G = pow(g, (p-1)//n, p); H = pow(A, (p-1)//n, p)
    b = pow(G, q**(e-1), p); x = 0
    for k in range(e):
        h = pow(H * pow(G, -x, p) % p, q**(e-1-k), p)
        x += bsgs(h, b, q) * q**k
    rs.append(x); ms.append(n)
x, M = crt(ms, rs)
assert pow(g, x, p) == A
```

With `x` in hand, the symmetric key is `SHA256` of `x` serialized big-endian, and the flag is **AES-CTR** (zero IV) under either the first or last 16 bytes of that digest:

```python
D = hashlib.sha256(x.to_bytes((x.bit_length()+7)//8, 'big')).digest()
Cipher(AES(D[:16]), CTR(bytes(16))).decryptor().update(ct)   # or D[16:]
```

I recovered the discrete log — `x` is saved in `x.txt`:

```
21780433637965628836084848596627405323855816698082972782865722890555319278921894231822207972962053786162564535038237524613241337666954674896953392010511879556
```

Feeding the recovered key into the AES-CTR decrypt gives the flag.

## Flag
```
BYPASS_CTF{sm00th_ord3rs_sp1ll_th3_wh0le_s3cr3t}
```
