# PALIMPSEST
**Category:** Cryptography · **Points:** 150

## The challenge
We were handed a fully documented field cipher machine (`machine.json`: ten wheels with fixed wiring permutations, their inverses, an engage set per wheel, and a rooted-tree linkage) along with a stack of its traffic. The one page of the manual that *didn't* survive is the one that explains how the wheel windows advance between keypresses. Encryption of a single letter is public and runs the letter through the `letter_path` of wheels, but the stepping rule is missing. The goal is to reconstruct that stepping mechanism exactly, decrypt `final.json`, and use its recovered plaintext plus the final windows to derive the AES-256-GCM key that opens `flag.enc`.

## Approach & solution
The encryption of one letter `x` at the current windows is given:

```python
for w in letter_path:
    x = (wiring[w][(x + window[w]) % 26] - window[w]) % 26
```

So every output letter depends on every window, which means the stepping rule is pinned down tightly by the surviving traffic. The two trace files are the lever: `short_records.json` gives the windows *after every keypress* (calibration), and `samples.json` gives longer messages with windows only at each word end (confirmation).

Working through the per-keypress deltas in the short records, the hidden state turned out to be one **direction bit per wheel** (all starting at 0, 0 = step +1, 1 = step −1) plus a **cursor wheel** that starts at some fixed index. Each keypress does the following:

1. Encrypt the letter at the current windows.
2. Pick the source wheel: `source = (plaintext_letter + window[cursor]) mod 10`.
3. Walk the tree from the source. At each wheel: step it by ±1 according to its bit; if it was reached from another wheel whose window is now greater than this wheel's new window, flip this wheel's bit. Then move to the parent if the new window is in the wheel's engage set, otherwise to `child[bit mod n_children]`. Stop at a dead end or a wheel already stepped this keypress.
4. The last wheel stepped becomes the new cursor.

I implemented this and brute-forced the only remaining unknown, the initial cursor index (0–9), validating against *all* traffic: every short-record ciphertext and per-keypress window, and every sample ciphertext and word-end window, in both encrypt and decrypt directions.

```python
def step(w, b, cur, p):
    n = (p + w[cur]) % 10; prev = None; vis = set()
    while True:
        w[n] = (w[n] + (-1 if b[n] else 1)) % 26; vis.add(n)
        if prev is not None and w[prev] > w[n]: b[n] ^= 1
        nx = par[n] if w[n] in E[n] else (ch[n][b[n] % len(ch[n])] if ch[n] else -1)
        if nx < 0 or nx in vis: return n
        prev, n = n, nx
```

Initial cursor **7** was the one value that reproduced all 28 traffic checks perfectly (every other start matched only a handful). With the mechanism fixed I decrypted `final.json`:

- Final plaintext: `WBRBCZARZGIIEJVULRSXDDFPSNKEJYGXLKRGODGNBVJFIZPH`
- Final windows after the last keypress: `10,14,17,14,6,25,9,15,4,17`

The key is `SHA256(b"PALIMPSEST-v1|" + plaintext + b"|" + end_windows)`, and feeding that to AES-256-GCM over `flag.enc` gave the flag.

## Flag
```
BYPASS_CTF{the_quill_remembers_which_way_it_last_turned}
```
