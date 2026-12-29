# Pittsburgh Checkpoint
**Category:** Reverse Engineering · **Points:** 150

## The challenge
We were handed a single container file, `Pittsburgh_Checkpoint.cvm`. It is a nested puzzle: an outer custom VM whose output unlocks a second-stage blob, which in turn contains an inner VM and a long chained archive. The flag sits at the very end of that chain.

## Approach & solution
The file starts with a `CVM9` magic, a little-endian u32 header length, then a JSON spec, then bytecode, then an encrypted archive. The JSON describes several VM modules. The trick is that the opcode numbers and the physical register indices are deliberately scrambled per module, so you cannot just read the instruction set off the header.

I recovered the real register mapping and opcode table from the calibration data that ships in the header. Each module carries a physical-probe fingerprint list and a set of before/after calibration states. For every encoded opcode I ran all candidate operations against the calibration and kept only the ones whose `(before) -> (after)` transition matched exactly. That narrows every word down to a single operation:

```python
def step(op, a, b, c, i, s):
    r, m, pc = list(s[0]), list(s[1]), s[2]; q = pc + 1; v = None
    if   op == 'MOV':   v = r[b]
    elif op == 'ADD':   v = r[b] + r[c]
    elif op == 'XOR':   v = r[b] ^ r[c]
    elif op == 'ROL':   v = rol(r[b], (r[c] + i) % 16)
    elif op == 'MUL':   v = r[b] * r[c]
    elif op == 'LOAD':  v = m[(r[b] + i) % 16]
    elif op == 'JNZ':   q = i if r[a] else q
    # ... plus SUB/AND/OR/LOADI/STORE/SWAP/CMPLT/ADC/NOT
    if v is not None: r[a] = v & 65535
    return [r, m, q]

for M in o['modules']:
    fp = M['logical_register_fingerprints']
    ph = {p: fp.index(f) for p, f in M['physical_probe']}
    F = {}
    for c in M['calibrations']:
        w = c['word']; x = [ph[z] for z in w[1:4]]
        g = {op for op in o['operations'] if step(op, *x, w[4], c['before']) == c['after']}
        F[w[0]] = F.get(w[0], set(o['operations'])) & g
```

With the maps fitted I ran every program to its terminal state, and the token is just the SHA-256 of the compact JSON of all terminal states:

```python
tok = hashlib.sha256(json.dumps(fin, separators=(',', ':')).encode()).hexdigest()
```

The archive in the outer header is an HMAC-SHA256 keystream stream, keyed with SHA-256 of that token. The stored digest matched after decrypt+inflate, which confirmed the token was right, and that gave me `w/stage2.bin`.

Stage 2 is the inner `CVM3` VM (the same format used in Clockwork Requiem). I fit its packing, opcodes and export masks the same way, then ran its `PROG` backwards from the stored `TERM` state to recover a `CV|len|data|crc32` frame that CRC-checked clean — a `DISPATCH-...` dispatch string.

Finally the real payload is a 17-record `ARCV` chain. Each record is zlib data XORed against a keystream derived from the running answers, and each solved record feeds the next. The `ARCI` index told me the key domain (`SE`), and every record type was one my earlier solvers already handled, so the chain ran end to end in about 16 seconds. Record 17 held the flag, and `verify.py` re-walked all 17 links to confirm nothing was fudged.

## Flag
```
BYPASS_CTF{7h3_8r0k3n_9473_r3m3m83r5}
```
