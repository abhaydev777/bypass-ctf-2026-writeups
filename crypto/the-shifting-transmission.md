# The Shifting Transmission
**Category:** Cryptography · **Points:** 150

## The challenge
A 45 MB AVI "field recording" (CASE GH-17) that is really a slideshow of 10 damaged relay exposures plus several instruction cards. Each exposure is a partly-erased 5x5 letter grid; the task is to reassemble a single keyed 5x5 alphabet, rebuild the eight "states" the relay cycles through, and use them to decrypt a 40-symbol final transmission into the flag.

## Approach & solution
The AVI has one MJPEG video track, no audio and no metadata. `ffmpeg -i file frame_%04d.png` gave 780 frames, but only 16 are unique (`md5sum` dedup) — the title card, three instruction cards, and the 10 exposures, separated by a recurring "SIGNAL INTERRUPTION" transition frame.

Reading the cards gave the full ruleset:
- One keyed 5x5 master alphabet, **I and J share a cell**. Columns never move; only whole rows are swapped.
- The 8 states are generated from the master by adjacent row swaps: the top row "walks down" 4 times (swap rows 1-2,2-3,3-4,4-5), then the new top row walks down 3 more (1-2,2-3,3-4). Start + 7 moves = 8 states. As row-orderings of the master rows:
  `S1 01234, S2 10234, S3 12034, S4 12304, S5 12340, S6 21340, S7 23140, S8 23410`.
- 10 exposures, 8 genuine (one per state) + **2 corrupted**. An amber notch marks the original top-left; if a plate is rotated, rotate it back so the notch returns to top-left.

I detected each grid's bounding box and per-cell occupancy from the extracted frames (white-pixel count per cell), cropped every occupied cell into a labelled montage to read the glyphs exactly, and found the amber notch by colour: it was present on only 4 plates — bottom-left on G9/Q3/F2 (→ rotate 90° CW) and top-left on D8 (correct); the other six had no notch, so all four rotations were left open.

Then a small backtracking solver assigned 8 of the 10 plates to the 8 states (trying every allowed orientation), merging each filled cell `(pos,col)` of state *k* into master cell `(perm_k[pos], col)` and rejecting any contradiction or repeated letter. **Exactly one** globally consistent reconstruction survived — all 25 cells filled, every letter distinct, J absent (merged into I), with **B7 and Q3** forced out as the corrupted pair:

```
Master (state 1):     States used:
N Y C I F             S1=C3 S2=K6 S3=F2 S4=W2
K V X M W             S5=H5 S6=M1 S7=D8 S8=G9
L A G H Z
B D Q E U
S R P T O
```

Decryption: the 40-symbol output splits into 8 groups of 5, group *i* enciphered under state *i*. Encipher = "one row down, one column right, wrap at every edge", so decipher = find the ciphertext letter in that state's grid and read the cell one row **up** and one column **left**. Running `QYUOY XOFOF ROXOG FXPSK NFYFO IFWCN KEUFU OVAKN` through states 1-8 gave:

`ASHESREMEMBEREVERYFOOTSTEPTHROUGHTHESNOW`

Splitting by the given word lengths 5-8-5-8-7-3-4 yields a clean sentence, and re-enciphering the plaintext reproduces the ciphertext exactly.

## Flag
```
BYPASS_CTF{ashes_remember_every_footstep_through_the_snow}
```
