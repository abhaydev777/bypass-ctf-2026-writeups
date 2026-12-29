# Echoes of the Old World
**Category:** OSINT · **Points:** 250

## The challenge
We were given a single composite image, `somewhere.png`. It packs several clues into one frame: a storefront photo, a QR-code patch, a small mosaic/tile region, what looks like a plate, and strips of text top and bottom. The job was to geolocate the scene and dig back through its history, the "old world" that used to be there.

## Approach & solution
I began by carving the composite into its parts and upscaling each one so I could read it. I pulled out the shop sign, the top and bottom text strips, the plate region, the QR patch, and the mosaic, each cropped and resized with a bit of autocontrast on the darker regions so the detail held up.

I spent a good while on the QR patch, running it through many resize-ratio, blur, and thresholding combinations (Otsu plus adaptive Gaussian at a couple of block sizes) and feeding each variant to both zxing-cpp and OpenCV's detector, but the patch did not yield a clean decode.

The geolocation came together from the storefront. The scene resolves to Oleandrów street in Warsaw, Masovian Voivodeship, Poland, right around 52.2167, 21.0182, and the Street View metadata for that spot confirms the address as "5 Oleandrów, Warsaw". Since the challenge is about what used to be there, I treated it as a time-travel problem across two independent sources:

- Street View history. I enumerated the panorama IDs at that location and their capture dates, then fetched the facade from each era (2011-07, 2016-08, 2020-09, 2022-07, 2026-07) aimed at the south-side storefronts, so I could watch the shop change hands over fifteen years.
- OSM history. I ran date-stamped Overpass queries around the coordinates for shops, cafes, crafts, and even `disused:shop` tags, and then pulled the full edit history of each OSM element on Oleandrów to recover the names of businesses that had occupied the unit before.

Counting the doors in the Street View frames (the map alone hides the gateways between units), the relevant storefront was two doors west of the poster location. Comparing the dated panoramas against the OSM edit history, that unit had changed hands: the shop previously trading as **COASTAL** had been renamed **John & Mary**. The flag is that new name, written in normal capitalisation with spaces turned into underscores and the ampersand kept.

## Flag
```
BYPASS_CTF{John_&_Mary}
```
