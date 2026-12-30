# Quarantine Zone Perimeter
**Category:** OSINT · **Points:** 100

## The challenge
An OSINT image challenge (`wowww.png`): identify the real-world location shown in the photograph and derive a code from it in the form `BYPASS_CTF{CODE}`.

## Approach & solution
**Recon.** The PNG carried no EXIF/XMP, the page JS held no flag, and the checker was server-side, so there was nothing to grab for free. Reverse image search (Lens, Yandex, Bing) only returned generic look-alikes — the tell-tale signature of a Street View frame rather than a real photo.

**Narrowing the region.** Reading the scene — tan block wall with capped pillars and spear railings, a red-framed gate with green sheet panels, closed vendor carts, black-and-white kerbs, reddish soil and rain trees — placed it in South India at a forest/park edge. Free open-source geolocation models (StreetCLIP, Plonk and similar) all converged on the Pune region.

**Pinning it exactly.** Rather than eyeball coordinates, I enumerated Google Street View panorama IDs across the candidate areas, reprojected the challenge frame onto an angular grid, and ran normalised cross-correlation against every heading of each panorama. One panorama was a clear outlier: the wall of the **Army Institute of Technology (AIT), Dighi Hills, Alandi Road, Pune** — the host institution of this CTF. Camera at roughly `18.6070, 73.8734`, looking south-east (pano `Iu04AEO2WqYdDL0vc-PzYg`, March 2026 imagery). The uncropped Street View even shows the "…TECHNOLOGY" gate board that had been cut out of the challenge frame, confirming the match.

**The code.** The riddle deliberately points *past* the wall — "they marked what stood beside them... the one place nearby that everyone in this city could name" — so the answer is a code for an adjacent landmark, not AIT itself. I submitted the obvious candidates (the plus code of the AIT College bus shelter beside the wall, the Pune airport IATA/ICAO, and the area PIN), but each was rejected on the board, so the exact intended code stayed just out of reach on my side.

The location solve is solid; the challenge was cleared on the team account, but the exact accepted code was not captured in my records.

## Flag
_Cleared on the team account; the exact accepted code is being confirmed and will be added._
