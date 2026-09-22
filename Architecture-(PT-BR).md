# 🏗️ Arquitetura

<p align="center">
  <a href="Architecture"><b>🇬🇧 English</b></a> | <b>🇧🇷 Português</b>
</p>

---

## Visão Geral

`jev-harness` implementa uma **arquitetura tri-runtime** com paridade semântica estrita entre Python, TypeScript e Rust. Cada gate, cada subcomando CLI e cada exit code se comporta de forma idêntica independentemente do runtime que seu agente ou ambiente de CI utiliza.

---

## Layout Tri-Runtime

```
jev-harness/
├── src/jev_harness/          # Núcleo Python (PyPI: jev-harness)
│   ├── client.py             # Cliente HTTP ultra-resiliente (urllib puro)
│   ├── gates.py              # 5 gates de decisão semântica
│   ├── mcp_server.py         # Servidor MCP stdio universal
│   ├── cli.py                # CLI UNIX (jev-harness / jev-mcp)
│   └── session.py            # Telemetria, ROI, proteção de cache
│
├── packages/
│   ├── ts/                   # Pacote TypeScript (npm: @ismaelsoilet/jev-harness)
│   │   ├── src/
│   │   │   ├── client.ts     # Cliente HTTP (zero deps de runtime)
│   │   │   ├── gates.ts      # 5 gates semânticos (Node / Bun / Deno)
│   │   │   ├── mcp.ts        # Servidor MCP stdio
│   │   │   └── cli.ts        # Entry point CLI via npx
│   │   └── package.json      # Zero dependências de runtime
│   │
│   └── rust/                 # Crate Rust (crates.io: jev-harness)
│       ├── src/
│       │   ├── client.rs     # Cliente HTTP assíncrono com Tokio
│       │   ├── gates.rs      # 5 gates semânticos (Serde tipado)
│       │   └── main.rs       # Binário CLI standalone (jev / jev-harness)
│       └── Cargo.toml        # Apenas Tokio + Serde (sem deps pesadas)
│
├── tests/                    # Bateria de 122 testes (73 Python, 25 Rust, 24 TS)
├── scripts/release.sh        # Automação de release quad-sync
└── .github/workflows/        # Pipeline de CD do GitHub Actions
```

---

## Fluxo de Dados: Pipeline Completo de Decisão

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                         Contexto de Execução do Agente                       │
│  (Claude Code, Cursor, Antigravity, Pi, OpenCode, CI/CD, Loop SDK Customizado)│
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                   Execução de Teste / Build / Step
                                  │
                        [Saída de Erro / Log]
                                  │
              ┌───────────────────┼────────────────────────┐
              ▼                   ▼                        ▼
    [Modo: MCP Tool]       [Modo: CLI Pipe]        [Modo: SDK Nativo]
  jev_triage_test_failure  pytest | jev-harness    triage_test_failure()
  (JSON estruturado)       (stdio + exit code)     (chamada Python/TS/Rust)
              │                   │                        │
              └───────────────────┴────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │   JevClient.request()   │
                    │  (client.py / client.ts │
                    │   / client.rs)          │
                    └────────────┬────────────┘
                                 │
          ┌──────────────────────┼─────────────────────────┐
          ▼                      ▼                         ▼
  [TypeSafe AI Direct]  [OpenCode Zen (Grátis)]  [Adaptador OpenRouter]
  api.typesafe.ai       opencode.ai/zen/v1       openrouter.ai/api
  \$0,042/1M tokens      \$0,00 (Tier Gratuito)   Preço por modelo
          │                      │                         │
          └──────────────────────┴─────────────────────────┘
                                 │
                       [HTTP ~400ms médio]
                       [< 500µs se offline]
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │   Jev System One        │
                    │   Motor de Decisão      │
                    │   Não-Autoregressivo    │
                    └────────────┬────────────┘
                                 │
                    ┌────────────┼────────────┐
                    ▼            ▼            ▼
              [categoria]  [confiança]  [skip_llm]
              [severidade] [ação_rec.]  [provider_params]
                    │
                    ▼
          ┌──────────────────┐
          │  Objeto Resposta │  (dataclass / interface tipada / struct Serde)
          └────────┬─────────┘
                   │
         ┌─────────┴──────────┐
         ▼                    ▼
  [skip_llm = true]    [skip_llm = false]
  exit code: 0         exit code: 1
  Correção Determinística  Encaminhar ao LLM de Fronteira
```

---

## Os 5 Gates de Decisão Semântica

Cada gate é uma função de decisão tipada e não-autoregressiva exposta via CLI, MCP tool e SDK nativo:

| Gate | Comando CLI | MCP Tool | Propósito |
|:---|:---|:---|:---|
| **Triagem de Falha de Teste** | `test-gate` / `triage` | `jev_triage_test_failure` | Classifica erro → correção determinística ou despacho LLM |
| **Deve Abortar Trajetória** | `abort-check` / `abort` | `jev_should_abort_trajectory` | Detecta doom loops e repetições de becos sem saída |
| **Roteamento de Tier de Modelo** | `route` | `jev_route_model_tier` | Seleciona o modelo mais barato capaz para a tarefa |
| **Verificação de Conclusão de Step** | `verify` | `jev_verify_step_completion` | Correspondência calibrada de evidência para critério |
| **Modulação de Esforço de Reasoning** | `reasoning-effort` / `astra-jev` | `jev_modulate_reasoning_effort` | Governança dinâmica de esforço de reasoning por geração |

→ Veja a [Referência dos Gates](Gates-Reference-(PT-BR)) para documentação completa de entrada/saída/exit codes.

---

## Contrato Zero-Dependência (Princípio Anti-Frankenstein)

Inegociável em todos os três runtimes:

| Runtime | Proibido | Permitido |
|:---|:---|:---|
| **Python** | `requests`, `pydantic`, `httpx`, `aiohttp` | Apenas stdlib pura (`urllib.request`, `json`, `dataclasses`, `subprocess`) |
| **TypeScript** | QUALQUER `dependencies` de runtime em `package.json` | `devDependencies` apenas para build/test |
| **Rust** | Frameworks HTTP pesados, bloat de features `reqwest` | `tokio` (runtime async) + `serde` / `serde_json` (serialização) |

**Por quê:** Um otimizador de tokens que precisa de dependências pesadas para instalar é contraditório. O harness deve estar disponível instantaneamente em qualquer ambiente, incluindo imagens mínimas de CI e máquinas offline.

---

## Fallback de Simulação Autônoma

Se nenhuma chave de API estiver configurada ou a rede estiver indisponível, o motor heurístico ativa automaticamente:

```
Requisição API → [Erro de Conexão / Sem Chave]
                        │
                        ▼
         ┌────────────────────────────────┐
         │   Motor Heurístico Local       │
         │   (< 500µs — regex puro)       │
         │                                │
         │  Padrões detectados:           │
         │  • ModuleNotFoundError         │
         │  • Cannot find module          │
         │  • E0463 (crate Rust ausente)  │
         │  • ECONNREFUSED / timeout      │
         │  • Padrões de AssertionError   │
         │  • Histórico de tentativas     │
         └──────────────┬─────────────────┘
                        │
               [Decisão Heurística]
               (fallback conservador:
                prefere skip_llm=false
                para padrões desconhecidos)
```

O heurístico usa defaults conservadores: padrões desconhecidos retornam `skip_llm=false` para nunca bloquear um agente que precisa de assistência LLM em bugs genuínos.

---

## Telemetria de Sessão e Rastreamento de ROI

`session.py` rastreia métricas cumulativas durante uma sessão do agente:

```python
# Rastreado por sessão:
{
  "total_triage_calls": int,
  "llm_calls_skipped": int,       # contagem skip_llm=true
  "abort_stops_triggered": int,   # doom loops interceptados
  "deterministic_routes": int,    # route → DETERMINISTIC
  "reasoning_modulations": int,   # invocações Astra-Jev
  "tokens_saved_estimate": int,   # estimativa conservadora
  "dollars_saved_estimate": float # ao preço de fronteira
}
```

Visualize a qualquer momento: `jev-harness metrics`

---

## Exit Codes Semânticos (Filosofia UNIX)

Todos os comandos CLI e operações de pipe retornam exit codes consistentes:

| Código | Significado | Ação do Agente |
|:---|:---|:---|
| `0` | Seguro — `skip_llm=true`, correção determinística identificada | Executa `action_recommendation` diretamente. Sem chamada LLM. |
| `1` | Defeito de lógica profunda — `skip_llm=false`, OU abort de trajetória recomendado | Encaminha erro filtrado ao LLM de fronteira, ou para e notifica o usuário |
| `2` | Erro de sintaxe — argumentos CLI inválidos ou entrada malformada | Corrija a invocação. Não é um erro no código. |

---

## Pipeline de Release & Sincronização

Todos os quatro registros devem estar sincronizados em todo momento:

```
[Alteração de Código]
     │
     ▼
[1. ./scripts/release.sh --check]   ← 122 testes em todos os 3 runtimes
     │ (100% aprovados)
     ▼
[2. ./scripts/release.sh --bump X.Y.Z]  ← bump em pyproject.toml, package.json, Cargo.toml, __init__.py
     │
     ▼
[3. Rebuild de artefatos]           ← npm run build (TS) & cargo build --release (Rust)
     │
     ▼
[4. ./scripts/release.sh --verify-sync]  ← verificação de paridade em todos os 4 manifestos
     │ (100% sincronizado)
     ▼
[5. git tag vX.Y.Z && git push origin main --tags]
     │
     ▼
[6. GitHub Actions release.yml]     ← auto-publica no PyPI + npm + crates.io
```

> **REGRA INVIOLÁVEL:** Nunca execute `git push` sem antes rodar `./scripts/release.sh --verify-sync`. Divergência de versão entre registros é estritamente proibida.
