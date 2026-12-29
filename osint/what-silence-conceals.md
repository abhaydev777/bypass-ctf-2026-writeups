# What Silence Conceals
**Category:** OSINT · **Points:** 100

## The challenge
We were given an image, `unknown_img.jpeg`, and a short poem. The goal was a flag in the shape `BYPASS_CTF{Name_Year_Country}` describing who captured the photo, when, and where.

## Approach & solution
The poem was the key. Reading the first letter of each of its eight lines spells STEGHIDE, which is both the tool and the hint. The actual passphrase was the word SURVIVE, and with that the hidden payload came straight out:

```
steghide extract -sf unknown_img.jpeg -p SURVIVE
```

The extracted text told me the flag format: the name of whoever captured the image, the year, and the country abbreviation.

Now I needed to identify the photo. The object in it is a "Head of a Guardian", a 13th-century piece held at the Brooklyn Museum, so the country is the USA. The giveaway for the source was the file's dimensions, 243x304, which is exactly the thumbnail size Google Maps uses for gallery photos. So I went to Google Maps, opened the Brooklyn Museum, browsed its photos, and found the "Head of a Guardian" set (52 photos). Comparing pixel by pixel, photo 37 was a near-perfect match (difference 1.6 against the next-best 31.2, so no ambiguity). The credit on that photo reads Bruce Culbreath.

The one thing that cost me extra tries was the year. Maps displays "Photo - Dec 2023" and "Image capture: Dec 2023", but the accepted year turned out to be 2024, so the final answer uses 2024 rather than the date shown on the gallery entry.

## Flag
```
BYPASS_CTF{Bruce_Culbreath_2024_USA}
```
