# GitHub Action and CI

The repository is a **composite action** that installs `kcs` for the runner's platform and can prove, on that runner, that the compiler rebuilds itself.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest          # or windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: DivyanshuSinha136/KCS@v2.10.2
        with:
          verify-bootstrap: true    # kcs -> kcc2 -> kcc3 must be byte-identical (default)
      - run: kcs build --release
```

Use a tag that exists in the repository (for example `v2.10.2`).

| Runner | Behaviour |
|---|---|
| Linux x86-64 | uses `bin/kcs`; verification runs `sh bootstrap.sh` |
| Windows x86-64 | uses `bin/kcs.exe` only; verification runs `bootstrap.bat` |
| macOS, ARM runners | refused with a clear error |

| Input | Default | Meaning |
|---|---|---|
| `verify-bootstrap` | `true` | rebuild `kcs` with itself twice and fail unless the last two generations are identical; the verified build is the one installed |
| `add-to-path` | `true` | put `kcs` on `PATH` for the following steps |

Outputs: `kcs-path`, `kcs-version`, `kcs-sha256`, `bootstrap-verified`. The action works on a private copy, so it never modifies your checkout, and it writes the version and hash to the job summary.

## This repository's workflows

**`ci.yml`** (push to `main`, pull requests, manual run)
- Linux: bootstrap, check that the committed `kcs`, `kcs.exe` and `kcs.macos` are exactly what kcs produces, hello world, the full regression suite and the tutorial check (`examples/tutorial/check.sh`).
- Windows: `bootstrap.bat`, check that `kcs.exe` is the fixed point, compile and run a Windows program.
- The setup action itself on Ubuntu and Windows.

**`release.yml`** (a `v*` tag, or a manual run with a `tag` input)
- checks the tag matches the compiler version, re-checks reproducibility, runs the suite, then attaches the binaries and `SHA256SUMS` to the release (creating it if needed).

## Notes

- **SHA-256 repositories.** If your repository uses git's SHA-256 object format, set `GIT_DEFAULT_HASH: sha256` on the `actions/checkout` step; checkout initialises SHA-1 by default and fails with "mismatched algorithms: client sha1; server sha256".
- **Tests need `xxd`.** The regression suite uses it for one check; install it with `sudo apt-get install -y xxd`. `pip install unicorn lief` enables the emulator-based tests.
