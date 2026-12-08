## What has been tested where

| Area | Status |
|---|---|
| Linux x86-64 | built, run and regression-tested natively, including the self-hosting fixed point |
| Windows x86-64 | the Windows build has been run on a real Windows machine |
| HTTPS client (KTLS) | works against the real internet; e.g. `kcs install https://github.com/DivyanshuSinha136/TarboCharger@1.0.0` |
| macOS (Mach-O) | **emulator only**: a CPU emulator on top of a model of macOS's documented ABI. Never loaded by `dyld`, no code signature, **never run on real macOS** |
| flat x86-64 images | verified in `unicorn` |
| RISC-V, AArch64 | verified in emulators written for this project (`tests/rv/rvemu.py`). **Try the AArch64 back end on real hardware or QEMU before relying on it** |

## Limitations

- `-O1` is x86-64 only. `-O2`, `-O3` and `-Os` are aliases for the stock generator.
- Not provided: `-S` (assembly output), linking of `.o`/`.a` inputs, DWARF line information, 128-bit integers and `long double`, ARM Cortex-M (Thumb-2), AVR and Xtensa targets, proxies and IPv6 in the built-in HTTPS client.
- Language subset: kcs compiles the native core of KingCobra. The interpreter-hosted compiler still has the `std.*` modules, dynamic arrays and maps, and closures that share variables by reference.
- kcs itself is an x86-64 executable; ARM runners and ARM-native hosts are not supported (macOS on Apple Silicon works through Rosetta 2, unverified).
- `kcs watch` is Linux only.
- `kcs.toml`: `test.filter` is accepted but not read in 2.6.0; select tests by name with `kcs test <word>`.

## macOS specifics

- A downloaded binary carries the quarantine flag: `xattr -d com.apple.quarantine kcs.macos`.
- Recent macOS versions may want an ad-hoc signature: `codesign -s - kcs.macos`.
- kcs.macos is a static executable without dyld, which is outside what Apple documents (Apple advises linking libSystem). There is no arm64-native macOS target yet.
- DNS reads `/etc/resolv.conf` only (no mDNSResponder, no per-interface or VPN resolvers): use an IP address, or `KCS_USE_CURL=1`.
- `watch` has no parent-death signal on macOS.

Source of truth: the "Status and honest limitations" section of the [README](https://github.com/DivyanshuSinha136/KCS/blob/main/README.md).
