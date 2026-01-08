# Installation

zenv is distributed as a single binary with no runtime dependencies.

## Via Cargo (Recommended)

If you have Rust installed:

```bash
cargo install zorath-env
```

This installs the `zenv` binary to `~/.cargo/bin/`.

### Verify Installation

```bash
zenv --version
# zenv 0.1.1
```

## From Source

Clone and build from source:

```bash
git clone https://github.com/zorl-engine/zorath-env.git
cd zorath-env
cargo install --path .
```

## Run Without Installing

For quick testing without installing globally:

```bash
git clone https://github.com/zorl-engine/zorath-env.git
cd zorath-env
cargo run -- check
cargo run -- docs
cargo run -- init
```

## Requirements

- **Rust 1.70+** (for building from source or via cargo install)
- **No runtime dependencies** once built

## Platform Support

| Platform | Status |
|----------|--------|
| Linux (x64) | Supported |
| macOS (x64, ARM) | Supported |
| Windows (x64) | Supported |

## Updating

To update to the latest version:

```bash
cargo install zorath-env --force
```

## Uninstalling

```bash
cargo uninstall zorath-env
```

---

[Back to Home](Home) | [Next: Quick Start](Quick-Start)
