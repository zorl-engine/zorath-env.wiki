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

**Valid:** `true`, `false`, `1`, `0`, `yes`, `no`
**Invalid:** `TRUE`, `False`, `enabled`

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
