# The Silence of Fireflies
**Category:** Forensics · **Points:** 150

## The challenge
A ZIP recovered from a damaged Firefly radio receiver holds three WAV files, `Transmission_01/02/03.wav` — the "three fragments" of an intercepted transmission. Each is a 9.73 s, 16-bit mono clip at 24 kHz. The three fragments chain together into one message, and the title ("The Silence of Fireflies") is a strong hint that what you *hear* is a decoy and the signal is hidden in the sound.

## Approach & solution
First I looked at a spectrogram of `Transmission_01.wav`:

```
sox Transmission_01.wav -n spectrogram -o t01.png -x 2000 -y 700
```

The upper band (≈2.5–8 kHz) is loud graffiti-style text painted into the spectrum — eye candy / a red herring. The real payload is the thin band of keyed pulses sitting down near ~700 Hz, visible in every clip as groups of short and long bursts: on/off-keyed Morse on a single carrier.

I isolated that band and measured the tone — a steady ~700 Hz carrier switching on and off — which ruled out DTMF (a dual-tone decode produced only garbage). I low-passed to kill the painted text, then extracted the energy envelope in the 600–800 Hz band and turned the on/off run-lengths into Morse (dot ≈ 70 ms, dash ≈ 210 ms, element gap ≈ 70 ms, letter gap ≈ 210 ms):

```
sox Transmission_01.wav out01.wav sinc -2000      # keep < 2 kHz
# envelope -> threshold -> run-length -> Morse
```

Decoding each fragment:

- `Transmission_01` → `B Y P A S S _ C T F {`   (`-.--.` = `(` stands in for `{`)
- `Transmission_02` → `D 0 N T _ T R U S T _ Y…`
- `Transmission_03` → `…0 U R _ 3 4 R S }`   (`-.--.-` = `)` stands in for `}`)

Each clip is cut off mid-character at its boundary, so the letter straddling fragments 2→3 looked truncated when decoded in isolation. Concatenating the three carriers in order and decoding the stream as one continuous message fixes the boundaries:

```
sox out01.wav out02.wav out03.wav combined.wav
```

Full Morse stream:

```
-... -.-- .--. .- ... ...  ..--.-  -.-. - ..-.  -.--.
-.. ----- -. -  ..--.-  - .-. ..- ... -  ..--.-  -.--
----- ..- .-.  ..--.-  ...-- ....- .-. ...  -.--.-
```

which reads `BYPASS _ CTF ( D0NT _ TRUST _ Y0UR _ 34RS )` — i.e. the Fireflies' warning, **"don't trust your ears,"** exactly the trick the painted-text decoy was playing.

## Flag
```
BYPASS_CTF{D0NT_TRUST_Y0UR_34RS}
```
