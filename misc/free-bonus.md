# Free Bonussssss
**Category:** Miscellaneous · **Points:** 100

## The challenge
A tiny "follow us for the flag" challenge. The prompt reads:

> "FOLLOW FOR FLAG ! Don't just follow us. Explore us too !"

No files, no endpoint — the whole thing is an OSINT nudge toward the CTF's own social-media presence.

## Approach & solution
The organiser left the mechanic in plain sight. On the `@bypass_ctf` Instagram "10 Days Left" post, a user commented "flag" and the organiser account `@isdf_ait` replied: *"Read Description... Explore the Social media..."*. So the flag is hidden in a **description/bio field** on one of the CTF's social accounts, not in the post text itself.

I walked the social footprint from the Linktree (`linktr.ee/Bypass_CTF`), which lists Discord, WhatsApp, Instagram, isdf.dev, LinkedIn and Unstop. Working through them:

- Instagram bios for `@bypass_ctf` and `@isdf_ait` — no flag.
- `isdf.dev` — parked/dead domain.
- LinkedIn company page — gone; YouTube — no channel.
- The WhatsApp invite and Discord server descriptions, which require actually joining to read the "About"/description field — this is the "Read Description" the organiser pointed at.

Following that hint to the account description where the flag was planted is what solved it — the organiser had dropped the flag into the bio text, alongside a decoy (`BYPASS_CTF{just_a_decoy_env_keep_digging}`) left to waste attempts.

## Flag
```
BYPASS_CTF{T34M}
```
