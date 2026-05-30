# zenv Wiki

Welcome to the **zenv** documentation wiki.

**Package:** `zorath-env` | **Binary:** `zenv` | **Version:** 0.3.11

## What is zenv?

zenv is a fast, single-binary CLI for validating `.env` files against JSON/YAML schemas, detecting secrets, and generating documentation -- in any language. It is **AI-native**: it ships a built-in stdio MCP server (`zenv mcp`) and a Claude Code skill, so AI coding agents can drive it directly with no runtime, no hosting, and no telemetry.

## The Problem

Environment configuration files commonly suffer from:

- Variables diverge across different deployment environments
- Team members lack clarity on required variables or expected formats
- CI pipelines fail late when environment variables are missing or malformed
- Documentation becomes outdated and unreliable
- Secrets accidentally leak into committed files

**The solution:** zenv makes your schema the source of truth.

## Core Features

- **AI-native integration** -- a built-in stdio MCP server (`zenv mcp`, JSON-RPC 2.0 per MCP spec 2025-11-25; 5 tools, 3 resources, 3 prompts) AND a Claude Code skill, so AI agents drive zenv locally as a subprocess with no hosting and no telemetry
- **Type validation** for 14 types: string, int, float, bool, url, enum, uuid, email, ipv4, ipv6, semver, port, date, hostname
- **YAML schema support** (.yaml/.yml) in addition to JSON
- **Severity levels** for warnings vs errors (non-blocking validation)
- **JSON output** via `--format json` for CI/CD integration
- **Export** to 7 formats: shell, docker, k8s, json, systemd, dotenv, github-secrets
- **Health diagnostics** via `zenv doctor`
- **Auto-fix** common issues with `zenv fix` (with backup)
- **Code scanning** with `zenv scan` (9 languages supported)
- **Cache management** with `zenv cache` (includes `cache stats` for health overview)
- **CI/CD templates** with `zenv template` (GitHub, GitLab, CircleCI)
- **Duplicate key detection** with line numbers in check output
- **Required and optional** variable designation with default values
- **Validation rules** including min/max constraints, length limits, and regex patterns
- **Secret detection** to catch accidentally committed credentials
- **Watch mode** for continuous validation during development
- **Env file comparison** to diff environments and catch drift (with typo detection)
- **Variable interpolation** using `${VAR}` or `$VAR` syntax
- **Multiline values** with quoted string support
- **Escape sequences** like `\n`, `\t`, `\r` in double quotes
- **Comments** both full-line and inline
- **Shell export syntax** for `export VAR=value` format
- **Schema inheritance** extending base schemas up to 10 levels deep
- **Markdown/JSON documentation** generation
- **Remote schemas** via HTTPS URLs with automatic caching
- **Remote schema security** with hash verification and custom CA certificates
- **Automatic fallback** detection for `.env.local` and `.env.development`
- **Update checking** via `zenv version --check-update`
- **Shell completions** for bash, zsh, fish, and PowerShell
- **Global CLI flags** for `--config`, `--verbose`, `--quiet`, and `--no-color`
- **Structured error types** with CliError enum (exit codes 1/2/3)
- **Configuration file** (`.zenvrc`) for persistent project settings
- **Language-agnostic** compatibility with any tech stack
- **Zero dependencies** as a single standalone binary

## Quick Start

```bash
cargo install zorath-env
zenv init
zenv check
zenv docs > ENVIRONMENT.md
```

## Privacy

zenv runs entirely locally. No uploads, no secret fetching, no phoning home.

## Wiki Pages

- [Installation](Installation) - How to install zenv
- [Quick Start](Quick-Start) - Get up and running in minutes
- [Schema Format](Schema-Format) - Define your environment schema
- [Commands](Commands) - All available commands
- [CI Integration](CI-Integration) - Use zenv in your CI/CD pipeline
- [FAQ](FAQ) - Frequently asked questions

## Links

- [Official Site](https://zorl.cloud)
- [Documentation](https://zorl.cloud/zenv/docs)
- [GitHub](https://github.com/zorl-engine/zorath-env)
- [crates.io](https://crates.io/crates/zorath-env)
- [Issues](https://github.com/zorl-engine/zorath-env/issues)

## Community

- [Reddit: r/zorath_env](https://www.reddit.com/r/zorath_env/)

---

**Built by [Zorath LLC](https://zorl.cloud) - Infrastructure for builders.**
