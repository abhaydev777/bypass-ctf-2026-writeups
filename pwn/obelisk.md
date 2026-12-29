# Obelisk
**Category:** Pwn · **Points:** 100

## The challenge
`obelisk` is an x86-64 PIE (full RELRO, stripped, stack canary) running a custom "object" VM behind a libseccomp sandbox, shipped with the same glibc 2.35 as Cuttlefish. `main` reads a `u32` length (≤ 0x3fff) plus a program, prints `obelisk online.`, runs the VM, prints `halt.`, and then **returns** — which makes the saved return address ROP-able. seccomp is an ORW allowlist (no execve); flag is at `/flag.txt`.

## Approach & solution
The VM keeps 8 registers at bss `0x4080`, twelve `0x60`-byte slots at `0x40e0` (inline data of slot `k` at `0x4100 + 96*k`), and an 8-byte cookie read from `/dev/urandom` at `0x4060`. Instructions are 4 bytes `[op ^ 0x5a][A][B][C]` (LOAD_IMM carries an extra 8-byte immediate). The interesting ops:

```
01 DECLARE_ARENA(A, Breg)  slots[A].type=1, len = reg[B]   (inline buf only 0x40 bytes!)
03 STORE_INLINE(A, Boff, Cval)  mem[0x4100+96*A + reg[B]] = reg[C]   (checks reg[B]+8 <= len)
04 LOAD_INLINE(Adst, Bslot, Coff)  (same, read)
05/06 STORE/LOAD_BUF  (cookie- and size-checked heap access)
07 GET_FIELD(Adst, Bslot, Cfield<4)
0a WRITE   0b READ   (8 bytes each, over the live stdin/stdout)
```

**Two bugs.**
1. `DECLARE_ARENA` sets the inline capacity field (`len`) to an arbitrary register, with no clamp, but the real inline buffer is only `0x40` bytes. `STORE/LOAD_INLINE` only verify `reg[off] + 8 <= len`. Set `len = ~0` and `reg[off]` can be any 64-bit value, including "negative" — that's a linear OOB read/write across the whole bss relative to the fixed `0x4100`, and the offsets to the GOT are PIE-independent, giving a libc leak.
2. `GET_FIELD` hands back `slots[B].qword[C]` for `C` in 0..3 — which includes both `ptr` (at +0x10) and `ptr ^ cookie` (at +0x18). XOR them and the cookie falls out: `cookie = ptr ^ (ptr ^ cookie)`. Full cookie leak.

Because the program runs interactively (READ feeds values back in, WRITE leaks them out) within a single run, I did the whole thing live:

1. Arena slot0 with `len = ~0`; `LOAD_INLINE` at the GOT offset (`0x3fb8 - 0x4100`) → libc base.
2. `ALLOC` slot1, then `GET_FIELD` fields 2 and 3 → heap `ptr` and `ptr ^ cookie` → recover the cookie.
3. Forge slot2's metadata via the OOB `STORE_INLINE` from slot0: `type=2`, `size=~0`, `ptr=T`, `ptr^cookie = T ^ cookie` (I compute `T` and `T ^ cookie` on my side with the leaked cookie and feed them in through READ). Now `STORE_BUF`/`LOAD_BUF` give **absolute arbitrary read/write**, no PIE base needed.
4. `LOAD_BUF &environ` (libc `0x222200`) → a stack pointer. Re-forge to `environ`, dump a window, and scan for the qword equal to `libc + 0x29d90` — that's `main`'s saved return address, env-independent in value even though its stack *slot* offset wanders.
5. Re-forge to that return slot and `STORE_BUF` the ORW ROP chain over it. The canary sits elsewhere and is untouched, so when the program halts and `main` returns, it rets into the chain.

Chain (gadgets: `pop rdi 0x2a3e5`, `pop rsi 0x2be51`, `pop rdx;pop rbx 0x90399`, `pop rax 0x45e40`, `syscall;ret 0x91206`):

```
close(3); close(4); close(5)
open("/flag.txt", 0)
read(3, buf, n)
write(1, buf, n)
```

As with Cuttlefish, fd 3 is held by the wrapper socket remotely, so I close 3/4/5 before `open()` to make the returned fd deterministic, and I send the length+program blob *before* consuming the `obelisk online.` banner. That dumps the flag.

## Flag
```
BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}
```
