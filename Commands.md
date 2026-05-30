# Commands

zenv has thirteen commands: `check`, `diff`, `docs`, `init`, `example`, `version`, `completions`, `export`, `doctor`, `fix`, `scan`, `cache`, and `template`.

---

## zenv check

Validates your `.env` file against the schema.

### Usage

```
zenv check [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--env <PATH>` | Path to .env file | `.env` |
| `--schema <PATH>` | Path to schema file | `env.schema.json` |
| `--allow-missing-env` | Allow missing .env file | `false` |
| `--detect-secrets` | Scan for potential secrets | `false` |
| `--watch` | Watch mode for continuous validation | `false` |
| `--format <FORMAT>` | Output format: `text` or `json` | `text` |
| `--no-cache` | Skip schema cache (for remote schemas) | `false` |
| `--verify-hash <HASH>` | Verify remote schema SHA-256 hash | None |
| `--ca-cert <PATH>` | Custom CA certificate (PEM format) | None |

### Examples

```bash
# Default paths
zenv check

# Custom .env file
zenv check --env .env.production

# Custom schema
zenv check --schema config/env.schema.json

# Both custom
zenv check --env .env.staging --schema config/env.schema.json

# Require .env file to exist
zenv check --allow-missing-env=false

# Also scan for potential secrets
zenv check --detect-secrets

# Use remote schema
zenv check --schema https://example.com/env.schema.json

# Skip cache for fresh fetch
zenv check --schema https://example.com/env.schema.json --no-cache

# Verify remote schema integrity
zenv check --schema https://example.com/schema.json --verify-hash abc123def456...

# Use custom CA certificate for internal servers
zenv check --schema https://internal.corp/schema.json --ca-cert /path/to/ca.pem

# Watch mode (continuous validation)
zenv check --watch

# JSON output for CI/CD
zenv check --format json
```

### Watch Mode

The `--watch` flag enables continuous validation during development:

- Monitors .env and schema files for changes
- Delta detection: only shows changed variables
- Schema change detection: revalidates on schema updates
- Timestamped output for clear tracking
- Terminal bell on errors

```bash
zenv check --watch
# [14:32:15] Watching .env and env.schema.json...
# [14:32:20] Change detected in .env
# zenv: OK
```

Press `Ctrl+C` to exit watch mode.

### Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Validation passed |
| `1` | Validation failed |
| `2` | Input/file errors (not found, failed to read) |
| `3` | Schema errors (invalid JSON, parse failures) |

### Output Examples

**Success:**
```
zenv: OK
```

**Validation errors:**
```
zenv check failed:

- DATABASE_URL: expected url, got 'not-a-url'
- PORT: expected int, got 'three thousand'
- API_KEY: missing (required)
- OLD_VAR: not in schema (unknown key)
```

### Secret Detection

The `--detect-secrets` flag scans for potential secrets that shouldn't be committed:

```bash
zenv check --detect-secrets
```

**Detected patterns:**
- AWS Access Keys and Secret Keys (`AKIA...`, `aws_secret_access_key`)
- Stripe API keys (`sk_live_`, `sk_test_`, `pk_live_`, `pk_test_`)
- GitHub tokens (`ghp_`, `gho_`, `ghs_`, `ghr_`)
- GitLab tokens (`glpat-`)
- Slack tokens (`xoxb-`, `xoxp-`, `xoxa-`)
- Google API keys (`AIza...`)
- Heroku, SendGrid, Twilio, Mailchimp API keys
- npm tokens (`npm_...`)
- Private key headers (`-----BEGIN RSA PRIVATE KEY-----`, etc.)
- JWT tokens
- URLs with embedded passwords
- High-entropy strings (possible secrets)

**Output:**
```
Warning: Potential secrets detected:

- AWS_SECRET_KEY (line 12): AWS Secret Access Key
- DATABASE_URL (line 15): URL contains embedded password
- API_TOKEN (line 22): High-entropy string (possible secret)

These values may be real secrets. Consider using placeholders in committed files.
```

---

## zenv diff

Compares two `.env` files and shows differences.

### Usage

```
zenv diff <FILE_A> <FILE_B> [OPTIONS]
```

### Arguments

| Argument | Description |
|----------|-------------|
| `FILE_A` | First .env file |
| `FILE_B` | Second .env file |

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--schema <PATH>` | Also check schema compliance | None |
| `--format <FORMAT>` | Output format: `text` or `json` | `text` |
| `--no-cache` | Skip schema cache (for remote schemas) | `false` |
| `--verify-hash <HASH>` | Verify remote schema SHA-256 hash | None |
| `--ca-cert <PATH>` | Custom CA certificate (PEM format) | None |

### Examples

```bash
# Compare two env files
zenv diff .env.development .env.production

# Compare with schema validation
zenv diff .env.dev .env.prod --schema env.schema.json

# JSON output for tooling
zenv diff .env.local .env.production --format json
```

### Output

```
Comparing .env.development and .env.production

Only in .env.development:
- DEV_MODE
- DEBUG_LEVEL

Only in .env.production:
- SENTRY_DSN
- CDN_URL

Different values:
- NODE_ENV: "development" vs "production"
- LOG_LEVEL: "debug" vs "error"
- API_URL: "http://localhost:3000" vs "https://api.example.com"
```

With `--schema`:
```
Schema compliance:
- .env.development: Valid
- .env.production: Valid
```

---

## zenv docs

Generates documentation from the schema.

### Usage

```
zenv docs [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--schema <PATH>` | Path to schema file | `env.schema.json` |
| `--format <FORMAT>` | Output format: `markdown`, `md`, `json` | `markdown` |
| `--no-cache` | Skip schema cache (for remote schemas) | `false` |
| `--verify-hash <HASH>` | Verify remote schema SHA-256 hash | None |
| `--ca-cert <PATH>` | Custom CA certificate (PEM format) | None |

### Examples

```bash
# Output Markdown to terminal
zenv docs

# Save to file
zenv docs > ENVIRONMENT.md

# Custom schema
zenv docs --schema config/env.schema.json

# JSON output
zenv docs --format json

# Save JSON to file
zenv docs --format json > schema-docs.json

# Generate from remote schema
zenv docs --schema https://example.com/env.schema.json
```

### Markdown Output

```markdown
# Environment Variables

## `DATABASE_URL`
- Type: `url`
- Required: `true`

PostgreSQL connection string

## `PORT`
- Type: `int`
- Required: `false`
- Default: `3000`

HTTP server port
```

---

## zenv init

Creates a schema from an existing `.env.example` file.

### Usage

```
zenv init [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--example <PATH>` | Path to example file | `.env.example` |
| `--schema <PATH>` | Output schema path | `env.schema.json` |
| `--preset <NAME>` | Use a framework preset | None |
| `--list-presets` | List available presets | `false` |

### Examples

```bash
# Default paths
zenv init

# Custom example file
zenv init --example .env.template

# Custom output path
zenv init --schema config/env.schema.json

# Use a framework preset
zenv init --preset nextjs
zenv init --preset rails
zenv init --preset django

# List available presets
zenv init --list-presets
```

### Available Presets

| Preset | Framework |
|--------|-----------|
| `nextjs` | Next.js |
| `rails` | Ruby on Rails |
| `django` | Django |
| `fastapi` | FastAPI |
| `express` | Express.js |
| `laravel` | Laravel |

### Type Inference

| Value | Inferred Type |
|-------|---------------|
| `PORT=3000` | int |
| `RATE=1.5` | float |
| `DEBUG=true` | bool |
| `ENABLED=0` | bool |
| `URL=https://example.com` | url |
| `NAME=myapp` | string |

### After Running

The generated schema is a starting point. You should:

1. Review inferred types
2. Add descriptions
3. Set appropriate `required` values
4. Add `default` values
5. Convert strings to `enum` where applicable
6. Add validation rules

---

## zenv example

Generates `.env.example` from a schema (reverse of `init`).

### Usage

```
zenv example [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--schema <PATH>` | Path to schema file | `env.schema.json` |
| `--output <PATH>` | Output file (stdout if not specified) | stdout |
| `--include-defaults` | Include default values | `false` |
| `--no-cache` | Skip schema cache (for remote schemas) | `false` |
| `--verify-hash <HASH>` | Verify remote schema SHA-256 hash | None |
| `--ca-cert <PATH>` | Custom CA certificate (PEM format) | None |

### Examples

```bash
# Output to terminal
zenv example

# Write to file
zenv example --output .env.example

# Include defaults
zenv example --include-defaults

# Combined
zenv example --schema config/env.schema.json --output .env.example --include-defaults
```

### Output

**Without defaults:**
```
# DATABASE_URL (url, required)
# Primary database connection string
DATABASE_URL=

# NODE_ENV (enum: development, staging, production, required)
# Runtime environment
# Default: development
NODE_ENV=

# PORT (int, optional)
# HTTP server port
# Default: 3000
PORT=
```

**With `--include-defaults`:**
```
# DATABASE_URL (url, required)
DATABASE_URL=

# NODE_ENV (enum: development, staging, production, required)
NODE_ENV=development

# PORT (int, optional)
PORT=3000
```

---

## zenv version

Shows version and optionally checks for updates.

### Usage

```
zenv version [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--check-update` | Check crates.io for latest version | `false` |

### Examples

```bash
# Show version
zenv version

# Check for updates
zenv version --check-update
```

### Output

**Version only:**
```
zenv v0.3.11
```

**Up to date:**
```
zenv v0.3.11
You are on the latest version.
```

**Update available (example for users on older versions):**
```
zenv v0.3.7
Latest: v0.3.11 (update available)
Changelog: https://github.com/zorl-engine/zorath-env/blob/main/CHANGELOG.md
Releases: https://github.com/zorl-engine/zorath-env/releases
Run: cargo install zorath-env --force
```

---

## zenv completions

Generates shell completions.

### Usage

```
zenv completions <SHELL>
```

### Supported Shells

| Shell | Value |
|-------|-------|
| Bash | `bash` |
| Zsh | `zsh` |
| Fish | `fish` |
| PowerShell | `powershell` |

### Examples

```bash
# Bash
zenv completions bash > /etc/bash_completion.d/zenv

# Zsh
zenv completions zsh > ~/.zfunc/_zenv

# Fish
zenv completions fish > ~/.config/fish/completions/zenv.fish

# PowerShell
zenv completions powershell > zenv.ps1

# Evaluate directly
eval "$(zenv completions bash)"
```

---

## zenv export

Exports `.env` files to various deployment formats.

### Usage

```
zenv export <ENV_FILE> --format <FORMAT> [OPTIONS]
```

### Arguments

| Argument | Description |
|----------|-------------|
| `ENV_FILE` | Path to .env file to export |

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--format <FORMAT>` | Output format (required) | None |
| `--schema <PATH>` | Filter to only schema-defined variables | None |
| `--output <PATH>` | Write to file instead of stdout | stdout |
| `--no-cache` | Skip schema cache (for remote schemas) | `false` |
| `--verify-hash <HASH>` | Verify remote schema SHA-256 hash | None |
| `--ca-cert <PATH>` | Custom CA certificate (PEM format) | None |

### Supported Formats

| Format | Output |
|--------|--------|
| `shell` | `export FOO="bar"` |
| `docker` | `ENV FOO=bar` |
| `k8s` | Kubernetes ConfigMap YAML |
| `json` | JSON object |
| `systemd` | `Environment="FOO=bar"` |
| `dotenv` | `FOO=bar` |
| `github-secrets` | `gh secret set FOO --body 'bar'` |

### Examples

```bash
# Export to shell script
zenv export .env --format shell > env.sh

# Export for Dockerfile
zenv export .env --format docker

# Export Kubernetes ConfigMap
zenv export .env --format k8s > configmap.yaml

# Export as JSON
zenv export .env --format json

# Export only schema-defined variables
zenv export .env --format docker --schema env.schema.json
```

---

## zenv doctor

Runs comprehensive health diagnostics.

### Usage

```
zenv doctor [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--env <PATH>` | Path to .env file | `.env` |
| `--schema <PATH>` | Path to schema file | `env.schema.json` |
| `--no-cache` | Skip schema cache (for remote schemas) | `false` |
| `--verify-hash <HASH>` | Verify remote schema SHA-256 hash | None |
| `--ca-cert <PATH>` | Custom CA certificate (PEM format) | None |

### Examples

```bash
# Run full health check
zenv doctor

# Use custom schema path
zenv doctor --schema custom.json

# Use specific env file
zenv doctor --env .env.local

# With remote schema verification
zenv doctor --schema https://example.com/schema.json --verify-hash abc123...

# With custom CA certificate
zenv doctor --schema https://internal.corp/schema.json --ca-cert /path/to/ca.pem
```

### Output

```
zenv Doctor
===========

Installation
  Version: 0.3.11
  Binary: /usr/local/bin/zenv

Schema Files
  env.schema.json: found

Environment Files
  .env: found
  .env.local: found

Cache
  Path: ~/.cache/zorath-env
  Entries: 3

Shell Completions
  bash: not installed
  zsh: installed
```

### Checks

- **Installation**: Version and binary location
- **Schema Files**: Finds env.schema.json, env.schema.yaml
- **Environment Files**: Finds .env, .env.local, .env.development
- **Cache**: Remote schema cache status
- **Shell Completions**: Which shells have completions installed

---

## zenv fix

Automatically fixes common `.env` issues with backup.

### Usage

```
zenv fix [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--env <PATH>` | Path to .env file | `.env` |
| `--schema <PATH>` | Path to schema file | `env.schema.json` |
| `--remove-unknown` | Remove keys not defined in schema | `false` |
| `--dry-run` | Preview changes without modifying files | `false` |
| `--no-cache` | Skip schema cache (for remote schemas) | `false` |
| `--verify-hash <HASH>` | Verify remote schema SHA-256 hash | None |
| `--ca-cert <PATH>` | Custom CA certificate (PEM format) | None |

### Examples

```bash
# Preview changes
zenv fix --dry-run

# Apply fixes (creates .env.backup automatically)
zenv fix

# Also remove keys not in schema
zenv fix --remove-unknown

# With remote schema verification
zenv fix --schema https://example.com/schema.json --verify-hash abc123...
```

### What it fixes

- Adds missing required variables (with schema defaults)
- Removes unknown keys (with `--remove-unknown`)

### What it reports but does not fix

- Invalid types (cannot guess correct value)
- Invalid enum values (needs human choice)

### Output

**Dry run:**
```
Would make the following changes:
  + Add: LOG_LEVEL=info (default)
  - Remove: DEPRECATED_VAR
```

**Applied:**
```
Backup created: .env.backup
Fixed 2 issues in .env
```

---

## zenv scan

Scans source code for environment variable usage.

### Usage

```
zenv scan [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--path <DIR>` | Directory to scan | `.` |
| `--schema <PATH>` | Path to schema file | `env.schema.json` |
| `--format <FORMAT>` | Output format: `text` or `json` | `text` |
| `--show-unused` | Show variables in schema but not in code | `false` |
| `--show-paths` | Show file:line paths for all found variables | `false` |
| `--no-cache` | Skip schema cache (for remote schemas) | `false` |
| `--verify-hash <HASH>` | Verify remote schema SHA-256 hash | None |
| `--ca-cert <PATH>` | Custom CA certificate (PEM format) | None |

### Supported Languages

- JavaScript / TypeScript
- Python
- Go
- Rust
- Ruby
- PHP
- Java
- C#
- Shell scripts

### Examples

```bash
# Scan current directory
zenv scan

# Show unused variables
zenv scan --show-unused

# Scan specific directory
zenv scan --path src/

# Show file:line locations for all found variables
zenv scan --show-paths

# JSON output
zenv scan --format json
```

### Output

```
Scanning 142 files...

Unused (in schema but not in code):
  - OLD_API_KEY
  - LEGACY_MODE

Used variables: 23
Files scanned: 142
Languages: JavaScript, TypeScript, Python
```

---

## zenv cache

Manages the remote schema cache.

### Usage

```
zenv cache <SUBCOMMAND>
```

### Subcommands

| Subcommand | Description |
|------------|-------------|
| `path` | Show cache directory path |
| `list` | List all cached schemas with ages |
| `stats` | Show cache statistics (size, count, TTL) |
| `clear [URL]` | Clear all cache or specific URL |

### Examples

```bash
# Show cache directory
zenv cache path

# List cached schemas
zenv cache list

# Show cache statistics
zenv cache stats

# Clear all cache
zenv cache clear

# Clear specific URL
zenv cache clear https://example.com/schema.json
```

### Output

**List:**
```
Cached schemas:
  1. https://example.com/schema.json (2h ago)
  2. https://team.dev/env.schema.json (15m ago)
```

**Clear:**
```
Cleared 2 cached schemas
```

---

## zenv template

Generates CI/CD configuration templates for popular platforms.

### Usage

```
zenv template [NAME] [OPTIONS]
```

### Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `NAME` | Template name (github, gitlab, circleci) | `github` |

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--output <PATH>` | Write to file instead of stdout | stdout |
| `--list` | List available templates | `false` |
| `--use-binary` | Use binary download instead of cargo install (faster) | `false` |

### Available Templates

| Template | Aliases | Description |
|----------|---------|-------------|
| `github` | `gh`, `github-actions` | GitHub Actions workflow |
| `gitlab` | `gl`, `gitlab-ci` | GitLab CI configuration |
| `circleci` | `circle` | CircleCI configuration |

### Examples

```bash
# Output GitHub Actions workflow
zenv template github

# Write GitLab CI config to file
zenv template gitlab --output .gitlab-ci.yml

# Output CircleCI config
zenv template circleci

# List available templates
zenv template --list

# Use binary download (faster CI)
zenv template github --use-binary

# Use aliases
zenv template gh
zenv template gl -o .gitlab-ci.yml
```

### Output

The generated templates include:
- Pre-configured triggers for `.env*` and schema file changes
- zenv installation step
- Validation with `zenv check --allow-missing-env`
- Commented examples for docs generation and secret detection

**GitHub Actions example:**
```yaml
name: Validate Environment

on:
  push:
    paths:
      - '.env*'
      - 'env.schema.json'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install zenv
        run: cargo install zorath-env
      - name: Validate .env
        run: zenv check --allow-missing-env
```

---

## zenv mcp

Runs an in-binary stdio Model Context Protocol (MCP) server so AI coding agents (Claude Code, Cursor, Cline, Windsurf) can drive zenv directly. Speaks JSON-RPC 2.0 over stdin/stdout per [MCP spec 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25) -- no hosting, no telemetry, no vendor URL.

### Usage

```
zenv mcp
```

### Client configuration

Add to your MCP client config (Claude Code, Cursor, Cline, Windsurf):

```json
{
  "mcpServers": {
    "zenv": { "command": "zenv", "args": ["mcp"] }
  }
}
```

### Surface

| Type | Items |
|------|-------|
| Tools (5) | `zenv_check`, `zenv_scan`, `zenv_diff`, `zenv_doctor`, `zenv_docs` -- each runs the matching subcommand with `--format json` |
| Resources (3) | `zenv://schema` (active schema), `zenv://env` (masked `.env`), `zenv://docs` (machine-readable docs) |
| Prompts (3) | `audit_env`, `new_var_workflow`, `diagnose_missing` |

zenv also ships a **Claude Code skill** at `integrations/claude-code/SKILL.md` -- drop it into `~/.claude/skills/zenv/` to teach Claude Code when and how to drive zenv.

---

## Global Flags

These flags work with any command:

| Flag | Description |
|------|-------------|
| `--config <PATH>` | Path to config file (default: `.zenvrc` in current or parent directories) |
| `--verbose` | Show verbose diagnostic output |
| `--quiet` | Suppress all diagnostic output |
| `--no-color` | Disable colored output (also respects `NO_COLOR` env var and `.zenvrc`) |
| `--help`, `-h` | Show help |
| `--version`, `-V` | Show version |

```bash
# Verbose output for debugging
zenv check --verbose

# Quiet mode for scripts
zenv check --quiet

# Disable colors (for CI logs or piping)
zenv check --no-color

# Use custom config file
zenv check --config /path/to/.zenvrc
```

## Configuration File (.zenvrc)

zenv supports a `.zenvrc` JSON configuration file for persistent project settings. Place it in your project root.

```json
{
  "schema": "env.schema.json",
  "env": ".env",
  "allow_missing_env": false,
  "detect_secrets": false,
  "format": "text",
  "no_color": false,
  "verbose": false,
  "quiet": false,
  "rate_limit_seconds": 60,
  "scan_path": "."
}
```

**Precedence:** CLI flags > `.zenvrc` values > hardcoded defaults.

zenv searches for `.zenvrc` in the current directory and parent directories.

---

[Back to Home](Home) | [Previous: Schema Format](Schema-Format) | [Next: CI Integration](CI-Integration)
