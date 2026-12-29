# Build Games
**Category:** Web · **Points:** 100

## The challenge
A small web app with a player leaderboard. Every player on the board links to their own profile at `/player/<id>`, and the goal is to reach the one locker that the UI refuses to link to.

## Approach & solution
I logged in with the demo account (`priya` / `priya123`) and looked at the leaderboard. Every row linked to a profile page at `/player/<id>`, and the visible players were numbered 2 through 23. One row, the "private" staff entry, was shown without any link at all. The missing id jumped out immediately: there was no id 1 anywhere in the list.

That gap is the whole challenge. The staff locker is just another `/player/<id>` page, the app only hides the link, it does not actually check who is allowed to open it. So I requested it directly while still logged in as the demo user:

```
GET /player/1
```

The page rendered the staff member's private locker, flag included. Classic IDOR: the authorization lives in the UI, not on the server, so swapping the id in the URL walks straight past it. It went in first try.

## Flag
```
BYPASS_CTF{1d0r_pl4y3r_l0ck3r_1d_sw4p}
```
