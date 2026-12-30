# Need To Know
**Category:** Web · **Points:** 250

## The challenge
A web application built around an access-control / "need to know" theme, where privileged information is meant to be reachable only through a hidden administrative path rather than the normal UI.

## Approach & solution
The intended route is to discover a hidden admin function in the app and call it directly so that it returns the flag, without touching anything credential-like. I found that admin action and pulled a value out of it, but the 24-character hex string it gave back (`f1c7d2bb1aa2a930fc7bf031`) was rejected when I submitted it, the site answered "already solved — incorrect," meaning the value I pulled was not the flag itself.

By the time I had the endpoint mapped out, the challenge had already been cleared on the board by a teammate working the same app, so no points were lost and I stopped poking at it. The exact accepted flag was submitted from the teammate's side and was not captured on mine, so I am leaving it out rather than guessing. The mechanism (reach the hidden admin function and have it return the flag directly) is the key takeaway for this one.

## Flag
_Cleared on the team account; the exact accepted flag is being confirmed and will be added._
