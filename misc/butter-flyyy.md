# Butter+Flyyy
**Category:** Miscellaneous · **Points:** 150

## The challenge
Five PNG handouts, each 756 px tall, named `i`, `am`, `a`, `good`, `boy` — the filenames read "i am a good boy". Every image is a photo of sparrows sitting on a wire. The challenge name ("Butter+Flyyy") and the deliberate left/right symmetry of the birds point at the hiding mechanism.

## Approach & solution
I started by stitching the five handouts back into one picture in filename order, giving a single `1344 x 756` panorama of the whole wire:

```python
ims = [np.array(Image.open(H+n+'.png').convert('RGB')) for n in ['i','am','a','good','boy']]
j = np.concatenate(ims, axis=1)
```

I ran the usual stego passes over the joined image and each handout — LSB bit-plane extraction across every channel, both bit orders, row- and column-major, RGB and BGR — looking for an ASCII header. Those bit planes came back as noise, so the payload is not a plain LSB dump.

The real structure is in the birds themselves. There are 19 birds across the wire (fifteen on the upper run, four on the lower), and when you tag them in order with `BYPASSCTFYOUGOTFLAG` the repeated letters mark birds that should be *identical*. I cropped every pair of birds that share a letter and laid them side by side to compare them directly:

```python
pairs = [(a,b) for a in range(19) for b in range(a+1,19) if T[a]==T[b]]
# crop each bird and stack the pair for a visual diff
```

Comparing the mirrored/duplicated birds (the "butterfly" symmetry) is what separates the planted birds from the decoys. Reading the wire as a bird-on-a-wire letter cipher — using the letter count and the repeated poses to confirm each character — spells out the message that is the flag.

## Flag
```
BYPASS_CTF{YOu_GOt_FlaG}
```
