# The Broken Compass
**Category:** Cryptography · **Points:** 150

## The challenge
`The_Broken_Compass.html` looks at first like another notebook-style puzzle chain, but it is actually a turning-grille (Fleissner) cipher. A stencil has to be reassembled and rotated over a grid to read out the hidden message.

## Approach & solution
This one is not a chain at all, it is a classic turning-grille cipher.

**Assembling the stencil.** Seven pieces (FLINT, RUST, MOTH, SILT, WREN, ASH, REED) fit a 20×20 frame, and they only fit in exactly four ways, which turn out to be the four rotations of a single assembly. One REED cell carries a rivet flag, and the constraint that the rivet must sit at the upper-left picks out one of those four orientations as the canonical one.

**Cutting the holes.** For a valid turning grille, each group of four cells that map onto one another under 90° rotation must expose exactly one hole across the four turns. With 25 scars to place and no group containing two scars, every hole is forced, there is only one legal grille. I verified it: all 100 rotation groups ended up with exactly one hole.

**Reading the bursts.** Laying the grille over the grid and turning it, I read three bursts, lifting the grille at the four rotations and scanning in a snake order:
- **Burst I** — the WREN dial is the true one; lifts at E, S, W, N with a row-snake scan read `CHECK / EMBER-27 / TRUE DIAL CONFIRMED…` (the MOTH dial produced a scrambled order, a decoy).
- **Burst II** — lifts at W, N, E, S with a column snake from the east wall.
- **Burst III** completes the message.

Reassembled, the plaintext spells out that the whole thing was a turning-grille cipher, which is the flag.

## Flag
```
BYPASS_CTF{IT_WAS_TURNING_GRILLE_CIPHER_007}
```
