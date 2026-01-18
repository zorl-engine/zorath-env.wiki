# FAQ

Frequently asked questions about zenv.

---

## General

### What is zenv?

zenv is a command-line tool that validates `.env` files against a JSON schema. It ensures your environment variables have the correct types, required fields are present, and generates documentation.

### Why not just use dotenv?

dotenv loads environment variables but doesn't validate them. zenv validates before your app runs, catching configuration errors early.

| Tool | Loads vars | Validates types | Generates docs |
|------|------------|-----------------|----------------|
| dotenv | Yes | No | No |
| zenv | No | Yes | Yes |

They're complementary - use dotenv to load, zenv to validate.

### Does zenv work with my programming language?

Yes! zenv is language-agnostic. It validates `.env` files (plain text) against JSON schemas. Use it with:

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

---

## Installation

### How do I install zenv?

**Easiest (no Rust needed):**
Download from [Releases](https://github.com/zorl-engine/zorath-env/releases/latest)

**With Rust:**
```bash
cargo install zorath-env
```

### I don't have Rust installed. Can I still use zenv?

Yes! Download pre-built binaries from the [Releases page](https://github.com/zorl-engine/zorath-env/releases/latest). Available for Linux, macOS (Intel & ARM), and Windows.

### How do I update zenv?

```bash
cargo install zorath-env --force
```

---

## Usage

### Where should I put env.schema.json?

In your project root, next to your `.env` and `.env.example` files.

```
my-project/
  .env              # Your actual env (gitignored)
  .env.example      # Template (committed)
  env.schema.json   # Schema (committed)
  package.json
  ...
```

### Should I commit env.schema.json to git?

Yes! The schema is your source of truth. Commit it so all team members and CI have the same validation rules.

### Should I commit .env to git?

No. Never commit `.env` - it contains secrets. Commit `.env.example` instead.

### How do I validate different environments?

Use the `--env` flag:

```bash
zenv check --env .env.development
zenv check --env .env.staging
zenv check --env .env.production
```

### What if I have variables that aren't in the schema?

zenv reports them as warnings:

```
- OLD_VAR: not in schema (unknown key)
```

This helps catch:
- Typos in variable names
- Leftover variables from old features
- Variables missing from the schema

---

## Schema

### What types does zenv support?

| Type | Description | Example |
|------|-------------|---------|
| `string` | Any text | `API_KEY=abc123` |
| `int` | Integer | `PORT=3000` |
| `float` | Decimal | `RATE=1.5` |
| `bool` | Boolean | `DEBUG=true` |
| `url` | Valid URL | `DB=postgres://...` |
| `enum` | One of values | `ENV=production` |

### How do I make a variable optional?

Set `required: false` (or omit it, as false is the default):

```json
{
  "OPTIONAL_VAR": {
    "type": "string",
    "required": false
  }
}
```

### How do I set a default value?

Use the `default` field:

```json
{
  "PORT": {
    "type": "int",
    "required": false,
    "default": 3000
  }
}
```

### How do I validate against a list of allowed values?

Use the `enum` type:

```json
{
  "LOG_LEVEL": {
    "type": "enum",
    "values": ["debug", "info", "warn", "error"]
  }
}
```

---

## New Features (v0.3.4)

### What is watch mode?

Watch mode (`--watch`) provides continuous validation during development:

```bash
zenv check --watch
```

Features:
- Monitors .env and schema files for changes
- Delta detection: only shows changed variables
- Timestamped output for clear tracking
- Terminal bell on errors

Press `Ctrl+C` to exit.

### How do I compare two .env files?

Use the `diff` command:

```bash
zenv diff .env.development .env.production
```

Options:
- `--schema` - Check both files against schema
- `--format json` - Machine-readable output

### How do I generate a .env.example from my schema?

Use the `example` command (reverse of `init`):

```bash
zenv example --output .env.example
```

Options:
- `--include-defaults` - Use schema defaults instead of placeholders
- `--schema` - Specify schema path

### What are type-aware placeholders?

When generating `.env.example`, zenv creates smart placeholder values:

| Key | Placeholder |
|-----|-------------|
| `PORT` | `3000` |
| `DATABASE_URL` | `postgres://user:password@localhost:5432/dbname` |
| `*_API_KEY` | `your_api_key_here` |
| `NODE_ENV` | `development` |

### What is smart description inference?

When running `zenv init`, descriptions are auto-generated from key names:

| Key | Description |
|-----|-------------|
| `STRIPE_API_KEY` | Stripe API key |
| `DATABASE_URL` | Database connection string |
| `PORT` | Port number for network service |

### How do I detect secrets in my .env file?

Use the `--detect-secrets` flag:

```bash
zenv check --detect-secrets
```

Detects AWS keys, Stripe tokens, JWT, private keys, and high-entropy strings.

### How do I use remote schemas?

Load schemas from HTTPS URLs:

```bash
zenv check --schema https://example.com/env.schema.json
```

Remote schemas are cached for 1 hour. Use `--no-cache` to force refresh.

### What happens with duplicate keys in .env?

zenv warns you with line numbers:

```
Warning: Duplicate key 'API_KEY' at line 15 (previously defined at line 3)
```

The last value wins, matching standard .env behavior.

### What are actionable tips?

When unknown keys are found, zenv suggests how to fix them:

```
Tip: 4 unknown keys found. To add them to your schema:
  zenv init --example .env --schema env.schema.json
```

---

## .env Features

### How does variable interpolation work?

Reference other variables using `${VAR}` or `$VAR` syntax:

```env
BASE_URL=https://api.example.com
API_ENDPOINT=${BASE_URL}/v2
GREETING=Hello $USER!
```

zenv expands references before validation. Circular references are detected and reported as errors.

### Can I use multiline values?

Yes! Use quoted strings for multiline values:

```env
SSH_KEY="-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEA...
-----END RSA PRIVATE KEY-----"

MESSAGE='Line 1
Line 2
Line 3'
```

### What escape sequences are supported?

In double-quoted strings:

| Escape | Result |
|--------|--------|
| `\n` | newline |
| `\t` | tab |
| `\r` | carriage return |
| `\\` | backslash |
| `\"` | double quote |

Single-quoted strings are literal (no escape processing).

### How do I add validation rules?

Use the `validate` field in your schema:

```json
{
  "PORT": {
    "type": "int",
    "validate": { "min": 1024, "max": 65535 }
  },
  "API_KEY": {
    "type": "string",
    "validate": { "min_length": 32, "pattern": "^sk_" }
  }
}
```

See [Schema Format - Validation Rules](Schema-Format#validation-rules) for details.

### How does schema inheritance work?

Use `extends` to inherit from a base schema:

```json
{
  "extends": "base.schema.json",
  "EXTRA_VAR": { "type": "string" }
}
```

Child schemas inherit all parent variables and can override them.

---

## Troubleshooting

### "zenv: command not found"

Make sure `~/.cargo/bin` is in your PATH:

```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

Add this to your `.bashrc` or `.zshrc`.

### "No such file: .env"

zenv looks for `.env` by default. If you don't have one, specify the file:

```bash
zenv check --env .env.example
```

### "No such file: env.schema.json"

Create a schema first:

```bash
zenv init
```

Or specify the path:

```bash
zenv check --schema path/to/schema.json
```

### Validation fails but my app works

Your app might be using defaults or ignoring type mismatches. zenv is stricter - that's the point! Fix the .env to match the schema.

---

## Contributing

### How do I report a bug?

Open an issue on GitHub: [zorl-engine/zorath-env/issues](https://github.com/zorl-engine/zorath-env/issues)

### How do I request a feature?

Open an issue or discussion on GitHub. We're actively developing and welcome feedback!

### Can I contribute code?

Yes! Fork the repo, make changes, and submit a PR. See the README for contribution guidelines.

---

## Support

- **GitHub Issues:** [Report bugs](https://github.com/zorl-engine/zorath-env/issues)

---

[Back to Home](Home) | [Previous: CI Integration](CI-Integration)
