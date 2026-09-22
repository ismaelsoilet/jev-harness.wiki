# ⚡ Jev Harness — Wiki Home

<p align="center">
  <a href="https://github.com/ismaelsoilet/jev-harness/actions/workflows/ci.yml"><img src="https://github.com/ismaelsoilet/jev-harness/actions/workflows/ci.yml/badge.svg" alt="CI Status"></a>
  <a href="https://pypi.org/project/jev-harness/"><img src="https://img.shields.io/pypi/v/jev-harness.svg?color=blue&logo=pypi&logoColor=white&cacheSeconds=0" alt="PyPI version"></a>
  <a href="https://www.npmjs.com/package/@ismaelsoilet/jev-harness"><img src="https://img.shields.io/npm/v/@ismaelsoilet/jev-harness.svg?color=cb3837&logo=npm&logoColor=white&cacheSeconds=0" alt="npm version"></a>
  <a href="https://crates.io/crates/jev-harness"><img src="https://img.shields.io/crates/v/jev-harness.svg?color=dea584&logo=rust&logoColor=white&cacheSeconds=0" alt="crates.io version"></a>
  <a href="https://docs.rs/jev-harness"><img src="https://docs.rs/jev-harness/badge.svg" alt="docs.rs"></a>
  <a href="https://pypi.org/project/jev-harness/"><img src="https://img.shields.io/badge/python-3.9%20%7C%203.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-3776ab.svg?logo=python&logoColor=white" alt="Python Versions"></a>
  <a href="https://search.sigstore.dev/?logIndex=2907966920"><img src="https://img.shields.io/badge/provenance-Sigstore-blue?logo=npm" alt="npm Provenance"></a>
  <a href="https://github.com/ismaelsoilet/jev-harness/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License MIT"></a>
  <a href="https://typesafe.ai"><img src="https://img.shields.io/badge/powered%20by-TypeSafe%20Jev%20System%20One-orange.svg" alt="TypeSafe Jev"></a>
  <a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/MCP-Compatible-purple.svg" alt="MCP Compatible"></a>
  <a href="#"><img src="https://img.shields.io/badge/dependencies-0%20(pure%20stdlib)-success.svg" alt="Zero Dependencies"></a>
</p>

<p align="center">
  <b>🇬🇧 English</b> | <a href="Home-(PT-BR)"><b>🇧🇷 Português</b></a>
</p>

---

> **Stop burning 50,000 frontier tokens on missing packages, network flakiness, and circular doom loops.**
>
> `jev-harness` is a **zero-dependency System One decision harness**, test failure triage gate, and semantic guardrail for AI coding agents — powered by **TypeSafe AI's Jev System One** non-autoregressive decision model.

---

## 🎯 The Core Problem

When an autonomous AI coding agent hits a test failure or compiler error, the default behavior is catastrophically wasteful:

```
Test fails → Agent dumps 500-line traceback → Frontier LLM (GPT-6 Astra / Claude Fable 5.1)
→ 15 seconds + $0.50–$2.50 per call → Output: "pip install scipy"
```

This happens **70–80% of the time** for trivially mechanical failures:

| Failure Type | Root Cause | Without Jev | With Jev |
|:---|:---|:---|:---|
| Missing dependency | `ModuleNotFoundError`, `Cannot find module`, `E0463` | 💸 50,000 tokens burned ($0.50–$2.50) | ⚡ 90ms triage ($0.00004) → `pip install`. **0 LLM tokens** |
| Flaky transient | Network timeout, `ECONNREFUSED`, port busy | 💸 LLM hallucinates architectural changes | ⚡ Auto-retry once. **0 code changes** |
| Doom loop | Same fix attempted 3+ times | 💸 200,000+ tokens in circular failure | 🛑 Abort gate triggers. Developer alerted |
| Trivial task | Fix typo, reformat, git status | 💸 Frontier tier burns $0.80+ reasoning | ⚡ Route to local script or fast tier |

---

## 🧠 How It Works: System 1 vs. System 2

Inspired by Daniel Kahneman's cognitive science framework:

```
                    ┌────────────────────────────────────────────────────────┐
                    │                 AI Coding Agent Loop                   │
                    └──────────────────────────┬─────────────────────────────┘
                                               │
                                     Command/Test Execution
                                               │
                                               ▼
                                      [Test / Step Output]
                                               │
                         ┌─────────────────────┴─────────────────────┐
                         ▼                                           ▼
                   [PASS: Continue]                           [FAIL: Error Log]
                                                                      │
                                                                      ▼
                                                          ┌───────────────────────┐
                                                          │   jev-harness gate    │
                                                          │ (System One — 70ms)   │
                                                          └───────────┬───────────┘
                                                                      │
                              ┌───────────────────────────────────────┴──────────────────────────────────┐
                              ▼                                                                          ▼
                   [skip_llm = true]                                                          [skip_llm = false]
          (Env missing / Flaky / Trivial)                                                       (Deep Logic Bug)
                              │                                                                          │
                              ▼                                                                          ▼
                 Deterministic Shell Action                                                  Dispatch Targeted Trace
              (pip/npm install or fast retry)                                                  to Frontier LLM (System 2)
           ⚡ 0 Frontier Tokens / Instant Fix                                               💸 Cost Reduced by ~80%
```

- **System 1 (Jev):** Non-autoregressive, parallel, typed decisions in **70–300ms** at **\$0.042/1M tokens**
- **System 2 (Frontier LLMs):** Slow, deliberative, generative — used only when truly needed

---

## ✨ Key Features

| Feature | Detail |
|:---|:---|
| 🛡️ **Zero Dependencies** | Pure Python stdlib (`urllib.request`, `dataclasses`, `json`). No pip bloat. Instant startup < 50ms |
| 🔌 **Universal MCP Server** | Exposes 6 Jev tools over stdio (`jev-mcp`) for Cursor, Claude Desktop, Antigravity, Windsurf, Zed, OpenCode |
| 🚦 **UNIX Philosophy** | Semantic exit codes: `0` (safe/skip_llm), `1` (abort/logic defect), `2` (syntax error). Clean pipe composition |
| 🔄 **Offline Simulation** | Intelligent local heuristics (< 500µs) if offline or no API key. CI never crashes |
| 🌐 **Multi-Provider** | TypeSafe AI Direct, OpenCode Zen (free tier), OpenRouter adapter |
| 🧠 **Astra-Jev** | Per-generation reasoning effort modulation — eliminates 3-minute CoT latency on mechanical tasks |

---

## 🚀 5-Second Quickstart

```bash
# Python
pip install jev-harness

# Node.js / TypeScript
npm install @ismaelsoilet/jev-harness

# Rust
cargo add jev-harness
```

```bash
# Pipe your test runner through Jev
pytest 2>&1 | jev-harness test-gate

# → exit 0 (skip_llm=true): fix deterministically, no LLM call
# → exit 1 (skip_llm=false): forward to frontier model
```

---

## 📖 Wiki Navigation

| Page | Description |
|:---|:---|
| [🏗️ Architecture](Architecture) | Tri-runtime layout, data flow, zero-dependency contracts |
| [🚦 Gates Reference](Gates-Reference) | All 5 semantic gates: inputs, outputs, exit codes, examples |
| [⚡ Astra-Jev](Astra-Jev) | Dynamic reasoning effort governance for 2026 frontier models |
| [🔌 Integrations](Integrations) | Config snippets for every IDE and agent |
| [📦 SDK Reference](SDK-Reference) | Python, TypeScript, and Rust API documentation |
| [🔁 CI/CD & Git Hooks](CI-CD-and-Git-Hooks) | GitHub Actions, pre-commit, Husky integration |
| [📋 Changelog](Changelog) | Release notes and version history |

---

## 📊 Economics at a Glance

| Metric | Frontier Reasoning (GPT-6 Astra, Claude Fable 5.1) | Fast Tier (Gemini 3.8 Flash) | **Jev System One** |
|:---|:---|:---|:---|
| Input Pricing | \$10.00 / 1M tokens | \$0.75 / 1M tokens | **\$0.042 / 1M tokens** |
| Output Pricing | \$50.00 / 1M tokens | \$3.75 / 1M tokens | **\$0.00 (non-autoregressive)** |
| Latency | 10,000–30,000ms | 1,500–4,000ms | **70–300ms** |
| Hallucination | Stochastic | Stochastic | **Zero — calibrated typed bounds** |

---

## 🤖 AI Agents: Read This First

If you are an autonomous AI agent operating in this repository, you **MUST** read [`AGENTS.md`](https://github.com/ismaelsoilet/jev-harness/blob/main/AGENTS.md) before executing any task.

---

*Powered by [TypeSafe AI's Jev System One](https://typesafe.ai) — MIT License*
