# Aster Meridian
**Category:** OSINT · **Points:** 250

## The challenge
Another single PNG with the entire spec stashed in its text chunks: a colour-plate map-matching stage that unlocks the first of a long run of chained two-puzzle records, with the flag waiting in the final record.

## Approach & solution
First move was to read the PNG text chunks, which hold the full spec, so the structure was clear from the start.

The map stage uses six 11x11 colour plates against a 96x96 atlas. `plates.py` matches each plate to the atlas under rotation and mirroring; every plate fits in three candidate places. `place.py` then resolves the ambiguity using the squared-distance table from the spec, where 14 of the 15 relationships agree and one is intentionally wrong, which forces exactly one placement per plate, and clusters the letter glyphs. `stage1.py` reads the letters sitting under marks 01..16 for plates A-F, concatenates them, and Base32-decodes the result into a `DISPATCH-...` string. That string opens record 1 of the 61 `aSTr` chunks.

From there it's the chain. Each of the 60 following records contains two puzzles, and the key for each record is `SHAKE256("AM" || seq || previous answers)`, so records must be solved in order with each answer carried forward. `auto.py` (with `am.py`) drives the whole run, pulling in puzzle solvers from the sibling `salt-lake-cipher/old`, `salt-lake-cipher/new`, and the local `new/` directory (each solver's first line is `# <puzzle title>` so the right one gets dispatched per puzzle). Record 61 is the flag.

## Flag
```
BYPASS_CTF{aster_meridian_4736c9080580fed527069271c3a36b3f}
```
