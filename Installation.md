# Installation

zenv is a single binary with no runtime dependencies.

## Pre-built Binary (Recommended)

No Rust installation required:

1. Go to the [Releases page](https://github.com/zorl-engine/zorath-env/releases/latest)
2. Download the binary for your platform:
   - Linux: `zenv-linux`
   - macOS Intel: `zenv-macos-intel`
   - macOS Apple Silicon: `zenv-macos-arm`
   - Windows: `zenv.exe`

3. Make executable and move to PATH:

**Linux/macOS:**
```bash
chmod +x zenv-linux
sudo mv zenv-linux /usr/local/bin/zenv
```

**Windows:**
Move `zenv.exe` to a folder in your PATH.

## Via Cargo

Requires Rust 1.70+:

```bash
cargo install zorath-env
```

## From Source

```bash
git clone https://github.com/zorl-engine/zorath-env.git
cd zorath-env
cargo install --path .
```

## Test Without Installing

```bash
git clone https://github.com/zorl-engine/zorath-env.git
cd zorath-env
cargo run -- check
```

## Platform Notes

### Windows
SmartScreen may block execution. Click "More info" then "Run anyway".

### macOS
Gatekeeper may show a warning. Either:
- Right-click and select "Open"
- Or run: `xattr -d com.apple.quarantine zenv-macos-*`

### Linux
Make the binary executable: `chmod +x zenv-linux`

## Verify Installation

```bash
zenv --version
# zenv v0.3.11
```

## Check for Updates

```bash
zenv version --check-update
```

## Update

**Via Cargo:**
```bash
cargo install zorath-env --force
```

**Pre-built binary:**
Download the latest release and replace the existing binary.

## Uninstall

**Via Cargo:**
```bash
cargo uninstall zorath-env
```

**Pre-built binary:**
Remove the binary from your PATH (e.g., `rm /usr/local/bin/zenv`).

---

[Back to Home](Home) | [Next: Quick Start](Quick-Start)
