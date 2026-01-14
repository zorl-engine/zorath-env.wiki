# Quick Start

Get zenv running in 3 steps.

## Step 1: Install

```bash
cargo install zorath-env
```

## Step 2: Create a Schema

If you have a `.env.example` file:

```bash
zenv init
```

This creates `env.schema.json` with inferred types from your `.env.example`.

**Or create manually:**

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

**Success output:**
```
zenv: OK
```

**Error output:**
```
zenv check failed:

- DATABASE_URL: expected url, got 'not-a-url'
- PORT: expected int, got 'three thousand'
- API_KEY: missing (required)
```

## Bonus: Generate Documentation

```bash
zenv docs > ENVIRONMENT.md
```

Creates a Markdown file documenting all your environment variables.

## File Locations

By default, zenv looks for:

| File | Purpose |
|------|---------|
| `.env` | Your actual environment variables |
| `.env.example` | Template for new developers |
| `env.schema.json` | The schema (source of truth) |

### Env File Fallback

If `.env` doesn't exist, zenv automatically checks:

1. `.env.local`
2. `.env.development`
3. `.env.development.local`

This is useful for Next.js and other frameworks that use `.env.local` for secrets.

## .env File Syntax

### Comments

Full-line and inline comments are supported:

```env
# This is a full-line comment
DATABASE_URL=postgres://localhost/db  # inline comment
```

### Export Prefix

Shell-style export prefix is supported for compatibility:

```env
export DATABASE_URL=postgres://localhost/db
export NODE_ENV=development
```

## Custom Paths

Override default paths:

```bash
# Custom .env location
zenv check --env .env.production

# Custom schema location
zenv check --schema config/env.schema.json

# Custom example file for init
zenv init --example .env.template
```

## Next Steps

- [Learn the schema format](Schema-Format)
- [Explore all commands](Commands)
- [Set up CI integration](CI-Integration)
- [Full documentation at zorl.cloud](https://zorl.cloud/zenv/docs)

---

[Back to Home](Home) | [Previous: Installation](Installation) | [Next: Schema Format](Schema-Format)
