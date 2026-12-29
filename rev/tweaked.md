# tweaked
**Category:** Reverse Engineering · **Points:** 200

## The challenge
We were given a small ELF called `tweaked`. The name is the hint: it looks like a standard block cipher but the S-box has been tampered with, so it is not real AES. The verification constants live in `.rodata`, lightly obfuscated, and the goal is to invert the transform and recover the flag.

## Approach & solution
Everything the checker needs sits in `.rodata`, and in this binary the file offset equals the virtual address, so I could read the tables straight out of the bytes. Every table is XORed with a one-byte key. There are two keys present: `0xc3` is the anti-debug/ptrace decoy, and the real key for the data tables is `0x3c`. Pulling the tables with `0x3c`:

```python
d = open('tweaked', 'rb').read()
KEY = 0x3c
t = lambda a, n: bytes(b ^ KEY for b in d[a:a+n])
S  = t(0x21e0, 256)   # substitution box
K1 = t(0x21a0, 50)    # additive key
K2 = t(0x2160, 50)    # xor key
R  = t(0x2120, 50)    # rotation amounts
T  = t(0x20e0, 50)    # target / expected output
```

I confirmed `S` was a genuine permutation (all 256 values present), which means it is invertible. There is also a decoy flag stored as two XORed buffers, which decodes to `BYPASS_CTF{d3c0y_v3r1f13r_n0t_th3_r34l_fl4g}` — a nice trap if you grab the first flag-looking string you see.

The per-byte transform the binary applies is: substitute through the S-box, add `K1`, rotate left by `(R & 31) % 8`, then XOR with `K2`, and compare against `T`. To recover the flag I just run that backwards for each of the 50 positions — XOR out `K2`, undo the rotate, subtract `K1`, then look up which input byte the S-box maps to that value:

```python
out = []
for i in range(50):
    v = T[i] ^ K2[i]
    r = (R[i] & 31) % 8
    v = ((v >> r) | (v << (8 - r))) & 255   # undo rol
    v = (v - K1[i]) & 255
    out.append([c for c in range(256) if S[c] == v])
print(bytes(c[0] for c in out if c))
```

Every position resolved to exactly one candidate byte (the S-box is a bijection), so the flag came out unambiguously.

## Flag
```
BYPASS_CTF{tw34k3d_sb0x_n0t_4es_tr4c3_m3_1f_u_c4n}
```
