# Installation

zenv is distributed as a single binary with no runtime dependencies.

## Download Pre-built Binary (Easiest)

No Rust required! Download the binary for your platform:

1. Go to [Releases](https://github.com/zorl-engine/zorath-env/releases/latest)
2. Download the binary for your OS:
   - **Linux:** `zenv-linux-x64`
   - **macOS Intel:** `zenv-macos-x64`
   - **macOS Apple Silicon:** `zenv-macos-arm64`
   - **Windows:** `zenv-windows-x64.exe`
3. Make it executable (Unix only):
   ```bash
   chmod +x zenv-linux-x64
   ```
4. Move to your PATH:
   ```bash
   # Linux/macOS
   sudo mv zenv-linux-x64 /usr/local/bin/zenv

   # Windows - move to a folder in your PATH, or add folder to PATH
   ```

### Windows SmartScreen Warning

When running the Windows binary for the first time, you may see:

> "Windows protected your PC - Microsoft Defender SmartScreen prevented an unrecognized app from starting."

This is normal for unsigned binaries. To proceed:
1. Click **"More info"**
2. Click **"Run anyway"**

The binary is safe - it's just not code-signed (certificates cost ~$300/year).

### Verify Installation

```bash
zenv --version
# zenv 0.1.1
```

---

## Via Cargo

If you have Rust installed:

```bash
cargo install zorath-env
```

This installs the `zenv` binary to `~/.cargo/bin/`.

---

## From Source

Clone and build from source:

```bash
git clone https://github.com/zorl-engine/zorath-env.git
cd zorath-env
cargo install --path .
```

---

## Run Without Installing

For quick testing without installing globally:

```bash
git clone https://github.com/zorl-engine/zorath-env.git
cd zorath-env
cargo run -- check
cargo run -- docs
cargo run -- init
```

---

## Requirements

- **Pre-built binaries:** No requirements - just download and run
- **Cargo install:** Rust 1.70+
- **No runtime dependencies** once installed

---

## Platform Support

| Platform | Pre-built Binary | Cargo Install |
|----------|------------------|---------------|
| Linux (x64) | Yes | Yes |
| macOS (Intel) | Yes | Yes |
| macOS (Apple Silicon) | Yes | Yes |
| Windows (x64) | Yes | Yes |

---

## Updating

### Pre-built Binary
Download the latest release and replace your existing binary.

### Cargo
```bash
cargo install zorath-env --force
```

---

## Uninstalling

### Pre-built Binary
```bash
# Linux/macOS
sudo rm /usr/local/bin/zenv

# Windows - delete the exe file
```

### Cargo
```bash
cargo uninstall zorath-env
```

---

[Back to Home](Home) | [Next: Quick Start](Quick-Start)
