# WLF Midnight Dispatch
**Category:** Forensics · **Points:** 150

## The challenge
Another packet capture full of IPv4 fragments. Reassembly gives a JSON manifest that describes several interleaved streams; those streams rebuild into a *second* pcap, and that one carries the control message, dispatch, and 18 encrypted records whose puzzle chain ends at the flag.

## Approach & solution
**Reassemble the fragments (`reasm.py`).** First I rebuilt the IPv4 datagrams. The datagram from `192.0.2.1` is a JSON manifest that is the full spec for the rest of the challenge.

**Rebuild the inner pcap (`asm.py`).** The manifest describes 7 streams of data mixed with stale traffic. Per stream I dropped parts with a bad CRC and parts from the wrong epoch (the stale traffic), XORed an 8-byte mask recovered from the calibration pairs, ordered the pieces by `(seq - first_seq) mod 65536`, interleaved the 7 streams, and inflated the result. That gives a second pcap, and every SHA-256 in the manifest matched.

**Reassemble the inner pcap (`s2.py`).** Same reassembly on the recovered capture. It contains `LDC3` (a control JSON), `LDP3` (the dispatch), and `LDA3` (18 encrypted records). As in the sibling challenges, two dispatch parts are CRC-valid decoys, so I used the anchor SHA-256 to select the genuine parts.

**Walk the record chain (`auto.py` + `wm.py`).** Each record `n` is `zlib(data XOR SHAKE256("SR" || n || previous_answers))`, so solving the puzzles in each record derives the key for the next:

```
record_n = zlib( data XOR SHAKE256("SR" || n || previous answers) )
```

Several puzzle types were new here and needed their own solvers in `solver/new/`: `deltalog`, `detuned`, `erasure`, `eightlane`, `textile`, `fragpool`, and `carved`. Running the chain from `reasm.py` through `asm.py`, `s2.py`, and finally `auto.py`, the last record (18) inflates to the flag.

## Flag
```
BYPASS_CTF{4_fr3qu3ncy_c4rr13d_h0p3}
```
