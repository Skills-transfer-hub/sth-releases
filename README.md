# sth-releases

This repository hosts public binary releases for [STH (Skills Transfer Hub)](https://github.com/Skills-transfer-hub/skills-transfer-hub) — a single-binary Go CLI to install and update AI skill bundles from a hosted catalog.

The source code is private; only release artifacts (binaries, checksums, manifests) are published here.

## Install

The recommended way is via a package manager:

- Homebrew (macOS, Linux): `brew install skills-transfer-hub/sth/sth`
- Scoop (Windows): `scoop bucket add sth https://github.com/Skills-transfer-hub/scoop-sth && scoop install sth`
- Winget (Windows): `winget install STH.STH`
- Chocolatey (Windows): `choco install sth`

Or download a binary directly from the [Releases page](https://github.com/Skills-transfer-hub/sth-releases/releases) and verify it against `SHA256SUMS`.

## License

Binaries published here are distributed under the [MIT License](LICENSE).

## Issues

Bug reports go on this repo: <https://github.com/Skills-transfer-hub/sth-releases/issues>.