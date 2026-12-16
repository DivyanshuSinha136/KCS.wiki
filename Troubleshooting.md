# Troubleshooting

Start with `kcs doctor`. Error codes: `kcs explain KC0201`.

## Command line and build

| Symptom | Cause and fix |
|---|---|
| `cannot read file [KC0604]` for a word you meant as a command | a mistyped command is treated as a file name; check `kcs help` |
| `.: there is no kcs.toml here` | a project command ran outside a project; `kcs init` or `cd` into one |
| `unrecognized command-line option ... did you mean ...` | options are matched exactly; use the suggestion |
| `-O1` fails or is ignored on a non-x86 target | the optimizer is x86-64 only |
| `--check` on RISC-V or AArch64 gives a clear error | run-time traps are x86-64 only |
| a program built with `-mavx2` / `-march=native` crashes elsewhere | it needs a CPU with those instructions (`kcs cpu`) |
| `no tests found in tests/` | a test is a `.kc` file with `fn main() -> int` in `tests/` (or `[test] dir`) |
| stale output you cannot explain | `kcs clean`, or `--no-cache` |
| `kcs watch` does nothing useful on Windows | `watch` is Linux only |
| `kcs lsp` only prints a notice on Windows | the language server is Linux and macOS only |
| `util: no such file (looked next to the importing file ...)` | add the folder to `build.include`, or write the extension: `import "util.kc";` |
| `import "tls/ktls.kc"` is not found | add the compiler's `src/` directory with `-I` |
| `KC9901` | internal compiler error: report it as a bug |

## Language errors you are likely to meet

| Message | Cause and fix |
|---|---|
| `this match does not cover Light.Yellow; add the missing arms or a `_` arm [KC0503]` | an enum `match` used as a value must name every member; add the arm (or `_`). As a statement it is only a warning (`-Wmatch`) |
| `this match on a Result does not cover Err(..) [KC0503]` | cover both `Ok` and `Err`, or add `_` |
| `a match used as a value needs a `_` arm (or a name that matches everything) [KC0503]` | integers and `Result` matched as a value need a final `_ => ...`; or write the `match` as a statement with `return` in each arm |
| `print: a struct value must be a variable (assign it to one first) [KC0702]` | `println(Point.origin())` is not allowed: `let o = Point.origin(); println(o);` |
| `syscall is a Linux intrinsic; it does not exist on Windows [KC0606]` | a target-specific intrinsic on the wrong target; guard it with `#ifdef __LINUX__` |
| `impl Shape for Square is missing the method 'grow'` | an `impl ... for` must provide every method of the interface |
| `the type Blob does not implement the interface Shape` | write `impl Shape for Blob { ... }` |
| `static assertion failed: ...` | a `static_assert` condition is false; the message is the one you wrote |
| `error: <your message>` from `#error` | a preprocessor condition you guarded was not met, for example a missing `-DTARGET=1` |
| `asm: a byte must be 0..255` | on x86-64 each value in `asm { }` is one byte; 32-bit words are for RISC-V and AArch64 |
| `asm bytes must be constants` | an `asm` block cannot name variables; pass values as arguments (`rdi`, `rsi`, ...) |
| `asm: unknown x86-64 instruction 'mov' ...` | `asm("...")` takes only instructions without operands; spell the rest as bytes |
| `async/await and the socket keywords need an x86-64 executable for Linux, Windows or macOS` | async is not available on RISC-V, AArch64 or flat targets |
| a program exits with status `101` | it was built with `--check` and trapped: the message above the exit names the file and line (overflow, bounds, division by zero) |

## Networking and TLS

| Symptom | Cause and fix |
|---|---|
| `connect` returns `-111` | connection refused: nothing listens on that port |
| `udp_recvfrom_to` returns `-110` | the timeout expired |
| `connect tls` returns `-71` | handshake failed; print `tls_verify_error()` for the reason (wrong host name, expired or untrusted certificate) |
| `connect tls` returns `-5` | no trusted roots found: install the system CA bundle or set `KCS_CA_FILE` |
| `connect tls` returns `-38` | more than 64 TLS connections at once |
| UDP calls return `-38` | UDP does not exist in the Windows build |
| `connect` to a name fails in a sandbox or container | the resolver reads `/etc/hosts` and `/etc/resolv.conf`; check them, or use an IP address |
| an async program freezes | a task never awaits: add `await yield;` to long loops, or move CPU work to `pool_run` |
| `free of a pointer that alloc did not return` after importing `ktls.kc` | fixed in 2.10.2: the library's private allocator is `kzalloc`; update to 2.10.2 |

## kcs.toml

| Message | Fix |
|---|---|
| `unknown key 'package.verion' ... did you mean ...` | a typo; the key is ignored until fixed |
| `unterminated '{' in the project file` | an inline table must be on one line; use `[dependencies.name]` |
| `the project file names no entry point and src/main.kc does not exist` | set `entry` or `sources`, or create `src/main.kc` |
| `build.out-dir must be a relative path inside the project` | no absolute path and no `..` |
| `the flat target needs the entry function (default kmain)` | `kind = "flat"` needs a `kmain` function |
| `test.filter` seems to do nothing | it is accepted but not read; use `kcs test <word>` |

## Packages and publishing

| Message | Fix |
|---|---|
| `no registry: set KCS_REGISTRY or [registry] url` | `search` and `add NAME` need a registry |
| `[package] license is missing` | add `license = "MIT"` (or yours) |
| `... is a path dependency` | replace `{ path = ... }` by a git or registry dependency before publishing |
| `the git working tree has uncommitted changes` | commit first, so the tag matches what you publish |
| `the tag v1.2.0 exists but does not point at the current commit` | bump `version`; a released version never changes |
| `cannot push the tag ... 'origin' does not appear to be a git repository` | `git remote add origin <url>`, then `kcs publish --push` |
| hash mismatch against `kcs.lock` | package content changed since it was locked; investigate, then `kcs update <n>` if you trust it |
| a range such as `^1.2` resolves to an older version than expected | `kcs.lock` pins the choice; run `kcs update <n>` to re-resolve. Yanked versions are skipped |
| `kcs publish` exits 1 with `no registry` | expected for git-only packages; the tag was created and the checks passed |

## GitHub Actions

| Symptom | Fix |
|---|---|
| `fatal: mismatched algorithms: client sha1; server sha256` | the repository uses SHA-256 objects: set `GIT_DEFAULT_HASH: sha256` on the checkout step |
| `couldn't find remote ref <64 hex digits>` | same cause: that is a SHA-256 commit id |
| `kcs`: `Exec format error` on a Windows runner | the Linux binary was found first on `PATH`; use the current action, which installs only `kcs.exe` |
| the suite fails the `flat binary` check | `xxd` is missing; `sudo apt-get install -y xxd` |
| `a release with the same tag name already exists` | the release was created by hand; use a workflow that uploads to an existing release |
