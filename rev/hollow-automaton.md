# Hollow Automaton
**Category:** Reverse Engineering · **Points:** 200

## The challenge
We were given `Hollow_Automaton.cvm`, a sectioned container holding a custom VM program and a chained archive. The sections are `HEAD ASMB TRCE PROG TERM ARCI ARCV`. The VM has to be reconstructed from the trace data before the archive chain can be unwound to the flag.

## Approach & solution
The `ASMB` section stores pairs that reveal the instruction packing. Each physical instruction is recovered by XORing the stored bytes with fixed masks:

```
physical = (b ^ 0x9f, a ^ 0xa3, op ^ 0x5c)
```

Five of the 48 rows are deliberately damaged, so I worked around those and fit the rest.

The opcode numbers do *not* follow the order listed in `HEAD`, which is the main trap. I recovered the real table from the 100 traces by looking at single-touch cells (cells where only one operation could have produced the observed change). That fixed the mapping as:

```
0=ROL 1=ADD 2=MUL 3=MIX 4=XOR 5=XORMIX 6=SWAP
```

plus the export permutation and the XOR masks. With all of that in place, every one of the 100 traces reproduced exactly, confirming the model.

I then ran the 6500 `PROG` instructions backwards from the stored `TERM` state. That reconstructs a framed value `CV|len|data|crc32` whose CRC checked out:

```
DISPATCH-152035707A662EA746BBDF89044EC6E2688DB81D7845FC40
```

The payload is the `ARCV` section: 55 records, each zlib data XORed with `SHAKE256("HA" || seq_be32 || previous_answer)`. Records 1-54 each carry two sub-puzzles, and the joined answers to a record form the key material for the next, so the chain is strictly ordered:

```
key_i   = SHAKE256("HA" + struct.pack(">I", seq) + previous_answer)
plain_i = zlib.decompress(xor(record_i, key_i))
```

I solved each sub-puzzle with the per-record solvers (`solver/rN_I.py`), re-ran the VM with `solver/vm2.py`, and chained the records forward with `solver/run.sh N` / `solver/auto.sh N`. Record 55 is the flag.

## Flag
```
BYPASS_CTF{hollow_automaton_02be89f94ee7acaa85671ca7c3b50e9f}
```
