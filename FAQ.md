# FAQ

Frequently asked questions about zenv.

---

## General

### What is zenv?

zenv is a command-line tool that validates `.env` files against JSON or YAML schemas. It ensures your environment variables have the correct types, required fields are present, and generates documentation.

### Why not just use dotenv?

dotenv loads environment variables but doesn't validate them. zenv validates before your app runs, catching configuration errors early.

| Tool | Loads vars | Validates types | Generates docs |
|------|-----------|-----------------|----------------|
| dotenv | Yes | No | No |
| zenv | No | Yes | Yes |

They're complementary: use dotenv to load, zenv to validate.

### Does zenv work with my programming language?

Yes! zenv is language-agnostic. It validates `.env` files (plain text) against JSON schemas. Works with:

- Node.js
- Python
- Go
- Ruby
- Rust
- Java
- PHP
- Any language that uses .env files

### Why Rust?

- **Single binary** - No runtime dependencies
- **Fast** - Validates in milliseconds
- **Portable** - Works on Linux, macOS, Windows
- **Reliable** - Memory-safe, no crashes

### Does zenv send data anywhere?

No. zenv runs entirely locally. No uploads, no secret fetching, no analytics, no phoning home.

---

## Installation

### How do I install zenv?

**Easiest (no Rust needed):**
Download from [Releases](https://github.com/zorl-engine/zorath-env/releases/latest)

**With Rust:**
```bash
cargo install zorath-env
```

### I don't have Rust. Can I still use zenv?

Yes! Download pre-built binaries from the [Releases page](https://github.com/zorl-engine/zorath-env/releases/latest). Available for Linux, macOS (Intel & ARM), and Windows.

### How do I update zenv?

```bash
cargo install zorath-env --force
```

Or download the latest release.

### How do I check for updates?

```bash
zenv version --check-update
```

---

## Usage

### Where should env.schema.json go?

In your project root, next to `.env` and `.env.example`:

```
my-project/
  .env              # Actual env (gitignored)
  .env.example      # Template (committed)
  env.schema.json   # Schema (committed)
  package.json
```

### Should I commit env.schema.json?

Yes! It's your source of truth. Commit it so all team members and CI use the same validation.

### Should I commit .env?

No. Never commit `.env` - it contains secrets. Commit `.env.example` instead.

### How do I validate different environments?

Use the `--env` flag:

```bash
zenv check --env .env.development
zenv check --env .env.staging
zenv check --env .env.production
```

### How do I compare two .env files?

Use the `diff` command:

```bash
zenv diff .env.development .env.production
```

Add `--schema` to also check schema compliance:

```bash
zenv diff .env.dev .env.prod --schema env.schema.json
```

---

## Secret Detection

### How do I detect secrets in my .env files?

Use the `--detect-secrets` flag:

```bash
zenv check --detect-secrets
```

### What secrets does zenv detect?

- AWS Access Keys and Secret Keys
- Stripe API keys (`sk_live_`, `sk_test_`, etc.)
- GitHub tokens (`ghp_`, `gho_`, `ghs_`, `ghr_`)
- GitLab tokens (`glpat-`)
- Slack tokens (`xoxb-`, `xoxp-`, etc.)
- Google API keys (`AIza...`)
- Heroku, SendGrid, Twilio, Mailchimp API keys
- npm tokens (`npm_...`)
- Private key headers (RSA, SSH, PGP)
- JWT tokens
- URLs with embedded passwords
- High-entropy strings (possible secrets)

### What should I do if secrets are detected?

1. Don't commit the file with real secrets
2. Replace real values with placeholders in `.env.example`
3. Use environment variables or secret managers for real values
4. Add `.env` to `.gitignore`

### Does secret detection upload my secrets anywhere?

No. All detection happens locally. Nothing is sent anywhere.

---

## Schema

### What types does zenv support?

zenv supports 14 types:

**Core types:**
| Type | Description | Example |
|------|-------------|---------|
| `string` | Any text | `API_KEY=abc123` |
| `int` | Integer | `PORT=3000` |
| `float` | Decimal | `RATE=1.5` |
| `bool` | Boolean | `DEBUG=true` |
| `url` | Valid URL | `DB=postgres://...` |
| `enum` | One of values | `ENV=production` |

**Specialized types:**
| Type | Description | Example |
|------|-------------|---------|
| `uuid` | UUID v4 | `ID=550e8400-e29b-41d4-a716-446655440000` |
| `email` | Email address | `ADMIN=admin@example.com` |
| `ipv4` | IPv4 address | `HOST=192.168.1.1` |
| `ipv6` | IPv6 address | `IPV6=::1` |
| `semver` | Semantic version | `VERSION=1.0.0` |
| `port` | Port (1-65535) | `PORT=8080` |
| `date` | ISO date | `DATE=2024-01-15` |
| `hostname` | Hostname | `HOST=api.example.com` |

### How do I make a variable optional?

Set `required: false` (or omit it - false is the default):

```json
{
  "OPTIONAL_VAR": {
    "type": "string",
    "required": false
  }
}
```

### How do I set a default value?

```json
{
  "PORT": {
    "type": "int",
    "default": 3000
  }
}
```

### How do I restrict to specific values?

Use the `enum` type:

```json
{
  "LOG_LEVEL": {
    "type": "enum",
    "values": ["debug", "info", "warn", "error"]
  }
}
```

### How does schema inheritance work?

Use `extends`:

```json
{
  "extends": "base.schema.json",
  "EXTRA_VAR": { "type": "string" }
}
```

### How do I use remote schemas?

Fetch from HTTPS URLs:

```bash
zenv check --schema https://example.com/env.schema.json
```

Cache is automatic (1-hour TTL). Use `--no-cache` to bypass.

### How do I verify remote schema integrity?

Use `--verify-hash` with the SHA-256 hash:

```bash
zenv check --schema https://example.com/schema.json --verify-hash abc123def456...
```

Hash prefix matching (16+ chars) is supported for convenience.

### How do I use schemas from internal HTTPS servers?

Use `--ca-cert` with your corporate CA certificate:

```bash
zenv check --schema https://internal.corp/schema.json --ca-cert /path/to/ca.pem
```

The certificate must be in PEM format.

### Why am I getting "rate limited" errors?

Remote schemas have a 60-second rate limit per URL to prevent excessive fetching. Options:

1. Wait for the rate limit to expire
2. Use `--no-cache` to bypass (fetches fresh but ignores rate limit)
3. Increase in `.zenvrc`: `"rate_limit_seconds": 120`
4. Disable: `"rate_limit_seconds": 0`

---

## .env Features

### How does variable interpolation work?

Reference other variables with `${VAR}` or `$VAR`:

```env
BASE_URL=https://api.example.com
API_ENDPOINT=${BASE_URL}/v2
```

### Can I use multiline values?

Yes, with quoted strings:

```env
SSH_KEY="-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEA...
-----END RSA PRIVATE KEY-----"
```

### What escape sequences work?

In double-quoted strings: `\n`, `\t`, `\r`, `\\`, `\"`

Single-quoted strings are literal (no escape processing).

---

## Troubleshooting

### "zenv: command not found"

Add cargo bin to your PATH:

```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

### "No such file: .env"

Specify the file explicitly:

```bash
zenv check --env .env.example
```

### "No such file: env.schema.json"

Create a schema:

```bash
zenv init
```

### Validation fails but my app works

Your app might use defaults or ignore type mismatches. zenv is stricter - that's the point! Fix the .env to match the schema.

---

## Configuration

### What global flags are available?

All commands support these global flags:

| Flag | Description |
|------|-------------|
| `--config <PATH>` | Custom config file path |
| `--verbose` | Show verbose diagnostic output |
| `--quiet` | Suppress all diagnostic output |
| `--no-color` | Disable colored output |

The `--no-color` flag also respects the `NO_COLOR` environment variable and the `no_color` setting in `.zenvrc`.

### What is .zenvrc?

`.zenvrc` is a JSON configuration file for persistent project settings. Place it in your project root:

```json
{
  "schema": "env.schema.json",
  "env": ".env",
  "allow_missing_env": false,
  "format": "text",
  "no_color": false,
  "rate_limit_seconds": 60
}
```

CLI flags always take precedence over `.zenvrc` values. zenv searches the current directory and parent directories for `.zenvrc`.

### How do I use framework presets?

Use `zenv init --preset` to generate a schema tailored to your framework:

```bash
zenv init --preset nextjs
zenv init --preset rails
zenv init --list-presets
```

Available presets: nextjs, rails, django, fastapi, express, laravel.

---

## Community & Support

### Where can I get help?

- **Reddit:** [r/zorath_env](https://www.reddit.com/r/zorath_env/)
- **GitHub Issues:** [Report bugs](https://github.com/zorl-engine/zorath-env/issues)
- **Documentation:** [zorl.cloud/zenv/docs](https://zorl.cloud/zenv/docs)

### How do I report a bug?

Open an issue: [github.com/zorl-engine/zorath-env/issues](https://github.com/zorl-engine/zorath-env/issues)

### How do I request a feature?

Open an issue or post on [r/zorath_env](https://www.reddit.com/r/zorath_env/).

### Can I contribute?

Yes! Fork the repo, make changes, submit a PR. See [CONTRIBUTING.md](https://github.com/zorl-engine/zorath-env/blob/main/CONTRIBUTING.md).

---

[Back to Home](Home) | [Previous: CI Integration](CI-Integration)
