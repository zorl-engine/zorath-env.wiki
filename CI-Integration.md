# CI Integration

zenv is designed to work in CI/CD pipelines. It exits with code `1` on validation failure, making it perfect for automated checks.

## GitHub Actions

### Official GitHub Action (Recommended)

The easiest way to use zenv in GitHub Actions:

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
| `allow-missing-env` | Allow missing .env file | `true` |
| `version` | zenv version to use | `latest` |

**Outputs:**

| Output | Description |
|--------|-------------|
| `valid` | `true` if validation passed |
| `errors` | JSON array of error messages |

**Using Outputs:**

```yaml
- name: Validate environment
  id: zenv
  uses: zorl-engine/zorath-env/.github/actions/zenv-action@main
  continue-on-error: true
  with:
    schema: env.schema.json
    env-file: .env.example

- name: Handle validation result
  if: steps.zenv.outputs.valid == 'false'
  run: |
    echo "Validation failed!"
    echo "Errors: ${{ steps.zenv.outputs.errors }}"
```

---

### Manual Setup (Alternative)

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  validate-env:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Rust
        uses: dtolnay/rust-toolchain@stable

      - name: Install zenv
        run: cargo install zorath-env

      - name: Validate environment schema
        run: zenv check --env .env.example --schema env.schema.json
```

### With Caching (Faster)

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  validate-env:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Rust
        uses: dtolnay/rust-toolchain@stable

      - name: Cache cargo
        uses: actions/cache@v3
        with:
          path: |
            ~/.cargo/bin/
            ~/.cargo/registry/
            ~/.cargo/git/
          key: cargo-zenv-${{ runner.os }}

      - name: Install zenv
        run: |
          if ! command -v zenv &> /dev/null; then
            cargo install zorath-env
          fi

      - name: Validate environment schema
        run: zenv check --env .env.example --schema env.schema.json
```

### Multi-Environment Validation

```yaml
jobs:
  validate-env:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        env: [development, staging, production]
    steps:
      - uses: actions/checkout@v4

      - name: Install Rust
        uses: dtolnay/rust-toolchain@stable

      - name: Install zenv
        run: cargo install zorath-env

      - name: Validate ${{ matrix.env }} environment
        run: zenv check --env .env.${{ matrix.env }} --schema env.schema.json
```

---

## GitLab CI

```yaml
# .gitlab-ci.yml
validate-env:
  image: rust:latest
  stage: test
  script:
    - cargo install zorath-env
    - zenv check --env .env.example --schema env.schema.json
  cache:
    paths:
      - /usr/local/cargo/bin/
```

---

## CircleCI

```yaml
# .circleci/config.yml
version: 2.1

jobs:
  validate-env:
    docker:
      - image: rust:latest
    steps:
      - checkout
      - run:
          name: Install zenv
          command: cargo install zorath-env
      - run:
          name: Validate env schema
          command: zenv check --env .env.example --schema env.schema.json

workflows:
  main:
    jobs:
      - validate-env
```

---

## Jenkins

```groovy
// Jenkinsfile
pipeline {
    agent any

    stages {
        stage('Validate Environment') {
            steps {
                sh 'cargo install zorath-env'
                sh 'zenv check --env .env.example --schema env.schema.json'
            }
        }
    }
}
```

---

## Pre-commit Hook

Add validation before every commit:

```bash
#!/usr/bin/env bash
# .git/hooks/pre-commit
set -e

if [ -f "env.schema.json" ]; then
  if command -v zenv >/dev/null 2>&1; then
    echo "Validating environment schema..."
    zenv check --env .env.example --schema env.schema.json || exit 1
  else
    echo "Warning: zenv not installed, skipping env validation"
  fi
fi
```

Make it executable:

```bash
chmod +x .git/hooks/pre-commit
```

---

## Docker

```dockerfile
# Dockerfile
FROM rust:latest as builder
RUN cargo install zorath-env

FROM debian:bookworm-slim
COPY --from=builder /usr/local/cargo/bin/zenv /usr/local/bin/zenv

# Validate at build time
COPY env.schema.json .env.example ./
RUN zenv check --env .env.example --schema env.schema.json
```

---

## Best Practices

### 1. Validate .env.example, Not .env

Your `.env` file contains real secrets and shouldn't be in git. Validate `.env.example` instead:

```bash
zenv check --env .env.example --schema env.schema.json
```

### 2. Fail Fast

Put env validation early in your pipeline:

```yaml
jobs:
  validate:
    steps:
      - name: Validate env schema  # Run first!
        run: zenv check

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
```

### 3. Generate Docs in CI

Keep documentation always up to date:

```yaml
- name: Generate env docs
  run: |
    zenv docs --schema env.schema.json > ENVIRONMENT.md
    git diff --exit-code ENVIRONMENT.md || echo "Warning: ENVIRONMENT.md is out of date"
```

### 4. Block PRs on Validation Failure

GitHub Actions will automatically fail the PR if zenv exits with code 1.

---

[Back to Home](Home) | [Previous: Commands](Commands) | [Next: FAQ](FAQ)
