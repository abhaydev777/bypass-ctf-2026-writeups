# WLF Courier Intercept
**Category:** Forensics · **Points:** 100

## The challenge
`WLF_Courier_Intercept.pcap` is a captured network transmission. The capture has to be reassembled into its component streams, which together rebuild a token and a notebook that drive a page-by-page cipher chain ending in the flag.

## Approach & solution
The capture holds 712 UDP packets, which reassemble into 221 datagrams once the IP fragments are rejoined. Sorting out what each part is:

- A **control message** (`WLCCTRL`) carries the spec for everything else.
- Nine **`WLC4` streams** carry 10 frames each. 36 frames failed their CRC and another 36 carried a stale epoch, both kinds are dropped. Each stream uses a 4-byte XOR mask recovered from its own calibration pairs, and all nine stream SHA-256s matched the spec. Their bytes, joined in hex, form a 180-byte token.
- 58 **`NOTE` fragments** reassemble into a notebook JSON, which also matched its SHA-256.

The notebook is a page cipher. For each page the key is `SHA-256(previous_answer + salt)`, and the keystream is `HMAC-SHA256` over the 2-byte page number plus a 4-byte counter, followed by a zlib inflate. Working with the 180-byte token as the seed, all 16 pages decrypted and each passed its SHA-256 check, which confirms the answers before advancing. Page 17 then decrypts to the flag.

## Flag
```
BYPASS_CTF{7h3_3mp7y_ch4nn3l_r3m41n5}
```
