# Quick Start

These examples target **v0.3.13**. [Install zenv](Installation) and work in a new directory so existing configuration is preserved.

## 1. Define the schema

Save this as `env.schema.json`:

```json
{
  "DATABASE_URL": {
    "type": "url",
    "required": true,
    "description": "Database connection URL",
    "secret": true
  },
  "PORT": {
    "type": "int",
    "default": 3000,
    "validate": { "min": 1024, "max": 65535 }
  },
  "DEBUG": { "type": "bool", "default": false }
}
```

## 2. Create the env file

Save this nonproduction example as `.env`:

```dotenv
DATABASE_URL=postgres://localhost:5432/example
PORT=3000
DEBUG=false
```

Use your real local values when configuring an application, and keep real env files and backups out of Git. Schema defaults are generation/repair metadata: `check` does not fill missing values or inject them into your process. A valid schema default allows a required key to be absent during `check`, but your application must still supply or implement that fallback.

## 3. Validate

```bash
zenv check --env .env --schema env.schema.json
zenv check --env .env --schema env.schema.json --detect-secrets --format json
```

Both examples exit 0 with this fixture. Change `PORT` to `invalid` to see a validation failure (exit 1), then restore it. Secret findings and warning-severity issues can coexist with exit 0: inspect `warnings`, `duplicate_warnings`, and `secret_warnings` as well as `valid` in JSON output.

## 4. Generate docs and a shareable example

```bash
zenv docs --schema env.schema.json > ENVIRONMENT.md
zenv example --schema env.schema.json --output .env.example --include-defaults
zenv check --env .env.example --schema env.schema.json
```

Review the generated example before committing it. Defaults may contain sensitive values; do not publish real credentials. Typed placeholders cover common constraints, but arbitrary regex rules can need manual completion. A generated placeholder is not a usable credential.

## Starting from existing files or a framework

Instead of writing a schema manually, infer a new schema from an existing reviewed `.env.example`:

```bash
zenv init --example .env.example --schema generated.schema.json
```

Or use one of six presets:

```bash
zenv init --list-presets
zenv init --preset nextjs --schema nextjs.schema.json
```

Presets: `nextjs`, `rails`, `django`, `fastapi`, `express`, `laravel`. Review inferred types and requirements before adopting a generated schema. Do not overwrite an existing schema unintentionally.

## Daily workflow

```bash
zenv doctor
zenv check --watch
zenv scan --path src --show-unused --show-paths --format json
zenv diff .env.local .env.production --schema env.schema.json --format json
zenv fix --dry-run
```

Watch continues until interrupted. Scanning finds recognizable source-code references, not every dynamic lookup. Diff honors supplied schema secret declarations. After reviewing a repair preview, `zenv fix` adds missing required keys and creates a local backup; `--remove-unknown` also removes undeclared keys. Repair cannot choose your credentials or correct arbitrary invalid values.

## Discovery and parsing

Default schema discovery tries `env.schema.json`, then `env.schema.yaml`, then `env.schema.yml`. `--schema` and `.zenvrc` can select another file. When the selected env name is the default `.env` and absent, fallback tries `.env.local`, `.env.development`, then `.env.development.local`; a different explicit missing path is an error.

The parser supports comments, `export KEY=value`, quoted multiline values, and double-quoted escapes. Interpolation of `$VAR` and `${VAR}` happens after parsing, including in single-quoted values; single quotes are not a literal-interpolation escape. See [FAQ](FAQ) before sharing files with tools that use different dotenv semantics.

[Home](Home) | [Schema Format](Schema-Format) | [Commands](Commands) | [CI Integration](CI-Integration)
