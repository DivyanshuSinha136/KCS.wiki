# Command Line

`kcs` can be called in two styles. Full reference: [CLI.md](https://github.com/DivyanshuSinha136/KCS/blob/main/CLI.md) or `kcs help [topic]`.

| Style | Looks like | Use it for |
|---|---|---|
| **Project commands** | `kcs <command> [options]` | day-to-day work: reads `kcs.toml`, keeps profiles and caches, prints progress |
| **Classic** | `kcs [options] file.kc ...` | a GCC-style one-liner: compile files, write one output |

If the first word is not a command name, kcs treats it as a source file, so a mistyped command shows up as `cannot read file [KC0604]`. In classic mode the output is `a.out` (`a.exe` for Windows targets) unless you pass `-o`.

## Project commands

```text
kcs init | new <dir>            create a project here / in a new directory
kcs build [--release]           build the project (kcs.toml) or the given files into build/<profile>/<n>
kcs run [prog.kc] [-- args]     build and run (results are cached, so repeat runs are instant)
kcs check                       parse and type-check with -Wall, write nothing
kcs test                        compile and run every tests/*.kc that has fn main
kcs watch [command]             rebuild when a source file changes (Linux only)
kcs clean                       remove build output
```

A test passes when its `main` returns `0`. Options common to `build`, `run`, `check`, `test` and `watch`:

| Option | Meaning |
|---|---|
| `--release` | the optimized profile (`-O1`, no symbols); the default profile is `debug` (`-O0 -g`) |
| `-q`, `--quiet` | no progress lines |
| `--no-cache` | always compile (the cache keys on sources, imports, options and the compiler) |
| `-ftime-report` | show how long each phase took |

Any classic option works too (`-O1`, `-Wall`, `--target=windows`, `-I dir`, `-D NAME`, ...).

## Package commands

| Command | What it does |
|---|---|
| `kcs install [dir\|repo@ver\|name]` | install a package into the store so `import` finds it everywhere |
| `kcs uninstall name[@ver]`, `kcs use name@ver`, `kcs list`, `kcs paths` | manage installed versions; `paths` shows where `import` looks |
| `kcs add <repo@ver\|name[@ver]> [--dev]`, `add --path <dir>` | add a dependency to this project |
| `kcs remove <n>`, `kcs update [name]` | drop or re-resolve a dependency |
| `kcs fetch [--locked] [--offline]` | download what `kcs.lock` pins |
| `kcs vendor`, `kcs verify`, `kcs tree` | copy into `vendor/`; re-check hashes; print the dependency tree |
| `kcs patch <name\|repo> <dir>` | replace a dependency with a local directory |
| `kcs publish [--push] [--registry dir]` | check the package, tag `v<version>`, add it to a directory registry |
| `kcs search [term]`, `kcs yank name@ver [--undo]`, `kcs hash <file\|dir>` | search a registry; hide a version; print a checksum |
| `kcs get <url> [-o file]` | download with the built-in HTTPS client (TLS 1.3 from KTLS) |

Details: [Packages and Publishing](Packages-and-Publishing).

## Tools

| Command | What it does |
|---|---|
| `kcs fmt [paths] [--check] [--stdout]` | format source files (4-space indentation, no trailing whitespace) |
| `kcs lint [paths] [--max-line=N]` | style findings L001-L007; exits 1 when there are findings |
| `kcs lsp` | language server on stdin and stdout (Linux and macOS) |
| `kcs doc [paths] [--html] [--private] [-o file]` | API reference from `///` comments |
| `kcs doctor` | check the installation, terminal, CPU and surrounding tools |
| `kcs cpu` | what this CPU reports through CPUID, and whether `-mavx2` / `-march=native` will run |
| `kcs targets` | list the targets |
| `kcs explain [CODE]` | explain an error code; without a code, list them all |
| `kcs completions bash\|zsh\|fish` | print a shell completion script |
| `kcs help [topic]` | topics: build run check test watch project targets errors optimize warnings packages dependencies |
| `kcs version` | print the version |

See [Debugging and Editor Tools](Debugging-and-Editor-Tools).

## Classic options

| Option | Meaning |
|---|---|
| `-o <file>` | output file |
| `-c` | relocatable object (ELF `.o`, Linux target only) |
| `-shared` | shared library: `.so`, `.dll` or `.dylib` |
| `--target=<t>` | see [Targets](Targets) |
| `-E`, `-fsyntax-only` | preprocess only; parse and type-check only |
| `-D<n>[=v]`, `-U<n>`, `-I <dir>` | macros and import directories |
| `-M`, `-MM`, `-MD`, `-MMD`, `-MF`, `-MT`, `-MP` | Makefile dependency output |
| `-O0` | no optimization (debugging) |
| `-O1` | register-allocating optimizer (x86-64 only) |
| `-O2` `-O3` `-Os` | the single-pass generator (aliases) |
| `-mavx2`, `-mfma`, `-march=native` | with `-O1`: AVX2 / FMA3 code |
| `-fno-tree-vectorize`, `-fno-tensor-opt` | with `-O1`: no vector loops / no GEMM unroll-and-jam |
| `-fo1-report` | what `-O1` did to each function |
| `-fno-gc-functions`, `-fgc-report` | keep unreachable functions; report what was dropped |
| `-ftime-report` | where compile time went |
| `-g`, `-s` | DWARF 4 plus a symbol table / none |
| `--check`, `--check-overflow`, `--check-bounds`, `--check-div` | run-time traps for overflow, array bounds, division by zero (exit 101; x86-64 only) |
| `-Wall`, `-Wextra`, `-Wshadow`, `-Werror`, `-w` | warnings (`-Wmatch` is on by default) |
| `-fdiagnostics-color=auto\|always\|never`, `-fdiagnostics-format=json`, `-fno-diagnostics-hints` | diagnostic output |
| `-ffreestanding`, `-nostdlib`, `-fno-builtin` | never add the built-in runtime |
| `--base`, `--stack`, `--entry`, `--ram`, `--ram-size`, `--format=bin\|hex\|elf` | flat and RISC-V memory map and output format |
| `-l<n>`, `-L<dir>` | link a dependency library into a shared library |
| `--gui` | Windows: no console window |
| `@<file>` | read more options from a file, one per line |
| `-v`, `--version`, `-dumpversion`, `-dumpmachine` | verbose; version; bare version; host triple |

Options are matched exactly; a typo gets a suggestion:

```text
$ kcs build --releas
kcs: error: unrecognized command-line option '--releas'; did you mean '--release'? [KD0001]
```

## Diagnostics

Every error has a stable code and a fix hint:

```text
$ kcs explain KC0201
KC0201: undefined name
...
How to fix: declare it with let/var/const, import the file that defines it, or fix the spelling
```

| Range | Area |
|---|---|
| `KC01xx` | syntax |
| `KC02xx` | names |
| `KC03xx` | types |
| `KC04xx` | calls |
| `KC05xx` | control flow (`KC0503`: `match` / `switch` problems) |
| `KC06xx` | program and imports (`KC0605`: needs the built-in runtime, `KC0606`: a target-specific intrinsic) |
| `KC07xx` | built-ins (`KC0702`: an argument `print` cannot print) |
| `KC08xx` `KC09xx` | limits and globals |
| `KD00xx` | command line |

`KC9901` is an internal compiler error: report it as a bug. Use `-fdiagnostics-format=json` for one JSON object per diagnostic (editors). Exit status: `0` success; `1` compile errors, failed tests, or warnings under `-Werror`; `2` usage error; `101` a program built with `--check` trapped.

## Environment variables

| Variable | Effect |
|---|---|
| `KCS_FLAGS` | extra default options for every run |
| `NO_COLOR` | no coloured output |
| `TMPDIR`, `XDG_CACHE_HOME` | temporary files and the cache (`~/.cache/kcs`) |
| `KCS_PATH` | extra directories for `import` |
| `KCS_LIB` | the standard library directory |
| `KCS_HOME` | the package store (default `~/.kcs/packages`, Windows `%LOCALAPPDATA%\kcs\packages`) |
| `KCS_REGISTRY` | registry directory or URL |
| `KCS_CA_FILE`, `SSL_CERT_FILE` | trust this PEM file instead of the system roots (private registries, `connect tls`, `kcs get`) |
| `KCS_USE_CURL` | `1` = use `curl` for downloads (proxies) |
| `KCS_OFFLINE` | `1` = never touch the network |
| `KCS_LOCKED` | `1` = fail if `kcs.lock` would change |

## Where `import` looks

1. next to the importing file
2. `-I` directories and `[build] include`
3. `KCS_PATH`
4. installed packages (`~/.kcs/packages`)
5. the standard library (`lib/` next to the compiler, or `KCS_LIB`)

The async, `Result`, channel and TLS libraries need no search: they are embedded in the compiler.
