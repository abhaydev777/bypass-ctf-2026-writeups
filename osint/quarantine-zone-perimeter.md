# Quarantine Zone Perimeter
**Category:** OSINT · **Points:** 100

## The challenge
An OSINT image challenge (`wowww.png`): identify the real-world location shown in the photograph and derive a code from it in the form `BYPASS_CTF{CODE}`.

## Approach & solution
The photo shows the main gate of the Army Institute of Technology (AIT) on Alandi Road, Pune, which is also the host institution of this CTF. I confirmed the location by matching the distinctive pink boundary wall and the trees against Street View imagery from March 2026, the geography itself was never in doubt.

The hard part is the second step: turning that location into the exact code the setter wanted. I worked through the obvious candidates tied to the nearby Pune airport and the site, and submitted them, but each was rejected by the scoreboard:

| Submitted | Result |
|---|---|
| `BYPASS_CTF{PNQ}` (IATA passenger code) | Rejected |
| `BYPASS_CTF{VAPO}` (ICAO code) | Rejected |
| `BYPASS_CTF{HWH5+PH}` (Google Maps plus code) | Rejected |
| `BYPASS_CTF{411032}` (area PIN code) | Rejected |

The challenge was ultimately cleared on the board by a teammate, whose accepted code was not captured on my side. I am leaving the flag out rather than guessing, the location (AIT main gate, Pune) is solid, but the exact accepted code is unrecovered.

## Flag
_Cleared on the team account; the exact accepted code is being confirmed and will be added._
