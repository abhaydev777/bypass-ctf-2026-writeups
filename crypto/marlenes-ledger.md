# Marlene's Ledger
**Category:** Cryptography · **Points:** 100

## The challenge
We're handed a single `Marlenes_Ledger.json` "field notebook": a `calibration` block of four small math puzzles, a `token` recipe, and a `notebook` of 24 base64 "pages" sealed with a salted HMAC keystream. The gimmick is a chain: the four calibration answers hash into the key for page 1, and from there each page is its own mini crypto puzzle whose *canonical answer string* becomes the key for the next page. The last page is the flag, so you can't shortcut — you have to actually solve all 23 intermediate puzzles in order.

## Approach & solution

**The native token.** The four calibration tasks: (1) recover 4 rows of a matrix over F257 from dot-product probes with erasures; (2) fit a degree-6 polynomial over F65537 with 5 corrupt points; (3) CRT with moduli `[101,103,107,109,113]`; (4) pick 6 of 12 elements over F257 matching power sums 1..6 (Newton's identities → factor). The token is `SHA256(compact_json([a1,a2,a3,a4]))`. That gave `f7ddea4d...4f3cc2`, and the SHA-256 stored in page 1 confirmed it.

**The sealed pages.** For record `n`: `key = SHA256(prev_answer || salt)`, keystream `= HMAC-SHA256(key, u16be(n)||u32be(counter))` for `counter=0,1,…`, XOR the base64 body, `zlib.inflate`, check the stored SHA-256. `prev_answer` is the token for page 1, else the exact canonical-answer string of the preceding note. Each inflated note carries its own `description`, `evidence`, and often an `answer_sha256`/`crc32` oracle — which is gold, because it lets you verify every stage before moving on.

**The 23 note puzzles** (each solved then fed forward):
1. F31 Feistel/affine capture: recover the output permutation from label cards, the affine map `y=Ax+b` by RANSAC (9 bad samples), decrypt a CFB-style stream; answer = plaintext + bad sample IDs.
2. Order-11 linear recurrence mod 65537 — solve from the *first* post-seed value of each trace (pure seeds, 1 fault/trace), forecast 32.
3. GF(2) 20-bit affine with sparse bit faults — robust per-output-bit solve, invert.
4. Lost-modulus arithmetic bench: brute the prime in `[65000,66000]`, recover an affine tag relabeling, then two degree-8 "mirror" polynomials via `S=P+Q` fit + assignment search.
5. Group synchronization over F257 on a complete graph — per-node majority voting flags the ~260 altered edges.
6. 24 modular clock channels: per-channel affine calibration, then **robust CRT** (RANSAC 16-subsets) to rebuild a <2^150 integer, verified by SHA-256 of its 19-byte form.
7. Weighted CYK min-cost parse with lexicographic tie-break (DP).
8. Quadratic boolean function per bit (`+` one AND-monomial) — solve the full degree-2 GF(2) system, invert target → ASCII.
9. Pick 15 of 34 bits matching a weighted sum **and** a sum of cubed indices — meet-in-the-middle.
10. Nonlinear stream `c[i]=m[i]+k[i%P]+a·c[i-1] mod 251` — scan `(a,P)` for consistency, majority-recover key+IV.
11. 4-bit Feistel round — read F,G directly from probes, invert.
12. Linear congruences in 5 unknowns across 7 primes (3 bad rows each) → CRT.
13. `y=a·x+b+S; S←3S+5x+y` over F257 — linear solve for `a,b,S₀`, decode.
14. Degree-9 split poly over F257 with 5 bad points — robust fit, root-find.
15. **7×7 affine map over GF(2^8)** (not scalar!) — per-coordinate field Gaussian with 11 bad cells, invert.
16. Order-9 recurrence over F257 (4 bad streams), run *backward* (nonzero oldest coeff) to get the first 9 values.
17. Prefix-free 2–4 letter code: CSP backtracking over 224 three-symbol compounds to rebuild the 32-symbol lexicon, decode, CRC-check.
18. Integer model `intercept+6·linear+1 interaction` within `±15`, 14 bad rows — exact rational RANSAC over all 15 feature pairs.
19. 13×13 image with 63 missing cells from trusted XOR parities — one GF(2) solve.
20. 8 channels with odd exponents mod 65537 (order 2^16) — build a discrete-log table, `m = target^(e⁻¹ mod 65536)`.
21. Per-prime quadratic roots disambiguated by quadratic/cubic tags → CRT to a <2^105 integer.
22. Degree-9 split poly over F1000003 — evaluate to find all 9 roots.
23. 32-bit affine `out_i = in_{π(i)} ⊕ parity(mask,in) ⊕ c_i` (17 faulty probes) — robust per-bit GF(2) solve, invert the 32×32 matrix, words are little-endian ASCII.

Everything runs in one deterministic pass (~15 s). Core driver:

```python
def dec(prev, page):
    key = hashlib.sha256(prev.encode() + salt).digest()
    body = base64.b64decode(page['body'])
    ks = b''
    while len(ks) < len(body):
        ks += hmac.new(key, page['number'].to_bytes(2,'big') +
                       (len(ks)//32).to_bytes(4,'big'), hashlib.sha256).digest()
    pt = zlib.decompress(bytes(a ^ b for a, b in zip(body, ks)))
    assert hashlib.sha256(pt).hexdigest() == page['sha256']
    return pt

prev = TOKEN                      # from the four calibration answers
for n, page in enumerate(pages, 1):
    note = json.loads(dec(prev, page))   # page 24 isn't JSON -> it's the flag
    prev = HANDLERS[n](note)             # each handler returns the canonical answer string
```

The key realizations that unblocked me: use each note's embedded SHA-256/CRC as a correctness oracle so a wrong stage fails loudly instead of silently poisoning the chain; and in note 2 solve the recurrence only from the first post-seed value (whose predecessors are all exact seeds) rather than drowning in corrupted later equations. Page 24 inflates to plain text rather than JSON — that's the flag.

## Flag
```
BYPASS_CTF{m3rcy_w45_n3v3r_4_num83r}
```
