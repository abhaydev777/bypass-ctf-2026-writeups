# Saint Mary's Circuit
**Category:** Reverse Engineering · **Points:** 150

## The challenge
`Saint_Marys_Circuit.vcd` is a logic-analyser capture that hides a second, encrypted VCD inside it. Both layers have to be decoded in turn before the archive of records at the bottom gives up the flag.

## Approach & solution
**Outer layer.** The `CONFIG9` spec describes 16 modules, and each module's bit permutation and XOR mask are derived from its training words. The capture index is Gray-coded, the data words are Hamming(12,8) encoded, and each byte is XOR-chained to the one before it. Decoding all of that produces a token whose SHA-256 becomes the key for an HMAC keystream over the `SEALED9` section. Decrypting that yields an inner VCD of exactly 2,621,185 bytes, whose SHA-256 matched the spec, confirming the outer layer was done right.

**Inner VCD.** It runs in three modes:
- **MODE 0** gives the byte wiring, a bit permutation plus XOR, with 11 faulty bits to correct.
- **MODE 1** gives the dispatch string `DISPATCH-23C8802C1B0D8781FA036B3E47C39487102BAC16EC44EFC9`, which matched its CRC.
- **MODE 2** carries 21 archive records. Each record is opened with `SHAKE256` over `"QC"`, the sequence number (u32 big-endian) and the previous answers joined together, so the records are strictly ordered.

I solved the 20 earlier records (each holding 2 puzzles, 40 puzzles in all) in sequence, and record 21 decrypted to the flag.

## Flag
```
BYPASS_CTF{7h3_pul53_r3fu53d_70_d13}
```
