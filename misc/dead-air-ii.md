# Dead Air II
**Category:** Miscellaneous · **Points:** 250

## The challenge
A real-time web game at `/play/dead-air`. There is no download — the whole puzzle runs server-side and the state is shared by the entire team. Restoring a sequence of radio "circuits" eventually unlocks the final "Shut down" stage. This write-up covers the nine live rounds I ran plus the final cutoff code.

## Approach & solution
Each live round is a tight client loop: POST `/api/move` with a track action, then POST `/api/scope` with `{x, y, down, rev}`, and the server replies with a `400x230` PNG frame roughly every 230 ms. I ran a script inside the page that read each incoming frame, decided the next input, and sent it back — effectively playing the game by analysing pixels in real time.

The nine rounds fell into three kinds:

- **Repeaters 1–3** — detect every light in the frame, track them as a group (they move at constant speed with a slow turn and reflect off the box at x 16–384 / y 46–214), aim one frame ahead of the predicted position, and hold the input while the orange "wave" indicator is showing.
- **Crossings** — five or six barriers with moving gaps. I waited ~13 px to the left of each wall, lined the cross up with the predicted gap position, and crossed when it aligned.
- **Antennas** — the cross moves `0.24 x` the pointer offset per frame, and the direction mapping *rotates* at every ring. I relearned the mapping from the first mismatched move each time, and used the ring turning teal (cross inside) as the success signal; in round 3 the ring itself moves, so the aim point has to track it.

The final **"Shut down"** stage is not played live — its rules are scattered as "Cutoff" notes across the other apps. Collecting them gives a small state machine: a bead ring of 15 positions, a per-beat hop count derived from a radio string (`hop = digit + 1`), a set of positions where the walk direction reverses, and a `6x6` console rack read with a sign that depends on whether the derived "line" letter is a hot key. Running that produces the 15 rack letters:

```python
order="FDAEHGCB"; replay={order[i-1] for i in (1,5,6)}
radio="306432256512231"; beads="FLCKDGQBEAHPNJM"; hot=set("EPSTY")
rack="HHFDDDHEFFFDHEEECCBIIICGBAAICGBBAAGG"
pos,direction,out=0,1,""
for beat in range(15):
    if order[beat%8] in replay: direction=-direction
    hop=int(radio[beat])+1; pos=(pos+direction*hop)%15
    line=chr(65+(ord(beads[pos])-55+beat)%25)
    out+=rack[(pos+(hop if line in hot else -hop))%36]
print(out)   # -> EDAFGDFGDFDDFDF
```

Entering the cutoff sequence `EDAFGDFGDFDDFDF` shuts the station down and the server returns the flag.

## Flag
```
BYPASS_CTF{l00k_f0r_th3_l1ght_e2f2c3390ed9b88779fb5f96d6187891a50740c375ee36c4}
```
