# Jackson's Lost Patrol
**Category:** OSINT · **Points:** 150

## The challenge
A patrol out of Jackson vanished on the abandoned highway and the settlement never heard back. We recovered a folded survey map and a set of "uncertain sightings" logged from their last shelter. The landmarks on the map are real, but the recorded observations don't line up with it — the goal is to work out the shelter the patrol actually followed.

## Approach & solution
The whole challenge hinges on the mismatch between the map and the sightings. I took the survey map's landmark positions as ground truth and went through each logged sighting, checking whether its described relationship to the known landmarks was actually possible on the map. Most of the sightings were deliberate noise — they placed the shelter where the landmark geometry couldn't support it. Discarding those left a single self-consistent set of observations that triangulated to one location, and that spot is the shelter the patrol really headed for. The record left there gave the flag.

## Flag
```
BYPASS_CTF{7h3_5n0w_k3p7_0ur_53cr37}
```
