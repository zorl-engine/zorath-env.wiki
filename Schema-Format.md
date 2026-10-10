# Schema Format

This reference describes **v0.3.13**. Schemas are JSON or YAML objects mapping environment variable names to definitions. `extends` and `extends_hash` are reserved top-level inheritance fields.

## JSON example

```json
{
  "DATABASE_URL": { "type": "url", "required": true, "secret": true },
  "PORT": { "type": "int", "default": 3000, "validate": { "min": 1024, "max": 65535 } },
  "DEBUG": { "type": "bool", "default": false },
  "LOG_LEVEL": { "type": "enum", "values": ["debug", "info", "warn", "error"], "default": "info" },
  "LABEL": { "description": "Optional application label" }
}
```

## YAML example

Save as `env.schema.yaml` or `env.schema.yml`:

```yaml
DATABASE_URL:
  type: url
  required: true
  secret: true
PORT:
  type: int
  default: 3000
  validate:
    min: 1024
    max: 65535
DEBUG:
  type: bool
  default: false
LOG_LEVEL:
  type: enum
  values: [debug, info, warn, error]
  default: info
```

Default discovery prefers JSON, then `.yaml`, then `.yml`. An explicitly selected path takes precedence. Local filenames need a recognized extension; remote URLs use their path extension and otherwise default to JSON.

## Variable fields

| Field | Type | Meaning |
|---|---|---|
| `type` | string | One of the types below; defaults to `string` |
| `required` | boolean | Require the env value; defaults to `false` |
| `description` | string | Human-readable documentation |
| `values` | array of strings | Required, nonempty allowed list for `enum`; invalid on other types |
| `default` | string, number, or boolean | Validated metadata for docs, examples, and repair |
| `validate` | object | Type-specific rules below |
| `secret` | boolean | `true` declares sensitive output; `false` opts out of secret detection |
| `severity` | string | `error` (default) or `warning` |

Defaults must satisfy their type and rules. Null, arrays, and objects are not valid defaults. Unknown variable fields and rule names are rejected. `check` accepts an absent required key when it has a valid schema default, but does not write that value into the env file or inject it into your application. `--allow-missing-env` allows schema-only validation when the selected env file does not exist; it does not prove a deployment has its required values.

## Supported types

| Type | Accepted shape |
|---|---|
| `string` | String, with optional string rules |
| `int` | Signed 64-bit integer |
| `float` | Finite floating-point number; NaN/infinity rejected |
| `bool` | `true`, `false`, `1`, `0`, `yes`, `no` (case-insensitive) |
| `url` | Parseable absolute URL, including schemes such as `postgres` |
| `enum` | Exact member of the declared `values` list |
| `uuid` | Hexadecimal `8-4-4-4-12` form; not restricted to UUID v4 |
| `email` | Common email-address syntax, not deliverability verification |
| `ipv4` | IPv4 address |
| `ipv6` | IPv6 address, including valid compressed forms |
| `semver` | Semantic version, including valid prerelease/build metadata |
| `port` | Integer port from 1 to 65535 |
| `date` | Valid calendar date in `YYYY-MM-DD` form |
| `hostname` | Hostname syntax, not a DNS existence check |

## Validation rules

Rules apply only to their listed type:

| Type | Allowed rules |
|---|---|
| `int` | `min`, `max` (inclusive integer bounds) |
| `float` | `min_value`, `max_value` (inclusive finite bounds) |
| `string` | `min_length`, `max_length`, `pattern` (Rust regex) |

```json
{
  "WORKERS": { "type": "int", "validate": { "min": 1, "max": 32 } },
  "SAMPLE_RATE": { "type": "float", "validate": { "min_value": 0.0, "max_value": 1.0 } },
  "REGION": { "type": "string", "validate": { "min_length": 2, "max_length": 20, "pattern": "^[a-z-]+$" } }
}
```

Bounds with minimum greater than maximum, invalid regexes, and rules incompatible with the type are schema errors. For example, `port` has built-in range validation and does not accept `min`/`max`; use `int` for a custom integer range. `starts_with`, `ends_with`, and severity `info` are not supported.

## Severity

```json
{
  "DATABASE_URL": { "type": "url", "required": true },
  "ANALYTICS_ID": { "type": "string", "required": true, "severity": "warning" }
}
```

Missing or invalid `ANALYTICS_ID` is a nonblocking warning. Invalid schema definitions remain schema errors. Secret-detection and duplicate-key findings are also warnings; a zero exit code does not mean there were no findings.

## Secret declarations

`"secret": true` forces masking in schema-aware diagnostics, diff, fix previews, and masked MCP env output. `diff` must receive the schema. `"secret": false` skips secret detection for that variable; it does not turn off every output mask. Detection and masking are heuristic, so review output before publication.

Exports carry real values. Raw schemas and generated docs can carry defaults, and `example --include-defaults` can copy them. Use reviewed placeholder defaults, not real credentials.

## Schema inheritance

Save a parent as `base.schema.json`:

```json
{
  "PORT": { "type": "int", "default": 3000 },
  "LOG_LEVEL": { "type": "enum", "values": ["info", "debug"], "default": "info" }
}
```

Save the child in the same directory as `env.schema.json`:

```json
{
  "extends": "base.schema.json",
  "PORT": { "type": "int", "required": true, "validate": { "min": 1024, "max": 65535 } },
  "DEBUG": { "type": "bool", "default": false }
}
```

Children replace the complete definition of a same-named variable; individual fields are not merged. Cycles are rejected and inheritance is limited to 10 levels. Local parents must be relative paths contained within the child schema's directory after canonicalization; absolute paths and escapes outside that directory are rejected. Local schemas may also extend HTTPS URLs. Remote relative parents resolve against the child URL, and cross-origin inheritance produces a warning.

## Remote schemas and pins

```bash
zenv check --schema https://schemas.example.com/env.schema.json --verify-hash "$SCHEMA_SHA256"
```

This is a URL template: supply a real public endpoint and set `SCHEMA_SHA256` to its digest obtained from a trusted source. Prefer the full 64 hexadecimal SHA-256 characters; prefixes need at least 32 hex characters. Short examples such as `abc123` are rejected. Both cached and fresh content are verified.

For inherited schemas, add an `extends_hash` string beside `extends` containing the immediate parent's digest. Each inherited parent needs its own pin when the root is pinned; the root hash is not reused for its parent. `extends_hash` without `extends` is invalid. Changing a parent requires reviewing and updating its pin and then the digest of any child whose contents changed.

Only HTTPS remote schemas are accepted. Fetches reject private/nonpublic destinations at connection time, ignore environment proxy variables, and do not follow redirects. Custom trust roots do not override those destination restrictions:

```bash
zenv check --schema https://schemas.example.com/env.schema.json --verify-hash "$SCHEMA_SHA256" --ca-cert certificates/company-ca.pem
```

The CA file must be PEM. Proxy-only or private-network schema services need a local reviewed schema copy for this release.

## Cache behavior

Remote schemas are cached for one hour. The default network rate limit is 60 seconds per URL; a fresh valid cache entry remains usable during that window. `.zenvrc` can set `rate_limit_seconds` (0 disables rate limiting). `--no-cache` bypasses both cache and rate limiting.

```bash
zenv cache list
zenv cache stats
zenv cache clear https://schemas.example.com/env.schema.json
```

URL-specific clearing removes cached content and associated rate-limit metadata. See [Commands](Commands) for full cache/config usage.

[Home](Home) | [Quick Start](Quick-Start) | [Commands](Commands)
