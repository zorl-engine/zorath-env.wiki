# Schema Format

The schema file defines your environment variables, their types, requirements, and documentation.

**Supported formats:** JSON (`.json`) and YAML (`.yaml`, `.yml`)

## Basic Structure

**JSON:**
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

**YAML:**
```yaml
VARIABLE_NAME:
  type: string
  required: true
  default: value
  description: What this variable does
```

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes | Data type (14 types supported) |
| `required` | boolean | No | Is this variable required? (default: false) |
| `default` | any | No | Default value when not set |
| `description` | string | No | Human-readable description |
| `values` | array | For enum | Allowed values for enum type |
| `validate` | object | No | Validation constraints |
| `severity` | string | No | `error` (default) or `warning` |

## Supported Types

### string

Any text value.

```json
{
  "APP_NAME": {
    "type": "string",
    "default": "myapp"
  }
}
```

### int

Whole numbers (no decimals).

```json
{
  "PORT": {
    "type": "int",
    "default": 3000
  }
}
```

### float

Decimal numbers.

```json
{
  "RATE_LIMIT": {
    "type": "float",
    "default": 1.5
  }
}
```

### bool

Boolean values. Accepts: `true`, `false`, `1`, `0`, `yes`, `no` (case-insensitive).

```json
{
  "DEBUG": {
    "type": "bool",
    "default": false
  }
}
```

### url

Valid URL with protocol.

```json
{
  "DATABASE_URL": {
    "type": "url",
    "required": true
  }
}
```

### enum

One of a predefined set of values (case-sensitive).

```json
{
  "NODE_ENV": {
    "type": "enum",
    "values": ["development", "staging", "production"],
    "default": "development"
  }
}
```

### uuid

UUID version 4 format.

```json
{
  "SESSION_ID": {
    "type": "uuid",
    "required": true
  }
}
```

### email

Valid email address format.

```json
{
  "ADMIN_EMAIL": {
    "type": "email",
    "required": true
  }
}
```

### ipv4

IPv4 address in dotted decimal notation.

```json
{
  "SERVER_IP": {
    "type": "ipv4",
    "default": "127.0.0.1"
  }
}
```

### ipv6

IPv6 address in standard notation.

```json
{
  "IPV6_ADDR": {
    "type": "ipv6"
  }
}
```

### semver

Semantic version format (MAJOR.MINOR.PATCH).

```json
{
  "APP_VERSION": {
    "type": "semver",
    "default": "1.0.0"
  }
}
```

### port

Valid network port (1-65535).

```json
{
  "HTTP_PORT": {
    "type": "port",
    "default": "8080"
  }
}
```

### date

ISO 8601 date format (YYYY-MM-DD).

```json
{
  "RELEASE_DATE": {
    "type": "date"
  }
}
```

### hostname

Valid hostname or domain name.

```json
{
  "API_HOST": {
    "type": "hostname",
    "default": "localhost"
  }
}
```

## Validation Rules

Add constraints with the `validate` field.

### Integer validation

```json
{
  "PORT": {
    "type": "int",
    "validate": {
      "min": 1024,
      "max": 65535
    }
  }
}
```

### Float validation

```json
{
  "RATE": {
    "type": "float",
    "validate": {
      "min_value": 0.0,
      "max_value": 1.0
    }
  }
}
```

### String validation

```json
{
  "API_KEY": {
    "type": "string",
    "validate": {
      "min_length": 32,
      "max_length": 64,
      "pattern": "^sk_"
    }
  }
}
```

| Rule | Type | Description |
|------|------|-------------|
| `min` | int | Minimum value for int |
| `max` | int | Maximum value for int |
| `min_value` | float | Minimum value for float |
| `max_value` | float | Maximum value for float |
| `min_length` | int | Minimum string length |
| `max_length` | int | Maximum string length |
| `pattern` | string | Regex pattern for string |

## Severity Levels

Control whether validation failures block CI or just warn.

| Severity | Behavior |
|----------|----------|
| `error` | Fails validation (exit code 1) - **default** |
| `warning` | Reports issue but passes validation (exit code 0) |

```json
{
  "ANALYTICS_KEY": {
    "type": "string",
    "required": true,
    "severity": "warning",
    "description": "Optional analytics tracking key"
  }
}
```

Use warnings for:
- Optional configurations that should be reviewed
- Deprecated variables that still work
- Non-critical integrations

## Schema Inheritance

Extend a base schema using `extends`:

**base.schema.json:**
```json
{
  "DATABASE_URL": {
    "type": "url",
    "required": true
  }
}
```

**production.schema.json:**
```json
{
  "extends": "base.schema.json",
  "REDIS_URL": {
    "type": "url",
    "required": true
  }
}
```

- Child schemas inherit all parent variables
- Child can override parent variables
- Supports up to 10 levels of inheritance
- Circular references are detected and rejected

## Remote Schemas

Fetch schemas from HTTPS URLs for shared team configurations:

```bash
# Validate against remote schema
zenv check --schema https://example.com/env.schema.json

# Generate docs from remote schema
zenv docs --schema https://raw.githubusercontent.com/org/repo/main/env.schema.json

# Skip cache for fresh fetch
zenv check --schema https://example.com/env.schema.json --no-cache
```

**Features:**
- HTTPS only (HTTP rejected for security)
- Automatic caching with 1-hour TTL
- `--no-cache` flag to bypass cache
- Remote schemas can extend other remote schemas
- Relative URLs in `extends` resolved against parent schema URL

### Remote Schema Security

**Hash Verification** - Prevent tampering with SHA-256 verification:

```bash
# Verify schema integrity
zenv check --schema https://team.dev/schema.json --verify-hash abc123def456...

# Prefix matching supported (16+ chars)
zenv check --schema https://team.dev/schema.json --verify-hash abc123def456
```

Hash mismatches fail with a clear error showing expected vs actual hash.

**Custom CA Certificates** - For internal enterprise servers:

```bash
zenv check --schema https://internal.corp/env.schema.json --ca-cert /path/to/ca.pem
```

The certificate must be in PEM format.

**Rate Limiting** - Prevents excessive network requests:
- Default: 60 seconds between fetches per URL
- Cached content served within rate limit window
- `--no-cache` bypasses both cache and rate limit
- Configure in `.zenvrc`: `"rate_limit_seconds": 120` (or `0` to disable)

**Security Best Practices:**
1. Always use HTTPS URLs (HTTP is rejected)
2. Use `--verify-hash` for production schemas
3. Pin schema versions in URLs when possible
4. Store CA certificates securely
5. Review schema changes before accepting new hashes

## Complete Example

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
    "description": "HTTP server port",
    "validate": {
      "min": 1024,
      "max": 65535
    }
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
    "description": "External API key",
    "validate": {
      "min_length": 32,
      "pattern": "^sk_"
    }
  }
}
```

## Validation Error Messages

| Error | Meaning |
|-------|---------|
| `missing (required)` | Required variable not found |
| `expected X, got 'Y'` | Type mismatch |
| `expected one of [...]` | Invalid enum value |
| `value X is less than minimum Y` | Below min constraint |
| `value X is greater than maximum Y` | Above max constraint |
| `length X is less than minimum Y` | String too short |
| `length X is greater than maximum Y` | String too long |
| `does not match pattern` | Regex validation failed |
| `not in schema (unknown key)` | Variable not defined in schema |

## Best Practices

1. **Add descriptions** to every variable
2. **Set sensible defaults** for development
3. **Mark secrets as required** (no defaults for sensitive values)
4. **Use enum** for constrained values to prevent typos
5. **Commit the schema** to version control
6. **Use validation rules** for ports, lengths, patterns

---

[Back to Home](Home) | [Previous: Quick Start](Quick-Start) | [Next: Commands](Commands)
