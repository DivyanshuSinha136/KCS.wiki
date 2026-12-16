# Projects and kcs.toml

A project is a directory with a `kcs.toml`. `kcs new <dir>` creates one; `kcs init` does the same inside an existing directory. Full key reference: [kcs.toml.md](https://github.com/DivyanshuSinha136/KCS/blob/main/kcs.toml.md), or `kcs help project`.

```toml
[package]
name = "hello"
version = "0.1.0"
entry = "src/main.kc"
kind = "exe"          # exe | shared | object | flat
# target = "linux"    # see `kcs targets`

[build]
warnings = ["all"]
# include = ["lib"]
# define = ["DEBUG=1"]

[profile.debug]
opt = 0
symbols = true

[profile.release]
opt = 1
symbols = false
```

## [package]

| Key | Meaning |
|---|---|
| `name` | output file and package name (`a-z`, `0-9`, `_`, `-`, at most 64 characters) |
| `version` | shown in progress lines; used by packages |
| `entry` | main source file (default `src/main.kc`, then `main.kc`) |
| `sources` | several files forming one program (instead of `entry`) |
| `kind` | `exe`, `shared`, `object` or `flat` |
| `target` | any `--target` value (default: the host) |
| `description`, `authors`, `license`, `repository` | metadata; `license` is required to publish |

## [build]

| Key | Becomes | Meaning |
|---|---|---|
| `include` | `-I` | directories searched by `import` |
| `define` | `-DNAME=value` | preprocessor macros |
| `libs` | `-lname` | shared libraries (shared-library targets only) |
| `warnings` | `-Wname` | warning groups: `"all"`, `"shadow"`, ... |
| `werror` | `-Werror` | warnings become errors |
| `opt` | `-On` | optimization level for both profiles |
| `flags` | as written | any other option, e.g. `["-mfma", "-fno-gc-functions"]` |
| `out-dir` | - | output and cache directory (relative, inside the project; default `build`) |

`build.opt` beats the profile defaults: the level is the first of `profile.<name>.opt`, then `build.opt`, then 0 (debug) or 1 (release).

## Profiles

Only `debug` (the default) and `release` (`--release`) exist. Each has its own output directory (`build/debug/`, `build/release/`) and cache.

| Key | Debug default | Release default |
|---|---|---|
| `opt` | 0 | 1 |
| `symbols` | true (DWARF 4 and a symbol table, see [Debugging and Editor Tools](Debugging-and-Editor-Tools)) | false |
| `define`, `flags` | - | - |

## [test]

```toml
[test]
dir = "tests"        # the default
```

`kcs test` builds and runs every `*.kc` in that directory. A test passes when its `main` returns `0`. Packages under `[dev-dependencies]` are available to tests only. `test.filter` is an accepted key (so it does not trigger the unknown-key warning) but kcs does not read it: select tests by name with `kcs test <word>`.

## Dependencies

| Form | Example |
|---|---|
| git | `hal = "github.com/you/kc-hal@1.2.0"` (tag `v1.2.0` or `1.2.0`; a branch or a 40-digit commit also works) |
| registry | `"1.0.0"` or `"i2c@1.0.0"` |
| path | `{ path = "../dev" }` (cannot be published) |
| table | `[dependencies.x]` with `git`, `path`, `package` or `version` |

If two requirements name the same repository, the highest version wins. `[patch]` replaces a dependency with a local directory; `[registry] url` sets the registry.

### Version requirements (semver ranges)

A version after `@` (git) or on its own (registry) can be a **range** instead of one exact number:

| Written | Means |
|---|---|
| `1.2.3` | exactly that version |
| `^1.2` | `>=1.2.0, <2.0.0` |
| `~1.4` | `>=1.4.0, <1.5.0` |
| `>=1.0, <2` | both conditions |
| `1.x` | any `1.y.z` |
| `*` | any version |

```toml
[dependencies]
i2c = "^1.0"                               # registry package, any 1.x from 1.0.0 up
hal = "github.com/you/kc-hal@~1.2"         # git: the highest 1.2.z tag
```

kcs picks the **highest non-yanked version** that satisfies every requirement of the package and **pins it in `kcs.lock`** with its commit and SHA-256. Later builds follow the lock, not the range, until you run `kcs update`.

## kcs.lock

Written the first time dependencies are resolved. **Commit it; never edit it.** Each line pins a package by commit and by a SHA-256 of its files (every file in sorted path order, leaving out `build`, `.git`, `.kcs-cache`, `vendor` and `tests`), so a moved tag or a tampered copy is refused, and a git checkout, a vendored copy and an installed copy of the same package hash the same.

| You want | Do |
|---|---|
| builds use exactly the lock | nothing; the build reads `kcs.lock` |
| fail if the lock would change (CI) | `KCS_LOCKED=1 kcs build` or `kcs fetch --locked` |
| never touch the network | `KCS_OFFLINE=1` |
| ship a source tree | `kcs vendor`, commit `vendor/` |
| change versions | edit `kcs.toml`, then `kcs update` |
| check files against the lock | `kcs verify` |
