# CI Integration

Examples target **v0.3.13**. Validate reviewed example files in public CI; keep real env files and generated secret-bearing exports out of logs and repository history.

## GitHub Action

Pin both the Action reference (Action code) and `version` input (installed CLI). This complete workflow validates `.env.example` on a compatible Linux runner:

```yaml
name: Validate environment
on: [push, pull_request]
permissions:
  contents: read
jobs:
  validate:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
      - name: Validate example
        uses: zorl-engine/zorath-env/.github/actions/zenv-action@v0.3.13
        with:
          version: '0.3.13'
          schema: env.schema.json
          env-file: .env.example
          detect-secrets: 'true'
          format: json
```

The Action needs Bash, curl, and jq. Linux/Windows assets are x86-64; macOS has Intel/ARM assets. The Linux asset is built on Ubuntu 24.04 with glibc, not Alpine/musl. Unsupported Linux/Windows architectures or unavailable assets fall back to Cargo; source builds need Rust 1.85+ for v0.3.13. Use latest stable Rust 1.99.0 for current development/verification.

### Inputs and outputs

| Input | Default | Purpose |
|---|---|---|
| `schema` | `env.schema.json` | Local JSON/YAML path or public HTTPS URL |
| `env-file` | `.env` | File to validate |
| `allow-missing-env` | `false` | Permit schema-only validation when no env file exists |
| `version` | `latest` | Installed CLI version; pin for reproducibility |
| `detect-secrets` | `false` | Report secret warnings |
| `verify-hash` | empty | Trusted full SHA-256 or at least 32 hex prefix |
| `ca-cert` | empty | PEM custom trust-root file |
| `no-cache` | `false` | Bypass schema cache/rate limiting |
| `format` | `text` | `text` or `json` validation output |
| `skip-install` | `false` | Use the executable already on PATH |

Outputs are `valid` (`true`/`false`) and `errors` (a JSON array of messages). Input/schema errors include CLI diagnostics. Secret warnings do not make validation fail automatically. The Action caches downloads but does not yet verify their provenance automatically; to verify before execution, install as in [Installation](Installation#verify-provenance) and use `skip-install: 'true'`.

### Use validation outputs safely

Example job steps (after checkout):

```yaml
- name: Validate example
  id: validate
  continue-on-error: true
  uses: zorl-engine/zorath-env/.github/actions/zenv-action@v0.3.13
  with:
    version: '0.3.13'
    env-file: .env.example
    format: json
- name: Report failure
  if: steps.validate.outcome == 'failure'
  shell: bash
  env:
    ZENV_ERRORS: ${{ steps.validate.outputs.errors }}
  run: |
    printf '%s\n' "$ZENV_ERRORS" | jq -r '.[]'
    exit 1
```

Pass dynamic values through environment variables and quote their expansion. Do not insert error messages or other untrusted expressions directly into shell source. The final `exit 1` preserves a failed job despite `continue-on-error` on validation.

## Fail CI on secret findings

On a Bash runner with zenv and jq installed, use a report policy when secret findings must fail CI:

```bash
set -euo pipefail
zenv check --env .env.example --detect-secrets --format json > zenv-report.json
jq -e '.valid == true and (.secret_warnings | length == 0)' zenv-report.json
```

Blocking CLI errors already fail the first command. The jq step rejects secret warnings even when the CLI exits 0. Review false positives before using `secret: false` on a known public schema field. A report with no findings does not prove a file contains no secrets.

## Remote schemas in CI

Example job step, with a digest stored in your existing repository variables/secrets:

```yaml
- name: Validate pinned remote schema
  shell: bash
  env:
    SCHEMA_SHA256: ${{ secrets.SCHEMA_SHA256 }}
  run: |
    zenv check --env .env.example \
      --schema https://schemas.example.com/env.schema.json \
      --verify-hash "$SCHEMA_SHA256"
```

Replace the URL with your real public HTTPS endpoint and supply the expected digest from a trusted source. Each inherited parent needs its own `extends_hash` when the root is pinned. Custom CA files are supported, but private/internal destinations, redirects, and environment proxies remain blocked. Use local schemas for fully offline checks.

## Direct Cargo installation

With the latest stable Rust toolchain installed:

```bash
cargo +stable install zorath-env --version 0.3.13 --locked
zenv check --env .env.example --schema env.schema.json
```

Latest stable is [Rust 1.99.0](https://blog.rust-lang.org/2026/10/01/Rust-1.99.0/) as of October 10, 2026; Rust 1.85 is the minimum supported compiler for the locked crate.

## GitLab, CircleCI, and generated workflows

Generate into a new file and merge with your existing CI configuration after review:

```bash
zenv template github --output validate-env.example.yml
zenv template gitlab --output gitlab-ci.example.yml
zenv template circleci --output circleci.example.yml
zenv template github --use-binary --output validate-env-binary.example.yml
```

All three platforms have source and binary modes. The binary templates select the versioned Linux x86-64 asset and a compatible Ubuntu runtime. Cargo templates use locked dependencies; pin the crate version and select the intended stable Rust toolchain for repeatable builds. Generated branch/path filters are examples, not a guarantee that all relevant repository changes are covered.

Generated checks allow a missing env file. Replace them with `zenv check --env .env.example --schema env.schema.json` when validation must cover actual example values. Review any overwrite of existing workflows before adopting generated output.

## Containers

For a containerized check, use a compatible glibc runtime (Ubuntu 24.04 for the published Linux asset) or build/install with Cargo inside your chosen image. Do not copy a binary built on a newer glibc into an older runtime or assume the asset runs on Alpine. Keep schema and reviewed example files in the validation stage; do not bake production secrets into image layers. Native Docker/systemd execution compatibility has not been exhaustively verified; see [TESTED.md](https://github.com/zorl-engine/zorath-env/blob/main/TESTED.md).

## Pre-commit hook

Example `.git/hooks/pre-commit` for a project that tracks a reviewed `.env.example`:

```bash
#!/usr/bin/env bash
set -euo pipefail
command -v zenv >/dev/null 2>&1 || { printf '%s\n' 'Install zenv before committing.' >&2; exit 1; }
zenv check --env .env.example --schema env.schema.json --detect-secrets
```

Make the hook executable on Unix. This checks the working-tree file, not a staged snapshot, and secret findings remain warnings unless you add the JSON policy above. It supplements CI and review.

## Publishing this project's website metadata

The CLI release workflow publishes the crate and binaries from
`zorl-engine/zorath-env`. Website synchronization is owned by `Rex0Lux/zorl` on
`master`, using its own `GITHUB_TOKEN`, with an hourly schedule and a manual
**Sync zenv release** action. It checks GitHub and crates.io publication, refuses
downgrades, updates only zenv metadata, and verifies the live version. For an
immediate update, an account with website repository access can run:

```bash
gh workflow run sync-zenv.yml --repo Rex0Lux/zorl --ref master
```

After deployment, the CLI repository's **Verify Website** action checks the three
public zenv pages. Product descriptions, examples, counts, and wiki pages still
need a separate release review. See
[CONTRIBUTING.md](https://github.com/zorl-engine/zorath-env/blob/main/CONTRIBUTING.md#preparing-a-release).

[Home](Home) | [Commands](Commands) | [FAQ](FAQ)
