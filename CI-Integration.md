# CI Integration

zenv integrates into CI/CD pipelines with structured exit codes: `1` for validation failure, `2` for file errors, `3` for schema errors.

## Quick Start with Templates

Generate ready-to-use CI configurations instantly with `zenv template`:

```bash
# GitHub Actions
zenv template github --output .github/workflows/env-validation.yml

# GitLab CI
zenv template gitlab --output .gitlab-ci.yml

# CircleCI
zenv template circleci --output .circleci/config.yml

# List available templates
zenv template --list
```

These templates include triggers for `.env*` and schema file changes, zenv installation, and validation steps.

---

## GitHub Actions

### Official GitHub Action (Recommended)

```yaml
- name: Validate environment
  uses: zorl-engine/zorath-env/.github/actions/zenv-action@main
  with:
    schema: env.schema.json
    env-file: .env.example
```

**Inputs:**

| Input | Description | Default |
|-------|-------------|---------|
| `schema` | Path to schema file | `env.schema.json` |
| `env-file` | Path to .env file | `.env` |
| `allow-missing-env` | Allow missing .env | `false` |
| `version` | zenv version to use | `latest` |

**Outputs:**

| Output | Description |
|--------|-------------|
| `valid` | `true` if validation passed |
| `errors` | JSON array of error messages |

### Full Workflow Example

```yaml
name: Validate Environment

on:
  push:
    branches: [main]
  pull_request:

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Validate .env
        uses: zorl-engine/zorath-env/.github/actions/zenv-action@main
        with:
          schema: env.schema.json
          env-file: .env.example
```

### Multi-Environment Validation

```yaml
jobs:
  validate:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        env: [development, staging, production]
    steps:
      - uses: actions/checkout@v4

      - name: Validate ${{ matrix.env }}
        uses: zorl-engine/zorath-env/.github/actions/zenv-action@main
        with:
          schema: env.schema.json
          env-file: .env.${{ matrix.env }}.example
```

### Using Outputs

```yaml
- name: Validate .env
  id: validate
  uses: zorl-engine/zorath-env/.github/actions/zenv-action@main
  continue-on-error: true
  with:
    schema: env.schema.json

- name: Report errors
  if: steps.validate.outputs.valid == 'false'
  run: |
    echo "Validation failed:"
    echo '${{ steps.validate.outputs.errors }}' | jq -r '.[]'
```

### Pin to Specific Version

```yaml
- name: Validate .env
  uses: zorl-engine/zorath-env/.github/actions/zenv-action@main
  with:
    schema: env.schema.json
    version: '0.3.11'
```

### With Secret Detection

For manual setup with secret detection:

```yaml
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - run: cargo install zorath-env
      - run: zenv check --env .env.example --detect-secrets
```

### With Remote Schema Security

For production deployments using remote schemas with hash verification:

```yaml
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - run: cargo install zorath-env

      # Verify schema integrity with hash stored in secrets
      - run: |
          zenv check --env .env.example \
            --schema https://company.dev/prod.schema.json \
            --verify-hash ${{ secrets.SCHEMA_HASH }}
```

Store the trusted schema hash in GitHub Secrets.

### With Enterprise CA Certificates

For internal enterprise servers with custom certificates:

```yaml
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - run: cargo install zorath-env

      - name: Setup CA Certificate
        run: echo "${{ secrets.CORPORATE_CA_CERT }}" > /tmp/ca.pem

      - name: Validate with Internal Schema
        run: |
          zenv check --env .env.example \
            --schema https://internal.corp/env.schema.json \
            --ca-cert /tmp/ca.pem
```

## Other CI Platforms

### GitLab CI

```yaml
validate-env:
  image: rust:latest
  script:
    - cargo install zorath-env
    - zenv check --env .env.example --schema env.schema.json
```

### CircleCI

```yaml
jobs:
  validate-env:
    docker:
      - image: rust:latest
    steps:
      - checkout
      - run: cargo install zorath-env
      - run: zenv check --env .env.example
```

### Jenkins

```groovy
stage('Validate Environment') {
  steps {
    sh 'cargo install zorath-env'
    sh 'zenv check --env .env.example'
  }
}
```

### Azure Pipelines

```yaml
- script: |
    cargo install zorath-env
    zenv check --env .env.example
  displayName: 'Validate environment'
```

## Pre-commit Hook

Add to `.git/hooks/pre-commit`:

```bash
#!/usr/bin/env bash
set -e

if [ -f "env.schema.json" ]; then
  if command -v zenv >/dev/null 2>&1; then
    echo "Validating environment schema..."
    zenv check --env .env.example || exit 1
  fi
fi
```

Make executable:
```bash
chmod +x .git/hooks/pre-commit
```

## Docker

```dockerfile
FROM rust:latest as builder
RUN cargo install zorath-env

FROM debian:bookworm-slim
COPY --from=builder /usr/local/cargo/bin/zenv /usr/local/bin/zenv
COPY env.schema.json .env.example ./
RUN zenv check --env .env.example
```

## Best Practices

1. **Validate .env.example** - Never commit real `.env` files
2. **Fail fast** - Run validation early in your pipeline
3. **Use secret detection** - Add `--detect-secrets` to catch leaked credentials
4. **Multi-environment** - Validate all environment configs
5. **Generate docs** - Keep documentation in sync with `zenv docs`
6. **Pin versions** - Use specific versions for reproducible builds
7. **Secure remote schemas** - Use `--verify-hash` for production schemas
8. **Enterprise TLS** - Store CA certificates securely in CI secrets

---

[Back to Home](Home) | [Previous: Commands](Commands) | [Next: FAQ](FAQ)
