Full guide: [PACKAGE-PUBLISH.md](https://github.com/DivyanshuSinha136/KCS/blob/main/PACKAGE-PUBLISH.md). A package is a project with a `kcs.toml` whose public `.kc` file sits at the package root.

## Installing and using packages

```sh
kcs install https://github.com/you/greetlib@1.2.0     # into ~/.kcs/packages
kcs add     github.com/you/greetlib@1.2.0             # into this project's kcs.toml
```

The version after `@` is matched with the git tag `v<version>`. kcs fetches over HTTPS with its own built-in TLS 1.3 client. Installed packages live in `~/.kcs/packages/<name>/<version>`, with `<name>/.current` naming the default version.

## Publishing, git only

```sh
kcs test                                    # tests pass
# bump  version = "1.2.0"  in kcs.toml
git add -A && git commit -m "greetlib 1.2.0"
kcs publish --push                          # checks, tag v1.2.0, push the tag
```

Or just `git tag v1.2.0 && git push origin v1.2.0`. **Always tag as `v` plus the version in `kcs.toml`.**

`kcs publish` exits 1 when there is no registry. That is expected: the tag was created and the checks passed, and the last line only says there is nowhere to record the version.

## What `kcs publish` checks

| Check | Rule |
|---|---|
| name | only `a-z`, `0-9`, `_`, `-` |
| version | must parse as a version |
| license | `license` is required |
| repository | required when publishing to a registry |
| path dependencies | refused |
| `[patch]` | refused |
| git | must be a git repository with a clean tree |
| tag | `v<version>` must not already point at another commit |
| registry | the version must not already be listed |

## Registries

A registry is a directory (or a web server, or a git repository served over https) with `index/<name>` files and `names.txt`. Point at it with `KCS_REGISTRY` or `[registry] url`. Versions are immutable: to fix a bad release, bump the version. `kcs yank name@ver` hides a version from new projects; projects that locked it keep working.

```sh
kcs publish --registry ./registry
kcs search greet
kcs yank greetlib@1.2.0
kcs yank greetlib@1.2.0 --undo
```

## Verifying a package

```sh
kcs hash .            # SHA-256 of a directory (skips build, .git, tests)
kcs hash greetlib.kc  # SHA-256 of one file
kcs verify            # re-check dependencies against kcs.lock
```

## Releasing from GitHub Actions

See the example in [PACKAGE-PUBLISH.md](https://github.com/DivyanshuSinha136/KCS/blob/main/PACKAGE-PUBLISH.md#ci) and [GitHub Action and CI](GitHub-Action-and-CI).
