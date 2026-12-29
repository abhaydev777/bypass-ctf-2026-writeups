# Winter Protocol
**Category:** Miscellaneous · **Points:** 200

## The challenge
A single handout file drives a 54-record puzzle chain. Line 1 is a JSON spec describing a 57-layer reward graph and a glyph table; the following lines are `sequence|base85` ciphertext records. The goal is to walk the chain to the final record and read the flag.

## Approach & solution
Line 1 of `Winter_Protocol.txt` is the spec. The first job (`stage1.py`) is to find the maximum-reward path through the 57-layer graph with total cost `<= 228`, solved with a DP that uses a lexicographic tie-break so the result is deterministic. Reading the glyphs along that optimal path spells out a `DISPATCH-...` token, which is the seed for the chain.

Each record after that is decrypted the same way (`wp.py` / `am.py`): derive a keystream with `SHAKE256` over `"WP" || u32be(seq) || previous_answers_joined_by_LF`, XOR it against the base85-decoded ciphertext, then `zlib`-inflate the result:

```python
key = hashlib.shake_256(b'WP' + struct.pack('>I', seq) + '\n'.join(prev).encode()).digest(n)
plain = zlib.decompress(bytes(a ^ b for a, b in zip(ct, key)))
```

The chain is 54 records, two puzzles each, and every answer feeds into the next record's key — so one wrong answer breaks the rest of the chain. I solved them by pointing the existing puzzle solvers (the salt-lake, aster-meridian, and the local `new/` solvers) at each record and letting the inflate succeed/fail act as the correctness check. Record 55 is the terminal record and contains the flag.

## Flag
```
BYPASS_CTF{winter_protocol_ab5a310c75cfd31b3c68c296e79018fb}
```
