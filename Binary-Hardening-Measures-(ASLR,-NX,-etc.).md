Back in the mid 90's, when Aleph One first published "Smashing the Stack for Fun and Profit", binary exploitation was pretty easy. (This is of course neglecting the fact that the knowledge of how to actually do it wasn't as widespread or refined as it is now). You could pretty much disassemble any executable, find a `gets` or a `strcpy` without a bounds check and get root via shellcode. But, as is always the case in this field of ours, defensive measures were eventually developed and implemented. Modern binary exploitation is comparatively more difficult. This page will go through some of the more common defense measures and talk about how to get around them.

## Detecting defenses w/ `checksec`

The right way to check for defenses on a binary is to use [checksec.sh](http://www.trapkit.de/tools/checksec.html), a nifty little shell script that tells you everything. `checksec` now comes installed with `pwntools` so you should be able to use it immediately by just typing `checksec <binary>`.

```
[~]> checksec leakRop
[*] '/home/fortenforge/chals/rop/leakRop/leakRop'
    Arch:     i386-32-little
    RELRO:    Partial RELRO
    Stack:    No canary found
    NX:       NX enabled
    PIE:      No PIE (0x8048000)
[~]>
```

Note that `checksec` will not inform you about ASLR, because that protection is a property of the *machine* and not the *binary*. To check if ASLR is turned on on a machine, run:

```
cat /proc/sys/kernel/randomize_va_space
```

If you see a 0, then ASLR is turned off. If you see a 1 or a 2, then ASLR is on. In a CTF, where you don't have access to the remote machine, organizers will often explicitly tell you whether ASLR is on or off in the challenge description. (Another sign is if they provide you with the shared libraries that the binary is linked with; this is a good indication that ASLR is on). 

## NX (aka DEP)

In a standard shellcode attack, you write assembly into a buffer on the stack and overwrite the return address with the address of the buffer so that the instruction pointer starts executing instructions off of the stack (remember, usually the instruction pointer is confined to the `.text` region of memory). 

An easy defense is to mark the stack as not executable (NX) so that if the instruction pointer is ever set to point to the stack, the processor will refuse to execute instructions and will just segfault. A less-discussed feature of NX is that it also allows you to set regions of memory as non-writable, so usually the stack is marked writable but not executable and the `.text` section is marked as executable but not writable. 

This is all implemented with some [page-table](https://en.wikipedia.org/wiki/Page_table) tomfoolery. Note that NX is referred to as "Data Execution Prevention" (DEP) on Windows.

How do you get around NX? In a word, [ROP](https://en.wikipedia.org/wiki/Return-oriented_programming).

Most compilers turn on NX by default. In order to compile a binary with it off pass the `-z execstack` to gcc / clang.

## Stack Canaries (aka Stack Cookies)

## ASLR

## RELRO

## PIE