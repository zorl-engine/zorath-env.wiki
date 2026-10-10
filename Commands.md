# Commands

Reference for **v0.3.13**: 14 commands. Run `zenv <command> --help` for the installed executable's option list. Paths below are examples; select files that exist in your project.

## Shared schema options

`check`, `diff`, `docs`, `example`, `export`, `doctor`, `fix`, and `scan` accept:

| Option | Purpose |
|---|---|
| `--schema <PATH_OR_URL>` | Select a JSON/YAML file or public HTTPS schema |
| `--no-cache [true/false]` | Bypass remote cache and rate limiting |
| `--verify-hash <HASH>` | Trusted SHA-256 digest: 64 hex characters, or a prefix of at least 32 |
| `--ca-cert <PATH>` | PEM trust roots for public HTTPS endpoints |

For commands that require a schema, default discovery tries `env.schema.json`, `.yaml`, then `.yml`; `.zenvrc` can select a different path. Schema selection is optional for `diff` (compliance/masking) and `export` (key filtering). [Schema Format](Schema-Format) explains inherited pins and network restrictions.

Boolean options with optional values accept a bare flag or `--flag=false` to override config. Other switches, such as `--watch` and `--dry-run`, are simple flags.

## zenv check

Validate env values, required keys, types, and rules. Unknown keys, duplicates, warning-severity issues, and secret findings are reported according to their category.

```bash
zenv check
zenv check --env .env.production --schema env.schema.json --format json
zenv check --detect-secrets --format json
zenv check --allow-missing-env=false
zenv check --watch
```

| Option | Default / behavior |
|---|---|
| `--env <PATH>` | `.env`, or config selection |
| `--allow-missing-env [true/false]` | `false`; when missing, validate schema only and skip env requirements |
| `--detect-secrets [true/false]` | `false`; 22 regex patterns plus URL-password/entropy checks |
| `--watch` | Revalidate continuously; stop with Ctrl+C |
| `--format <FORMAT>` | `text` or `json`; default `text` unless configured |

JSON contains `valid`, `errors`, `warnings`, `duplicate_warnings`, `secret_warnings`, and `stats`. Secret warnings do **not** by themselves make `valid` false or change the exit code to 1. See [CI policy](CI-Integration#fail-ci-on-secret-findings).

### Exit codes

| Code | Meaning |
|---|---|
| 0 | No blocking validation errors; warnings may exist |
| 1 | Validation failure |
| 2 | Usage/input/config error |
| 3 | Schema loading, definition, or fetch error |

Input/schema failures may report diagnostics on stderr rather than a normal check JSON object. Preserve the exit code when consuming output.

### Watch mode

Watch uses filesystem events and polling, tracks local inherited schemas, and revalidates after repeated atomic editor saves. It reports current status and changed keys with sensitive-value masking. Verify behavior on the filesystem used by your project. Remote parent changes are not a remote push subscription; cache and refetch rules still apply.

## zenv diff

Compare two files, optionally with schema compliance and declared secret masking:

```bash
zenv diff .env.local .env.production
zenv diff .env.local .env.production --schema env.schema.json --format json
```

Arguments are `<ENV_A> <ENV_B>`. `--format` accepts `text` or `json`. JSON has `file_a`, `file_b`, `only_in_a`, `only_in_b`, `different_values`, and `identical`; `schema_compliance` appears when a schema is selected. The only-in arrays contain key/value objects; differences contain key/value_a/value_b objects.

Pass the schema to honor `secret: true`. An invalid supplied schema fails before diff values are printed. Masking remains heuristic; inspect the result before sharing. A difference is not itself a validation failure.

## zenv docs

Generate schema documentation, including descriptions, types, rules, and defaults:

```bash
zenv docs --schema env.schema.json > ENVIRONMENT.md
zenv docs --format json > schema-docs.json
```

`--format` / `-f` accepts `markdown` (`md`) or `json`, defaulting to Markdown unless configured. Output goes to stdout. Review defaults before publishing generated docs.

## zenv init

Create a schema from a reviewed env example or framework preset:

```bash
zenv init --example .env.example --schema generated.schema.json
zenv init --preset nextjs --schema nextjs.schema.json
zenv init --list-presets
```

| Option | Meaning |
|---|---|
| `--example <PATH>` | Source file, default `.env.example` |
| `--schema <PATH>` | Output schema, default/config selection |
| `--preset <NAME>` | nextjs, rails, django, fastapi, express, laravel |
| `--list-presets` | List bundled presets |

Inference is a starting point. Review types, requirements, defaults, and sensitive declarations. Use a new output path to preserve an existing schema.

## zenv example

Generate a typed env example:

```bash
zenv example --schema env.schema.json
zenv example --schema env.schema.json --include-defaults --output .env.example
```

`--output` / `-o` writes a file; otherwise stdout is used. `--include-defaults` copies declared defaults instead of placeholders. Placeholders satisfy common type/bound constraints; arbitrary regex patterns can require manual completion. Review generated values before committing, then validate the example.

## zenv export

Convert env values to a deployment format. The env path is an **option**, not a positional argument:

```bash
zenv export --env .env --format shell --output env.sh
zenv export --env .env --format json
zenv export --env .env --schema env.schema.json --format docker
```

| Option | Meaning |
|---|---|
| `--env <PATH>` | Default `.env`, or config selection |
| `--format <FORMAT>`, `-f` | Default `shell`, or config selection |
| `--schema <PATH_OR_URL>` | Filter to declared keys; does not validate values |
| `--output <PATH>`, `-o` | Write to a file instead of stdout |

| Format | Output |
|---|---|
| `shell` | Shell export statements; aliases `bash`, `sh` |
| `docker` | Dockerfile `ENV` directives; alias `dockerfile` |
| `k8s` | Kubernetes ConfigMap YAML; aliases `kubernetes`, `configmap` |
| `json` | JSON object |
| `systemd` | `Environment=` directives; alias `service` |
| `dotenv` | dotenv assignments; alias `env` |
| `github-secrets` | Shell commands feeding values to `gh secret set`; aliases `gh-secrets`, `github` |

Exports contain actual, unmasked values. A ConfigMap or Dockerfile is not secret storage. Docker output is not Docker `--env-file` syntax and rejects multiline values. Validate first, review the target runtime's semantics, and protect generated files. GitHub Secrets output uploads nothing until you explicitly execute the generated commands with GitHub access.

## zenv doctor

```bash
zenv doctor
zenv doctor --env .env.local --schema env.schema.yaml
```

Checks the selected schema, env file, config, cache accessibility, interpolation, and validation; it reports `[OK]`, `[WARN]`, and `[ERROR]` diagnostics. Accepts `--env` and the shared schema options. Doctor returns plain text and has no `--format json` option. Use `scan` for source/schema drift; doctor does not audit Git ignore rules, shell completions, or installed editor integrations.

## zenv fix

```bash
zenv fix --env .env --schema env.schema.json --dry-run
zenv fix --env .env --schema env.schema.json
```

Preview before applying. The env basename must be `.env` or begin with `.env.`. Fix adds missing required variables using schema defaults or placeholders. `--remove-unknown` also removes undeclared keys; include it in the preview first. It creates a backup without replacing an existing backup and writes atomically, preserving Unix permissions. Protect both the env file and its backups.

It reports invalid types/enums for manual repair; it cannot choose credentials, satisfy arbitrary application requirements, or sort keys on request. Run `check` after repair.

## zenv scan

```bash
zenv scan --path src --show-unused --show-paths --format json
```

`--path` defaults to `.`. `--format` accepts `text` or `json`. Supported pattern families are JavaScript/TypeScript, Python, Go, Rust, PHP, Ruby, Java, C#, and Kotlin. Dynamic lookups and custom wrappers may not be recognized.

JSON includes `scanned_path`, `files_scanned`, `total_vars_found`, `matched_in_schema`, `missing_from_schema_count`, `missing_from_schema`, and `success`. Missing entries have `var_name` and `usages` with file/line/language. `--show-paths` adds `found_vars`; `--show-unused` adds `unused_in_code` and `unused_in_code_count`. Exit 1 means source references variables absent from the schema; unused schema entries alone do not fail the scan.

## zenv cache

```bash
zenv cache path
zenv cache list
zenv cache stats
zenv cache clear https://schemas.example.com/env.schema.json
zenv cache clear
```

`path` prints the OS cache location; `list` and `stats` describe cached schemas and age/expiry. Counts exclude metadata and temporary files. `clear <URL>` removes that URL's schema and rate-limit metadata; bare `clear` clears all recognized schema cache entries and orphan metadata, leaving unrelated files alone. Clearing cannot be undone but schemas can be fetched again.

The cache TTL is one hour. A fresh cached schema can be read during the 60-second default network rate-limit window. `--no-cache` on schema-consuming commands bypasses both.

## zenv template

```bash
zenv template --list
zenv template github --output validate-env.yml
zenv template gitlab --output gitlab-ci.example.yml
zenv template circleci --output circleci.example.yml
zenv template github --use-binary
```

Names: `github` (default; aliases `gh`, `github-actions`), `gitlab` (`gl`, `gitlab-ci`), `circleci` (`circle`). `--output` / `-o` writes instead of printing. `--use-binary` selects the versioned Linux x86-64 release asset with a compatible Ubuntu runtime; source templates use Cargo with locked dependencies.

Review generated triggers, branch filters, env paths, and installs before adopting a template. Generated checks use `--allow-missing-env`; select an actual reviewed example file and remove that flag when CI must validate values. Pin source-install versions for reproducibility. See [CI Integration](CI-Integration).

## zenv version

```bash
zenv version
zenv version --check-update
```

The first prints `zenv v0.3.13` for this release. The second explicitly queries crates.io for newer releases. Top-level `zenv --version` also reports the installed version.

## zenv completions

```bash
zenv completions bash > zenv-completions.bash
zenv completions powershell > zenv-completions.ps1
```

The required shell argument accepts `bash`, `elvish`, `fish`, `powershell`, or `zsh`. Load the generated file through your shell's completion configuration after reviewing it.

## zenv mcp

Start the local stdio server with `zenv mcp`. A typical compatible client configuration is:

```json
{
  "mcpServers": {
    "zenv": { "command": "zenv", "args": ["mcp"] }
  }
}
```

Set the client's project working directory, or use an absolute config path in arguments: `["--config", "/absolute/project/.zenvrc", "mcp"]`. The selected config applies to both tools and resources. Client configuration varies; confirm your client's stdio support.

| Tool | Arguments | Result |
|---|---|---|
| `zenv_check` | Optional `env`, `schema`, `detect_secrets` | Check JSON |
| `zenv_scan` | Optional `path`, `schema`, `show_paths` | Scan JSON |
| `zenv_diff` | Required `env_a`, `env_b`; optional `schema` | Diff JSON |
| `zenv_doctor` | None | Plain text diagnostics |
| `zenv_docs` | Optional `schema` | Schema docs JSON |

JSON results are serialized in MCP text content. Inspect `isError` and parse the text payload when applicable. Unknown/mistyped arguments are rejected. CLI flags are not automatically accepted as tool arguments; use server config for supported shared defaults.

Resources: `zenv://schema` (raw JSON/YAML), `zenv://env` (masked env), `zenv://docs` (generated JSON). Prompts: `audit_env`, `new_var_workflow`, `diagnose_missing`. The server targets MCP 2025-11-25 and implements initialization, ping, logging level, and completion methods; full client/lifecycle/cancellation compatibility is still a verification priority, not an established guarantee.

The transport has no network listener. Remote schemas can still trigger HTTPS requests. Masking is heuristic; schema/docs resources may contain defaults, and the AI client may send output to its provider. See the [Claude Code integration](https://github.com/zorl-engine/zorath-env/tree/main/integrations/claude-code) for the separate skill.

## Global Flags

| Flag | Purpose |
|---|---|
| `--config <PATH>` | Select a config file |
| `--verbose` | Verbose diagnostics; also `ZENV_VERBOSE` |
| `--quiet` | Quiet diagnostic mode; also `ZENV_QUIET` |
| `--no-color` | Disable color; also `NO_COLOR` or config |
| `--help`, `-h` | Help |
| `--version`, `-V` | Top-level version |

`--quiet` and `--verbose` conflict. Use exit codes and supported structured formats for automation; quiet mode does not make export values safe to log.

## Configuration File (.zenvrc)

```json
{
  "schema": "env.schema.json",
  "env": ".env",
  "allow_missing_env": false,
  "detect_secrets": true,
  "no_cache": false,
  "no_color": true,
  "rate_limit_seconds": 60
}
```

Additional supported keys are `verify_hash`, `ca_cert`, and `format`. There are no config keys for `verbose`, `quiet`, or `scan_path`. Choose a format accepted by the command: `json` works for check/scan/diff/docs/export, while doctor has no format selection.

CLI options override configured defaults. Discovery walks ancestors but stops at a project marker such as `.git`, `Cargo.toml`, `package.json`, `pyproject.toml`, or `go.mod`. Relative schema/env/CA paths in config resolve from the config directory; explicit CLI paths resolve from the invocation directory. Invalid or explicitly missing config fails visibly.

[Home](Home) | [Schema Format](Schema-Format) | [CI Integration](CI-Integration) | [FAQ](FAQ)
