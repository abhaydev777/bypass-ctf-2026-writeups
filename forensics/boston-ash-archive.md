# Boston Ash Archive
**Category:** Forensics · **Points:** 150

## The challenge
The archive came as a corrupted SQLite image (`a.sqlite`) full of noisy "probe" data. It is layered: recovering the first database exposes a second, which hides an evidence database, which carries a dispatch and finally a record chain that ends at the flag. Every stage publishes a hash so you can confirm you rebuilt it exactly.

## Approach & solution
I ran the stages in order from the challenge folder.

**Stage 1 (`stage1.py`) — rebuild the inner volume.** The outer image stores a "sector volume" as noisy probes across 12 stations. I fit the address line, treated the data as points over GF(256) and reconstructed the byte bus, then ran Reed-Solomon decoding over any 9 of the 12 stations. Where multiple copies of a stripe existed, a per-stripe SHA-256 picked the true one. That produces `inner.sqlite`.

**Stage 2 (`stage2.py`) — apply the page journal.** The inner DB holds a journal of XOR patches, each keyed by its parent digest. Applying them in digest order reconstructs `volume2.bin`, which I copied to `vol2.sqlite`.

**Stage 3 (`stage3.py`) — recover the token and unseal evidence.** This layer stores 32 small encodings that decode to `RBL7` linked blocks. XORing all 32 shares together yields the token, and the token opens the `sealed_evidence` table into `evidence.sqlite`.

**Stage 4 (`dispatch.py`) — read the dispatch.** The evidence DB has a hash-linked journal; walking it in order reconstructs `dispatch.txt`.

**Stage 5 (`bo.py` + `run.sh`) — the record chain.** Finally there is a 20-record `PLR4` chain under domain tag `BI`. Each record is derived from the previous answers in the usual SHAKE-keyed, zlib-wrapped form, so I solved the pair of puzzles in each record and advanced:

```bash
python3 solver/bo.py
bash run.sh        # walks the 20-record PLR4 chain
```

The only puzzle type new to this chain needed a fresh solver, `new/dirroll.py`; everything else was reused. Each stage verified against the hash stored in the file, and the final record of the chain gives the flag.

## Flag
```
BYPASS_CTF{c1nd3r5_c4nn07_8ury_7ru7h}
```
