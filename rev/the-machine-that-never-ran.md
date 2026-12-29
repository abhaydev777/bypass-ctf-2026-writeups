# The Machine That Never Ran
**Category:** Reverse Engineering · **Points:** 250

## The challenge
The binary `the-machine` presents a little mechanical puzzle: a 5x6 tray of parts, each with a rotation, and a spring-driven plunger that strikes one cell seven times. It prints the starting layout, asks for the *resting* tray after the spring winds down, and only prints the flag if you type the correct final state.

## Approach & solution
The whole challenge is modelling the step function at `0x1003780`. The parts live in `.rodata`: five 6-character part strings (pointers at `0x10003b0`) and a flat table of initial rotations copied into `.bss` from seven xmmwords at `0x1000330`. I pulled those straight out of the file:

```python
off = lambda va: va - 0x1000000     # .rodata file offset == vaddr - image base
PARTS = [b[(p := off(struct.unpack_from('<Q', b, off(0x10003b0) + 8*i)[0])):p+6].decode() for i in range(5)]
flat = list(struct.unpack_from('<28i', b, off(0x1000330))) + [0, 0]
rot  = [flat[6*r:6*r+6] for r in range(5)]
```

Each part type exposes a set of faces relative to its rotation (`B`, `L`, `F`, `X` map to different face offsets), and the plunger enters at cell `(2,0)` heading west. The strike logic is a recursive traversal: a hit only registers if the incoming direction lands on an active face and the cell has not been hit more than once already. A struck cell advances its rotation by one, *unless* it is meshed with a neighbour that already moved this run or it is being re-hit, in which case it rotates backwards (`+3`). The strike then propagates out of the remaining faces (turned left, straight, right) to neighbouring cells:

```python
FACES = {'B': (0, 1), 'L': (0, 2), 'F': (3, 0, 1), 'X': (0, 1, 2, 3)}
DR, DC = (-1, 0, 1, 0), (0, 1, 0, -1)   # N E S W

def hit(r, c, d, prev, seen):
    if not (0 <= r < 5 and 0 <= c < 6) or PARTS[r][c] not in FACES: return
    faces = {(rot[r][c] + o) % 4 for o in FACES[PARTS[r][c]]}
    if d not in faces or seen[r][c] > 1: return
    meshed = any(0 <= r+DR[k] < 5 and 0 <= c+DC[k] < 6 and seen[r+DR[k]][c+DC[k]] > 0
                 and (r+DR[k], c+DC[k]) != prev for k in range(4))
    again = seen[r][c] == 1
    seen[r][c] += 1
    rot[r][c] = (rot[r][c] + 1 + 2*(meshed or again)) % 4
    for out in ((d+1) % 4, d ^ 2, (d-1) % 4):
        if out in faces: hit(r+DR[out], c+DC[out], out ^ 2, (r, c), seen)

for _ in range(7): hit(2, 0, 3, None, [[0]*6 for _ in range(5)])
```

Running the plunger seven times gave me the resting tray:

```
100331
301132
22303.
222210
3010.0
```

Then I fed that exact layout back to the binary. Internally it FNV-1a-hashes the input, uses the hash to seed an xorshift64 keystream, XORs that against a 64-byte table at `0x10003e0`, and checks that the first 11 decoded bytes spell `BYPASS_CTF{`. When they do, it prints the full 64-byte decoded buffer, which is the flag:

```
$ printf '100331\n301132\n22303.\n222210\n3010.0\n' | ./the-machine
...
BYPASS_CTF{the_machine_that_never_ran_remembers_who_moved_first}
```

## Flag
```
BYPASS_CTF{the_machine_that_never_ran_remembers_who_moved_first}
```
