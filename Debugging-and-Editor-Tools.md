# Debugging and Editor Tools

Full text: [TOOLS.md](https://github.com/DivyanshuSinha136/KCS/blob/main/TOOLS.md). The formatter, linter and DWARF output were run on Linux with kcs 2.10.2; the language server was exercised with a scripted client, not inside a real editor.

## `-g`: DWARF 4 debug information

```sh
kcs -g -O0 prog.kc -o prog
gdb ./prog
(gdb) break prog.kc:12
(gdb) run
(gdb) print point          # structs print field by field
(gdb) bt
(gdb) info locals
```

`-g` adds a symbol table and DWARF 4 to a static x86-64 Linux executable: a line table, functions with parameters, locals with lexical blocks, globals, and struct, array and pointer types. `kcs run` and `kcs build` use `-g` in the default `debug` profile. It works best with `-O0`; `-O1` keeps function entries and first lines only. Not covered: PE and Mach-O output, and the RISC-V and AArch64 targets. The symbol table also makes `objdump -d` readable.

## `--check`: run-time traps

| Flag | Traps on |
|---|---|
| `--check-overflow` | `+ - *` and negation on signed integers (not `u64`) |
| `--check-bounds` | indexing a fixed-size array (a constant out-of-range index is a compile error; pointer indexing is not checked) |
| `--check-div` | division and remainder by zero |
| `--check` | all three |

A trap prints the file and line, for example `app.kc:10: array index out of bounds (length 4) (program built with --check)`, and exits with status **101**. Constant folding of arithmetic is switched off so every operation is really checked. `--check` works on the x86-64 targets only. In code, `checked_add`, `checked_sub`, `checked_mul` and `wrapping_add`, `wrapping_sub`, `wrapping_mul` give you the arithmetic you ask for explicitly.

## `kcs fmt`

```sh
kcs fmt [files or directories] [--check] [--stdout]
```

Formats in place: 4-space indentation by nesting depth, continuation lines by parenthesis depth, trailing whitespace removed, runs of blank lines collapsed; strings and comments are respected. It is idempotent and only whitespace changes. `--check` writes nothing and exits 1 if a file would change (for CI); `--stdout` prints the result.

## `kcs lint`

```sh
kcs lint [files or directories] [--max-line=N]
```

| Rule | Finding |
|---|---|
| L001 | trailing whitespace |
| L002 | tab indentation |
| L003 | line longer than `N` (default 120) |
| L004 | comparison with `true` or `false` |
| L005 | `TODO` without an owner (`TODO(name)` passes) |
| L006 | function name not `snake_case` |
| L007 | type name not capitalised |

Each finding is `file:line: Lxxx message`; the exit status is 1 when there are findings. These are style rules; `-Wall` and `-Wextra` (unused variables, functions and parameters, shadowing) are compiler warnings.

## `kcs lsp`

A language server on stdin and stdout (JSON-RPC, full-document sync). **Linux and macOS only**; the Windows build prints a notice.

| Feature | How |
|---|---|
| diagnostics | the compiler's `-fsyntax-only` on a copy of the buffer next to the file, so imports resolve |
| completion | keywords, built-ins, declarations of the file and its imports |
| go to definition, hover, symbols | functions, types, constants, variables; imported files included |
| formatting | the `kcs fmt` formatter |

Point your editor's generic LSP client at the command `kcs lsp`. Setup notes for several editors are in `docs/editors.md` of the KCC source package.

## `kcs doc`

`kcs doc src/*.kc -o API.md` writes Markdown API documentation from `///` comments before declarations (`//!` describes the file). `--html` makes a self-contained page; `--private` includes `static` items.

## Ask the compiler

| Option | Shows |
|---|---|
| `-ftime-report` | how long lexing and parsing, checking and code generation, and writing the file took |
| `-fo1-report` | what `-O1` did to each function |
| `-fgc-report` | which unreachable functions were removed |
| `-E` | the preprocessed token stream |
| `-fsyntax-only` | parse and type-check, write nothing |
| `-v` | target, inputs and output |
| `-fdiagnostics-format=json` | one JSON object per diagnostic |
| `kcs explain CODE` | the meaning of an error code, with an example and a fix |

Dependencies accept semver ranges (`^1.2`, `~1.4`, `>=1.0, <2`, `1.x`, `*`); see [Projects and kcs.toml](Projects-and-kcs-toml).
