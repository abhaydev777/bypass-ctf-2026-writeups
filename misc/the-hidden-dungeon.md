# The Hidden Dungeon
**Category:** Miscellaneous · **Points:** 200

## The challenge
A seed-geolocation puzzle built on Minecraft "Java 26.4". The server starts a session, generates a world, and hands back a `seed` plus a cropped top-down terrain map with a dungeon spawner icon drawn in the dead centre. I had to submit the exact block coordinates `X, Z` of that spawner. There is no distance feedback, submissions are rate-limited, and the map is deliberately redrawn so the obvious reading is wrong.

## Approach & solution
The map turned out to be a standard Chunkbase "Terrain" render, not a custom image. Each cell is 16 px = 4 blocks (Chunkbase's 0.25 blocks/px), colours are biome colours, and the brightness is Chunkbase's hillshade. I verified that the climate noise from cubiomes' `MC_1_21` matches Mojang's 26.4.1 generation exactly (difference 0.000000) and matches the Chunkbase map on 99.9% of cells, so I could regenerate the whole world offline and search for the fragment.

The decisive trick: **the server rotates the fragment before drawing it** and then redraws the icon upright, so you cannot just overlay the crop north-up. I recovered the rotation from the shading. Chunkbase lights the terrain from the north-west, so brightness increases with height toward the east *and* the south. By regressing map brightness against the slope across a shallow/deep-ocean border, the sign of both gradients tells you how the fragment was turned. For the solved map both signs were negative, i.e. the fragment was turned 180 degrees.

I regenerated real heights and the biome/ocean-border grid for the seed, then ran an OpenCL border-fit scanner (`g5.cl` / `g8`) that sweeps all 8 orientations over 262144 blocks around spawn in a few seconds, scoring each candidate on how many cells match. Only a genuine hit matches ~0.99+ of cells; the 0.97–0.985 lookalikes are coincidences and submitting them just burns the rate limit. Before trusting any scan I planted a known location and recovered it first, which is how I caught a wrong shift axis and a GPU array bug.

```
# build the ocean-border filter from the label grid, then scan
python3 mk8.py            # border-fit filter from the biome grid
./g8                      # OpenCL scan, 8 orientations, ~16 tiles/s
```

For the map on seed `-8721652275825212759`, turned 180, the scan matched 1143 of 1144 cells and pinned the dungeon centre. Clicking that cell on Chunkbase gave the exact block, and the server accepted it on the first submission (`solved_response.json`: `"correct":true`, `attempts:1`).

## Flag
```
BYPASS_CTF{aab9812637086383aa7f5dd8c363443a}
```
