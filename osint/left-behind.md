# Left Behind
**Category:** OSINT · **Points:** 250

## The challenge
A single photograph of a hill ridge, with a flag in the shape `BYPASS_CTF{Place_DDMMYYYY}`. The task was to geolocate the scene, follow a wordplay twist to a second place, and then pin down an exact date tied to it.

## Approach & solution
The ridge in the photo matches Dighi Hills in Pune, which lines up with public photos of the same ridgeline, and the area is where the Army Institute of Technology sits (Dighi Hills, Alandi Road, Pune, Maharashtra). That gave me the starting location, but a date in DDMMYYYY form had to come from somewhere, so there was clearly a second step.

The twist is in the name. Changing the last letter, Dighi becomes Digha, and the Maharashtra hint points to Digha in Navi Mumbai rather than the better-known Digha in West Bengal. The interesting thing about that place is its railway station: it was first notified as "Dighe" back in March 2023, and later became "Digha Gaon".

So the date to find was the name-change notification. The Maharashtra Home Department notification that changed the station name is dated 08 January 2024, and it is cited in Central Railway's ARN No. 2 of 2024. That date, with the original "Dighe" spelling and a capital D, is the flag.

The only snag was capitalisation and the date choice: lowercase `dighe_` and several candidate dates were rejected before the correctly capitalised name with 08012024 went through.

## Flag
```
BYPASS_CTF{Dighe_08012024}
```
