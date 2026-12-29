# The Forgotten Supply Cache
**Category:** OSINT · **Points:** 150

## The challenge
An OSINT challenge that points at a specific real-world "supply cache", a storefront/retail location, that has to be identified from the clues, with the brand name as the answer.

## Approach & solution
Following the clues led to a convenience store, and the answer is the chain's name. The only real trap here was the exact formatting the scoreboard accepts: the brand name had to be written with the right separator. I burned two attempts getting there before the site took the flag on the third try:

| Submitted | Result |
|---|---|
| `BYPASS_CTF{7-eleven}` | Rejected |
| `BYPASS_CTF{the_ups_store}` | Rejected |
| `BYPASS_CTF{7_eleven}` | Accepted (150 pts) |

So the cache is a 7-Eleven, and the accepted form uses an underscore rather than a hyphen. Worth noting for the team: two wrong submissions were spent on formatting before the underscore version cleared.

## Flag
```
BYPASS_CTF{7_eleven}
```
