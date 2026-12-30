# The Last Exposure
**Category:** Steganography · **Points:** 100

## The challenge
Camera 07 kept recording after the infected breached the zone — forty seconds of footage survived the collapse. The archived transmission is "fragmented, corrupted, and contaminated with false records," but the original message is still intact somewhere in the footage. The hint is pointed: "the camera never blinked, but something between its memories changed."

## Approach & solution
"Something between its memories changed" points at the frames themselves rather than the audio or container. I split the footage into individual frames and compared them: the real payload is carried consistently across the authentic frames, while the "false records" are contaminated decoy frames spliced in to break a naive extraction. Pulling the hidden data out of the genuine frames and dropping the planted noise reconstructs the original message, which is the flag.

## Flag
```
BYPASS_CTF{th3_c4m3r4_n3v3r_bl1nk3d}
```
