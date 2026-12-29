# Jackson Gatekeeper
**Category:** Reverse Engineering · **Points:** 100

## The challenge
We were given `Jackson_Gatekeeper.bin`: a `JGATE4` magic, a little-endian u32 header length, a JSON header, then 7200 bytes of VM code. The header describes five stack-machine modules and a "notebook" of 20 sealed pages, where solving each page reveals the key to the next. The flag is behind page 21.

## Approach & solution
The first job was the VM. Each of the five modules uses its own scrambled opcode numbering, so I reconstructed the real meaning of every opcode from the calibration states the header ships. For each candidate operation I replayed the recorded `before` state and kept only the ops that produced the recorded `after` state, then propagated uniqueness (once an opcode is pinned, remove it from the others' candidate sets) until each number resolved:

```python
def step(op, a, s, r, pc):
    s = s[:]; r = r[:]; pc += 1
    if   op == 'PUSH': s.append(a)
    elif op == 'LOAD': s.append(r[a % 8])
    elif op == 'SAVE': r[a % 8] = s.pop()
    elif op in ('ADD','SUB','XOR','AND','OR','MUL'):
        b = s.pop(); x = s.pop()
        s.append({'ADD': x+b, 'SUB': x-b, 'XOR': x^b,
                  'AND': x&b, 'OR': x|b, 'MUL': x*b}[op] & 0xffff)
    elif op == 'ROT': x = s.pop(); k = a % 16; s.append((x << k | x >> (16-k)) & 0xffff)
    # ... DUP/SWAP/DROP/NEG/SELECT/JNZ
    return s, r, pc
```

With the opcode tables fitted I ran all 20 programs to their terminal states and took the token as the SHA-256 of the compact JSON of every final `[stack, registers, pc]`.

The notebook itself is the chain. Each page `n` is decrypted with a key of `SHA256(previous_answer + salt)`, expanded into an HMAC-SHA256 keystream, XORed over the base64 ciphertext, and zlib-inflated; the header stores a SHA-256 of each plaintext so I could verify every step:

```python
key = hashlib.sha256(prev.encode() + bytes.fromhex(salt)).digest()
ks  = b''.join(hmac.new(key, struct.pack('>HI', n, i), hashlib.sha256).digest()
               for i in range(len(ct)//32 + 1))
pt  = zlib.decompress(bytes(a ^ b for a, b in zip(ct, ks)))
assert sha(pt) == page['sha256']
```

`auto.py` walked the 20 pages, matching each page's description to a solver I already had and resuming from `answers.json`. The only page type my automation did not already know was page 19 — a weighted parse-tree (min-cost CYK-style) problem — which I solved separately in `p19.py` by filling a chart over the terminals and taking the cheapest derivation of the root symbol.

Once every page was answered, the final answer unsealed page 21, which held the flag in `data/p21.json`.

## Flag
```
BYPASS_CTF{7h3_l47ch_k3p7_175_pr0m153}
```
