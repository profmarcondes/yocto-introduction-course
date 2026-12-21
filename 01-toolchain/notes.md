# Notes

**Toolchain:** Ubuntu `gcc-aarch64-linux-gnu` 15.2.0 (prefix `aarch64-linux-gnu-`), installed with
`sudo apt install gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu`.

**Build:** `export CROSS_COMPILE=aarch64-linux-gnu-; make clean; make` (full log in `build.log`).

## Results
- `file`: `hello` is an ARM aarch64 PIE executable; `libmessage.so` is an ARM aarch64 shared object (`file.txt`).
- `hello` has `NEEDED libmessage.so` and `libc.so.6`; `print_message` is UND in `hello` and defined in `libmessage.so`.
- `message.c` uses `puts`, which is undefined in `libmessage.so` and supplied by `libc.so.6` (glibc).

## Runtime loader choice
`-Wl,-rpath,'$ORIGIN'` is used, shown as `RUNPATH [$ORIGIN]` in `readelf -d hello`. The loader then searches the
directory containing `hello`, so the two files work together once copied to the same directory, with no host path
baked in and no environment setup. `-L. -lmessage` only helps at link time; the rpath handles run time.
In the Makefile it is written `'$$ORIGIN'`: make turns `$$` into `$`, and the single quotes stop the shell expanding it.

## Questions
- **Why `-fPIC`?** It generates position-independent code (PC-relative addressing, GOT/PLT for globals), so the library
  can be loaded at any address and its code pages shared between processes without relocation.
- **Why can compiling on the PC not mean running on it?** The binary contains AArch64 instructions and uses the
  AArch64 loader (`/lib/ld-linux-aarch64.so.1`); an x86_64 CPU/kernel cannot execute them.

## Problems solved
- Cross-toolchain was not installed; installed via apt.
- The optional hardware run was not performed.
