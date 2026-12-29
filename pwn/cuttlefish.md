# Cuttlefish
**Category:** Pwn · **Points:** 100

## The challenge
`cuttlefish` is a small x86-64 service shipped with its exact glibc 2.35 and loader. `main` reads a `u32` length (1..0x800), reads that many bytes of "ink" into a `malloc(0x800)` buffer, and runs it as bytecode on a tiny register VM. There's a seccomp ORW allowlist (open/openat/read/write/close/lseek/fstat/mmap/… but **no execve**), so the goal is open-read-write the flag at `/flag.txt`.

## Approach & solution
The VM has 8 registers living at `[rsp..rsp+0x38]` and a 32-qword memory window at `[rsp+0x40]`. The opcodes are the usual LOADIMM/MOV/ADD/SUB/XOR, plus LOAD/STORE into the `mem[imm & 0x1f]` window, WRITE (`write(1, &reg, 8)`), READ (`read(0, &reg, 8)`), and crucially two register-indexed ops:

```
0x30 LOADR   reg[a] = mem[reg[b]]
0x31 STORER  mem[reg[a]] = reg[b]
```

The bug is that these use the **full 64-bit register value** as the memory index with no bounds check. The effective address is `rsp + 0x40 + reg*8`, and `reg` is unmasked, so I get arbitrary 8-byte-granular read/write relative to the VM's stack frame. The return-address slot is index 39 (`rsp+0x178`); the canary sits at index 33 and I just leave it alone.

**Leaks.** Two slots are frame-fixed and therefore identical local vs remote (only ASLR shifts them):
- `mem[65]` is a saved return address = `libc_base + 0x29e40`, so reading it and subtracting the offset gives the libc base.
- `mem[36]` is the saved `rbp`, which is the program buffer base (`malloc(0x800)`). That's a true heap leak, which matters because it lets me reference my own embedded data with no stack-alignment guessing.

```python
LIBC_SLOT = 65; LIBC_OFF = 0x29e40
HEAP_SLOT = 36
```

**Plan: one self-contained bytecode program, no I/O round trips.** I embed `"/flag.txt\0"` as raw data right after the VM halt byte and address it as `heap_base + F`. Then I write a classic ORW ROP chain into stack slots 39+ using `STORER` (which addresses off the real `rsp` automatically), and halt the VM with an invalid opcode so the epilogue — canary still intact — rets straight into my chain.

The chain, built from the shipped libc gadgets (`pop rdi 0x2a3e5`, `pop rsi 0x2be51`, `pop rdx;pop rbx 0x90399`, `pop rax 0x45e40`, `syscall;ret 0x91206`):

```
close(3); close(4); close(5)
open(heap+F, 0, 0)            # "/flag.txt"
read(3, heap+BUFOFF, 0x180)
write(1, heap+BUFOFF, 0x180)
exit(0)
```

Two gotchas burned real time and are worth recording:
1. Don't try to compute `rsp` from the libc anchor (`mem[37] - 0x2b0`). That offset `K` drifts by ±8 with stack-alignment parity remotely. Use the leaked heap pointer (`mem[36]`) for all data addressing instead — no ambiguity.
2. `fd 3` is **not** free remotely — the socat/wrapper holds the socket there, so `read(3)` would block forever. Closing fds 3/4/5 first makes the subsequent `open()` deterministically return fd 3.

Sending the single blob (`<u32 len><program><"/flag.txt\0">`) and reading back the output prints the flag.

## Flag
```
BYPASS_CTF{ink_vm_r4w_curs0r_oob_st4ck_r0p_f93cff54}
```
