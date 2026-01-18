# Schema Format

The `env.schema.json` file defines your environment variables, their types, requirements, and documentation.

## Basic Structure

```json
{
  "VARIABLE_NAME": {
    "type": "string",
    "required": true,
    "default": "value",
    "description": "What this variable does"
  }
}
```

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes | The data type (see below) |
| `required` | boolean | No | Whether the variable must be present (default: false) |
| `default` | any | No | Default value if not provided |
| `description` | string | No | Human-readable description |
| `values` | array | Only for enum | Allowed values for enum type |
| `validate` | object | No | Custom validation rules (see below) |

## Supported Types

### `string`

Any text value.

```json
{
  "API_KEY": {
    "type": "string",
    "required": true,
    "description": "Your API key"
  }
}
```

### `int`

Integer numbers (no decimals).

```json
{
  "PORT": {
    "type": "int",
    "required": false,
    "default": 3000,
    "description": "HTTP server port"
  }
}
```

**Valid:** `3000`, `8080`, `0`, `-1`
**Invalid:** `3.14`, `three`, `3000.0`

### `float`

Decimal numbers.

```json
{
  "RATE_LIMIT": {
    "type": "float",
    "required": false,
    "default": 1.5,
    "description": "Requests per second"
  }
}
```

**Valid:** `3.14`, `1.0`, `100`, `-0.5`
**Invalid:** `pi`, `3,14`

### `bool`

Boolean true/false values.

```json
{
  "DEBUG": {
    "type": "bool",
    "required": false,
    "default": false,
    "description": "Enable debug mode"
  }
}
```

**Valid:** `true`, `false`, `1`, `0`, `yes`, `no`, `TRUE`, `False` (case-insensitive)
**Invalid:** `enabled`, `maybe`, `on`

### `url`

Valid URL format.

```json
{
  "DATABASE_URL": {
    "type": "url",
    "required": true,
    "description": "PostgreSQL connection string"
  }
}
```

**Valid:** `https://example.com`, `postgres://user:pass@localhost:5432/db`
**Invalid:** `not-a-url`, `example.com` (missing protocol)

### `enum`

One of a predefined set of values.

```json
{
  "NODE_ENV": {
    "type": "enum",
    "values": ["development", "staging", "production"],
    "required": true,
    "default": "development",
    "description": "Runtime environment"
  }
}
```

**Valid:** `development`, `staging`, `production`
**Invalid:** `dev`, `prod`, `DEVELOPMENT`

## Complete Example

```json
{
  "DATABASE_URL": {
    "type": "url",
    "required": true,
    "description": "PostgreSQL connection string"
  },
  "REDIS_URL": {
    "type": "url",
    "required": false,
    "description": "Redis connection for caching"
  },
  "PORT": {
    "type": "int",
    "required": false,
    "default": 3000,
    "description": "HTTP server port"
  },
  "NODE_ENV": {
    "type": "enum",
    "values": ["development", "staging", "production"],
    "required": true,
    "default": "development",
    "description": "Runtime environment"
  },
  "DEBUG": {
    "type": "bool",
    "required": false,
    "default": false,
    "description": "Enable debug logging"
  },
  "API_KEY": {
    "type": "string",
    "required": true,
    "description": "External API key"
  },
  "RATE_LIMIT": {
    "type": "float",
    "required": false,
    "default": 10.0,
    "description": "Requests per second limit"
  }
}
```

## Validation Rules

Add custom validation constraints with the `validate` field:

### For `int` type

| Rule | Description |
|------|-------------|
| `min` | Minimum value (inclusive) |
| `max` | Maximum value (inclusive) |

```json
{
  "PORT": {
    "type": "int",
    "validate": {
      "min": 1024,
      "max": 65535
    },
    "description": "Server port (unprivileged range)"
  }
}
```

### For `float` type

| Rule | Description |
|------|-------------|
| `min_value` | Minimum value (inclusive) |
| `max_value` | Maximum value (inclusive) |

```json
{
  "RATE": {
    "type": "float",
    "validate": {
      "min_value": 0.0,
      "max_value": 1.0
    },
    "description": "Rate between 0 and 1"
  }
}
```

### For `string` type

| Rule | Description |
|------|-------------|
| `min_length` | Minimum string length |
| `max_length` | Maximum string length |
| `pattern` | Regex pattern to match |

```json
{
  "API_KEY": {
    "type": "string",
    "validate": {
      "min_length": 32,
      "pattern": "^sk_"
    },
    "description": "API key (must start with sk_ and be at least 32 chars)"
  }
}
```

## Schema Inheritance

Schemas can extend other schemas using the `extends` field. Child schemas inherit all variables from the parent and can override or add new ones.

### Basic Example

**base.schema.json:**
```json
{
  "DATABASE_URL": {
    "type": "url",
    "required": true,
    "description": "Database connection"
  },
  "DEBUG": {
    "type": "bool",
    "default": false
  }
}
```

**production.schema.json:**
```json
{
  "extends": "base.schema.json",
  "REDIS_URL": {
    "type": "url",
    "required": true,
    "description": "Redis for caching"
  },
  "DEBUG": {
    "type": "bool",
    "default": false,
    "description": "Always disabled in production"
  }
}
```

The production schema will have: `DATABASE_URL`, `DEBUG` (overridden), and `REDIS_URL`.

### Multi-Level Inheritance

Schemas can form inheritance chains:

```
base.schema.json
    |
    +-- common.schema.json (extends base)
            |
            +-- production.schema.json (extends common)
```

Circular inheritance is detected and will produce an error.

### Remote Schema Inheritance

Schemas can extend remote URLs (HTTPS only):

```json
{
  "extends": "https://example.com/base.schema.json",
  "LOCAL_VAR": { "type": "string" }
}
```

Remote schemas are cached for 1 hour. Use `--no-cache` to force a fresh fetch.

## Remote Schemas

Load schemas directly from HTTPS URLs:

```bash
zenv check --schema https://example.com/env.schema.json
zenv docs --schema https://raw.githubusercontent.com/org/repo/main/env.schema.json
```

**Features:**
- HTTPS only (HTTP rejected for security)
- Automatic caching with 1-hour TTL
- `--no-cache` flag to bypass cache
- Remote schemas can extend other remote schemas

**Cache location:**
- Windows: `%LOCALAPPDATA%\zorath-env\cache\`
- Unix: `~/.cache/zorath-env/`

## Documentation Output

When you run `zenv docs`, validation rules are included in the output:

```markdown
## `PORT`
- Type: `int` (optional)
- Default: `3000`
- Validation: min=1024, max=65535

HTTP server port
```

This makes documentation automatically reflect your validation constraints.

## Type-Aware Placeholders

When generating `.env.example` with `zenv example`, smart placeholders are used based on key names:

| Key Pattern | Placeholder |
|-------------|-------------|
| `PORT`, `*_PORT` | `3000` |
| `DATABASE_URL` | `postgres://user:password@localhost:5432/dbname` |
| `REDIS_*` | `redis://localhost:6379` |
| `*_API_KEY` | `your_api_key_here` |
| `*_SECRET` | `your_secret_here` |
| `*_TOKEN` | `your_token_here` |
| `NODE_ENV` | `development` |

## Best Practices

1. **Always add descriptions** - Future you will thank you
2. **Set sensible defaults** - Make local dev easy
3. **Mark secrets as required** - Catch missing credentials early
4. **Use enums for fixed options** - Prevent typos in environment names
5. **Keep schema in version control** - It's your source of truth

## Validation Errors

When validation fails, zenv reports specific errors:

| Error | Meaning |
|-------|---------|
| `missing (required)` | Required variable not found in .env |
| `expected X, got 'Y'` | Type mismatch |
| `expected one of [...]` | Enum value not in allowed list |
| `not in schema (unknown key)` | Variable in .env but not in schema |

---

[Back to Home](Home) | [Previous: Quick Start](Quick-Start) | [Next: Commands](Commands)
