# Commands

zenv has seven commands: `check`, `docs`, `init`, `diff`, `example`, `completions`, and `version`.

## zenv check

Validates your `.env` file against the schema.

### Usage

```bash
zenv check [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--env <PATH>` | Path to .env file | `.env` |
| `--schema <PATH>` | Path to schema file (local or HTTPS URL) | `env.schema.json` |
| `--allow-missing-env` | Allow missing .env file | `true` |
| `--detect-secrets` | Detect potential secrets in values | `false` |
| `--watch` | Watch mode for continuous validation | `false` |
| `--no-cache` | Skip cache for remote schemas | `false` |

### Examples

```bash
# Default paths
zenv check

# Custom .env file
zenv check --env .env.production

# Custom schema
zenv check --schema config/env.schema.json

# Remote schema (HTTPS only)
zenv check --schema https://example.com/env.schema.json

# Detect potential secrets
zenv check --detect-secrets

# Watch mode (continuous validation)
zenv check --watch

# Combine options
zenv check --env .env.local --schema https://example.com/schema.json --watch
```

### Watch Mode

The `--watch` flag enables continuous validation:

- Monitors .env and schema files for changes
- Delta detection: only shows changed variables
- Schema change detection: revalidates on schema updates
- Timestamped output for clear tracking
- Terminal bell on errors (audible notification)

```bash
zenv check --watch
# [14:32:15] Watching .env and env.schema.json...
# [14:32:20] Change detected in .env
# zenv: OK
# [14:32:45] Change detected in .env
# PORT: value changed (3000 -> 8080)
```

Press `Ctrl+C` to exit watch mode.

### Secret Detection

The `--detect-secrets` flag detects potential secrets:

- AWS Access Keys and Secret Keys
- Stripe API keys (sk_live_, pk_test_)
- GitHub/GitLab/Slack tokens
- Private key headers (RSA, SSH, PGP)
- JWT tokens
- URLs with embedded passwords
- High-entropy strings (possible secrets)

```bash
zenv check --detect-secrets
# Warning: Potential secrets detected:
# - AWS_SECRET_KEY (line 12): AWS Secret Access Key
# - DATABASE_URL (line 15): URL contains embedded password
```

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

**Failure:**
```
zenv check failed:

- DATABASE_URL: expected url, got 'not-a-url'
- PORT: expected int, got 'three thousand'
- API_KEY: missing (required)
- OLD_VAR: not in schema (unknown key)

Tip: 1 unknown key found. To add it to your schema:
  zenv init --example .env --schema env.schema.json
```

---

## zenv docs

Generates documentation from the schema in Markdown or JSON format.

### Usage

```bash
zenv docs [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--schema <PATH>` | Path to schema file (local or HTTPS URL) | `env.schema.json` |
| `--format <FORMAT>` | Output format: `markdown`, `md`, or `json` | `markdown` |
| `--no-cache` | Skip cache for remote schemas | `false` |

### Examples

```bash
# Output Markdown to terminal
zenv docs

# Save Markdown to file
zenv docs > ENVIRONMENT.md

# Custom schema path
zenv docs --schema config/env.schema.json > docs/ENV.md

# Output as JSON (for tooling integration)
zenv docs --format json

# Remote schema
zenv docs --schema https://example.com/env.schema.json
```

### Output Format

Validation rules are now shown in the output:

```markdown
# Environment Variables

## `PORT`
- Type: `int` (optional)
- Default: `3000`
- Validation: min=1024, max=65535

HTTP server port

## `API_KEY`
- Type: `string` (required)
- Validation: min_length=32, pattern=^sk_

Stripe API key
```

---

## zenv init

Creates a schema from an example .env file with smart description inference.

### Usage

```bash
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

### Smart Description Inference

zenv automatically generates intelligent descriptions based on key names:

| Key Pattern | Generated Description |
|-------------|----------------------|
| `DATABASE_URL` | Database connection string |
| `STRIPE_API_KEY` | Stripe API key |
| `REDIS_URL` | Redis connection URL |
| `PORT` | Port number for network service |
| `NODE_ENV` | Application environment (e.g., development, staging, production) |
| `*_TOKEN` | [Service] authentication token |
| `*_SECRET` | [Service] secret |
| `*_TIMEOUT` | Timeout duration in milliseconds |

### Type Inference

| Value in .env.example | Inferred Type |
|-----------------------|---------------|
| `PORT=3000` | int |
| `RATE=1.5` | float |
| `DEBUG=true` | bool |
| `ENABLED=0` | bool |
| `URL=https://example.com` | url |
| `NAME=myapp` | string |

---

## zenv diff

Compares two .env files and shows differences.

### Usage

```bash
zenv diff <FILE1> <FILE2> [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--schema <PATH>` | Check both files against schema | none |
| `--format <FORMAT>` | Output format: `text` or `json` | `text` |

### Examples

```bash
# Compare two env files
zenv diff .env.development .env.production

# With schema compliance check
zenv diff .env.dev .env.prod --schema env.schema.json

# JSON output for tooling
zenv diff .env.local .env.production --format json
```

### Output

**Text format:**
```
Only in .env.development:
  - DEBUG_MODE

Only in .env.production:
  - SENTRY_DSN

Different values:
  - NODE_ENV: development | production
  - LOG_LEVEL: debug | error
```

**JSON format:**
```json
{
  "only_in_first": ["DEBUG_MODE"],
  "only_in_second": ["SENTRY_DSN"],
  "different_values": {
    "NODE_ENV": { "first": "development", "second": "production" },
    "LOG_LEVEL": { "first": "debug", "second": "error" }
  }
}
```

---

## zenv example

Generates a `.env.example` file from a schema (reverse of `init`).

### Usage

```bash
zenv example [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--schema <PATH>` | Path to schema file | `env.schema.json` |
| `--output <PATH>` | Write to file instead of stdout | stdout |
| `--include-defaults` | Use schema defaults instead of placeholders | `false` |
| `--no-cache` | Skip cache for remote schemas | `false` |

### Examples

```bash
# Output to stdout
zenv example

# Include default values
zenv example --include-defaults

# Write to file
zenv example --output .env.example

# From remote schema
zenv example --schema https://example.com/env.schema.json
```

### Type-Aware Placeholders

zenv generates smart placeholder values based on key names:

| Key Pattern | Placeholder |
|-------------|-------------|
| `PORT`, `*_PORT` | `3000` |
| `DATABASE_URL` | `postgres://user:password@localhost:5432/dbname` |
| `REDIS_*` | `redis://localhost:6379` |
| `*_API_KEY` | `your_api_key_here` |
| `*_SECRET` | `your_secret_here` |
| `*_TOKEN` | `your_token_here` |
| `*_URL`, `*_URI` | `https://api.example.com` |
| `NODE_ENV` | `development` |
| `*_EMAIL` | `user@example.com` |
| `*_TIMEOUT` | `30000` |

### Output Format

```bash
# Database connection string
# Type: url (required)
DATABASE_URL=postgres://user:password@localhost:5432/dbname

# Port number for network service
# Type: int (optional)
# Default: 3000
# Validation: min=1024, max=65535
PORT=3000
```

---

## zenv completions

Generates shell completion scripts.

### Usage

```bash
zenv completions <SHELL>
```

### Supported Shells

- `bash`
- `zsh`
- `fish`
- `powershell`

### Examples

```bash
# Bash
zenv completions bash > /etc/bash_completion.d/zenv

# Zsh
zenv completions zsh > ~/.zfunc/_zenv

# Fish
zenv completions fish > ~/.config/fish/completions/zenv.fish

# PowerShell
zenv completions powershell >> $PROFILE

# Or evaluate directly (bash/zsh)
eval "$(zenv completions bash)"
```

---

## zenv version

Shows the installed version and optionally checks for updates.

### Usage

```bash
zenv version [OPTIONS]
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--check-update` | Query crates.io for latest version | `false` |

### Examples

```bash
# Show installed version
zenv version

# Check for updates
zenv version --check-update
```

### Output Examples

**Version only:**
```
zenv v0.3.4
```

**With update check (up to date):**
```
zenv v0.3.4
You are on the latest version.
```

**With update check (update available):**
```
zenv v0.3.3
Latest: v0.3.4 (update available)
Changelog: https://github.com/zorl-engine/zorath-env/blob/main/CHANGELOG.md
Releases: https://github.com/zorl-engine/zorath-env/releases
Run: cargo install zorath-env --force
```

---

## Global Options

| Option | Description |
|--------|-------------|
| `--help`, `-h` | Show help message |
| `--version`, `-V` | Show version |

```bash
zenv --help
zenv --version
zenv check --help
zenv docs --help
zenv init --help
zenv diff --help
zenv example --help
zenv completions --help
zenv version --help
```

---

[Back to Home](Home) | [Previous: Schema Format](Schema-Format) | [Next: CI Integration](CI-Integration)
