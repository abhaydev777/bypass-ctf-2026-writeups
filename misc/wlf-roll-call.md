# WLF Roll Call
**Category:** Miscellaneous · **Points:** 150

## The challenge
A long chain of small logic puzzles sealed behind a key-derivation scheme. Each answer derives the key that unlocks the next stage, and the chain only terminates at a final record that holds the flag. The twist is that nothing is given except the first dispatch token, so every stage has to be solved correctly and in order.

## Approach & solution
The chain has three linked parts plus a final archive.

First came 35 small puzzles (C01–C35). Each stage's key is `SHA256` of the canonical JSON of the previous answer, expanded into a BLAKE2b counter stream, with a SHA256 digest check so I knew immediately when an answer was right. Most of these were constraint puzzles, so I threw a generic backtracking/CSP solver at them and let the digest check confirm each step. Page 36 handed over the archive token.

That token unsealed `archive.csv` (size and SHA256 matched the terminal row, confirming the decryption). The archive contained a sudoku; solving it and reading one symbol per glyph row produced a `DISPATCH-...` token:

```
DISPATCH-401A2A1E84018525306FDEF2CA79570BDF68DC09BB695500
```

That dispatch token is the seed for the final chain. The records are stored base64-chunked inside `archive.csv`; each record `n` is `zlib`-inflated after XOR with a `SHAKE256` keystream over `"WC" || u32be(n) || previous_answer`:

```python
k = hashlib.shake_256(b'WC' + struct.pack('>I', n) + prev.encode()).digest(len(c))
p = zlib.decompress(bytes(a ^ b for a, b in zip(c, k)))
```

Records 1–18 are two puzzles each ("WC" domain), all solvable with the solvers I already had, and each solved record feeds the next. Record 19 is the terminal record and simply contains the flag.

## Flag
```
BYPASS_CTF{3v3ry_m1551n9_f4c3_m4773r3d}
```
