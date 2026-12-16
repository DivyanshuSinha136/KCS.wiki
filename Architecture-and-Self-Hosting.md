# Architecture and Self-Hosting

## Self-hosting

| Generation | Compiler | Input | Output |
|---|---|---|---|
| seed | `bin/kcs` (or one rebuilt by `contrib/stage0/rebuild-seed.sh`) | `src/main.kc` | `build/kcc2` |
| 2 | `build/kcc2` | `src/main.kc` | `build/kcc3` |

`kcc2` and `kcc3` must be **byte-identical**. `bootstrap.sh` checks that and only then installs `bin/kcs`:

```console
$ time sh bootstrap.sh
gen 1: kcs -> kcc2
gen 2: kcc2 -> kcc3
fixed point reached: kcc2 == kcc3 (1460576 bytes, sha256 18af272983bc970e)
installed bin/kcs

real    0m0.664s
```

Both generations, about 27,800 lines of KingCobra each, take well under a second on a modern machine (0.66 s in the run above). The result is **byte-identical to the shipped `bin/kcs`**, whose SHA-256 begins `18af2729`. Output carries no timestamps or paths, so builds are reproducible. On Windows, `bootstrap.bat` does the same. Set `KCS_SEED` to bootstrap from a different seed compiler.

**Trust.** A fixed point proves the compiler agrees with itself, not that the seed was honest. The shipped seed itself can be rebuilt: `contrib/stage0/rebuild-seed.sh` starts from the KingCobra interpreter-hosted compiler, compiles an older KCS snapshot (`contrib/stage0/src`), which compiles the current sources until a fixed point is reached. The result is byte-identical to the shipped `bin/kcs`.

## Pipeline

There is no assembler or linker stage because **KCS is the assembler and the linker**. Each back end appends encoded instructions to a module model (`obj.kc`), and a container writer lays out headers, sections, relocations and imports.

source -> preprocessor and lexer -> parser -> checker + stock generator **or** `-O1` optimizer -> encoders (x86-64, AArch64, RISC-V) -> container writers (ELF, PE, Mach-O, flat)

The driver (`main.kc`) works in this order: parse the command line and define the predefined macros (`__LINUX__`, `__RISCV__`, ...), parse every input file (following imports), look up the build cache, load the embedded runtime the program needs, register all declarations, emit the entry stub, generate code for every function, and hand the module to the writer. You can stop early with `-E` (after the preprocessor) or `-fsyntax-only`, and `-ftime-report` shows where the time went.

Three decisions explain most of the design:

1. **One pass per function.** The default generator (`gen.kc`) type-checks each expression *while* it emits the machine code for it. Every expression leaves its result in `rax`, and struct values are reached through their address.
2. **One generator for every CPU.** `gen.kc` targets an accumulator machine with x86-style register names. `x64.kc` encodes those operations as x86-64; `rv.kc` and `a64.kc` implement the same primitives on RISC-V and AArch64, mapping the names onto real registers. `native.kc` is **generated** by `contrib/gen-native.py` and dispatches each primitive to the right encoder. A language feature written once works on all three families.
3. **Everything is embedded.** The built-in runtime, the async runtime (`lib/async.kc`), `Result` and `Chan`, and the whole KTLS library are compiled into `kcs` as text and added to your program only when it uses them. Unreachable functions are then dropped (`-fgc-functions`), which is why a hello world is 4 KB.

The `-O1` optimizer is a separate path: per function it lowers the AST to a virtual-register IR, optimizes it, allocates registers by linear scan and emits x86-64. Functions outside its subset keep the stock code.

## Source map (2.10.2)

| Area | Files | Lines | What it does |
|---|---|---:|---|
| front end | `lex.kc` `parse.kc` `types.kc` | 4,203 | tokens, preprocessor, AST, constant folding, generics, namespaces, UTF-8 and UTF-16 source |
| checker and stock generator | `gen.kc` | 3,870 | type checking, warnings, hints, one-pass code generation, `match`, interfaces, `const fn` |
| `-O1` optimizer | `o1.kc` `o1ir.kc` `o1lw.kc` `o1st.kc` `o1opt.kc` `o1ra.kc` `o1em.kc` | 5,494 | IR, optimizations, linear-scan allocation, x86-64 emission, vectorizer |
| encoders | `x64.kc` `a64.kc` `rv.kc` `native.kc` | 1,912 | x86-64 (integer, SSE2, AVX2, FMA, hardware intrinsics), AArch64, RISC-V RV32/RV64 |
| containers | `elf.kc` `pe.kc` `macho.kc` `obj.kc` | 1,347 | ELF (exe, `.o`, `.so`, flat), PE (exe, dll), Mach-O (exe, dylib) |
| runtime | `rt.kc` `fp.kc` `builtins.kc` | 3,473 | syscalls, heap, exact decimal-to-double, `printf`, math library, `qsort` |
| debug and diagnostics | `dwarf.kc` `diag.kc` | 761 | DWARF 4; error codes, hints, `kcs explain` |
| tooling | `cli.kc` `main.kc` `pkg.kc` `dep.kc` `depcmd.kc` | 4,564 | driver, project file, build cache, packages, lock file |
| editor tools | `fmt.kc` `doc.kc` `lsp.kc` | 828 | formatter and linter, API reference, language server |
| networking | `net.kc` `http.kc` `proc.kc` `sha.kc` | 1,246 | DNS over UDP, HTTP/1.1, processes without a shell, SHA-256 |
| KTLS | `tls/` (22 files) | 5,006 | TLS 1.3 with X25519MLKEM768, X25519, P-256, P-384, ChaCha20-Poly1305, AES-GCM, X.509 chains |
| embedded text | `builtins_src.kc` `async_src.kc` `embed_src.kc` | 59 | generated by `contrib/embed-builtins.sh`: the runtime and libraries as strings |

The compiler is **27,757 lines** in `src/`, plus 5,006 for KTLS and about 4,300 in `lib/`. `src/builtins_src.kc` is generated from `src/builtins.kc`: run `make embed` after editing `builtins.kc`.

## Output formats

| Writer | Produces |
|---|---|
| `elf.kc` | static executable, relocatable object (`.o`), shared library, flat binary |
| `pe.kc` | PE32+ `.exe` and `.dll` with import tables, export tables and base relocations |
| `macho.kc` | static executable (raw BSD system calls, no `dyld`), PIE executable (`libSystem`), or `.dylib` |

A Linux hello world is a static ELF with no interpreter, no dynamic section and two `LOAD` segments: the compiler wrote the program headers itself and placed `_start` at the entry point. Programs with `extern fn` imports become dynamically linked instead.

## Repository layout

```text
bin/        kcs, kcs.exe, kcs.macos (built by this very source)
src/        the compiler (src/tls/ is KTLS)
lib/        async, chan, result (embedded in the compiler); x86, hw; MCU libraries: rv, mcu, hal, i2c, spi, uart, can, usb
examples/   hello_linux, hello_win, blink_rv32, kernel_x86, tutorial/ (20 programs + check.sh)
tests/      test programs, golden outputs, emulators; run.sh drives the suite
bench/      benchmarks
contrib/    stage0 seed rebuild, shell completions, generators, check-docs.py
docs/       REFERENCE.md (the full reference) and assets/; the numbered chapters, CHANGELOG and editors.md ship in the KCC source package
man/        kcs.1
```
