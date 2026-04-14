# Quick Start

Get zenv up and running in three steps.

## Step 1: Install

```bash
cargo install zorath-env
```

Or download a [pre-built binary](https://github.com/zorl-engine/zorath-env/releases/latest).

## Step 2: Create a Schema

### Option A: Auto-generate from .env.example

If you have a `.env.example` file:

```bash
zenv init
```

This creates `env.schema.json` with inferred types.

### Option A2: Use a framework preset

```bash
# List available presets
zenv init --list-presets

# Use a preset
zenv init --preset nextjs
zenv init --preset rails
zenv init --preset django
```

Available presets: nextjs, rails, django, fastapi, express, laravel.

### Option B: Write manually

Create `env.schema.json`:

```json
{
  "DATABASE_URL": {
    "type": "url",
    "required": true,
    "description": "PostgreSQL connection string"
  },
  "PORT": {
    "type": "int",
    "required": false,
    "default": 3000,
    "description": "HTTP server port"
  },
  "DEBUG": {
    "type": "bool",
    "required": false,
    "default": false,
    "description": "Enable debug mode"
  }
}
```

## Step 3: Validate

```bash
zenv check
```

**Success:**
```
zenv: OK
```

**Errors:**
```
zenv check failed:

- DATABASE_URL: expected url, got 'not-a-url'
- PORT: expected int, got 'three thousand'
- API_KEY: missing (required)
```

## Bonus Commands

### Generate documentation

```bash
zenv docs > ENVIRONMENT.md
```

### Generate .env.example from schema

```bash
zenv example --output .env.example
```

### Check for accidentally committed secrets

```bash
zenv check --detect-secrets
```

### Compare two .env files

```bash
zenv diff .env.development .env.production
```

## File Structure

| File | Purpose |
|------|---------|
| `.env` | Actual environment variables (gitignored) |
| `.env.example` | Template for developers (committed) |
| `env.schema.json` | Schema - source of truth (committed) |

### Env File Fallback

When `.env` doesn't exist, zenv automatically tries:

1. `.env.local`
2. `.env.development`
3. `.env.development.local`

Useful for Next.js and similar frameworks.

## .env Syntax

### Comments

```env
# Full-line comment
DATABASE_URL=postgres://localhost/db  # inline comment
```

### Export prefix

```env
export DATABASE_URL=postgres://localhost/db
export NODE_ENV=development
```

### Variable interpolation

```env
BASE_URL=https://api.example.com
API_ENDPOINT=${BASE_URL}/v2
```

## Custom Paths

```bash
# Custom .env location
zenv check --env .env.production

# Custom schema location
zenv check --schema config/env.schema.json

# Custom example file for init
zenv init --example .env.template
```

## Next Steps

- [Schema Format](Schema-Format) - Learn the full schema syntax
- [Commands](Commands) - All available commands
- [CI Integration](CI-Integration) - Automate validation in your pipeline

---

[Back to Home](Home) | [Previous: Installation](Installation) | [Next: Schema Format](Schema-Format)
