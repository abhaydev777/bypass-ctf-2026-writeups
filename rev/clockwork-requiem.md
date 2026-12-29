# Clockwork Requiem
**Category:** Reverse Engineering · **Points:** 250

## The challenge
We were given a `.cvm` container in the same sectioned format as Hollow Automaton, but with fresh keys. It holds a custom VM program plus a 61-record chained archive, and the flag is the final record in that chain.

## Approach & solution
I started by fitting the VM entirely from the file itself rather than guessing. The byte packing for each instruction comes out of the `ASMB` section — field order and bit masks are discoverable directly, and my solver prints them on run so I could sanity-check them. The opcode numbering is scrambled, so I recovered it from the trace cells that only touch a single operation: matching those against the 100 stored traces pinned the table down to `0=SWAP 1=ROL 2=ADD 3=MIX 4=XORMIX 5=MUL 6=XOR`, along with the export permutation and the XOR masks. With all of that fitted, every one of the 100 traces reproduced exactly, which told me the model was correct.

I then ran the `PROG` section backwards from the stored `TERM` state. That yields a framed value `CV|len|data|crc32`, and the CRC checked out — a clean `DISPATCH-...` string.

The payload is the `ARCV` section: 61 records, each one zlib data XORed against a keystream of `SHAKE256("CR" || seq_u32be || previous answers joined by LF)`. Because every record's key depends on the answers to the records before it, the chain has to be solved strictly in order:

```
key_i   = SHAKE256("CR" + struct.pack(">I", seq) + "\n".join(prev_answers))
plain_i = zlib.decompress(xor(record_i, key_i))
```

Each decoded record is a small puzzle whose type matched a solver I already had from the earlier challenges, so no new solver was needed. I drove the whole run with `am.py` + `auto.py` through `go.sh`:

```
./go.sh 560
```

That solved records 1 through 60; record 61 is the flag. Afterwards `solver/verify.py` re-walked all 61 links from the stored answers to confirm every key and digest lined up.

## Flag
```
BYPASS_CTF{clockwork_requiem_f38c7f1ac5e4b2e2c79f95b27d2120c6}
```
