# zenv - Schema-based .env Validation

**Package:** `zorath-env` | **Binary:** `zenv`

Welcome to the **zenv** wiki! zenv is a tiny, fast CLI that validates `.env` files against a JSON schema and generates documentation.

## Why zenv?

- `.env` files drift between environments
- Teams don't know what variables are required or what format they need
- CI fails late due to missing or malformed env vars
- Documentation goes stale

**zenv makes your schema the source of truth.**

## Quick Links

| Page | Description |
|------|-------------|
| [Installation](Installation) | How to install zenv |
| [Quick Start](Quick-Start) | Get running in 3 steps |
| [Schema Format](Schema-Format) | Full schema specification |
| [Commands](Commands) | CLI command reference |
| [CI Integration](CI-Integration) | Use zenv in your CI pipeline |
| [FAQ](FAQ) | Frequently asked questions |

## Features

- **Type Validation** - string, int, float, bool, url, enum
- **Required/Optional** - Mark variables as required with defaults
- **Validation Rules** - min/max, length limits, regex patterns
- **Variable Interpolation** - Reference other variables with `${VAR}` or `$VAR`
- **Multiline Values** - Quoted strings can span multiple lines
- **Escape Sequences** - Support for `\n`, `\t`, `\r`, `\\`, `\"` in double quotes
- **Comments** - Full-line and inline comments supported
- **Export Prefix** - Shell-style `export VAR=value` syntax supported
- **Schema Inheritance** - Extend base schemas with `extends` (up to 10 levels)
- **Documentation Generation** - Generate Markdown or JSON docs from schema
- **Env File Fallback** - Auto-detects `.env.local`, `.env.development` when `.env` missing
- **Version Check** - Check for updates with `zenv version --check-update`
- **CI-Friendly** - Exit codes for pass/fail
- **Language Agnostic** - Works with any stack (Node, Python, Go, Ruby, Rust, Java, PHP)
- **Zero Dependencies** - Single binary, no runtime required

## Example

```bash
# Install
cargo install zorath-env

# Create schema from .env.example
zenv init

# Validate your .env
zenv check

# Generate docs
zenv docs > ENVIRONMENT.md
```

## Privacy

zenv runs locally. No uploads, no secrets fetching, no phoning home.

## Links

- [Official Site](https://zorl.cloud)
- [Documentation](https://zorl.cloud/zenv/docs)
- [GitHub Repository](https://github.com/zorl-engine/zorath-env)
- [crates.io Package](https://crates.io/crates/zorath-env)
- [Report Issues](https://github.com/zorl-engine/zorath-env/issues)

---

Built by [Zorath LLC](https://zorl.cloud)
