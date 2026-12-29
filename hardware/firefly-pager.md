# firefly pager
**Category:** Hardware · **Points:** 150

## The challenge
The handout was a tiny ARM Cortex-M firmware image, `firefly_pager.bin`. Somewhere in there a routine derives a keystream and XORs it against a stored blob to produce the message the pager "displays." The job was to reverse the firmware, follow what it actually runs, and recover the real message.

## Approach & solution
I disassembled the image as Thumb (M-class) with Capstone to get the lay of the land. The header is the usual Cortex-M vector table: initial SP and reset vector in the first two words. From the reset vector the code falls into a small routine that builds a key schedule and then writes bytes out to an MMIO register.

Rather than trace every instruction by hand, I emulated the firmware from the reset vector with Unicorn, mapped the flash at 0, some RAM, and a fake peripheral at `0x40000000`, and hooked writes to that peripheral so every output byte got logged. I also hooked the two call sites so I could watch the seed and buffer pointer go by. Running it to the end spat out the emulated MMIO bytes directly.

The important realization was that there are two code paths: a decoy and the real one, and you have to follow the actual call graph to know which keystream is applied to which blob. The quarter-round in the schedule is straight ChaCha:

```python
def qr(s):
    a, b, c, d = s
    a = (a + b) & M; d = rol(d ^ a, 16); c = (c + d) & M; b = rol(b ^ c, 12)
    a = (a + b) & M; d = rol(d ^ a, 8);  c = (c + d) & M; b = rol(b ^ c, 7)
    return [a, b, c, d]
```

Once I understood the schedule I re-derived the keystream statically to confirm the emulation. The seed is `0xDEC0AD42`, and three 32-bit constants are read out of the image at offset `0xec`. The state is `[seed, k1, seed ^ k2, k3]`, run through four quarter-rounds, then squeezed one byte at a time, re-running a quarter-round every four bytes:

```python
seed = 0xDEC0AD42
k1, k2, k3 = struct.unpack_from('<III', fw, 0xec)
s = [seed, k1, seed ^ k2, k3]
for _ in range(4): s = qr(s)
ks = []
for i in range(0x21):
    ks.append((s[i & 3] >> (8 * ((i >> 2) & 3))) & 0xff)
    if i & 3 == 3: s = qr(s)

real = bytes(a ^ b for a, b in zip(fw[0x180:0x1a1], ks))
```

XORing the real keystream against the blob at `0x180` gives the flag. For completeness, the decoy path uses a trivial single-byte key `(seed ^ 0x5a5a5a5a) & 0xff` over the blob at `0x164`, and it decodes to `BYPASS_CTF{WR0NG_D3C0Y_PATH}` — which is exactly the trap. Following the genuine call graph to the ChaCha-derived keystream is what gets you the real one.

## Flag
```
BYPASS_CTF{F0LLOW_THE_C4LL_GR4PH}
```
