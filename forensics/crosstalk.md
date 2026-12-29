# crosstalk
**Category:** Forensics · **Points:** 200

## The challenge
Two files: `capture.pcap`, a packet capture with 16 DNS queries, and `dump.bin`, a 512-byte blob that looks completely random with no header. The task was to find the key hidden in the DNS traffic and use it to decrypt the blob, where the flag sits inside random padding.

## Approach & solution
The DNS traffic is where the key material lives. There are 16 DNS queries, and the only fields that vary meaningfully are the transaction IDs. Splitting each 16-bit transaction ID into its high and low byte was the key insight:

- The **high bytes**, read in order, spell `USE_THE_LOW_IDS!` — a hint, not key material.
- The **low bytes** are the actual 16-byte key: `3285e642a1affbbb46ffa9749cebe34a`.

The query name itself decodes from hex to `not_the_real_channel`, a decoy, and the other varying fields (IP ID, checksum, source port, timestamps) are all just plain counters.

I burned a lot of time before the organisers clarified the construction — I had tried an enormous sweep of ciphers, KDFs, and key manglings against `dump.bin` with no hit. Once the description was updated, the scheme was simple: `dump.bin` is XORed with a SHA-256 counter keystream where each 32-byte block is `SHA-256(key + b"CTR" + i_as_u32be)`:

```python
key = bytes(p[DNS].id & 0xff for p in rdpcap('files/capture.pcap'))   # the 16 low bytes
d   = open('files/dump.bin','rb').read()
ks  = b''.join(hashlib.sha256(key+b'CTR'+i.to_bytes(4,'big')).digest()
               for i in range(len(d)//32+1))
pt  = bytes(a ^ b for a, b in zip(d, ks))
print(re.findall(rb'BYPASS_CTF\{[^}]*\}', pt))
```

The decrypted plaintext is mostly random padding, and the flag is embedded in the middle of it. The lesson that made it click: the low IDs are the key verbatim, the literal label is `CTR`, and the counter is a big-endian 32-bit block index.

## Flag
```
BYPASS_CTF{dns_txid_br34dcrumb_n0_s1gn4tur3_cr0ss_4rt1f4ct}
```
