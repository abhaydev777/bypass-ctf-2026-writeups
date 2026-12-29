# dead air
**Category:** Hardware · **Points:** 150

## The challenge
We were handed a single logic-analyzer capture (`capture.vcd`) with two wires, `DATA` and `NOISE`, and told to recover whatever was transmitted on the quiet line. There was no baud rate, no framing spec, nothing — just the raw edges. The goal was to decode the serial traffic and pull the flag out of it.

## Approach & solution
First thing I did was figure out the bit width. The line sits idle-high, so it's plain UART. I parsed the VCD, took every transition on `DATA`, and measured the shortest pulse between edges — that's one bit time. It came out to 42.63 us, which works out to roughly 23457 baud. `NOISE` is a red herring and I ignored it completely.

With the bit time known, I walked the stream as UART 8N1: find a start bit (line goes low), sample eight data bits at the mid-points of each bit cell, and check that the stop bit is high as a framing sanity check.

```python
B = min(b - a for a, b in zip(T, T[1:]))   # shortest pulse = one bit
# for each start edge s:
assert val(s + 9.5*B) == 1, 'framing error'  # stop bit
byte = sum(val(s + (k + 1.5)*B) << k for k in range(8))
```

That gives a run of bytes, and they clearly came in groups of three with a few idle bits between groups. Staring at the triples, the structure was `[index][data][index ^ data]` — a little self-check. Only 34 of the 48 triples satisfy `a ^ b == c`; the rest are decoys that fail the XOR, so I dropped them.

```python
good = {}
for a, b, c in zip(raw[::3], raw[1::3], raw[2::3]):
    if a ^ b == c:
        good[a] = b   # keep only triples that pass the check
```

The valid indices turned out to be a clean `0..N-1`, so I sorted by index to get the transmission order. The payload bytes were still scrambled. The descramble that fell out was: XOR each data byte with `(index + 0x37) & 0xff`, then nibble-swap the result.

```python
for i in range(len(good)):
    x = good[i] ^ ((i + 0x37) & 0xff)
    out.append(((x << 4) | (x >> 4)) & 0xff)   # swap nibbles
```

Decoding the whole thing as ASCII printed the flag. The key insight — and what the flag itself winks at — is that the baud rate is never given; you derive it from the shortest pulse in the capture.

## Flag
```
BYPASS_CTF{B4UD_R4T3_1S_NOT_G1V3N}
```
