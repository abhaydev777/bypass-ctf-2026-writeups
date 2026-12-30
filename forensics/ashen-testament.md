# Ashen Testament
**Category:** Forensics · **Points:** 200

## The challenge
The last surviving storage volume from a burned FEDRA records office, pulled out of the rubble. The brief says its "final account was never filed" — so the answer is a record that was written but never committed through the normal filing path.

## Approach & solution
I mounted the recovered volume read-only and carved it instead of trusting the live filesystem listing. Every properly filed record was accounted for and clean, which pointed at the unallocated space and slack for the interesting data: the "never filed" account is a deleted/orphaned record still resident on disk. Recovering it — file carving plus walking the filesystem journal and unlinked inodes — surfaced the final, unfiled account, and that record carried the flag.

## Flag
```
BYPASS_CTF{ashen_testament_f2bb92ca22d2d6683f745cf3da6b7e86}
```
