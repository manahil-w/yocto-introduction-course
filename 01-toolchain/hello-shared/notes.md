# hw01-toolchain notes

## Toolchain and build command
- Host: Arch Linux, with the build done inside an Ubuntu 22.04 distrobox.
- Toolchain: Ubuntu's aarch64-linux-gnu- GCC and binutils (packages gcc-aarch64-linux-gnu and binutils-aarch64-linux-gnu). The exact compiler version is printed at the top of build.log.
- Build command:

      export CROSS_COMPILE=aarch64-linux-gnu-
      make clean
      make

  The Makefile takes the prefix from CROSS_COMPILE (CC = $(CROSS_COMPILE)gcc), so no compiler is hardcoded.

## Which option produces position-independent code, and why?
The option is -fPIC. A shared library can be loaded by the dynamic loader at a different address in every process, so its machine code cannot assume a fixed address for its code or data. Position-independent code accesses data and functions relative to the program counter or through the GOT/PLT, so the same library works wherever it is mapped, and its code pages can be shared between processes. message.c is therefore compiled with -fPIC before being linked with -shared.

## Why compiling on my PC does not mean the result can run on my PC
- The cross-compiler emits AArch64 machine code, and my x86_64 CPU cannot execute those instructions.
- The executable asks for the dynamic loader /lib/ld-linux-aarch64.so.1 (shown by file), which does not exist on an x86_64 system. The libc it needs, libc.so.6, would also have to be the AArch64 build.
- Compiling only needs the compiler to run on the host. Running needs the target's CPU architecture, loader and C library.

## Dynamic linkage findings (from readelf, see verification.txt)
- hello has NEEDED entries libmessage.so and libc.so.6. The libmessage.so entry records the dependency on my library. It came from linking with -L. -lmessage; the library's SONAME is libmessage.so.
- print_message is UND (undefined) in hello's dynamic symbol table. It is defined in libmessage.so as a GLOBAL FUNC in a real section (size 12).
- message.c calls printf with a constant string ending in a newline, and GCC turns that into puts. In libmessage.so, puts@GLIBC_2.17 is UND and libmessage.so has NEEDED libc.so.6, so the output routine comes from the C library (libc.so.6).
- file reports both outputs as ARM aarch64: hello as a dynamically linked PIE executable, libmessage.so as a shared object.

## Runtime loader choice
I linked with -Wl,-rpath,'$ORIGIN', which produces RUNPATH [$ORIGIN] in hello (readelf -d shows it). At run time the loader expands $ORIGIN to the directory containing hello, so libmessage.so is found as long as the two files are copied into the same directory. No host path is baked in and nothing has to be set on the target. I preferred this to LD_LIBRARY_PATH, which would have to be exported correctly in every shell that runs the program.

Build time and run time are separate steps: -L. -lmessage lets the linker find the library while building, and RUNPATH $ORIGIN lets the loader find it when the program starts. In the Makefile the $ is written as $$ so make passes a literal $ORIGIN to the linker.

## Problems solved
- Pasted multi-line commands in the terminal lost characters (a missing leading "s" in sudo, and the | in a pipe), so I typed the commands one at a time.
- Makefile recipe lines need a real Tab character, not spaces. I converted the spaces to Tabs.
- Distrobox keeps the host's prompt and hostname, so the prompt looks the same inside and outside the box. I checked where I was with cat /etc/os-release and used apt, not pacman, for the toolchain.
- The existing matlab-box is Ubuntu 26.04, which is too new for Yocto, so I created a separate box with Ubuntu 22.04.

## Optional hardware run
Not done: no ARM64 board available.
