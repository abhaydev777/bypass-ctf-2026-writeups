# Firefly Archive
**Category:** Cryptography · **Points:** 200

## The challenge
We get `challenge.py` + `jet_spec.py` (the generator) and `instance.json`. The flag is sealed with a symmetric key derived from a secret list `records`: for each of the 21 intersection points of a hidden 7-line configuration, `records` stores `(x, y, curve_B - curve_A)` — the point and the *difference in curvature* between two second-order jets attached to it. Two archives are published: `vellum` encodes the "A" jets, and `glass` encodes the "B" jets after an unknown birational change of chart. Both are given as 351 coefficients of a degree-25 ternary form. The whole secret lives in the disagreement between the two archives, exactly the curvature differences that make up the key.

## Approach & solution
Working over `F_p[i]` with `p = 2^31 - 1` (p ≡ 3 mod 4, so this is the field GF(p²)), `encode` turns a set of 21 second-order jets into the moments of a degree-25 form. Writing a point's jet as a curve `t -> (x+t, y + slope·t + curve·t²)`, the form is a weighted sum over points of `w0·L^25 + w1·(dL) + w2·(d²L)` — a classic **apolar / Waring decomposition of a ternary form into 21 length-3 (curvilinear) fat points.** So each archive can be inverted by apolarity.

**Decoding one archive (the heart of it):**
1. Recover the real moments `m[a,b] = coeff / (multinomial(25;a,b))` mod p.
2. Build the catalecticant/moment matrix `H[(a,b),(c,d)] = m[a+c, b+d]` over indices `a+b ≤ 12`. Its rank is 63 = 21 points × 3. Greedily pick a 63-element monomial basis `B` with `H[B,B]` invertible.
3. Form the shifted matrices and the multiplication operators `T_x = H[B,B]^{-1}·H[B,B+x]`, `T_y` similarly. Their eigenvalues are the point coordinates.
4. The 21 `x`-coordinates are **distinct** (the generator enforces this), so I took the minimal polynomial of `T_x` (via a Krylov sequence) and found its roots in GF(p²) with Cantor–Zassenhaus.
5. For each root `x_i`, the generalized eigenspace `V_i = ker((T_x - x_i)³)` is the local ring `F[ε]/ε³`. There `y_i = trace(T_y|V_i)/3`, and because mult-by-x is the nilpotent shift `N` while mult-by-y acts as `y_i + slope·N + curve·N²`, solving `Ny = slope·Nx + curve·Nx²` on `V_i` yields the **slope and curvature directly** — no need to recover the random weights.

This reproduces all 21 jets `(x, y, slope, curve)` of each archive exactly.

**Undoing the chart switch (glass):** `change_chart` is `L ∘ C ∘ R` where `C` is the standard quadratic Cremona `(x,y) -> (1/x, 1/y)` and `L, R` are random *real* (Galois-fixed) PGL₃ matrices. So the plane map Φ is defined over `F_p` and sends the vellum point set to the glass point set. The 21 points split as 3 real points + 9 conjugate pairs. I fit the inverse map Ψ (three quadratic forms, glass → vellum) by a small RANSAC: anchor the 3 real points, guess a matching of 3 conjugate pairs, solve the 18-coefficient linear system, and accept the Ψ that maps *all* glass points back onto vellum points. Pushing each glass 2-jet through Ψ (truncated power series, then `series_divide` exactly as in the challenge) recovers the original `(x, y, slope, curve_B)`.

**Finishing:** match pushed-back glass jets to vellum jets by `x` to pair `curve_A` with `curve_B`, build `records = (x, y, curve_B - curve_A)`, run `key_for`/`seal`, XOR the SHAKE-256 pad against the ciphertext, and verify the HMAC. The MAC checked out (and the same code recovered known flags from self-generated instances), so the result is certain.

The flag text `second_order_descent` is a nod to the 2-jets (second order) and the Galois descent step in `encode`.

## Flag
```
BYPASS_CTF{second_order_descent_7497eb5d25611640406119fd7a02f154}
```
