# Paper Trail
**Category:** Web · **Points:** 250

## The challenge
"Paper Trail" is a "Vantage Markets" paper-trading site — Node/Express with `express-session` (`connect.sid`) and MySQL behind it. Looking at `settings.html`, the flag is gated behind an admin check: if `GET /api/me` reports `role == "admin"`, the page calls `GET /api/admin/flag` and shows it. The flag isn't in the database at all (the only tables are `users`, `stocks`, `positions`), so the entire challenge boils down to obtaining an **admin session**.

## Approach & solution
The intended path is a four-link chain.

**1 — Mass assignment on registration.** `POST /api/register` honors a client-supplied `role`. Registering with `role: "admin"` creates a genuine admin user — but it's forced inactive ("Admin accounts require activation before first use"). Only `role` is mass-assignable; `active` and `activation_token` are not, so I couldn't just flip myself active.

```json
{"username":"...", "email":"...", "password":"...", "role":"admin"}
```

**2 — Login is blocked.** Logging in as the inactive admin returns `403 {"error":"account not active"}`.

**3 — Activation needs my own token.** `POST /api/activate {username, token}` works only if `token` matches `users.activation_token` (a 32-hex value). That compare is parameterized, so there's no injection there — I have to *leak* my own token.

**4 — Blind time-based SQLi to leak the token.** `POST /api/activation-probe` has a `probe` field (the page JS seeds it with `1=1`) injected unquoted into a boolean context like `... IF((<probe>), ...)`. It's MySQL, errors are swallowed (the response is always `{"status":"ok"}`), and there's no boolean/error oracle — so it's purely time-based via `SLEEP()`. Stacked queries are off, and login/activate aren't injectable. I extracted my own row's token, referencing my username as a hex literal to avoid needing quotes:

```sql
-- oracle: TRUE if the response takes > 2.0s
1=1 AND IF((<cond>), SLEEP(3), 0)
-- target:
SELECT activation_token FROM users WHERE username = 0x<hexuser>
```

**5 — Activate and grab the flag.** With the leaked 32-hex token, `POST /api/activate` returns `{"activated":true}`, login then succeeds, `GET /api/me` shows `role: admin`, and `GET /api/admin/flag` hands over the flag.

The timing oracle was the fiddly part. A single DB connection serializes concurrent `SLEEP`s, so running threads corrupts the timing and produces garbage characters — I went fully serial. I used `D=3s` / `THR=2s`, a persistent keep-alive session, and a `CONV(substr, 16, 10)` nibble search (4 requests per hex char), then verified the whole token with one `(token)=0x..` oracle before activating. Extraction took about five minutes, and since the instance rotates/expires, an occasional "Network is unreachable" was just a blip worth retrying.

Note on format: this challenge's flag is lowercase `bypass{...}`, **not** `BYPASS_CTF{...}`.

## Flag
```
bypass{f5b39799929fb13f268d5c13}
```
