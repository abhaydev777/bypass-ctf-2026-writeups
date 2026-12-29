# Feral Circuit
**Category:** Hardware · **Points:** 200

## The challenge
`Feral_Circuit.vcd` is a logic-analyser capture (Value Change Dump) salvaged from an electronic recorder that caught the final moments of an underground lab. The bus traffic has to be reconstructed from the waveforms before anything readable comes out.

## Approach & solution
The VCD header comment describes the whole scheme, and the capture is split into three modes.

1. **Calibration (mode 0).** The recording includes known reference bytes alongside the raw bus values. Comparing the two let me recover the bus's bit order and which bits were inverted, even though 11 bits in the capture were faulty.
2. **First key (mode 1).** Undoing that scrambling on the mode-1 section produced a `DISPATCH-…` string whose CRC32 matched the value in the header, confirming the wiring was correct.
3. **The archive (mode 2).** This section holds 55 encrypted records. Each record's key is `SHAKE256("FC", record_number, previous_record_answers)`, so the records are strictly ordered, you cannot open record *n* until record *n−1* is fully solved.

I worked through all 55 in sequence, feeding each solved answer forward as part of the next key. The final record decompressed cleanly, including its built-in checksum, which only succeeds if the answers to record 54 are exactly right. That gave the flag.

## Flag
```
BYPASS_CTF{feral_circuit_73fbfc602356d5cc79253748c5511ec1}
```
