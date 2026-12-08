Start with `kcs doctor`. Error codes: `kcs explain KC0201`.

## Command line and build

| Symptom | Cause and fix |
|---|---|
| `cannot read file [KC0604]` for a word you meant as a command | a mistyped command is treated as a file name; check `kcs help` |
| `.: there is no kcs.toml here` | a project command ran outside a project; `kcs init` or `cd` into one |
| `unrecognized command-line option ... did you mean ...` | options are matched exactly; use the suggestion |
| `-O1` fails or is ignored on a non-x86 target | the optimizer is x86-64 only |
| a program built with `-mavx2` / `-march=native` crashes elsewhere | it needs a CPU with those instructions |
| `no tests found in tests/` | a test is a `.kc` file with `fn main() -> int` in `tests/` (or `[test] dir`) |
| stale output you cannot explain | `kcs clean`, or `--no-cache` |
| `kcs watch` does nothing useful on Windows | `watch` is Linux only |
| `util: no such file (looked next to the importing file ...)` | add the folder to `build.include`, or write the extension: `import "util.kc";` |
| `KC9901` | internal compiler error: report it as a bug |

## kcs.toml

| Message | Fix |
|---|---|
| `unknown key 'package.verion' ... did you mean ...` | a typo; the key is ignored until fixed |
| `unterminated '{' in the project file` | an inline table must be on one line; use `[dependencies.name]` |
| `the project file names no entry point and src/main.kc does not exist` | set `entry` or `sources`, or create `src/main.kc` |
| `build.out-dir must be a relative path inside the project` | no absolute path and no `..` |
| `the flat target needs the entry function (default kmain)` | `kind = "flat"` needs a `kmain` function |

## Packages and publishing

| Message | Fix |
|---|---|
| `no registry: set KCS_REGISTRY or [registry] url` | `search` and `add NAME` need a registry |
| `[package] license is missing` | add `license = "MIT"` (or yours) |
| `... is a path dependency` | replace `{ path = ... }` by a git or registry dependency before publishing |
| `the git working tree has uncommitted changes` | commit first, so the tag matches what you publish |
| `the tag v1.2.0 exists but does not point at the current commit` | bump `version`; a released version never changes |
| `cannot push the tag ... 'origin' does not appear to be a git repository` | `git remote add origin <url>`, then `kcs publish --push` |
| hash mismatch against `kcs.lock` | package content changed since it was locked; investigate, then `kcs update <name>` if you trust it |
| `kcs publish` exits 1 with `no registry` | expected for git-only packages; the tag was created and the checks passed |

## GitHub Actions

| Symptom | Fix |
|---|---|
| `fatal: mismatched algorithms: client sha1; server sha256` | the repository uses SHA-256 objects: set `GIT_DEFAULT_HASH: sha256` on the checkout step |
| `couldn't find remote ref <64 hex digits>` | same cause: that is a SHA-256 commit id |
| `kcs`: `Exec format error` on a Windows runner | the Linux binary was found first on `PATH`; use the current action, which installs only `kcs.exe` |
| the suite fails the `flat binary` check | `xxd` is missing; `sudo apt-get install -y xxd` |
| `a release with the same tag name already exists` | the release was created by hand; use a workflow that uploads to an existing release |
