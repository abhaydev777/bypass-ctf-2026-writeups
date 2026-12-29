# The Last Witness
**Category:** Hardware · **Points:** 250

## The challenge
This one was a full forensic bench reconstruction. We got a board netlist (`board.net`), an EPROM dump (`reader.bin`, 32 KB), two oscilloscope captures (`scope-1.vcd`, `scope-2.vcd`), a couple of continuity/probe CSVs, and a `submission.txt` that spelled out the scoring: rebuild the sensor's measurement stream exactly and the flag is the lowercase SHA-256 of those bytes. The instructions were strict — use only complete measurement groups from the latest recording generation, in chronological order, packed as six unsigned 16-bit little-endian words per sample (serial, ADC0..3, T1 total), no padding.

## Approach & solution
From `board.net` the system is an 8051 (U1) with a 27C256 EPROM (U3), battery-backed SRAM (U4), a 4×16 ADC (U5), two PCF8574 I/O expanders driving an 8×8 diode keypad matrix, and a serial line out on `U1.P3.1`. So the firmware in `reader.bin` is the thing that formats and signs each sample, and the SRAM holds the stored readings.

**Recover the firmware first.** The EPROM dump isn't used raw — the design stores several generations of firmware, and the two scope captures are logic traces of the bus during operation. I decoded both VCDs into bus frames, which gave me the sequence of MMIO reads/writes the CPU performed, and from those I reconstructed the live SRAM image plus six candidate firmware blobs (`fw0.bin`..`fw5.bin`). Disassembling the 8051 code (`fw0.asm` and friends) showed the per-sample encoding: each record is addressed in SRAM via a serial-dependent slot function, the ADC deltas are obfuscated through a substitution box plus a running key, and each record carries a CRC8 and a generation byte.

**Pin the firmware generation with the scope.** I used the scope frames as an oracle. The frames that the CPU actually emitted (`0x73`/`0xb6` payloads) are known-good outputs, so I turned the per-byte transform into a big GF(2) linear system over the unknown SRAM/key bits and solved it. Only `fw2.bin` reproduced every observed frame with zero inconsistencies — that's the firmware generation that was really running, which matters because `submission.txt` says to use the *latest* generation only.

```python
E, pairs, pm = S.eqs(fw)      # one XOR equation per output bit
piv, bad = S.solve(E)         # Gaussian elimination over GF(2)
assert bad == 0               # fw2 is the only fully consistent image
```

**Resolve the ambiguous SRAM words.** A handful of SRAM byte-pairs weren't fully determined by the linear solve (they only appear inside non-linear mixing). Each record's slot is `slot(ser) = (ser*0x1d + 0x13) & 63`, deltas accumulate within a group of eight, and every record is validated by a CRC8 (init `0xA5`, poly `0x07`). I brute-forced each unknown word against those constraints — the CRC and a cross-check `D2` frame narrowed the candidates to exactly one consistent assignment:

```python
A = cand(0,1,65535); Bc = cand(2,3,7); C = cand(4,5,15)
# intersect against the D2 frame's folding function -> unique solution
# OUT solutions 1  [0xf223, 0x52d5, 0x54bd, 0xe820, 0xcecd, 0x5d0e]
```

**Rebuild the stream.** With the SRAM fully reconstructed, I walked all 64 slots, decoded each record (serial, four ADC values, T1 total), kept only records whose generation byte was current, whose marker was `0x5c`, and whose CRC verified, then grouped them by `serial >> 3`. I kept only the complete groups of eight, ordered chronologically by serial, and serialized each sample as six little-endian `uint16`s exactly as the submission demanded. That produced four complete groups — 32 samples, 384 bytes.

```python
data += b''.join(struct.pack('<6H', *q) for q in group)   # 6x u16 LE per sample
flag = 'BYPASS_CTF{%s}' % hashlib.sha256(data).hexdigest()
```

Hashing the 384-byte stream gave the flag. The whole trick was treating the scope captures as ground truth to pick the right firmware generation, then grinding the CRC-protected records back into a byte-exact stream.

## Flag
```
BYPASS_CTF{9a549df95f703b1ba88fcc1f1137edc48697ca629dc99dc12a2ce4c726b2729f}
```
