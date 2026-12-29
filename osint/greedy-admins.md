# Greedy Admins?
**Category:** OSINT · **Points:** 150

## The challenge
We were given an image whose filename nudged us toward sending a payment (`send_money_get_flag.jpeg`). The picture contains a QR code, and the whole point of the challenge is what that code resolves to, not actually paying anyone.

## Approach & solution
The image carries a QR code, so the first step was simply to decode it rather than act on it. It resolves to a UPI payment URI:

```
upi://pay?pa=...make.me.richh@fam
```

That `pa=` parameter is the payee's UPI address, and that handle is the answer the challenge is fishing for. I did not send any money, the flag is just the greedy admin's payment ID lifted out of the QR. Wrapping the UPI handle in the flag format gave the accepted answer; part one went green within seconds of submitting `make.me.richh@fam`, which confirms the spelling.

For completeness: the harder follow-up ("Greedy Admins? II") reuses a byte-identical image and pivots into tracing the admin's online identity (the author went by a "Jack Sparrow" / pirate persona on the CTF Discord and had a second Instagram account), but that part was not solved before the event closed, so only the first flag is confirmed here.

## Flag
```
BYPASS_CTF{make.me.richh@fam}
```
