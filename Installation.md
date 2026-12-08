# Installation

kcs ships as a single native x86-64 executable. There is nothing else to install to *use* it.

## Download a release

Get the files from the [v2.6.0 release](https://github.com/DivyanshuSinha136/KCS/releases/tag/v2.6.0):

| File | Platform |
|------|----------|
| `kcs` | Linux x86-64 |
| `kcs.exe` | Windows x86-64 |
| `kcs.macos` | macOS x86-64 (Apple Silicon through Rosetta 2) - see [Status and Limitations](Status-and-Limitations) |

Compare the SHA-256 with the value in the release notes (`sha256sum kcs`).

**Linux**

```sh
chmod +x kcs
sudo mv kcs /usr/local/bin/kcs
kcs version
```

**Windows**: put `kcs.exe` in a folder on your `PATH` and run `kcs version`.

**macOS**: `chmod +x kcs.macos`, then you may need `xattr -d com.apple.quarantine kcs.macos` and `codesign -s - kcs.macos`. This build has not been run on a real Mac yet.

## From a clone of the repository

```sh
git clone https://github.com/DivyanshuSinha136/KCS
cd KCS
bin/kcs prog.kc -o prog      # use the shipped compiler directly
sh bootstrap.sh              # rebuild kcs with itself and check the fixed point
sudo make install            # kcs, man page, shell completions, standard library
```

`make install` puts `kcs` under `/usr/local` (change with `PREFIX=`), plus the man page, bash/zsh/fish completions and the MCU libraries from `lib/`.

On Windows, `bootstrap.bat` does the same rebuild with no other tools.

## Check the install

```sh
kcs version     # kcs (KingCobra Compiler Suite) 2.6.0
kcs doctor      # environment check
kcs targets     # the nine targets
```

## Not trusting the shipped binary?

`sh contrib/stage0/rebuild-seed.sh` rebuilds the seed from the KingCobra interpreter-hosted compiler and checks the result is byte-identical. See [Architecture and Self-Hosting](Architecture-and-Self-Hosting).

## Using kcs in CI

See [GitHub Action and CI](GitHub-Action-and-CI).
