# FAQ

Answers describe **zenv v0.3.13**. Start with [Quick Start](Quick-Start) or [Commands](Commands) for runnable examples.

## What is zenv for?

zenv validates `.env` configuration against a schema during development and CI. It also compares env files, scans recognizable source references, generates examples/docs, previews repairs, exports values, and exposes local MCP tools. It works independently of the application's language.

It does not load variables into your app process, encrypt env files, rotate secrets, or provide a hosted vault. Those are separate concerns. See the [comparison and R&D notes](https://github.com/zorl-engine/zorath-env/blob/main/docs/comparison.md) and [verification record](https://github.com/zorl-engine/zorath-env/blob/main/TESTED.md) for current limits and remaining work.

## Is it free? Does it need Rust installed?

The project is MIT-licensed. Prebuilt native binaries do not need a Rust toolchain, but do need a compatible OS/architecture. Cargo/source installation needs Rust 1.85 or newer for the locked v0.3.13 dependencies. Use the latest stable toolchain, [Rust 1.99.0](https://blog.rust-lang.org/2026/10/01/Rust-1.99.0/), for current development and verification. [Installation](Installation) lists supported release assets and provenance verification.

Rust's safety model reduces classes of implementation errors; it does not establish that the CLI cannot crash or has no bugs.

## Why is the package called zorath-env but the command zenv?

Install package `zorath-env`, then run binary `zenv`:

```bash
cargo +stable install zorath-env --version 0.3.13 --locked
zenv version
```

The CLI repository is `zorl-engine/zorath-env` on `main`; its wiki is a separate repository. The website is maintained separately in `Rex0Lux/zorl` on `master`. A CLI release does not automatically prove that the website or wiki content is current.

## Does zenv send my secrets anywhere?

zenv does not upload env values or send telemetry. Local schemas with local parents can be checked offline. Explicit HTTPS schemas, inherited remote parents, and update checks make outbound requests. MCP communicates over local stdin/stdout, but your AI client can send results to its model provider. Review both client policy and result contents.

## Why did secret detection still exit 0?

`--detect-secrets` adds warnings; it is not a fail-on-secret switch. A valid check can have nonempty `secret_warnings`. Use the [JSON policy example](CI-Integration#fail-ci-on-secret-findings) if CI must reject findings.

Detection includes 22 regex patterns (including AWS, OpenAI, Anthropic, Stripe, GitHub/GitLab, Slack/Discord credentials and webhooks, HuggingFace, Datadog, private keys, and JWTs), plus URL-password and high-entropy checks. Patterns can miss credentials or produce false positives. `secret: false` skips detection for a reviewed public field; it does not disable every output mask.

## Is masked output safe to publish?

Review it first. Masking uses key/value heuristics and `secret: true` declarations when the schema is available. Pass the schema to `diff` for declared sensitivity. An unmasked value is not evidence that it is public. Exports contain raw values, and schema/docs/example output can expose defaults. Keep real `.env` files and backups out of Git.

## Do defaults satisfy missing required variables?

For validation, yes: `check` accepts an absent required key when it has a valid schema default. That default is not written into the env file or injected into your application. Your application must implement its own fallback. Defaults are also used in docs, example generation, and repair. Without a default, an absent required key fails validation (or warns if its severity is `warning`). `--allow-missing-env` skips value validation when the selected file does not exist, so schema-only success does not prove deployability.

## Which schema fields and types are supported?

There are 14 types. `type` defaults to `string`, `required` to `false`, and `severity` to `error`. Severity can also be `warning`; `info` is unsupported. Unknown variable/rule fields and incompatible rules fail schema loading.

`uuid` checks the hyphenated hexadecimal shape, not UUID v4 specifically. Dates must be real calendar dates, floats must be finite, and IPv6/SemVer values must parse correctly. Regex and length rules apply to `string`; integer bounds to `int`; floating bounds to `float`. See [Schema Format](Schema-Format).

## Can schemas extend other schemas?

Yes, using top-level `extends`. Children replace complete variable definitions. Cycles and excessive depth are rejected. Local parents must resolve inside the child schema directory; absolute/local escaping paths are rejected. HTTPS parents are allowed. A pinned root requires an independent `extends_hash` for every parent in the chain. See [inheritance](Schema-Format#schema-inheritance).

## Why does my schema hash or corporate URL fail?

`--verify-hash` requires 64 hexadecimal characters or a prefix of at least 32; examples with only a few hex digits are invalid. Obtain the expected hash from a separately trusted source, and remember inherited parents need their own pins.

Only public HTTPS destinations are supported. Custom PEM CA certificates change trust roots, not destination restrictions. Private IPs, internal hosts, redirects, and environment proxies remain unsupported for schema fetches. Use a reviewed local copy on private/proxy-only networks.

## Why is a remote schema stale or rate limited?

Cache entries last one hour. The default fetch interval is 60 seconds per URL, while a fresh valid cached entry is still usable. To deliberately refetch, use `--no-cache` or clear that URL first:

```bash
zenv cache clear https://schemas.example.com/env.schema.json
```

This removes content and associated rate-limit metadata. `rate_limit_seconds` in `.zenvrc` controls the fetch interval; increasing it increases the wait. Zero disables the limiter, and `--no-cache` bypasses both cache and rate limiting.

## Why is a different env/schema/config file being selected?

CLI flags override config defaults. Default schemas are tried as `env.schema.json`, then `.yaml`, then `.yml`. When the selected env name is `.env` and absent, fallback tries `.env.local`, `.env.development`, then `.env.development.local`. Another explicitly selected missing path fails.

Config discovery walks ancestors to the project boundary (`.git`, `Cargo.toml`, `package.json`, `pyproject.toml`, or `go.mod`). Configured relative env/schema/CA paths are relative to the config's directory. Explicit CLI paths are relative to the current directory. Use `--config` to select a file and `zenv doctor` to inspect selection; invalid config fails visibly.

## Are quoting and interpolation identical to my dotenv library?

Not necessarily. zenv supports multiline quoted values, comments, `export` prefixes, double-quoted escapes, and `$VAR` / `${VAR}` interpolation. Interpolation happens after parsing even for single-quoted input; single quotes prevent escape decoding, not interpolation. Verify special-character behavior against your application's loader. A strict literal dotenv mode is a future R&D item, not a current feature.

## Why does export reject a positional file or multiline Docker value?

Use `zenv export --env .env --format json`, not a positional env path. Docker output produces Dockerfile `ENV` statements and rejects multiline values; it is not Docker `--env-file` input. `--schema` filters keys but does not validate values. Exports are unmasked; review target format semantics before use.

## What can fix and doctor actually do?

`fix --dry-run` previews adding missing required keys and optional removal of unknown keys. Applying `fix` creates a local backup and writes atomically. Invalid values and real credentials need manual correction. There is no sort option.

`doctor` checks selected schema/env/config/cache, interpolation, and validation. It produces plain text, not JSON. It does not inspect Git ignore rules or source references; use `scan` separately for code/schema drift.

## Does scan find every environment variable my program uses?

No. It recognizes common access patterns in nine language families, respecting its file discovery rules. Dynamic variable names, wrappers, generated code, and unsupported syntax can be missed. `--show-unused` identifies schema entries not seen by this scan; it is not proof they can be deleted. See [scan](Commands#zenv-scan) for JSON fields and exit behavior.

## Does MCP support my AI client?

The server targets stdio MCP and exposes five tools, three resources, and three prompts. Four tools return JSON serialized in text content; doctor returns plain text. Client configuration, working directory, lifecycle behavior, and cancellation support need verification with the actual client. Use `--config` for a deliberate project context. The [Claude Code skill](https://github.com/zorl-engine/zorath-env/tree/main/integrations/claude-code) is a separate integration.

## Why does crates.io show Rust 1.85 while the README says Rust 1.99.0?

The crates.io sidebar displays the package's minimum supported Rust version,
declared as `rust-version = "1.85"`. The release is built and tested with the latest
stable compiler, Rust 1.99.0 as of October 10, 2026. These describe different
compatibility guarantees. Use `cargo +stable install zorath-env --locked` for a
current stable toolchain; CI also tests the 1.85 minimum.

## Why did the release run fail even though v0.3.13 was published?

The v0.3.13 release published its binaries and crate, then the old website sync
could not access the separate private website repository. The replacement sync
now runs inside `Rex0Lux/zorl` with that repository's own GitHub token, hourly or
by manual dispatch. Its metadata commit and Vercel deployment were verified.
Historical failed runs keep their old workflow. See the current
[release procedure](https://github.com/zorl-engine/zorath-env/blob/main/CONTRIBUTING.md#preparing-a-release)
and [verification record](https://github.com/zorl-engine/zorath-env/blob/main/TESTED.md).

The GitHub README badge can also lag because of GitHub's image cache. The stale
v0.3.12 badge reported on October 10 was refreshed and verified as v0.3.13; it was
not an unpublished crate or a second package.

## How do I report a problem or contribute?

Include `zenv version`, OS/architecture, the exact command, exit code, and a minimal schema/env example with real secrets replaced. Use [Issues](https://github.com/zorl-engine/zorath-env/issues) for ordinary bugs and [private security reporting](https://github.com/zorl-engine/zorath-env/security/advisories/new) for vulnerabilities. See [CONTRIBUTING.md](https://github.com/zorl-engine/zorath-env/blob/main/CONTRIBUTING.md) for development, release, and wiki maintenance instructions.

[Home](Home) | [Installation](Installation) | [Commands](Commands)
