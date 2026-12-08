## Self-hosting

| Generation | Compiler | Input | Output |
|---|---|---|---|
| seed | `bin/kcs` (or one rebuilt by `contrib/stage0/rebuild-seed.sh`) | `src/main.kc` | `build/kcc2` |
| 2 | `build/kcc2` | `src/main.kc` | `build/kcc3` |

`kcc2` and `kcc3` must be **byte-identical**. `bootstrap.sh` checks that and only then installs `bin/kcs`:

```console
$ sh bootstrap.sh
gen 1: kcs -> kcc2
gen 2: kcc2 -> kcc3
fixed point reached: kcc2 == kcc3 (939552 bytes, sha256 662a5aa86d4ca2da)
installed bin/kcs
```

The whole thing takes well under a second. On Windows, `bootstrap.bat` does the same. Set `KCS_SEED` to bootstrap from a different seed compiler.

**Trust.** The shipped seed itself can be rebuilt: `contrib/stage0/rebuild-seed.sh` starts from the KingCobra interpreter-hosted compiler, compiles an older KCS snapshot (`contrib/stage0/src`), which compiles the current sources until a fixed point is reached. The result is byte-identical to the shipped `bin/kcs`.

## Pipeline

There is no assembler or linker stage because **KCS is the assembler and the linker**. Each back end appends encoded instructions to a module model (`obj.kc`), and a container writer lays out headers, sections, relocations and imports.

source -> lexer/preprocessor -> parser -> checker -> stock generator **or** `-O1` optimizer -> encoders (x86-64, AArch64, RISC-V) -> container writers (ELF, PE, Mach-O, flat)

## Source map

| Area | Files | What it does |
|---|---|---|
| front end | `lex.kc` `parse.kc` `types.kc` | tokens, preprocessor, AST, constant folding, generics, namespaces |
| checker and stock generator | `gen.kc` | type checking, warnings, hints, one-pass code generation |
| `-O1` optimizer | `o1.kc` `o1ir.kc` `o1lw.kc` `o1st.kc` `o1opt.kc` `o1ra.kc` `o1em.kc` | IR, optimizations, linear-scan allocation, x86-64 emission, vectorizer |
| encoders | `x64.kc` `a64.kc` `rv.kc` | x86-64 (integer, SSE2, AVX2, FMA), AArch64, RISC-V RV32/RV64 |
| containers | `elf.kc` `pe.kc` `macho.kc` `obj.kc` | ELF, PE, Mach-O |
| runtime | `rt.kc` `fp.kc` `builtins.kc` | syscalls, heap, exact decimal-to-double, `printf`, math library, `qsort` |
| tooling | `cli.kc` `main.kc` `pkg.kc` `dep.kc` `depcmd.kc` `diag.kc` | project file, build cache, packages, lock file, diagnostics |
| networking | `net.kc` `http.kc` `tls/` | DNS over UDP, HTTP/1.1, KTLS: TLS 1.3 with X25519, ChaCha20-Poly1305, AES-GCM, X.509 chains |

`src/builtins_src.kc` is generated from `src/builtins.kc`: run `make embed` after editing `builtins.kc`.

## Repository layout

```text
bin/        kcs, kcs.exe, kcs.macos (built by this very source)
src/        the compiler
lib/        MCU helper libraries: rv, mcu, hal, i2c, spi, uart, can, usb
examples/   hello_linux, hello_win, blink_rv32, tutorial/
tests/      test programs, golden outputs, emulators; run.sh drives the suite
bench/      benchmarks
contrib/    stage0 seed rebuild, shell completions, generators
man/        kcs.1
```
