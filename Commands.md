# Commands

zenv has six commands: `check`, `docs`, `init`, `version`, `completions`, and `example`.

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
| `--schema <PATH>` | Path to schema file | `env.schema.json` |
| `--allow-missing-env` | Allow missing .env file (validates schema defaults/required only) | `true` |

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

# Require .env file to exist (fail if missing)
zenv check --allow-missing-env=false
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
```

When unknown variables are found in your `.env` that are not in the schema, zenv will show a helpful tip suggesting you update your schema.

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
| `--schema <PATH>` | Path to schema file | `env.schema.json` |
| `--format <FORMAT>` | Output format: `markdown`, `md`, or `json` | `markdown` |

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

# Save JSON to file
zenv docs --format json > schema-docs.json
```

### Output Format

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

Creates a schema from an example .env file.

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

# Both custom
zenv init --example .env.sample --schema schemas/env.json
```

### How It Works

1. Reads each line from the example file
2. Parses `KEY=value` pairs
3. Infers types from values:
   - Numbers without decimals -> `int`
   - Numbers with decimals -> `float`
   - `true`/`false`/`1`/`0` -> `bool`
   - URLs (http://, https://) -> `url`
   - Everything else -> `string`
4. Marks all variables as `required: true`
5. Writes the schema file

### Output

```
zenv: wrote schema to env.schema.json
```

### Type Inference Examples

| Value in .env.example | Inferred Type |
|-----------------------|---------------|
| `PORT=3000` | int |
| `RATE=1.5` | float |
| `DEBUG=true` | bool |
| `ENABLED=0` | bool |
| `URL=https://example.com` | url |
| `NAME=myapp` | string |

### After Running Init

The generated schema is a starting point. You should:

1. Review inferred types (some might need adjustment)
2. Add descriptions to each variable
3. Set appropriate `required` values
4. Add `default` values where needed
5. Convert strings to `enum` where applicable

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
zenv v0.3.1
```

**With update check (up to date):**
```
zenv v0.3.1
You are on the latest version.
```

**With update check (update available):**
```
zenv v0.3.0
Latest: v0.3.1 (update available)
Run: cargo install zorath-env --force
```

---

## zenv completions

Generates shell completions for bash, zsh, fish, and PowerShell.

### Usage

```bash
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
# Generate bash completions
zenv completions bash > /etc/bash_completion.d/zenv

# Generate zsh completions
zenv completions zsh > ~/.zfunc/_zenv

# Generate fish completions
zenv completions fish > ~/.config/fish/completions/zenv.fish

# Generate PowerShell completions
zenv completions powershell > zenv.ps1

# Or evaluate directly in current shell
eval "$(zenv completions bash)"
```

### Output

Outputs the completion script to stdout. Redirect to appropriate file for your shell.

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
| `--output <PATH>` | Output file path (stdout if not specified) | stdout |
| `--include-defaults` | Include default values in generated file | `false` |

### Examples

```bash
# Output to terminal
zenv example

# Write to file
zenv example --output .env.example

# Include default values
zenv example --include-defaults

# Custom schema, write to file with defaults
zenv example --schema config/env.schema.json --output .env.example --include-defaults
```

### Output Format

```env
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

With `--include-defaults`:

```env
# DATABASE_URL (url, required)
DATABASE_URL=

# NODE_ENV (enum: development, staging, production, required)
NODE_ENV=development

# PORT (int, optional)
PORT=3000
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
zenv version --help
```

---

[Back to Home](Home) | [Previous: Schema Format](Schema-Format) | [Next: CI Integration](CI-Integration)
