# Sable Waypoint
**Category:** OSINT · **Points:** 200

## The challenge
A single PNG carried the whole challenge. Hidden in its text chunks was a full spec describing a map-matching stage followed by a long chain of chained puzzle records, with the flag sitting at the very end of the chain.

## Approach & solution
I started by reading the PNG's text chunks. Two of them, `field-record` and `archive-record`, held the complete specification for the challenge, so nothing about the task needed guessing once I had those.

Stage one is a map puzzle. There are six 11x11 colour plates and a 96x96 atlas. Each plate matches the atlas under some rotation/mirror, and each fits in three candidate places. To disambiguate I used the squared-distance table given in the spec: 14 of the 15 pairwise relationships agree on one consistent placement (one entry is deliberately bad), which pins down exactly one place per plate. With the placements fixed I read the letter glyphs sitting under marks 1..16 for plates A-F. The letter and number glyph shapes are shared with the sibling challenge `aster-meridian`, so I reused those references. Concatenated and Base32-decoded, the marks spell a `DISPATCH-...` string, and that string opens record 1.

Stage two is the chain. There are 55 `aSTr` chunks, each a record containing two independent puzzles. The decryption key for each record is `SHAKE256("SW" || seq || previous answers)`, so you must solve records strictly in order, feeding each record's answers forward. I ran both puzzles of a record in parallel to speed things up (`auto.py` driving `am.py`, orchestrated by `go.sh`), with extra solvers for the landmark, alias, and notices puzzle types (`new/landmarks.py`, `new/alias.py`, `new/notices.py`). `solver/stage1.py` does the whole map stage in one run, and `solver/verify.py` replays the full key chain from the original PNG as a sanity check.

Record 55 is the flag.

## Flag
```
BYPASS_CTF{sable_waypoint_8b7d50e9025cd3bed12be7d41c92d9e6}
```
