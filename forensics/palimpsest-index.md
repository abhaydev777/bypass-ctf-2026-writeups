# Palimpsest Index
**Category:** Forensics · **Points:** 250

## The challenge
`Palimpsest_Index.img` is a 512-byte-sector image with two stacked layers, like writing scraped off and written over again. Sector 0 documents the first layer. Recovering the first layer's dispatch unlocks a second layer manifest, which drives a 61-record puzzle chain to the flag.

## Approach & solution
**Parse the first layer (`parse.py`).** The image holds 30 `CLK2` clock records, 120 `HIX2` history records (24 generations x 5 siblings), and 240 valid `PLF2` fragments. There are 48 extra fragments with bad CRCs that are just distractors and can be ignored.

**Rebuild the true chain (`chain.py`).** The clocks use two media with offsets 7876 (medium 0) and 3379 (medium 1) and jitter of +-3 ticks. Each fragment payload is `(A|B) XOR prev`, and SHA-256 confirmed all 120 pairings. Bytes 6-37 of the header are the hash of the newest generation, so I anchored there and followed `prev` back through the generations to reconstruct the real chain.

**Read the dispatch (`final.py`).** The three `D` records on the true chain, joined and inflated, give the `DISPATCH-...` string that bootstraps the second layer.

**Second layer (`asm.py`).** Sector 1339 (`PLV4`) is a JSON manifest. It describes 2,732 valid `PLX4` sectors that join into 61 records. Record 1 opens with the dispatch; after that each record's key is `SHAKE256("PI" || seq_u32be || previous answers joined by LF)` followed by zlib:

```
key = SHAKE256("PI" || seq_u32be || answers joined by "\n")
record = zlib( data XOR key )
```

**Walk the chain (`./go.sh`).** This runs `auto.py` plus `am.py`. Most puzzle solvers were reused from earlier challenges (salt-lake-cipher and aster-meridian); only two puzzle types were new and needed fresh solvers, `new/orchard.py` and `new/textile.py`. Record 61 is the flag, and `verify.py` re-checks all 61 links from the stored answers.

## Flag
```
BYPASS_CTF{palimpsest_index_3728eedc6adafdd0ff6359cb547e105e}
```
