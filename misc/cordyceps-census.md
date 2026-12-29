# Cordyceps Census
**Category:** Miscellaneous · **Points:** 200

## The challenge
`Cordyceps_Census.csv` is described as a handwritten quarantine register transcribed just before its keeper disappeared, with the final entries pointing somewhere. The CSV is really a telemetry dump that has to be reassembled into a byte stream.

## Approach & solution
The file's notes describe register banks and two telemetry lanes, with a `telemetry.csv` block of `lane,offset,payload,crc32` rows.

1. **Pick the right lane.** Lane `31` is the real stream. Lane `72` is the "synthetic baseline" the shift note mentions, a decoy, when I ran it through the same pipeline it only produced random bytes.
2. **Order the bytes and undo the gain.** I sorted lane 31's 24 fragments by `offset` to recover the 96 stored bytes. The spool had multiplied each byte by `0x02^i` in GF(2^8) under the polynomial `0x11d`, where `i` is the byte's absolute position, so I divided that factor back out to get the raw bytes.
3. **Split the banks.** Even positions clock into bank E, odd positions into bank O, each capped at 24 octets, which reassembles the real payload.

From there the payload drives a chained archive of 55 encrypted stages, each stage's key derived from the previous stage's answers, so they have to be solved in order. All 55 decrypted cleanly and the final stage produced the flag.

## Flag
```
BYPASS_CTF{cordyceps_census_d2cb6be32e9057854b43abc5ade69799}
```
