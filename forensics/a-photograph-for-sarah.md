# A Photograph for Sarah
**Category:** Forensics · **Points:** 100

## The challenge
We get `A_Photograph_for_Sarah.bmp`, reported as an odd 312x19x24 bitmap. The flavour text talks about a contact sheet of paired photographs where some exposures look distorted and others carry tiny deliberate differences, and about someone preserving a message in "the surviving image record." The paired panels and tiny per-pixel differences are the real hint: the message is hidden as a differential between a reference panel and a transformed "negative" of it, and that recovered value is only the first key in a long sealed chain.

## Approach & solution
**1. Find the real payload.** `file`/`xxd` show the pixel data is only 17784 bytes (ending at offset 0x45AE), but the file is 715774 bytes. Everything after the image is an appended container beginning with magic `PHOT4` + a length, followed by a big JSON blob. `zsteg -a` flagged it too ("extra data after image end"). Pulling the trailer out and JSON-parsing it gives the whole structure.

```bash
xxd A_Photograph_for_Sarah.bmp | head      # 312x19, data ends 0x45AE
python3 -I -c "d=open('A_Photograph_for_Sarah.bmp','rb').read(); open('trailer.bin','wb').write(d[0x45ae:])"
```

**2. Read the panel differential ("native token").** The JSON `layout`/`geometry`/`exposure`/`readout` fields describe the image precisely: 8 paired 19x19 grayscale panels laid left-to-right as `reference | 1-col gap | transformed negative` (8 * 39 = 312). For each panel I:
- solved the per-panel coordinate affine transform `(X,Y) = (a*x+b*y+c, d*x+e*y+f) mod 19` from the 8 calibration points (Gaussian elimination over GF(19));
- solved the per-panel brightness affine `N = (scale*R + offset) mod 251` from the same unchanged calibration pixels;
- at each listed readout cell, restored brightness (`adjusted = scale^-1 * (N - offset) mod 251`) and took `adjusted - reference`: `+1` is a 1-bit, `-1` a 0-bit.

Every one of the 320 bits came out as a clean +/-1 and every calibration check held, which confirmed the model. MSB-first that is 40 bytes = the lowercase hex token:
`77a4226f5c81947caccc5addfaefaa10e1129e02ff8910ce05c4510aca1e4a3d6e8535bc6d528efc`.

**3. The sealed notebook.** The container's `notebook` field is the actual message: 21 "sealed field notes." Each page body is base64, keystreamed with `HMAC-SHA256(key, uint16be(n) || uint32be(counter))`, XORed, then zlib-inflated and checked against a stored SHA-256, where `key = SHA256(UTF-8(previous_answer) || salt_bytes)` and `salt_bytes = fromhex(salt)`. The first `previous_answer` is the native hex token; every later one is the *canonical answer of the preceding note*; the last plaintext is the flag. Critically, the SHA check makes each note a verification oracle: a candidate answer is correct iff it decrypts the next page.

```python
key = sha256(prev.encode() + bytes.fromhex(salt)).digest()
ks  = b"".join(hmac.new(key, struct.pack(">H",n)+struct.pack(">I",c), sha256).digest() for c in range(...))
pt  = zlib.decompress(bytes(a^b for a,b in zip(b64decode(body), ks)))  # sha256(pt) must match
```

**4. Grind the 20 sub-puzzles.** Notes 1-20 are each a self-contained forensics/geometry/crypto challenge whose stated "Canonical answer" is the next key. I wrote a solver per note and confirmed each against the oracle. The range was wide, e.g.:
- N1 fiducial-lattice LSB frames with CRC32-selected fragments; N2 star-field similarity registration (RANSAC + ICP, reflection x->-x, scale 1.73, 42 inliers); N3 affine integer model where the *minority* model is genuine; N4 49-tile edge-matched mural reassembly; N5 GF(2) affine decode; N6 multilateration beacon; N7 Reed-Solomon stripes over GF(257); N8 tomography grid via MILP; N9 model with a pairwise interaction term; N10/N12 axis-permutation point registrations; N11 QAP branch-and-bound; N13/N16 LSB/base32 messages; N14 PPM nibble archive; N15 rotation-Hamming decode; N17 ultrametric tree reconstruction; N18 exact-cover polyform packing (Algorithm X); N19 phase-mesh majority voting; N20 edit-distance consensus with CRC32.

**5. The flag.** Note 20's answer decrypts page 21, whose plaintext is the flag itself:

```bash
python3 -I -c "from lib import *; print(decrypt_page(21, open('n20_answer.txt').read().strip()))"
# b'BYPASS_CTF{4_m3m0ry_7h3_w0rld_c4nn07_3r453}'
```

Key insight: the "tiny deliberate differences" were a reference/negative differential cipher that only yielded a key, and the fitting "memory the world cannot erase" message lived at the bottom of a 21-layer authenticated-decryption onion.

## Flag
```
BYPASS_CTF{4_m3m0ry_7h3_w0rld_c4nn07_3r453}
```
