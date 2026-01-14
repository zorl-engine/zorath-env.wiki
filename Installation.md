# Installation

**Package:** `zorath-env` | **Binary:** `zenv`

zenv is distributed as a single binary with no runtime dependencies.

## Download Pre-built Binary (Easiest)

No Rust required! Download the binary for your platform:

1. Go to [Releases](https://github.com/zorl-engine/zorath-env/releases/latest)
2. Download the binary for your OS:
   - **Linux:** `zenv-linux`
   - **macOS Intel:** `zenv-macos-intel`
   - **macOS Apple Silicon:** `zenv-macos-arm`
   - **Windows:** `zenv.exe`
3. Make it executable (Unix only):
   ```bash
   chmod +x zenv-linux
   ```
4. Move to your PATH:
   ```bash
   # Linux
   sudo mv zenv-linux /usr/local/bin/zenv

   # macOS
   sudo mv zenv-macos-intel /usr/local/bin/zenv
   # or for Apple Silicon:
   sudo mv zenv-macos-arm /usr/local/bin/zenv

   # Windows - move zenv.exe to a folder in your PATH
   ```

### Platform Security Notes

**Windows (SmartScreen):**

When running the Windows binary for the first time, you may see:

> "Windows protected your PC - Microsoft Defender SmartScreen prevented an unrecognized app from starting."

To proceed:
1. Click **"More info"**
2. Click **"Run anyway"**

**macOS (Gatekeeper):**

You may see: "cannot be opened because the developer cannot be verified"

To proceed, either:
- Right-click the file and select **"Open"**, then click **"Open"** again
- Or remove the quarantine attribute:
  ```bash
  xattr -d com.apple.quarantine zenv-macos-intel
  # or for Apple Silicon:
  xattr -d com.apple.quarantine zenv-macos-arm
  ```

**Linux:**

No warning, but you must make the binary executable:
```bash
chmod +x zenv-linux
```

---

These warnings are normal for unsigned binaries. The binaries are safe - they're just not code-signed (certificates cost ~$300/year).

### Verify Installation

```bash
zenv --version
# zenv 0.2.2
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

## More Information

For detailed documentation, visit [zorl.cloud/zenv/docs](https://zorl.cloud/zenv/docs).

---

[Back to Home](Home) | [Next: Quick Start](Quick-Start)
