# Installation

This guide targets **zenv v0.3.13**. The executable is named `zenv`; the Cargo package is `zorath-env`.

## Via Cargo

Use the latest stable Rust toolchain: [Rust 1.99.0](https://blog.rust-lang.org/2026/10/01/Rust-1.99.0/), released October 1, 2026. The supported minimum for the locked v0.3.13 dependencies remains Rust 1.85.

```bash
rustup update stable
cargo +stable install zorath-env --version 0.3.13 --locked
zenv version
```

The final command prints `zenv v0.3.13`. Cargo installs to its bin directory (normally `~/.cargo/bin` or `%USERPROFILE%\.cargo\bin`); that directory must be on PATH.

## Prebuilt binaries

No Rust toolchain is needed. Download the matching asset from the [v0.3.13 release](https://github.com/zorl-engine/zorath-env/releases/tag/v0.3.13):

| Platform | Architecture | Asset |
|---|---|---|
| Linux with glibc, built on Ubuntu 24.04 | x86-64 | `zenv-linux` |
| macOS | Intel x86-64 | `zenv-macos-intel` |
| macOS | Apple Silicon ARM64 | `zenv-macos-arm` |
| Windows | x86-64 | `zenv.exe` |

Native binaries still depend on compatible OS libraries. There is no prebuilt Linux ARM or musl/Alpine asset in this release. Use Cargo on other supported Rust targets and verify the result on that platform.

### Verify provenance

With GitHub CLI installed, verify the downloaded asset before executing it. For example:

```bash
gh attestation verify zenv-linux --repo zorl-engine/zorath-env
```

Use the actual downloaded filename (`zenv.exe`, `zenv-macos-arm`, or `zenv-macos-intel`) on other platforms. Confirm verification succeeds and the reported repository/workflow matches the release you intended to install. The [release workflow](https://github.com/zorl-engine/zorath-env/blob/main/.github/workflows/release.yml) emits build provenance; the composite Action does not yet automatically verify downloaded attestations.

### Add to PATH

Linux example, from the download directory:

```bash
mkdir -p "$HOME/.local/bin"
chmod +x zenv-linux
cp zenv-linux "$HOME/.local/bin/zenv"
export PATH="$HOME/.local/bin:$PATH"
zenv version
```

For macOS, substitute `zenv-macos-arm` or `zenv-macos-intel` in both filename positions. Persist the PATH entry in your shell configuration if necessary. On Windows, place `zenv.exe` in a dedicated directory on your user PATH and reopen the terminal.

If the OS blocks an unfamiliar executable, verify its source and provenance first, then use the OS's per-file approval flow if you trust it. Do not disable system-wide execution protections.

## From source

```bash
git clone --branch v0.3.13 https://github.com/zorl-engine/zorath-env.git
cd zorath-env
cargo +stable install --path . --locked
```

For current development source, clone `main` instead. To run without installing from a checkout:

```bash
cargo +stable run --locked -- check --schema examples/env.schema.json --env examples/.env.example
```

## Updates and removal

`zenv version --check-update` queries crates.io over HTTPS. For the newest published crate:

```bash
cargo +stable install zorath-env --locked --force
```

Binary users can download and verify a new release, then replace their installed executable. Remove a Cargo installation with `cargo uninstall zorath-env`; remove a manual installation by deleting the executable you placed on PATH.

[Home](Home) | [Next: Quick Start](Quick-Start)
