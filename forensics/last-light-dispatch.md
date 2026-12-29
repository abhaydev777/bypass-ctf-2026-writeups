# Last Light Dispatch
**Category:** Forensics · **Points:** 200

## The challenge
The drop was a packet capture carrying thousands of IPv4 fragments. Buried in them was a control message describing a dispatch format, a set of encrypted records, and a puzzle chain to walk before the last record would give up the flag.

## Approach & solution
First job was reassembly. `s1.py` rebuilds 2,053 IPv4 datagrams from their fragments. Two message types show up: `LDC3`, a JSON control message that is the full spec for everything else, and `FILL`, which is just noise to pad the capture. Reading `LDC3` told me exactly how the records were framed.

`s2.py` handles the record layer. 108 `LDA3` parts carry a bad CRC and have to be dropped; the 55 good ones join into the record set. The nasty part is the dispatch: two `LDP3` parts are CRC-valid *decoys*, so a plain CRC check is not enough. The spec includes an anchor SHA-256, and only the genuine parts hash to it, so I used that to pick the real dispatch and recover the `DISPATCH` token.

That token seeds the puzzle chain. Each record `n` is `zlib(data XOR SHAKE256("LL" || n_as_u32be || previous_answers))` — the key for a record is derived from a domain tag, the record number, and everything you have answered so far:

```python
k = hashlib.shake_256(b'LL'+struct.pack('>I',n)+prev.encode()).digest(len(c))
p = zlib.decompress(bytes(a^b for a,b in zip(c,k)))
```

The first `prev` is the dispatch token; after that, each record's solved answers become the next key. I drove this with `am.py` and `auto.py`, looping `./go.sh` to advance records until it reached 55. Most puzzle types were reused from earlier solves; the only new solver I had to write for this chain was `new/quadwm.py`, a quadrature-watermark reader that runs an FFT over each 64-sample block and matches it against the pilot tone.

Record 55 is the terminal record and inflates directly to the flag.

## Flag
```
BYPASS_CTF{last_light_dispatch_bc8fe783552f2afacf5b184c5fdb749d}
```
