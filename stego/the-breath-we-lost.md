# The Breath We Lost
**Category:** Steganography · **Points:** 100

## The challenge
We were handed four PNGs named `Patient_01.png` through `Patient_04.png`, each a 1024x1024 RGB medical scan, plus a `SHA256SUMS.txt`. The four scans look practically identical at a glance. The goal was to pull the message hidden across the set.

## Approach & solution
First thing I did was check the PNGs for the easy wins: trailing data after `IEND`, and any `tEXt`/`zTXt`/`iTXt` chunks. Nothing there, all four files end cleanly on `IEND` with only the usual `IHDR`/`sRGB`/`gAMA`/`pHYs` chunks. So whatever was hidden had to live in the pixels.

The images being near-duplicates was the tell. I looked at the LSB of each image on its own, and each one is basically random (about 50% ones), same for any pair XORed together. That rules out a plain single-image LSB stash and points at the whole set being needed at once. So I XORed the least-significant bit plane of all four images together:

```python
import glob, numpy as np
from PIL import Image

A = [np.array(Image.open(f))[..., 0] & 1
     for f in sorted(glob.glob('Patient_*.png'))]
x = np.bitwise_xor.reduce(A)                 # XOR all four LSB planes
Image.fromarray((x * 255).astype('uint8')).save('revealed.png')
```

The individual planes cancel out and a clean black-on-white text image drops out: the **QUARANTINE FIELD LEXICON**. It is a token table, `CASE 04 | TOKEN = SYMBOL | CASE SENSITIVE`, mapping three-letter words to single characters (`ash=a`, `bog=b`, ... `ape=A`, `bat=B`, `rut=_`, `den={`, `lid=}`), with the note "READ LEFT TO RIGHT. ONE TOKEN, ONE CHARACTER. PRESERVE LETTER CASE AND PUNCTUATION." (The same table is what `vocabulary.png` contains, so it doubled as a sanity check.)

That lexicon is the key. The ciphertext is the stream of three-letter tokens, and translating each token through the table rebuilds the flag:

```python
L = dict(p.split('=') for p in
    "ash=a bog=b cap=c dew=d elm=e fog=f gap=g hex=h ivy=i jar=j kit=k log=l "
    "mud=m net=n oak=o pod=p qat=q rag=r sap=s tar=t urn=u vet=v web=w axe=x "
    "yam=y zip=z ape=A bat=B cup=C fin=F pin=P sun=S tin=T yak=Y rut=_ den={ lid=}".split())

t = ("bat yak pin ape sun sun rut cup tin fin den elm net dew urn rag elm rut "
     "ash net dew rut sap urn rag vet ivy vet elm lid").split()
print(''.join(L[w] for w in t))
```

`bat yak pin ape sun sun rut` -> `BYPASS_`, `cup tin fin den` -> `CTF{`, and so on, which spells out the flag. Fitting theme too, straight out of The Last of Us.

## Flag
```
BYPASS_CTF{endure_and_survive}
```
