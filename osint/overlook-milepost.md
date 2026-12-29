# Overlook Milepost
**Category:** OSINT · **Points:** 100

## The challenge
We were handed a single file, `Overlook_Milepost.png`. The visible image is a milepost mural, but the real puzzle lives in the file's metadata and in a chained set of sealed notebook pages that only open once you decode the survey data buried inside.

## Approach & solution
The first thing I always do with a suspicious PNG is dump its chunks. There was a `tEXt` chunk keyed `Survey` holding a JSON spec: a legend, a landmark palette, four "charts", and a 20-page notebook with a salt and per-page SHA-256 hashes.

Each chart is a 37x37 affine map over GF(37). For every chart I located the six landmark palette colours inside the decoded pixel grid to get their pixel positions, then recovered the affine transform by solving over three non-collinear landmark coordinates and their pixel positions (modular inverse of the determinant mod 37). The transform checks out against all six landmarks, which confirmed the fit. The 28 range observations are circle-intersection points: for each observation I found the single cell where exactly five of the six landmark distance constraints hold, mapped it through the affine transform, and read off the legend index at that location. That gave me a list of 28 decoded observations across the four charts.

Hashing the canonical JSON of those 28 observations (SHA-256) produced the token that seals page 1 of the notebook. From there it's a chain: page *n* is XOR-encrypted with a keystream from `HMAC-SHA256(SHA256(prev_answer || salt), n || counter)`, decompressed, and verified against its stored SHA-256. Each unsealed page is itself a mini edge-matching jigsaw (24x24 colour tiles, dark borders on the outer frame) that you reconstruct and submit; the accepted answer for page *n* becomes the key material for page *n+1*. I automated this with `solve1.py` for stage one and `n1.py` through `n19.py` for the 20 chained notes, writing each result into `work/`.

The final note yielded the plaintext whose SHA-256 matched the flag.

## Flag
```
BYPASS_CTF{7h3_r04d_83nd5_70w4rd_h0m3}
```
