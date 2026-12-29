# The Colours We Lost
**Category:** Steganography · **Points:** 150

## The challenge
`The_Colours_We_Lost.png` is a photograph recovered from an abandoned survivor hideout twenty years after the outbreak. It looks like a plain black-and-white image, but the colour is where the message lives.

## Approach & solution
The picture reads as greyscale, but on the left side the red, green and blue channels do not actually match, they differ by a tiny amount. That is the tell: each channel carries its own hidden word, with all three layered on top of each other so they cancel out visually.

I split the image into its separate R, G and B channels and boosted the contrast on each. Read in RGB order they spell three words:

- **Red:** `IRONIC`
- **Green:** `PARTIES`
- **Blue:** `SOGGY`

"Three words, one destination" points straight at what3words. The address `ironic.parties.soggy` resolves to a real 3m square near Pune, Maharashtra, sitting on the Army Institute of Technology campus. The what3words page gives the square's centre as `18.606929, 73.8751`, which rounds to `18.607, 73.875`, and neither number is anywhere near a rounding boundary, so the rounded pair is unambiguous. That rounded coordinate is the flag.

## Flag
```
BYPASS_CTF{18.607,73.875}
```
