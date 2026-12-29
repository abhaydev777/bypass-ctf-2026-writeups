# The Reservoir Crossing
**Category:** Miscellaneous · **Points:** 100

## The challenge
A handout (`The_Reservoir_Crossing.txt`) holds three "register" tasks and a notebook of 21 sealed field notes. Solving the three register tasks produces a token that unseals the notebook, and each note's plaintext is the key to the next, ending at note 21 which holds the flag.

## Approach & solution
The register has three independent tasks (`stage1.py`):

- **Fuel route** — a shortest-time path through a directed graph where edges cost both time and fuel, with a fuel budget and a one-time portal jump. I ran a Dijkstra over the state `(time, fuel, portal_used, node)`.
- **Jobs** — a deadline-constrained scheduling problem; I brute-forced the subset of jobs that maximises profit while meeting every deadline (sorting the chosen set by deadline to test feasibility).
- **Assignment** — a cost-minimising permutation with a group quota constraint, solved by enumerating the `8!` permutations and keeping the cheapest valid one.

The compact JSON of `[route, jobs, assign]` hashed with SHA256 gives the token:

```python
s = json.dumps([route(A), jobs(B), assign(C)], separators=(',', ':'))
tok = hashlib.sha256(s.encode()).hexdigest()
```

That token seeds the notebook chain. Each page is base64 ciphertext decrypted with an HMAC-SHA256 counter keystream keyed on `SHA256(previous_answer || salt)`, then `zlib`-inflated. The first line of each decrypted note is the start of its description, which I fed to the matching solver (reusing the salt-lake / aster-meridian / jackson solvers, with `qap.c` as the placement optimiser for note 10). Each answer becomes the `prev` for the next page. Note 21 decrypts straight to the flag.

## Flag
```
BYPASS_CTF{c4rry_7h3_w319h7_70937h3r}
```
