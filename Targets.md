# Targets

One `kcs` binary generates code for nine targets. Cross-compiling is a flag, not a toolchain install: `kcs --target=<name> prog.kc -o out`. List them with `kcs targets`; set one for a project with `target = "..."` under `[package]`.

| `--target=` | Triple | Produces | Notes |
|---|---|---|---|
| `linux` (default on Linux) | `x86_64-linux-gnu` | static ELF executable, `.o`, `.so` | no libc |
| `windows` | `x86_64-w64-mingw32` | `.exe`, `.dll` | imports `msvcrt.dll` / `kernel32.dll` |
| `macos` | `x86_64-apple-darwin` | Mach-O executable, `.dylib` | written, never run on a real Mac |
| `flat` | `x86_64-unknown-elf` | flat binary | kernels and boot loaders; `--base --stack --entry kmain` |
| `riscv32` | `riscv32-unknown-elf` | `.bin` `.hex` `.elf` | microcontrollers: ESP32-C3, GD32V, CH32V |
| `riscv64` | `riscv64-linux-gnu` | static ELF executable | Linux boards |
| `riscv64-elf` | `riscv64-unknown-elf` | `.bin` `.hex` `.elf` | 64-bit bare metal |
| `aarch64` | `aarch64-linux-gnu` | static ELF executable | Raspberry Pi OS |
| `aarch64-elf` | `aarch64-unknown-elf` | `.bin` (`kernel8.img`) `.hex` `.elf` | Raspberry Pi bare metal (EL1) |

```sh
kcs h.kc --target=windows -o h.exe
kcs h.kc --target=macos   -o h.macho
kcs h.kc --target=aarch64 -o h_arm
kcs -c h.kc -o h.o              # relocatable object (Linux target only)
kcs -shared h.kc -o h.so        # shared library
```

## Hello world sizes (kcs 2.10.2)

| Target | Output | Size |
|---|---|---:|
| linux | static ELF64, x86-64 | 4,096 B |
| windows | PE32+ `.exe` | 6,656 B |
| macos | Mach-O executable | 8,200 B |
| riscv64 | static ELF64, RISC-V | 8,192 B |
| aarch64 | static ELF64, ARM64 | 8,192 B |

## Bare metal

`riscv32`, `riscv64-elf`, `aarch64-elf` and `flat` set up the stack, copy `.data`, clear `.bss`, install a trap handler (`trap_handler` / `isr_*`) and emit `.bin`, `.hex` or `.elf`. RISC-V options:

| Option | Meaning |
|---|---|
| `-march=rv32im[a][f]`, `rv64im[a]` | instruction set |
| `--base`, `--ram`, `--ram-size`, `--stack`, `--entry` | memory map (defaults: base `0x80000000`, entry `main`) |
| `--format=bin\|hex\|elf` | output format |

`isr_*` and `trap_handler` functions save all registers and return with `mret`; `trap_handler` is installed in `mtvec`. Guide: [RISCV.md](https://github.com/DivyanshuSinha136/KCS/blob/main/RISCV.md). The `lib/` directory has register-level drivers written in KingCobra: GPIO/HAL, bit-banged I2C and SPI (with 25-series NOR flash commands), UART (16550, PL011, soft UART), CAN (frames, bit timing, J1939, MCP2515) and a USB 2.0 device stack (CDC-ACM, HID).

## Which features work on which target

| Feature | Where |
|---|---|
| `-O1` optimizer | x86-64 only (RISC-V and AArch64 use the one-pass generator) |
| `--check` run-time traps | x86-64 targets only |
| `-g` (DWARF 4) | static x86-64 Linux executables |
| `async`, `await` and the socket keywords, `connect tls` | x86-64 executables for Linux, Windows and macOS |
| UDP, IPv6 sockets, worker pool, async file I/O | Linux and macOS (Windows: no) |
| x86-64 hardware intrinsics, `isr_*` returning with `iretq` | x86-64; privileged ones need ring 0 (`flat` kernels) |
| `isr_*` / `trap_handler` returning with `mret` / `eret` | RISC-V / AArch64 bare metal |
| `asm { ... }` | all targets: bytes on x86-64, 32-bit words on RISC-V and AArch64 |
| `kcs lsp` | Linux and macOS |

Target-specific intrinsics are rejected on the wrong target, for example `syscall is a Linux intrinsic; it does not exist on Windows [KC0606]`.

## Dead-function pruning

Executables drop functions `main` cannot reach (`-fgc-functions`, on by default). Shared libraries, object files and flat or bare-metal images are never pruned. `-fno-gc-functions` keeps everything; `-fgc-report` says what was removed.

## What has been tested

Linux x86-64 and Windows x86-64 are tested on real systems. Every other target was verified in emulators only (macOS in a CPU emulator, flat images in `unicorn`, RISC-V and AArch64 in `tests/rv/rvemu.py`). Details: [Status and Limitations](Status-and-Limitations).
