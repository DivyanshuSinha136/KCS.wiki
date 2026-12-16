# KCS - the KingCobra Compiler Suite

**KCS** (`kcs`, source package *KCC*) is a native compiler toolchain for the **KingCobra** language, and it is **written in KingCobra**. The `kcs` binary compiles its own source code, byte for byte.

It is also **freestanding**: no libc, no C compiler, no assembler, no linker, no interpreter. It talks to the kernel through raw system calls, encodes machine code itself (x86-64, AArch64, RISC-V) and writes every output format itself (ELF, PE, Mach-O, flat binaries, Intel HEX). The whole toolchain - compiler, package manager, TLS 1.3 stack, async runtime and language server - is one static executable of **1,460,576 bytes** (about 1.4 MB; it was 939,552 bytes at 2.6).

```console
$ kcs examples/hello_linux.kc -o hello && ./hello
Hello from a freestanding Linux executable
```

Current version: **2.10.2** - [Release notes](https://github.com/DivyanshuSinha136/KCS/releases/tag/v2.10.2) - [What's new since 2.6](Whats-New)

## Start here

| I want to... | Go to |
|---|---|
| install kcs | [Installation](Installation) |
| write and run my first program | [Quick Start](Quick-Start) |
| see what changed since 2.6 | [What's New](Whats-New) |
| learn the language | [Language Overview](Language-Overview) |
| use `match`, `const fn`, the preprocessor | [Patterns and Compile Time](Patterns-and-Compile-Time) |
| write servers, clients, `async` code | [Async and Networking](Async-and-Networking) |
| use HTTPS or TLS from my program | [TLS and KTLS](TLS-and-KTLS) |
| write kernels, drivers, inline machine code | [Systems and Hardware](Systems-and-Hardware) |
| look up a command or option | [Command Line](Command-Line) |
| set up a project, dependencies, packages | [Projects and kcs.toml](Projects-and-kcs-toml), [Packages and Publishing](Packages-and-Publishing) |
| compile for Windows, macOS, RISC-V, ARM | [Targets](Targets) |
| make code faster | [Optimizer and Benchmarks](Optimizer-and-Benchmarks) |
| debug, format, lint, use an editor | [Debugging and Editor Tools](Debugging-and-Editor-Tools) |
| see how the compiler works | [Architecture and Self-Hosting](Architecture-and-Self-Hosting) |
| use kcs in GitHub Actions | [GitHub Action and CI](GitHub-Action-and-CI) |
| work on the compiler itself | [Contributing](Contributing) |
| know what is and is not tested | [Status and Limitations](Status-and-Limitations) |
| fix an error | [Troubleshooting](Troubleshooting) |

## Highlights

- **Self-hosting.** `kcs` builds `kcs`; generation 2 and 3 are byte-identical, checked by `bootstrap.sh` before it installs anything.
- **One file, no toolchain.** Copy one binary to a machine and compile.
- **Nine targets from one binary.** Linux, Windows, macOS, flat x86-64, RISC-V 32/64 and AArch64, hosted and bare metal. Cross-compiling is `--target=`.
- **A modern language core.** Interfaces and `dyn`, `Result<T, E>` with `?`, `match` with ranges, guards and exhaustiveness checks, `const fn`, generics, closures, f-strings.
- **Async and networking built in.** `async fn`, `await`, `listen`/`accept`/`connect`/`send`/`recv`, real DNS, UDP, IPv6 and a TLS 1.3 client, with no libraries to link.
- **Systems programming.** `volatile`, `asm`, x86-64 hardware intrinsics, interrupt handlers, `@align`/`@packed`, a textual preprocessor.
- **An optimizing back end.** `-O1` uses a virtual-register IR, linear-scan register allocation and an SSE2/AVX2 vectorizer.
- **Batteries included.** A cargo-style CLI (`kcs new/build/run/test/watch`), `kcs.toml` projects, a package manager with semver ranges, a lock file and a registry, `kcs fmt`, `kcs lint`, `kcs doc`, a language server (`kcs lsp`), DWARF 4 debug information, and a built-in HTTPS client (KTLS 2.0.0, with post-quantum hybrid key exchange).
- **Readable diagnostics.** GCC-style errors with a caret, stable error codes (`kcs explain KC0201`), *did you mean...?* hints and JSON output for editors.

The authoritative documents live in the repository. This wiki is the map; each page links to the full text.

License: MIT, (c) Divyanshu Sinha.