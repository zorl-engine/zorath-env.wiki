# Commands

zenv has seven commands: `check`, `diff`, `docs`, `init`, `example`, `version`, and `completions`.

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
| `--allow-missing-env` | Allow missing .env file | `true` |
| `--detect-secrets` | Scan for potential secrets | `false` |
| `--watch` | Watch mode for continuous validation | `false` |
| `--no-cache` | Skip schema cache (for remote schemas) | `false` |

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

# Watch mode (continuous validation)
zenv check --watch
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

### Examples

```bash
# Default paths
zenv init

# Custom example file
zenv init --example .env.template

# Custom output path
zenv init --schema config/env.schema.json
```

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
zenv v0.3.4
```

**Up to date:**
```
zenv v0.3.4
You are on the latest version.
```

**Update available:**
```
zenv v0.3.3
Latest: v0.3.4 (update available)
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

## Global Options

| Option | Description |
|--------|-------------|
| `--help`, `-h` | Show help |
| `--version`, `-V` | Show version |

```bash
zenv --help
zenv check --help
zenv diff --help
zenv docs --help
```

---

[Back to Home](Home) | [Previous: Schema Format](Schema-Format) | [Next: CI Integration](CI-Integration)
