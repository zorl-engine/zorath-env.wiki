# zenv - Schema-based .env Validation

**Package:** `zorath-env` | **Binary:** `zenv` | **Version:** 0.3.4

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

### Validation
- **Type Validation** - string, int, float, bool, url, enum
- **Required/Optional** - Mark variables as required with defaults
- **Validation Rules** - min/max, length limits, regex patterns
- **Unknown Key Detection** - Catch typos and stale variables
- **Duplicate Key Warnings** - Detect duplicate keys with line numbers
- **Secret Detection** - Detect AWS keys, Stripe tokens, JWT, private keys

### Parser
- **Variable Interpolation** - Reference other variables with `${VAR}` or `$VAR`
- **Multiline Values** - Quoted strings can span multiple lines
- **Escape Sequences** - Support for `\n`, `\t`, `\r`, `\\`, `\"` in double quotes
- **Env File Fallback** - Auto-detects `.env.local`, `.env.development` when `.env` missing

### Schema
- **Schema Inheritance** - Extend base schemas with `extends`
- **Remote Schemas** - Fetch schemas from HTTPS URLs with caching
- **Smart Description Inference** - Auto-generate descriptions from key names
- **Type-Aware Placeholders** - Smart defaults (PORT=3000, DATABASE_URL=postgres://...)

### Developer Experience
- **Watch Mode** - Continuous validation with delta detection
- **Documentation Generation** - Generate Markdown or JSON docs from schema
- **Diff Command** - Compare two .env files with JSON output
- **Example Generation** - Create .env.example from schema
- **Shell Completions** - bash, zsh, fish, powershell
- **Version Check** - Check for updates with changelog links

### Deployment
- **CI-Friendly** - Exit codes for pass/fail
- **GitHub Action** - Ready-to-use action for CI/CD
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

# Watch for changes during development
zenv check --watch

# Generate docs
zenv docs > ENVIRONMENT.md

# Compare environments
zenv diff .env.development .env.production

# Generate .env.example from schema
zenv example --output .env.example
```

## Privacy

zenv runs locally. No uploads, no secrets fetching, no phoning home.

## Links

- [GitHub Repository](https://github.com/zorl-engine/zorath-env)
- [crates.io Package](https://crates.io/crates/zorath-env)
- [Changelog](https://github.com/zorl-engine/zorath-env/blob/main/CHANGELOG.md)
- [Report Issues](https://github.com/zorl-engine/zorath-env/issues)

---

Built by [Zorath LLC](https://github.com/zorl-engine)
