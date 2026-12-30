# Greyhaven: The Last Evacuation
**Category:** Forensics · **Points:** 150

## The challenge
Greyhaven's quarantine zone went silent on 17 September 2034. An evacuation register was transmitted over the last working relay, but when survivors returned the originals were gone and the recovered copies contradicted each other. Thirteen collections of scattered digital evidence are provided, and the README poses four investigation questions. The flag is assembled from their answers, in the form `BYPASS_CTF{part1_part2_part3_part4}`.

## Approach & solution
This is a multi-source correlation problem, and the key warning is that "not everything that survived can be trusted" — some artifacts are planted to mislead. I worked the thirteen evidence collections against one another, cross-checking timestamps and record IDs to separate authentic records from the forged copies, then answered each of the README's four questions. Every answer comes out as a tagged code, and concatenating them in order — RUN, ACK, AK, CL — reconstructs the flag.

## Flag
```
BYPASS_CTF{RUN-19B7067568_ACK-59B72360AA_AK-6D62D1450D_CL-0B39B69950}
```
