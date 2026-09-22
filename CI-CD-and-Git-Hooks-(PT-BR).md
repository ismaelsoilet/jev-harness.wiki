# 🔧 CI/CD e Git Hooks

[🇬🇧 English](CI-CD-and-Git-Hooks) | 🇧🇷 Português

---

## 1. Visão Geral

Cada token consumido em uma falha trivial e reproduzível é um recurso desperdiçado. O `jev-harness` fecha essa lacuna inserindo uma camada de decisão semântica **entre o seu executor de testes e o seu LLM**: se a falha for determinística e a correção for conhecida, o harness a resolve localmente em menos de 500 µs e retorna o código de saída `0` (`skip_llm = true`), preservando inteiramente a sua cota.

Aplicar isso em dois níveis oferece defesa em profundidade:

| Camada | Quando dispara | O que previne |
|---|---|---|
| **Git hook** (pre-commit / Husky) | Antes de um commit ser registrado localmente | Commits quebrados chegando ao repositório remoto |
| **Pipeline de CI** (GitHub Actions, GitLab CI, CircleCI) | A cada push e pull request | Chamadas de LLM desperdiçadas em builds com falhas conhecidas |

Ambas as camadas consomem a mesma interface binária — `jev-harness test-gate` — portanto o comportamento é idêntico tanto quando um desenvolvedor o executa localmente quanto quando um runner o executa na nuvem.

---

## 2. Pre-commit Hook — `.pre-commit-hooks.yaml`

Coloque este arquivo na **raiz do repositório `jev-harness`** (ele já está lá na v0.1.6). Ele declara o hook que os consumidores referenciam via `.pre-commit-config.yaml`.

```yaml
# .pre-commit-hooks.yaml  (raiz do repositório jev-harness)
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

### Referência dos campos do hook

| Campo | Valor | Observações |
|---|---|---|
| `id` | `jev-test-gate` | Identificador estável referenciado nas configs dos consumidores |
| `name` | Rótulo legível por humanos | Exibido na saída do pre-commit |
| `entry` | `jev-harness test-gate` | O entrypoint CLI instalado no virtualenv |
| `language` | `python` | O pre-commit cria um venv isolado automaticamente |
| `stages` | `[pre-commit]` | Executa antes de o commit ser finalizado |
| `pass_filenames` | `false` | O gate lê stdin, não arquivos individuais |
| `always_run` | `true` | Dispara mesmo quando nenhum arquivo rastreado foi alterado |

---

## 3. Config do Consumidor — `.pre-commit-config.yaml`

Adicione isso à **raiz de qualquer projeto** que queira usar o hook:

```yaml
# .pre-commit-config.yaml  (raiz do seu projeto)
repos:
  - repo: https://github.com/ismaelsoilet/jev-harness
    rev: v0.1.6
    hooks:
      - id: jev-test-gate
        # Opcional: passe seu comando de teste explicitamente.
        # Padrão: detecta automaticamente pytest / jest / cargo test.
        args: ["--cmd", "pytest -x --tb=short"]
```

Instale e ative:

```bash
pip install pre-commit
pre-commit install
# Verifique manualmente
pre-commit run jev-test-gate --all-files
```

> **Fixando `rev`:** Sempre fixe em uma tag de release (`v0.1.6`) em vez de um nome de branch. Isso garante reprodutibilidade entre máquinas e runners de CI.

---

## 4. Husky Hook — `.husky/pre-commit`

Para projetos JavaScript / TypeScript que utilizam o [Husky](https://typicode.github.io/husky/), a interface via npx é equivalente:

```bash
#!/usr/bin/env bash
# .husky/pre-commit

set -e

echo "▶  Executando o semantic test gate do jev-harness..."

# Execute sua suíte de testes e passe pelo gate
npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate

EXIT_CODE=$?

if [ "$EXIT_CODE" -eq 0 ]; then
  echo "✅  Gate aprovado (skip_llm=true) — correção determinística aplicada."
  exit 0
elif [ "$EXIT_CODE" -eq 1 ]; then
  echo "❌  Defeito profundo detectado (skip_llm=false) — commit bloqueado. Consulte seu LLM."
  exit 1
else
  echo "⚠️  Gate retornou código de saída $EXIT_CODE — verifique a configuração."
  exit "$EXIT_CODE"
fi
```

Instale o Husky e registre o hook:

```bash
npm install --save-dev husky
npx husky install
npx husky add .husky/pre-commit "bash .husky/pre-commit"
chmod +x .husky/pre-commit
```

---

## 5. GitHub Actions — Workflow de CI

O workflow de CI executa em cada push para `main` e em cada pull request. Ele passa a suíte de testes pelo `jev-harness test-gate` e expõe o código de saída semântico como resultado do job.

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

      # ── Runtime Python ────────────────────────────────────────────────────
      - name: Configurar Python 3.12
        if: matrix.runtime == 'python'
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Instalar dependências Python
        if: matrix.runtime == 'python'
        run: |
          pip install --upgrade pip
          pip install jev-harness pytest

      - name: Executar gate de testes Python
        if: matrix.runtime == 'python'
        env:
          TYPESAFE_API_KEY: ${{ secrets.TYPESAFE_API_KEY }}
        run: |
          pytest -x --tb=short 2>&1 | jev-harness test-gate
          echo "GATE_EXIT=$?" >> "$GITHUB_ENV"

      # ── Runtime TypeScript ─────────────────────────────────────────────────
      - name: Configurar Node.js 22
        if: matrix.runtime == 'typescript'
        uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Instalar dependências TypeScript
        if: matrix.runtime == 'typescript'
        run: |
          cd packages/ts
          npm ci

      - name: Executar gate de testes TypeScript
        if: matrix.runtime == 'typescript'
        env:
          TYPESAFE_API_KEY: ${{ secrets.TYPESAFE_API_KEY }}
        run: |
          cd packages/ts
          npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate
          echo "GATE_EXIT=$?" >> "$GITHUB_ENV"

      # ── Runtime Rust ───────────────────────────────────────────────────────
      - name: Configurar Rust (stable)
        if: matrix.runtime == 'rust'
        uses: dtolnay/rust-toolchain@stable

      - name: Cache de dependências Rust
        if: matrix.runtime == 'rust'
        uses: Swatinem/rust-cache@v2
        with:
          workspaces: "packages/rust"

      - name: Executar gate de testes Rust
        if: matrix.runtime == 'rust'
        env:
          TYPESAFE_API_KEY: ${{ secrets.TYPESAFE_API_KEY }}
        run: |
          cd packages/rust
          cargo test 2>&1 | jev-harness test-gate
          echo "GATE_EXIT=$?" >> "$GITHUB_ENV"

      # ── Resultado do gate ──────────────────────────────────────────────────
      - name: Avaliar resultado do gate
        run: |
          if [ "$GATE_EXIT" -eq 0 ]; then
            echo "✅ skip_llm=true — gate resolveu a falha deterministicamente."
          elif [ "$GATE_EXIT" -eq 1 ]; then
            echo "❌ skip_llm=false — defeito profundo detectado. Consulta ao LLM necessária."
            exit 1
          else
            echo "⚠️ Gate exit $GATE_EXIT — erro de configuração ou argumentos inválidos."
            exit "$GATE_EXIT"
          fi
```

### Adicionando `TYPESAFE_API_KEY` como um GitHub Secret

1. Navegue até **Settings → Secrets and variables → Actions** no seu repositório.
2. Clique em **New repository secret**.
3. Nome: `TYPESAFE_API_KEY` — Valor: sua chave do painel do provedor.
4. Clique em **Add secret**.

O secret fica então disponível como `${{ secrets.TYPESAFE_API_KEY }}` em qualquer step do workflow.

---

## 6. GitHub Actions — Workflow Completo de Release

O workflow de release dispara ao fazer push de uma tag de versão (`vX.Y.Z`) e publica em todos os quatro registros simultaneamente.

```yaml
# .github/workflows/release.yml
name: Release — Quad-Sync Publish

on:
  push:
    tags:
      - "v[0-9]+.[0-9]+.[0-9]+"

permissions:
  contents: write      # Criação de GitHub Release
  id-token: write      # Publicação confiável npm via OIDC (proveniência Sigstore)

jobs:
  # ── Preflight: verificar se 122 testes passam nos 3 runtimes ─────────────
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

      - name: Configurar Python 3.12
        if: matrix.runtime == 'python'
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Executar testes Python (68)
        if: matrix.runtime == 'python'
        run: |
          pip install pytest
          pip install -e ".[dev]"
          pytest --tb=short -q

      - name: Configurar Node.js 22
        if: matrix.runtime == 'typescript'
        uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Executar testes TypeScript (18)
        if: matrix.runtime == 'typescript'
        run: |
          cd packages/ts
          npm ci
          npm test

      - name: Configurar Rust stable
        if: matrix.runtime == 'rust'
        uses: dtolnay/rust-toolchain@stable

      - name: Executar testes Rust (23)
        if: matrix.runtime == 'rust'
        run: |
          cd packages/rust
          cargo test

  # ── Verificação de paridade: versões devem coincidir nos 4 manifestos ────
  verify-sync:
    name: "Verificação de Paridade de Versão"
    needs: test-matrix
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Verificar quad-sync
        run: ./scripts/release.sh --verify-sync

  # ── Publicar no PyPI ───────────────────────────────────────────────────────
  publish-python:
    name: "Publicar → PyPI"
    needs: verify-sync
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Build e publicação
        env:
          PYPI_API_TOKEN: ${{ secrets.PYPI_API_TOKEN }}
        run: |
          pip install build twine
          python -m build
          twine upload dist/* -u __token__ -p "$PYPI_API_TOKEN"

  # ── Publicar no npm (publicação confiável via OIDC) ────────────────────────
  publish-npm:
    name: "Publicar → npm"
    needs: verify-sync
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
          registry-url: "https://registry.npmjs.org"
      - name: Build e publicação com proveniência
        run: |
          cd packages/ts
          npm ci
          npm run build
          npm publish --provenance --access public
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}

  # ── Publicar no crates.io ──────────────────────────────────────────────────
  publish-rust:
    name: "Publicar → crates.io"
    needs: verify-sync
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - name: Publicar crate
        env:
          CARGO_REGISTRY_TOKEN: ${{ secrets.CARGO_REGISTRY_TOKEN }}
        run: |
          cd packages/rust
          cargo publish --token "$CARGO_REGISTRY_TOKEN"

  # ── Criar GitHub Release ───────────────────────────────────────────────────
  github-release:
    name: "Criar GitHub Release"
    needs: [publish-python, publish-npm, publish-rust]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Extrair versão da tag
        id: version
        run: echo "VERSION=${GITHUB_REF_NAME}" >> "$GITHUB_OUTPUT"
      - name: Criar release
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

# ── Matriz de testes ──────────────────────────────────────────────────────────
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

# ── Gate de paridade ───────────────────────────────────────────────────────────
verify-sync:
  stage: gate
  image: python:3.12-slim
  script:
    - ./scripts/release.sh --verify-sync
  needs: [test:python, test:typescript, test:rust]

# ── Release (somente tags) ────────────────────────────────────────────────────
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

Armazene `TYPESAFE_API_KEY`, `PYPI_API_TOKEN`, `NPM_TOKEN` e `CARGO_REGISTRY_TOKEN` em **Settings → CI/CD → Variables** com a flag *Masked* ativada.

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
          name: Instalar dependências
          command: pip install pytest jev-harness -e ".[dev]"
      - run:
          name: Executar gate de testes Python (68 testes)
          command: pytest --tb=short -q 2>&1 | jev-harness test-gate
          environment:
            TYPESAFE_API_KEY: $TYPESAFE_API_KEY

  test-typescript:
    executor: node-executor
    steps:
      - checkout
      - run:
          name: Instalar dependências
          command: cd packages/ts && npm ci
      - run:
          name: Executar gate de testes TypeScript (18 testes)
          command: cd packages/ts && npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate
          environment:
            TYPESAFE_API_KEY: $TYPESAFE_API_KEY

  test-rust:
    executor: rust-executor
    steps:
      - checkout
      - run:
          name: Executar gate de testes Rust (23 testes)
          command: cd packages/rust && cargo test 2>&1 | jev-harness test-gate
          environment:
            TYPESAFE_API_KEY: $TYPESAFE_API_KEY

  verify-sync:
    executor: python-executor
    steps:
      - checkout
      - run:
          name: Verificação de paridade quad-sync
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

Defina as variáveis de ambiente em **Project Settings → Environment Variables** no painel do CircleCI.

---

## 9. Script de Release — `./scripts/release.sh`

O script de release orquestra todas as etapas do pipeline Quad-Sync a partir de uma única interface. Deve ser executado a partir da raiz do repositório.

### Referência completa de comandos

```bash
# # ── Executar a bateria completa de 122 testes nos 3 runtimes ────────────────
./scripts/release.sh --check

# ── Fazer bump síncrono da versão nos 4 manifestos ──────────────────────────
#    Atualiza: pyproject.toml, packages/ts/package.json,
#              packages/rust/Cargo.toml, src/jev_harness/__init__.py
./scripts/release.sh --bump 0.1.7

# ── Verificar paridade nos 4 manifestos ─────────────────────────────────────
#    Aborta se qualquer divergência de versão for detectada.
./scripts/release.sh --verify-sync

# ── Publicar runtimes individuais ───────────────────────────────────────────
./scripts/release.sh --publish rust
./scripts/release.sh --publish npm
./scripts/release.sh --publish python

# ── Criar tag Git e enviar ──────────────────────────────────────────────────
#    Cria a tag anotada vX.Y.Z e envia para origin main com as tags.
./scripts/release.sh --git-tag 0.1.7
```

### Sequência completa de release em 6 etapas

```bash
# Etapa 1 — Todos os 122 testes devem passar
./scripts/release.sh --check

# Etapa 2 — Atualizar versão nos 4 manifestos simultaneamente
./scripts/release.sh --bump 0.1.7

# Etapa 3 — Reconstruir artefatos de distribuição
npm run build --prefix packages/ts
cargo build --release --manifest-path packages/rust/Cargo.toml

# Etapa 4 — Confirmar paridade (OBRIGATÓRIO antes de qualquer git push)
./scripts/release.sh --verify-sync

# Etapa 5 — Commit, tag, push
git add -A
git commit -m "chore: release v0.1.7"
./scripts/release.sh --git-tag 0.1.7
# Equivalente a: git tag v0.1.7 && git push origin main --tags

# Etapa 6 — Criar GitHub Release e monitorar CD
gh release create v0.1.7 --title "jev-harness v0.1.7" --notes-file CHANGELOG.md --latest
gh run list --workflow=release.yml
```

> **Regra de Ouro:** Executar `git push` sem antes executar `./scripts/release.sh --verify-sync` é **estritamente proibido**. Qualquer divergência de versão entre os quatro manifestos causará rejeições nos registros downstream e badges quebrados.

---

## 10. Referência de Secrets

Todos os secrets devem ser configurados como **repository secrets** (Settings → Secrets and variables → Actions), salvo indicação em contrário.

| Nome do Secret | Usado por | Descrição | Onde obter |
|---|---|---|---|
| `TYPESAFE_API_KEY` | Workflow de CI (test gate) | Chave de API para chamadas de triagem remota ao LLM | Painel do seu provedor de LLM |
| `PYPI_API_TOKEN` | Workflow de release, etapa PyPI | Token de upload do PyPI | [pypi.org/manage/account/token/](https://pypi.org/manage/account/token/) |
| `NPM_TOKEN` | Workflow de release, etapa npm | Token de automação npm (OIDC) | [npmjs.com → Access Tokens](https://www.npmjs.com/settings/~/tokens) |
| `CARGO_REGISTRY_TOKEN` | Workflow de release, etapa crates.io | Token de API do crates.io | [crates.io → Account Settings](https://crates.io/settings/tokens) |
| `GITHUB_TOKEN` | Criação do GitHub Release | Fornecido automaticamente pelo Actions | Nenhuma ação necessária |

> **Nota sobre OIDC:** A etapa de publicação no npm usa publicação confiável via OIDC com proveniência Sigstore (`--provenance`). A permissão `id-token: write` no workflow concede isso sem exigir um token de longa duração. `NPM_TOKEN` permanece como fallback para ambientes sem OIDC.

---

## 11. Códigos de Saída Semânticos em CI

O `jev-harness` segue a semântica estrita de códigos de saída Unix. Cada etapa de CI que usa pipe pelo `test-gate` deve ramificar com base nesses códigos:

| Código de Saída | Significado | Ação em CI |
|---|---|---|
| `0` | `skip_llm = true` — falha determinística; correção aplicada localmente | Marcar etapa como **verde**, não invocar LLM |
| `1` | `skip_llm = false` — defeito lógico profundo; consulta ao LLM justificada | Marcar etapa como **vermelha**, expor erro ao desenvolvedor |
| `2` | Erro de sintaxe ou argumentos CLI inválidos | Marcar etapa como **vermelha**, corrigir configuração |

### Padrão para etapas de CI

```bash
# Padrão recomendado em qualquer etapa de CI baseada em shell
pytest -x --tb=short 2>&1 | jev-harness test-gate
GATE_EXIT=${PIPESTATUS[1]}   # captura saída do gate, não do pytest

case $GATE_EXIT in
  0)
    echo "skip_llm=true — prosseguindo sem LLM."
    ;;
  1)
    echo "skip_llm=false — defeito profundo, abortando pipeline."
    exit 1
    ;;
  2)
    echo "Erro de configuração na invocação do jev-harness."
    exit 2
    ;;
  *)
    echo "Código de saída inesperado $GATE_EXIT."
    exit "$GATE_EXIT"
    ;;
esac
```

> **Nota sobre `PIPESTATUS`:** Em bash, `$?` após um pipe reflete a saída do último comando. Use `${PIPESTATUS[1]}` (o índice do `jev-harness test-gate` no pipe) para capturar o código de saída do gate independentemente do executor de testes.

---

*Gerado para **jev-harness v0.1.6** · Setembro de 2026 · [GitHub](https://github.com/ismaelsoilet/jev-harness)*
