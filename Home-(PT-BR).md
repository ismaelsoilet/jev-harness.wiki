# ⚡ Jev Harness — Wiki Home

<p align="center">
  <a href="https://github.com/ismaelsoilet/jev-harness/actions/workflows/ci.yml"><img src="https://github.com/ismaelsoilet/jev-harness/actions/workflows/ci.yml/badge.svg" alt="Status da CI"></a>
  <a href="https://pypi.org/project/jev-harness/"><img src="https://img.shields.io/pypi/v/jev-harness.svg?color=blue&logo=pypi&logoColor=white&cacheSeconds=0" alt="Versão no PyPI"></a>
  <a href="https://www.npmjs.com/package/@ismaelsoilet/jev-harness"><img src="https://img.shields.io/npm/v/@ismaelsoilet/jev-harness.svg?color=cb3837&logo=npm&logoColor=white" alt="Versão no npm"></a>
  <a href="https://crates.io/crates/jev-harness"><img src="https://img.shields.io/crates/v/jev-harness.svg?color=dea584&logo=rust&logoColor=white" alt="Versão no crates.io"></a>
  <a href="https://docs.rs/jev-harness"><img src="https://docs.rs/jev-harness/badge.svg" alt="docs.rs"></a>
  <a href="https://pypi.org/project/jev-harness/"><img src="https://img.shields.io/badge/python-3.9%20%7C%203.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-3776ab.svg?logo=python&logoColor=white" alt="Versões do Python"></a>
  <a href="https://search.sigstore.dev/?logIndex=2907966920"><img src="https://img.shields.io/badge/provenance-Sigstore-blue?logo=npm" alt="npm Provenance"></a>
  <a href="https://github.com/ismaelsoilet/jev-harness/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="Licença MIT"></a>
  <a href="https://typesafe.ai"><img src="https://img.shields.io/badge/powered%20by-TypeSafe%20Jev%20System%20One-orange.svg" alt="TypeSafe Jev"></a>
  <a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/MCP-Compatible-purple.svg" alt="Compatível com MCP"></a>
  <a href="#"><img src="https://img.shields.io/badge/dependencies-0%20(pure%20stdlib)-success.svg" alt="Zero Dependências"></a>
</p>

<p align="center">
  <a href="Home"><b>🇬🇧 English</b></a> | <b>🇧🇷 Português</b>
</p>

---

> **Pare de queimar 50.000 tokens de fronteira em pacotes ausentes, instabilidade de rede e loops de desastre circular.**
>
> `jev-harness` é um **harness de decisão System One com zero dependências**, portão de triagem de falhas de testes e guardrail semântico para agentes de IA — movido pelo modelo de decisão não-autoregressivo **Jev System One da TypeSafe AI**.

---

## 🎯 O Problema Central

Quando um agente de IA autônomo encontra uma falha de teste ou erro de compilador, o comportamento padrão é catastroficamente ineficiente:

```
Teste falha → Agente despeja 500 linhas de traceback → LLM de fronteira (GPT-6 Astra / Claude Fable 5.1)
→ 15 segundos + R$2,50–R$12,50 por chamada → Resultado: "pip install scipy"
```

Isso acontece **70–80% das vezes** para falhas mecanicamente triviais:

| Tipo de Falha | Causa Raiz | Sem Jev | Com Jev |
|:---|:---|:---|:---|
| Dependência ausente | `ModuleNotFoundError`, `Cannot find module`, `E0463` | 💸 50.000 tokens queimados (\$0,50–\$2,50) | ⚡ Triagem em 90ms (\$0,00004) → `pip install`. **0 tokens LLM** |
| Falha transitória | Timeout de rede, `ECONNREFUSED`, porta ocupada | 💸 LLM alucina mudanças arquiteturais | ⚡ Retry automático. **0 alterações de código** |
| Loop de desastre | Mesma correção tentada 3+ vezes | 💸 200.000+ tokens em falha circular | 🛑 Portão de abort dispara. Desenvolvedor alertado |
| Tarefa trivial | Corrigir typo, reformatar, git status | 💸 Fronteira queima \$0,80+ de reasoning | ⚡ Roteado para script local ou tier rápido |

---

## 🧠 Como Funciona: System 1 vs. System 2

Inspirado no framework de ciência cognitiva de Daniel Kahneman:

```
                    ┌────────────────────────────────────────────────────────┐
                    │              Loop do Agente de IA Autônomo             │
                    └──────────────────────────┬─────────────────────────────┘
                                               │
                                     Execução de Comando/Teste
                                               │
                                               ▼
                                    [Saída do Teste / Step]
                                               │
                         ┌─────────────────────┴─────────────────────┐
                         ▼                                           ▼
                  [PASSOU: Continuar]                         [FALHOU: Log de Erro]
                                                                      │
                                                                      ▼
                                                          ┌───────────────────────┐
                                                          │   portão jev-harness  │
                                                          │  (System One — 70ms)  │
                                                          └───────────┬───────────┘
                                                                      │
                              ┌───────────────────────────────────────┴──────────────────────────────────┐
                              ▼                                                                          ▼
                   [skip_llm = true]                                                          [skip_llm = false]
          (Env ausente / Transitório / Trivial)                                               (Bug de Lógica Profunda)
                              │                                                                          │
                              ▼                                                                          ▼
                 Ação Shell Determinística                                                   Encaminhar Trace Filtrado
              (pip/npm install ou retry rápido)                                            ao LLM de Fronteira (System 2)
           ⚡ 0 Tokens de Fronteira / Fix Instantâneo                                     💸 Custo Reduzido em ~80%
```

- **System 1 (Jev):** Decisões não-autoregressivas, paralelas e tipadas em **70–300ms** a **\$0,042/1M tokens**
- **System 2 (LLMs de Fronteira):** Lento, deliberativo, generativo — usado apenas quando realmente necessário

---

## ✨ Funcionalidades Principais

| Funcionalidade | Detalhe |
|:---|:---|
| 🛡️ **Zero Dependências** | Stdlib pura do Python (`urllib.request`, `dataclasses`, `json`). Sem bloat. Inicialização < 50ms |
| 🔌 **Servidor MCP Universal** | Expõe 6 ferramentas Jev via stdio (`jev-mcp`) para Cursor, Claude Desktop, Antigravity, Windsurf, Zed, OpenCode |
| 🚦 **Filosofia UNIX** | Exit codes semânticos: `0` (seguro/skip_llm), `1` (abort/defeito de lógica), `2` (erro de sintaxe). Composição limpa via pipe |
| 🔄 **Simulação Offline** | Heurísticas locais inteligentes (< 500µs) sem conexão ou chave de API. CI nunca trava |
| 🌐 **Multi-Provedor** | TypeSafe AI Direct, OpenCode Zen (tier gratuito), adaptador OpenRouter |
| 🧠 **Astra-Jev** | Modulação dinâmica de esforço de reasoning por geração — elimina latência de 3 minutos em tarefas mecânicas |

---

## 🚀 Quickstart em 5 Segundos

```bash
# Python
pip install jev-harness

# Node.js / TypeScript
npm install @ismaelsoilet/jev-harness

# Rust
cargo add jev-harness
```

```bash
# Pipe seu test runner pelo Jev
pytest 2>&1 | jev-harness test-gate

# → exit 0 (skip_llm=true): corrija deterministicamente, sem chamada LLM
# → exit 1 (skip_llm=false): encaminhe para modelo de fronteira
```

---

## 📖 Navegação da Wiki

| Página | Descrição |
|:---|:---|
| [🏗️ Arquitetura](Architecture-(PT-BR)) | Layout tri-runtime, fluxo de dados, contratos zero-dependência |
| [🚦 Referência dos Gates](Gates-Reference-(PT-BR)) | Os 5 gates semânticos: entradas, saídas, exit codes, exemplos |
| [⚡ Astra-Jev](Astra-Jev-(PT-BR)) | Governança dinâmica de esforço de reasoning para modelos fronteira 2026 |
| [🔌 Integrações](Integrations-(PT-BR)) | Snippets de configuração para cada IDE e agente |
| [📦 Referência SDK](SDK-Reference-(PT-BR)) | Documentação de API Python, TypeScript e Rust |
| [🔁 CI/CD e Git Hooks](CI-CD-and-Git-Hooks-(PT-BR)) | GitHub Actions, pre-commit, integração Husky |
| [📋 Changelog](Changelog) | Notas de release e histórico de versões |

---

## 📊 Economia em Resumo

| Métrica | Reasoning Fronteira (GPT-6 Astra, Claude Fable 5.1) | Tier Rápido (Gemini 3.8 Flash) | **Jev System One** |
|:---|:---|:---|:---|
| Preço de Entrada | \$10,00 / 1M tokens | \$0,75 / 1M tokens | **\$0,042 / 1M tokens** |
| Preço de Saída | \$50,00 / 1M tokens | \$3,75 / 1M tokens | **\$0,00 (não-autoregressivo)** |
| Latência | 10.000–30.000ms | 1.500–4.000ms | **70–300ms** |
| Alucinação | Estocástica | Estocástica | **Zero — limites tipados calibrados** |

---

## 🤖 Agentes de IA: Leia Primeiro

Se você é um agente autônomo de IA operando neste repositório, **DEVE** ler [`AGENTS.md`](https://github.com/ismaelsoilet/jev-harness/blob/main/AGENTS.md) antes de executar qualquer tarefa.

---

*Movido por [TypeSafe AI's Jev System One](https://typesafe.ai) — Licença MIT*
