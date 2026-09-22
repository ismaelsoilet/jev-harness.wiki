# 🔧 CI/CD and Git Hooks

🇬🇧 English | [🇧🇷 Português](CI-CD-and-Git-Hooks-(PT-BR))

---

## 1. Overview

Every token burned on a trivial, reproducible failure is a wasted resource. `jev-harness` closes this gap by inserting a semantic decision layer **between your test runner and your LLM**: if the failure is deterministic and the fix is known, the harness resolves it locally in under 500 µs and returns exit code `0` (`skip_llm = true`), sparing your quota entirely.

Enforcing this at two levels gives you defense-in-depth:

| Layer | When it fires | What it prevents |
|---|---|---|
| **Git hook** (pre-commit / Husky) | Before a commit is recorded locally | Broken commits reaching the remote |
| **CI pipeline** (GitHub Actions, GitLab CI, CircleCI) | On every push and pull request | Wasted LLM calls on known-bad builds |

Both layers consume the same binary surface — `jev-harness test-gate` — so behavior is identical whether a developer runs it locally or a runner executes it in the cloud.

---

## 2. Pre-commit Hook — `.pre-commit-hooks.yaml`

Place this file at the **root of the `jev-harness` repository** (it is already there in v0.1.6). It declares the hook that consumers reference via `.pre-commit-config.yaml`.

```yaml
# .pre-commit-hooks.yaml  (jev-harness repository root)
- id: jev-test-gate
  name: "Jev Harness — Semantic Test Gate"
  entry: jev-harness test-gate
  language: python
  stages: [pre-commit]
  pass_filenames: false
  always_run: true
  description: >
    Pipes test output through the jev-harness semantic gate.
    Exit 0  → skip_llm = true  (deterministic fix applied locally).
    Exit 1  → deep defect detected, LLM consultation warranted.
    Exit 2  → invalid arguments or misconfiguration.
```

### Hook fields reference

| Field | Value | Notes |
|---|---|---|
| `id` | `jev-test-gate` | Stable identifier referenced in consumer configs |
| `name` | Human-readable label | Shown in pre-commit output |
| `entry` | `jev-harness test-gate` | The CLI entrypoint installed into the virtualenv |
| `language` | `python` | pre-commit creates an isolated venv automatically |
| `stages` | `[pre-commit]` | Runs before the commit is finalised |
| `pass_filenames` | `false` | The gate reads stdin, not individual files |
| `always_run` | `true` | Fires even when no tracked files have changed |

---

## 3. Consumer Config — `.pre-commit-config.yaml`

Add this to the **root of any project** that wants to use the hook:

```yaml
# .pre-commit-config.yaml  (your project root)
repos:
  - repo: https://github.com/ismaelsoilet/jev-harness
    rev: v0.1.6
    hooks:
      - id: jev-test-gate
        # Optional: pass your test command explicitly.
        # Default: auto-detects pytest / jest / cargo test.
        args: ["--cmd", "pytest -x --tb=short"]
```

Install and activate:

```bash
pip install pre-commit
pre-commit install
# Verify manually
pre-commit run jev-test-gate --all-files
```

> **Pinning `rev`:** Always pin to a release tag (`v0.1.6`) rather than a branch name. This guarantees reproducibility across machines and CI runners.

---

## 4. Husky Hook — `.husky/pre-commit`

For JavaScript / TypeScript projects that use [Husky](https://typicode.github.io/husky/), the npx surface is equivalent:

```bash
#!/usr/bin/env bash
# .husky/pre-commit

set -e

echo "▶  Running jev-harness semantic test gate..."

# Run your test suite and pipe through the gate
npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate

EXIT_CODE=$?

if [ "$EXIT_CODE" -eq 0 ]; then
  echo "✅  Gate passed (skip_llm=true) — deterministic fix applied."
  exit 0
elif [ "$EXIT_CODE" -eq 1 ]; then
  echo "❌  Deep defect detected (skip_llm=false) — commit blocked. Consult your LLM."
  exit 1
else
  echo "⚠️  Gate returned exit code $EXIT_CODE — check configuration."
  exit "$EXIT_CODE"
fi
```

Install Husky and register the hook:

```bash
npm install --save-dev husky
npx husky install
npx husky add .husky/pre-commit "bash .husky/pre-commit"
chmod +x .husky/pre-commit
```

---

## 5. GitHub Actions — CI Workflow

The CI workflow runs on every push to `main` and on every pull request. It pipes the test suite through `jev-harness test-gate` and surfaces the semantic exit code as a job outcome.

```yaml
# .github/workflows/ci.yml
name: CI — Semantic Test Gate

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test-gate:
    name: "Test Gate (${{ matrix.runtime }})"
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        runtime: [python, typescript, rust]

    steps:
      # ── Checkout ──────────────────────────────────────────────────────────
      - name: Checkout
        uses: actions/checkout@v4

      # ── Python runtime ────────────────────────────────────────────────────
      - name: Set up Python 3.12
        if: matrix.runtime == 'python'
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install Python dependencies
        if: matrix.runtime == 'python'
        run: |
          pip install --upgrade pip
          pip install jev-harness pytest

      - name: Run Python test gate
        if: matrix.runtime == 'python'
        env:
          TYPESAFE_API_KEY: ${{ secrets.TYPESAFE_API_KEY }}
        run: |
          pytest -x --tb=short 2>&1 | jev-harness test-gate
          echo "GATE_EXIT=$?" >> "$GITHUB_ENV"

      # ── TypeScript runtime ─────────────────────────────────────────────────
      - name: Set up Node.js 22
        if: matrix.runtime == 'typescript'
        uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Install TypeScript dependencies
        if: matrix.runtime == 'typescript'
        run: |
          cd packages/ts
          npm ci

      - name: Run TypeScript test gate
        if: matrix.runtime == 'typescript'
        env:
          TYPESAFE_API_KEY: ${{ secrets.TYPESAFE_API_KEY }}
        run: |
          cd packages/ts
          npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate
          echo "GATE_EXIT=$?" >> "$GITHUB_ENV"

      # ── Rust runtime ───────────────────────────────────────────────────────
      - name: Set up Rust (stable)
        if: matrix.runtime == 'rust'
        uses: dtolnay/rust-toolchain@stable

      - name: Cache Rust dependencies
        if: matrix.runtime == 'rust'
        uses: Swatinem/rust-cache@v2
        with:
          workspaces: "packages/rust"

      - name: Run Rust test gate
        if: matrix.runtime == 'rust'
        env:
          TYPESAFE_API_KEY: ${{ secrets.TYPESAFE_API_KEY }}
        run: |
          cd packages/rust
          cargo test 2>&1 | jev-harness test-gate
          echo "GATE_EXIT=$?" >> "$GITHUB_ENV"

      # ── Gate outcome ───────────────────────────────────────────────────────
      - name: Evaluate gate outcome
        run: |
          if [ "$GATE_EXIT" -eq 0 ]; then
            echo "✅ skip_llm=true — gate resolved failure deterministically."
          elif [ "$GATE_EXIT" -eq 1 ]; then
            echo "❌ skip_llm=false — deep defect detected. LLM consultation required."
            exit 1
          else
            echo "⚠️ Gate exit $GATE_EXIT — misconfiguration or invalid arguments."
            exit "$GATE_EXIT"
          fi
```

### Adding `TYPESAFE_API_KEY` as a GitHub Secret

1. Navigate to **Settings → Secrets and variables → Actions** in your repository.
2. Click **New repository secret**.
3. Name: `TYPESAFE_API_KEY` — Value: your key from the provider dashboard.
4. Click **Add secret**.

The secret is then available as `${{ secrets.TYPESAFE_API_KEY }}` in any workflow step.

---

## 6. GitHub Actions — Full Release Workflow

The release workflow triggers on a version tag push (`vX.Y.Z`) and publishes to all four registries simultaneously.

```yaml
# .github/workflows/release.yml
name: Release — Quad-Sync Publish

on:
  push:
    tags:
      - "v[0-9]+.[0-9]+.[0-9]+"

permissions:
  contents: write      # GitHub Release creation
  id-token: write      # npm OIDC trusted publishing (Sigstore provenance)

jobs:
  # ── Preflight: verify 122 tests pass across all 3 runtimes ───────────────
  test-matrix:
    name: "Preflight Tests (${{ matrix.runtime }})"
    runs-on: ubuntu-latest
    strategy:
      fail-fast: true
      matrix:
        include:
          - runtime: python
            test_count: 68
          - runtime: typescript
            test_count: 18
          - runtime: rust
            test_count: 23

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python 3.12
        if: matrix.runtime == 'python'
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Python tests (68)
        if: matrix.runtime == 'python'
        run: |
          pip install pytest
          pip install -e ".[dev]"
          pytest --tb=short -q

      - name: Set up Node.js 22
        if: matrix.runtime == 'typescript'
        uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Run TypeScript tests (18)
        if: matrix.runtime == 'typescript'
        run: |
          cd packages/ts
          npm ci
          npm test

      - name: Set up Rust stable
        if: matrix.runtime == 'rust'
        uses: dtolnay/rust-toolchain@stable

      - name: Run Rust tests (23)
        if: matrix.runtime == 'rust'
        run: |
          cd packages/rust
          cargo test

  # ── Parity check: versions must match across all 4 manifests ─────────────
  verify-sync:
    name: "Version Parity Check"
    needs: test-matrix
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Verify quad-sync
        run: ./scripts/release.sh --verify-sync

  # ── Publish to PyPI ───────────────────────────────────────────────────────
  publish-python:
    name: "Publish → PyPI"
    needs: verify-sync
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Build and publish
        env:
          PYPI_API_TOKEN: ${{ secrets.PYPI_API_TOKEN }}
        run: |
          pip install build twine
          python -m build
          twine upload dist/* -u __token__ -p "$PYPI_API_TOKEN"

  # ── Publish to npm (OIDC trusted publishing) ──────────────────────────────
  publish-npm:
    name: "Publish → npm"
    needs: verify-sync
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
          registry-url: "https://registry.npmjs.org"
      - name: Build and publish with provenance
        run: |
          cd packages/ts
          npm ci
          npm run build
          npm publish --provenance --access public
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}

  # ── Publish to crates.io ──────────────────────────────────────────────────
  publish-rust:
    name: "Publish → crates.io"
    needs: verify-sync
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - name: Publish crate
        env:
          CARGO_REGISTRY_TOKEN: ${{ secrets.CARGO_REGISTRY_TOKEN }}
        run: |
          cd packages/rust
          cargo publish --token "$CARGO_REGISTRY_TOKEN"

  # ── Create GitHub Release ─────────────────────────────────────────────────
  github-release:
    name: "Create GitHub Release"
    needs: [publish-python, publish-npm, publish-rust]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Extract version from tag
        id: version
        run: echo "VERSION=${GITHUB_REF_NAME}" >> "$GITHUB_OUTPUT"
      - name: Create release
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          gh release create "${{ steps.version.outputs.VERSION }}" \
            --title "jev-harness ${{ steps.version.outputs.VERSION }}" \
            --notes-file CHANGELOG.md \
            --latest
```

---

## 7. GitLab CI — `.gitlab-ci.yml`

```yaml
# .gitlab-ci.yml
stages:
  - test
  - gate
  - release

variables:
  PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"

cache:
  paths:
    - .cache/pip/

# ── Test matrix ──────────────────────────────────────────────────────────────
test:python:
  stage: test
  image: python:3.12-slim
  script:
    - pip install pytest jev-harness -e ".[dev]"
    - pytest --tb=short -q 2>&1 | jev-harness test-gate
  variables:
    TYPESAFE_API_KEY: $TYPESAFE_API_KEY

test:typescript:
  stage: test
  image: node:22-slim
  script:
    - cd packages/ts && npm ci && npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate
  variables:
    TYPESAFE_API_KEY: $TYPESAFE_API_KEY

test:rust:
  stage: test
  image: rust:slim
  script:
    - cd packages/rust && cargo test 2>&1 | jev-harness test-gate
  variables:
    TYPESAFE_API_KEY: $TYPESAFE_API_KEY

# ── Parity gate ───────────────────────────────────────────────────────────────
verify-sync:
  stage: gate
  image: python:3.12-slim
  script:
    - ./scripts/release.sh --verify-sync
  needs: [test:python, test:typescript, test:rust]

# ── Release (tags only) ───────────────────────────────────────────────────────
release:pypi:
  stage: release
  image: python:3.12-slim
  only:
    - tags
  script:
    - pip install build twine
    - python -m build
    - twine upload dist/* -u __token__ -p "$PYPI_API_TOKEN"
  needs: [verify-sync]

release:npm:
  stage: release
  image: node:22-slim
  only:
    - tags
  script:
    - cd packages/ts && npm ci && npm run build && npm publish --access public
  variables:
    NODE_AUTH_TOKEN: $NPM_TOKEN
  needs: [verify-sync]

release:cargo:
  stage: release
  image: rust:slim
  only:
    - tags
  script:
    - cd packages/rust && cargo publish --token "$CARGO_REGISTRY_TOKEN"
  needs: [verify-sync]
```

Store `TYPESAFE_API_KEY`, `PYPI_API_TOKEN`, `NPM_TOKEN`, and `CARGO_REGISTRY_TOKEN` in **Settings → CI/CD → Variables** with the *Masked* flag enabled.

---

## 8. CircleCI — `config.yml`

```yaml
# .circleci/config.yml
version: 2.1

orbs:
  node: circleci/node@6
  rust: circleci/rust@1

executors:
  python-executor:
    docker:
      - image: cimg/python:3.12
  node-executor:
    docker:
      - image: cimg/node:22.0
  rust-executor:
    docker:
      - image: cimg/rust:1.0

jobs:
  test-python:
    executor: python-executor
    steps:
      - checkout
      - run:
          name: Install dependencies
          command: pip install pytest jev-harness -e ".[dev]"
      - run:
          name: Run Python test gate (68 tests)
          command: pytest --tb=short -q 2>&1 | jev-harness test-gate
          environment:
            TYPESAFE_API_KEY: $TYPESAFE_API_KEY

  test-typescript:
    executor: node-executor
    steps:
      - checkout
      - run:
          name: Install dependencies
          command: cd packages/ts && npm ci
      - run:
          name: Run TypeScript test gate (18 tests)
          command: cd packages/ts && npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate
          environment:
            TYPESAFE_API_KEY: $TYPESAFE_API_KEY

  test-rust:
    executor: rust-executor
    steps:
      - checkout
      - run:
          name: Run Rust test gate (23 tests)
          command: cd packages/rust && cargo test 2>&1 | jev-harness test-gate
          environment:
            TYPESAFE_API_KEY: $TYPESAFE_API_KEY

  verify-sync:
    executor: python-executor
    steps:
      - checkout
      - run:
          name: Quad-sync parity check
          command: ./scripts/release.sh --verify-sync

workflows:
  ci:
    jobs:
      - test-python
      - test-typescript
      - test-rust
      - verify-sync:
          requires:
            - test-python
            - test-typescript
            - test-rust
          filters:
            branches:
              only: main
```

Set environment variables in **Project Settings → Environment Variables** in the CircleCI dashboard.

---

## 9. Release Script — `./scripts/release.sh`

The release script orchestrates all steps of the Quad-Sync pipeline from a single interface. It must be run from the repository root.

### Full command reference

```bash
# ── Run the full 122-test battery across all 3 runtimes ─────────────────────
./scripts/release.sh --check

# ── Bump version synchronously across all 4 manifests ───────────────────────
#    Updates: pyproject.toml, packages/ts/package.json,
#             packages/rust/Cargo.toml, src/jev_harness/__init__.py
./scripts/release.sh --bump 0.1.7

# ── Verify parity across all 4 manifests ────────────────────────────────────
#    Aborts if any version divergence is detected.
./scripts/release.sh --verify-sync

# ── Publish individual runtimes ──────────────────────────────────────────────
./scripts/release.sh --publish rust
./scripts/release.sh --publish npm
./scripts/release.sh --publish python

# ── Create Git tag and push ───────────────────────────────────────────────────
#    Creates annotated tag vX.Y.Z and pushes to origin main with tags.
./scripts/release.sh --git-tag 0.1.7
```

### Complete 6-step release sequence

```bash
# Step 1 — All 122 tests must pass
./scripts/release.sh --check

# Step 2 — Bump version in all 4 manifests simultaneously
./scripts/release.sh --bump 0.1.7

# Step 3 — Rebuild distribution artifacts
npm run build --prefix packages/ts
cargo build --release --manifest-path packages/rust/Cargo.toml

# Step 4 — Confirm parity (MANDATORY before any git push)
./scripts/release.sh --verify-sync

# Step 5 — Commit, tag, push
git add -A
git commit -m "chore: release v0.1.7"
./scripts/release.sh --git-tag 0.1.7
# Equivalent to: git tag v0.1.7 && git push origin main --tags

# Step 6 — Create GitHub Release and monitor CD
gh release create v0.1.7 --title "jev-harness v0.1.7" --notes-file CHANGELOG.md --latest
gh run list --workflow=release.yml
```

> **Golden Rule:** Running `git push` without first executing `./scripts/release.sh --verify-sync` is **strictly prohibited**. Any version divergence across the four manifests will cause downstream registry rejections and broken badges.

---

## 10. Secrets Reference

All secrets must be configured as **repository secrets** (Settings → Secrets and variables → Actions) unless noted otherwise.

| Secret Name | Used By | Description | Where to obtain |
|---|---|---|---|
| `TYPESAFE_API_KEY` | CI workflow (test gate) | API key for remote LLM triage calls | Your LLM provider dashboard |
| `PYPI_API_TOKEN` | Release workflow, PyPI step | PyPI upload token | [pypi.org/manage/account/token/](https://pypi.org/manage/account/token/) |
| `NPM_TOKEN` | Release workflow, npm step | npm automation token (OIDC) | [npmjs.com → Access Tokens](https://www.npmjs.com/settings/~/tokens) |
| `CARGO_REGISTRY_TOKEN` | Release workflow, crates.io step | crates.io API token | [crates.io → Account Settings](https://crates.io/settings/tokens) |
| `GITHUB_TOKEN` | GitHub Release creation | Automatically provided by Actions | No action required |

> **OIDC note:** The npm publish step uses OIDC trusted publishing with Sigstore provenance (`--provenance`). The `id-token: write` permission in the workflow grants this without requiring a long-lived token. `NPM_TOKEN` remains a fallback for non-OIDC environments.

---

## 11. Semantic Exit Codes in CI

`jev-harness` follows strict Unix exit code semantics. Every CI step piping through `test-gate` should branch on these codes:

| Exit Code | Meaning | CI action |
|---|---|---|
| `0` | `skip_llm = true` — failure is deterministic; fix applied locally | Mark step **green**, do not invoke LLM |
| `1` | `skip_llm = false` — deep logic defect; LLM consultation warranted | Mark step **red**, surface error to developer |
| `2` | Syntax error or invalid CLI arguments | Mark step **red**, fix configuration |

### Pattern for CI steps

```bash
# Recommended pattern in any shell-based CI step
pytest -x --tb=short 2>&1 | jev-harness test-gate
GATE_EXIT=${PIPESTATUS[1]}   # capture gate exit, not pytest exit

case $GATE_EXIT in
  0)
    echo "skip_llm=true — proceeding without LLM."
    ;;
  1)
    echo "skip_llm=false — deep defect, aborting pipeline."
    exit 1
    ;;
  2)
    echo "Configuration error in jev-harness invocation."
    exit 2
    ;;
  *)
    echo "Unexpected exit code $GATE_EXIT."
    exit "$GATE_EXIT"
    ;;
esac
```

> **`PIPESTATUS` note:** In bash, `$?` after a pipe reflects the last command's exit. Use `${PIPESTATUS[1]}` (the index of `jev-harness test-gate` in the pipe) to capture the gate's exit code independently of the test runner.

---

*Generated for **jev-harness v0.1.6** · September 2026 · [GitHub](https://github.com/ismaelsoilet/jev-harness)*
