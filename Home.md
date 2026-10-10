# zenv Wiki

**Package:** `zorath-env` | **Binary:** `zenv` | **Current release:** [v0.3.13](https://github.com/zorl-engine/zorath-env/releases/tag/v0.3.13) (October 10, 2026)

zenv validates `.env` files against JSON or YAML schemas in any language stack. Use it during development and CI to check configuration, find likely secrets, compare environments, and generate documentation. A built-in stdio MCP server and a Claude Code skill let compatible AI clients use the local CLI.

## Start here

1. [Install zenv](Installation), then run `zenv version`.
2. Follow the [Quick Start](Quick-Start) to create a schema and a matching env file.
3. Run `zenv check --detect-secrets --format json` and review both errors and warnings.
4. Add [CI validation](CI-Integration) for your reviewed example/configuration files.

## What ships today

- **14 commands:** check, diff, docs, init, example, export, doctor, fix, scan, cache, template, version, completions, and mcp.
- **14 types**, required/optional fields, error/warning severity, and type-specific bounds or regex rules.
- JSON/YAML schemas, local inheritance, HTTPS schemas with SHA-256 pins, custom trust roots, and local caching.
- **22 secret patterns**, plus URL-password and high-entropy checks. Findings are warnings, not automatic CI failures.
- Source scanning for JavaScript/TypeScript, Python, Go, Rust, PHP, Ruby, Java, C#, and Kotlin.
- Seven export formats: shell, Dockerfile, Kubernetes ConfigMap, JSON, systemd, dotenv, and GitHub Secrets scripts.
- Six framework presets: Next.js, Rails, Django, FastAPI, Express, and Laravel.
- Watch mode, comparison, repair previews/backups, documentation/example generation, and CI templates.
- MCP: five tools, three resources, three prompts. Review client compatibility and output sensitivity before use.

v0.3.13 corrects CLI/MCP help and published guidance and is verified with Rust 1.99.0. It builds on v0.3.12, which hardens config discovery, inherited-schema pins, validation rules, watch updates, masking, MCP argument handling, cache cleanup, and release workflows. See the [changelog](https://github.com/zorl-engine/zorath-env/blob/main/CHANGELOG.md) and [verification record](https://github.com/zorl-engine/zorath-env/blob/main/TESTED.md) for tested behavior and remaining work. The CLI does not inject variables into your app, encrypt env files, or manage a hosted secret store.

## Documentation

| Page | Covers |
|---|---|
| [Installation](Installation) | Rust/Cargo, platform binaries, provenance, updates |
| [Quick Start](Quick-Start) | A working schema/env pair and daily workflow |
| [Schema Format](Schema-Format) | Types, rules, defaults, secrets, inheritance, HTTPS |
| [Commands](Commands) | All 14 commands, output formats, config, MCP |
| [CI Integration](CI-Integration) | Pinned Action usage, templates, secret-warning policy |
| [FAQ](FAQ) | Troubleshooting, privacy, limitations, common mistakes |

## Privacy and output handling

Local schemas with local parents can be validated offline. Explicit HTTPS schemas (including inherited parents) and `zenv version --check-update` make network requests. zenv does not upload env values or send telemetry. MCP uses local stdin/stdout; your AI client controls whether results are sent to a model provider.

Masking recognizes common sensitive values and schema `secret: true` declarations, but cannot guarantee that every secret is recognized. Exports contain actual values; documentation and examples can contain schema defaults. Review before sharing or committing.

## Project links

- [CLI repository](https://github.com/zorl-engine/zorath-env), branch `main`
- [crates.io package](https://crates.io/crates/zorath-env)
- [Product website](https://zorl.cloud/zenv) and [website documentation](https://zorl.cloud/zenv/docs)
- [Website repository](https://github.com/Rex0Lux/zorl), branch `master` (separate access)
- [Report a bug](https://github.com/zorl-engine/zorath-env/issues) or [report a security vulnerability privately](https://github.com/zorl-engine/zorath-env/security/advisories/new)
- [Community: r/zorath_env](https://www.reddit.com/r/zorath_env/)

Built by [Zorath LLC](https://zorl.cloud).
