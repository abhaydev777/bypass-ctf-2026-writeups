# The Last Retry
**Category:** Miscellaneous · **Points:** 200

## The challenge
A webcam gesture game at `lastretry.isdf.tech`. The server shows a target hand gesture each round and expects you to perform it on camera; a client-side recogniser (MediaPipe-style 21-point hand landmarks) grades you. There are 24 rounds — single and dual-hand gestures, "copy" and "reverse" modes, and a final boss run — all under a global time limit.

## Approach & solution
The key realisation is that the server trusts whatever landmark geometry the client POSTs. The camera and the recogniser both run in the browser; the API only receives the computed landmark samples. So instead of ever opening a webcam, I synthesised the hand landmarks directly from the gesture rules and submitted them.

I pulled the gesture definitions straight from the page's own `gestures.js` (`ruleFor`, `recognizeDetailed`, the single/dual gesture tables) and built a hand skeleton from a fixed set of MCP joints and finger directions, bending or extending each finger — and placing the thumb/pinch — according to the target gesture's rule. Each submitted frame is lightly rotated and jittered so it looks like a real noisy capture:

```js
export function good(id){
  for(let k=0;k<200;k++){
    const s=samples(id);
    if(s.every(f=>{const r=recognizeDetailed(f,id);return r.label===id&&r.confidence>=.7;}))return s;
  }
  return null;
}
```

`good(id)` keeps generating candidate sample sets until the *real* in-page recogniser labels them as the target with confidence ≥ 0.7, which guarantees the server will accept them too. The play loop (`node solve.js play`) just calls `start`, and for each round reads the target, generates matching samples, waits a human-ish 1.1–1.5 s, and POSTs the answer. For "reverse" rounds the server already reports the correct `target`, so the same generator handles copy and reverse identically. It cleared all 24 rounds (including the 5-step boss) in ~43 seconds and the final response returned the flag (`run1.log`).

## Flag
```
BYPASS_CTF{e2621e83763cad62ce2ae36f6c51}
```
