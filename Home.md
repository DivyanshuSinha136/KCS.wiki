# KCS - the KingCobra Compiler Suite

**KCS** (`kcs`, source package *KCC*) is a native compiler toolchain for the **KingCobra** language, and it is **written in KingCobra**. The `kcs` binary compiles its own source code, byte for byte.

It is also **freestanding**: no libc, no C compiler, no assembler, no linker, no interpreter. It talks to the kernel through raw system calls, encodes machine code itself (x86-64, AArch64, RISC-V) and writes every output format itself (ELF, PE, Mach-O, flat binaries, Intel HEX). The whole toolchain is one static executable of about 940 KB.

```console
$ kcs examples/hello_linux.kc -o hello && ./hello
Hello from a freestanding Linux executable
```

Current version: **2.6.0** - [Release notes](https://github.com/DivyanshuSinha136/KCS/releases/tag/v2.6.0)

## Start here

| I want to... | Go to |
|---|---|
| install kcs | [Installation](Installation) |
| write and run my first program | [Quick Start](Quick-Start) |
| learn the language | [Language Overview](Language-Overview) |
| look up a command or option | [Command Line](Command-Line) |
| set up a project, dependencies, packages | [Projects and kcs.toml](Projects-and-kcs-toml), [Packages and Publishing](Packages-and-Publishing) |
| compile for Windows, macOS, RISC-V, ARM | [Targets](Targets) |
| make code faster | [Optimizer and Benchmarks](Optimizer-and-Benchmarks) |
| see how the compiler works | [Architecture and Self-Hosting](Architecture-and-Self-Hosting) |
| use kcs in GitHub Actions | [GitHub Action and CI](GitHub-Action-and-CI) |
| work on the compiler itself | [Contributing](Contributing) |
| know what is and is not tested | [Status and Limitations](Status-and-Limitations) |
| fix an error | [Troubleshooting](Troubleshooting) |

## Highlights

- **Self-hosting.** `kcs` builds `kcs`; generation 2 and 3 are byte-identical, checked by `bootstrap.sh` before it installs anything.
- **One file, no toolchain.** Copy one binary to a machine and compile.
- **Nine targets from one binary.** Linux, Windows, macOS, flat x86-64, RISC-V 32/64 and AArch64, hosted and bare metal. Cross-compiling is `--target=`.
- **An optimizing back end.** `-O1` uses a virtual-register IR, linear-scan register allocation and an SSE2/AVX2 vectorizer.
- **Batteries included.** A cargo-style CLI (`kcs new/build/run/test/watch`), `kcs.toml` projects, a package manager with a lock file and registry, and a built-in HTTPS client (TLS 1.3).
- **Readable diagnostics.** GCC-style errors with a caret, stable error codes (`kcs explain KC0201`), *did you mean...?* hints and JSON output for editors.

The authoritative documents live in the repository. This wiki is the map; each page links to the full text.

License: MIT, (c) Divyanshu Sinha.