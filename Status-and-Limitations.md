# Status and Limitations

## What has been tested where

| Area | Status |
|---|---|
| Linux x86-64 | built, run and regression-tested natively, including the self-hosting fixed point and the regression suite (`sh tests/run.sh`) |
| Windows x86-64 | the Windows build (`kcs.exe`) has been run on a real Windows machine, including async and networking and installing a package over HTTPS (see the next row) |
| HTTPS client (KTLS 2.0.0) | `kcs install https://github.com/DivyanshuSinha136/TarboCharger@1.0.0` runs successfully with kcs 2.10.2 on Windows 10 (build 19045). The library's own 143-check test passes under both code generators and it interoperates with OpenSSL 3.0 and 3.5 |
| macOS (Mach-O) | **emulator only**: a CPU emulator on top of a model of macOS's documented ABI. Never loaded by `dyld`, no code signature, **never run on real macOS** |
| flat x86-64 images | verified in `unicorn` |
| RISC-V, AArch64 | verified in emulators written for this project (`tests/rv/rvemu.py`). **Try the AArch64 back end on real hardware or QEMU before relying on it** |
| privileged x86-64 instructions, interrupt handlers | run **only inside a CPU emulator**; user-mode intrinsics (`cpuid`, `rdtsc`, bit operations, atomics) run natively |
| language server (`kcs lsp`) | exercised with a scripted client, not inside a real editor |

The regression suite on Linux runs about 310 checks natively (`all passed`), plus emulator-based ones when `unicorn` and `lief` are installed. The 20 tutorial programs and the code blocks in the documents are checked by `sh examples/tutorial/check.sh`.

## Limitations

- `-O1` is x86-64 only. `-O2`, `-O3` and `-Os` are aliases for the stock generator.
- `--check` run-time traps work on the x86-64 targets only. `-g` (DWARF 4) is for static x86-64 Linux executables.
- **Async and networking** are for x86-64 executables (Linux, Windows, macOS): no async on RISC-V or AArch64, no Windows IOCP. UDP, IPv6 sockets, the worker-thread pool and async file I/O are Linux and macOS only, and the IPv6 sockets were compiled but never run (the test machine's kernel had no IPv6). On macOS timers use a wall clock that is clamped never to run backwards. There is no TLS server through `connect`.
- **TLS:** no 0-RTT, no certificate revocation checking. AES uses a table S-box (prefer ChaCha20-Poly1305), and constant-time behaviour of the compiled code has not been measured. The library is not thread-safe.
- **Compile time:** `const fn` evaluates integers only; macros are textual.
- **Patterns:** strings are not matchable; a `match` used as a value needs a `_` arm for integers and for `Result`.
- Not provided: `-S` (assembly output), linking of `.o`/`.a` inputs, DWARF for non-x86 targets and for PE/Mach-O output, 128-bit integers and `long double`, ARM Cortex-M (Thumb-2), AVR and Xtensa targets, proxies and IPv6 in the built-in HTTPS client.
- Language subset: kcs compiles the native core of KingCobra. The interpreter-hosted compiler still has the `std.*` modules, dynamic arrays and maps, and closures that share variables by reference.
- kcs itself is an x86-64 executable; ARM runners and ARM-native hosts are not supported (macOS on Apple Silicon works through Rosetta 2, unverified).
- `kcs watch` is Linux only; `kcs lsp` is Linux and macOS only.
- `kcs.toml`: `test.filter` is accepted but not read; select tests by name with `kcs test <word>`.
- The benchmark numbers are from kcs 2.6.0 and were not re-measured: see [Optimizer and Benchmarks](Optimizer-and-Benchmarks).

## macOS specifics

- A downloaded binary carries the quarantine flag: `xattr -d com.apple.quarantine kcs.macos`.
- Recent macOS versions may want an ad-hoc signature: `codesign -s - kcs.macos`.
- `kcs.macos` is a static executable without dyld, which is outside what Apple documents (Apple advises linking libSystem). There is no arm64-native macOS target yet.
- DNS reads `/etc/hosts` and `/etc/resolv.conf` only (no mDNSResponder, no per-interface or VPN resolvers): use an IP address, or `KCS_USE_CURL=1` for downloads.
- `watch` has no parent-death signal on macOS.

Source of truth: the "Status and honest limitations" section of the [README](https://github.com/DivyanshuSinha136/KCS/blob/main/README.md).
