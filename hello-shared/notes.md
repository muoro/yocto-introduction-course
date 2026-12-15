# Build notes

I used Bootlin GCC 13.3.0 on an x86-64 PC to build for ARM64 Linux.
I fixed the `command not found` error by adding the toolchain’s `bin` directory to `PATH`.

In `hello-shared/`, I set `CROSS_COMPILE=aarch64-linux-` and ran `make clean && make`.

## Homework questions

**1. Why did I compile `message.c` with `-fPIC`?**

`-fPIC` generates position-independent code. This lets the loader place the shared library at different memory addresses.

**2. Why can’t I run `hello` directly on my PC?**

The cross-compiler runs on my x86-64 PC, but it produces ARM64 instructions. My CPU can’t execute those instructions directly.

**3. Which entry shows that `hello` needs my library?**

The dynamic section of `hello` lists `libmessage.so` in a `NEEDED` entry.

**4. Where is `print_message` defined?**

`hello` calls `print_message`, so its symbol table lists it as undefined (`UND`). `libmessage.so` defines it in section 11.

**5. Which library provides the output function?**

GCC optimized my `printf` call into `puts`. The symbol `puts@GLIBC_2.17` comes from glibc (`libc.so.6`).

**6. How does the loader find `libmessage.so` on another machine?**

I set the executable’s `RPATH` to `$ORIGIN`. The loader looks next to `hello`, so I can move both files together and run the program from any directory.
