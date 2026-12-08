## Build and test

```sh
git clone https://github.com/DivyanshuSinha136/KCS && cd KCS
sh bootstrap.sh                # kcs rebuilds itself; fails unless kcc2 == kcc3
sh tests/run.sh                # regression suite
```

`tests/run.sh` uses `bin/kcs`; set `KCS=path` to test another build. It needs `gcc`, `git`, `python3`, `openssl` and `xxd`. `pip install unicorn lief` enables the Mach-O, flat-binary and RISC-V/AArch64 emulator tests; without them the suite prints `skip` for those and still passes.

`make` targets:

| Target | What it does |
|---|---|
| `make bootstrap` | rebuild `bin/kcs` with itself and check the fixed point |
| `make test` | run the regression suite |
| `make embed` | regenerate `src/builtins_src.kc` after editing `src/builtins.kc` |
| `make macos` | rebuild `bin/kcs.macos` and `bin/kcs.exe` with the installed kcs |
| `make seed` | rebuild `bin/kcs` from the KingCobra repository (`KINGCOBRA_REPO=...`) |
| `make completions` | regenerate the shell completions from the compiler's option table |
| `make install` / `uninstall` | install or remove kcs under `PREFIX` (default `/usr/local`) |

## The binaries are committed

`bin/kcs`, `bin/kcs.exe` and `bin/kcs.macos` are built by this very source, and CI checks that they match what kcs produces. So after changing anything in `src/`:

```sh
sh bootstrap.sh                 # installs the new bin/kcs
make macos                      # rebuilds bin/kcs.macos and bin/kcs.exe
sh tests/run.sh
git add bin src
```

If you skip this, the "shipped binaries are what kcs produces" CI step fails.

## Release checklist

1. Bump `kcs_version` in `src/main.kc`; rebuild the binaries as above.
2. Tests pass (`sh tests/run.sh`).
3. Commit, then tag `v<version>` (the release workflow checks the tag matches `kcs version`).
4. Push the tag. The Release workflow attaches the binaries and `SHA256SUMS` to the GitHub release.

## Reporting bugs

- A `KC9901` error is an internal compiler error: please report it with the source that triggers it.
- macOS results are especially welcome: run `sh tests/macos_smoke.sh` on a Mac and report what fails.
- AArch64 and RISC-V output has only been verified in emulators; hardware reports are welcome.
