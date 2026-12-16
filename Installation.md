# Installation

kcs ships as a single native x86-64 executable. There is nothing else to install to *use* it.

## Download a release

Get the files from the [v2.10.2 release](https://github.com/DivyanshuSinha136/KCS/releases/tag/v2.10.2):

| File | Platform | Size (bytes) |
|------|----------|---:|
| `kcs` | Linux x86-64 | 1,460,576 |
| `kcs.exe` | Windows x86-64 | 1,666,048 |
| `kcs.macos` | macOS x86-64 (Apple Silicon through Rosetta 2) - see [Status and Limitations](Status-and-Limitations) | 1,466,376 |

SHA-256 of each file (also in `SHA256SUMS` on the release page; check with `sha256sum`, `shasum -a 256` or `certutil -hashfile <file> SHA256`):

```text
18af272983bc970e1177f1b51368a333eed83e0118718f6457cb98953c245a92  kcs
aeb57f38b30c7d2bef8591567eae100fefc9805fc7859e48f0e6431ec245eac9  kcs.exe
4d8826904f5b7bff645386d368011bd57b32102c8f19e6478c7e3394b8e9cc08  kcs.macos
```

**Linux**

```sh
chmod +x kcs
sudo mv kcs /usr/local/bin/kcs
kcs version
```

**Windows**: put `kcs.exe` in a folder on your `PATH` and run `kcs version`. This build has been run on real Windows, including `kcs install` over HTTPS.

**macOS**: `chmod +x kcs.macos`, then you may need `xattr -d com.apple.quarantine kcs.macos` and `codesign -s - kcs.macos`. This build has not been run on a real Mac yet; if you have one, run `sh tests/macos_smoke.sh` and report what fails.

## From a clone of the repository

```sh
git clone https://github.com/DivyanshuSinha136/KCS
cd KCS
bin/kcs prog.kc -o prog      # use the shipped compiler directly
sh bootstrap.sh              # rebuild kcs with itself and check the fixed point
sudo make install            # kcs, man page, shell completions, standard library
```

`make install` puts `kcs` under `/usr/local` (change with `PREFIX=`), the man page, bash, zsh and fish completions, and the libraries from `lib/` (under `share/kcs/lib`).

On Windows, `bootstrap.bat` does the same rebuild with no other tools.

## Check the install

```console
$ kcs version
kcs (KingCobra Compiler Suite) 2.10.2
Written in KingCobra and compiled by itself (no libc, no assembler, no linker).
Copyright (c) Divyanshu Sinha. MIT License.
Host target: x86_64-linux-gnu
$ kcs doctor     # environment check: binary, cache, CPU features, optional tools
$ kcs targets    # the nine targets
$ kcs cpu        # what this CPU reports through CPUID (is -mavx2 safe here?)
```

## Not trusting the shipped binary?

`sh bootstrap.sh` proves the compiler agrees with itself (`kcc2` and `kcc3` must be byte-identical, and on a fresh checkout the result equals the shipped `bin/kcs`). To rebuild the seed itself, run `sh contrib/stage0/rebuild-seed.sh`: it starts from the KingCobra interpreter-hosted compiler and checks that the result is byte-identical. See [Architecture and Self-Hosting](Architecture-and-Self-Hosting).

## Using kcs in CI

See [GitHub Action and CI](GitHub-Action-and-CI).