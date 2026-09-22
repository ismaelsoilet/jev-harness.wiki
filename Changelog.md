# 📋 Changelog

🇬🇧 English | 🇧🇷 Português

---

## v0.1.6 — September 2026

- 🛡️ **Expanded Direct Model Safeguards**: Auto-identifies non-reasoning direct execution models (`gpt-4o`, `gpt-4o-mini`, `gemini-2.5-flash`, `gemini-2.0-flash`, `claude-3-5-haiku`, `qwen-2.5-coder`, `llama-3.3`), injecting `{}` to prevent fatal HTTP 400 Bad Request parameter rejections across all 3 runtimes.
- 🧠 **Active Session Context Tokens & Cache Risk Warning**: Added `--session-context-tokens` parameter to CLI and MCP tool. Emits proactive **HIGH CACHE RISK** advisory when session context exceeds 30,000 tokens.
- 💻 **TypeScript CLI `reasoning-effort`**: Full native CLI command support matching Python and Rust.
- 🧪 **Hardened Adversarial Heuristics & 122-Test Battery**: Hardened regex matching for Jest and Pytest logs where `AssertionError` contains module names (guaranteeing `deep_logic` and `skip_llm=false`), preventing premature aborts on forward-progress implementation steps, and reaching 100% pass across 122 tests (73 Python, 25 Rust, 24 TypeScript).
- 🌐 **OpenRouter & Provider Enhancements**: Updated OpenRouter fallback to `google/gemini-2.5-flash` with direct provider config.

---

## v0.1.5 — August 2026

- ⚡ **Astra-Jev Dynamic Reasoning Effort Governance**: Pioneered from Vechen (@miu21590). Modulates per-generation reasoning effort in <500 µs local / 70 ms remote.
- 🌐 **2026 Frontier Models & Dialect Compiling**: Full provider params mapping for OpenAI, Anthropic, Gemini, DeepSeek, Qwen, Kimi, Xiaomi MiMo.
- 🛡️ **Zero-Failure Model Safeguards**: Auto-detects direct single-pass models (`gpt-5.6-luna`, `gemini-3.8-live`) to prevent HTTP 400.
- 🧠 **Prompt Cache (KV Cache) Advisories**: Cache-safety recommendations for 100k+ token sessions.
- 🔌 **Universal MCP Tool & CLI Subcommand**: `jev_modulate_reasoning_effort` MCP tool + `jev-harness reasoning-effort` CLI.
- 🧪 **94-Test Battery**: 100% pass rate (Python 62, Rust 18, TypeScript 14).

---

## v0.1.4 — July 2026

- 🎨 **Badge Standardization**: All badges across PyPI, npm, Crates.io standardized.
- 🔐 **npm OIDC Trusted Publishing**: Migrated to OpenID Connect with Sigstore provenance. No expiring tokens.
- ⚡ **Cross-Runtime CLI Unification**: Standardized subcommands across Python, TypeScript, and Rust.
- 🧪 **82-Test Battery**: 100% pass (Python 54, TypeScript 13, Rust 15).
- 📦 **Tri-Registry Synchronization**: Crates.io, npm, PyPI sync with automated CD.
- 🛡️ **Cross-Platform Hardening**: Python 3.9–3.13, Node 18–22, Rust stable.

---
---

# 📋 Changelog (Português)

🇬🇧 English | 🇧🇷 Português

---

## v0.1.6 — Setembro de 2026

- 🛡️ **Proteções de Modelos Diretos Expandidas**: Identifica automaticamente modelos de execução direta sem raciocínio (`gpt-4o`, `gpt-4o-mini`, `gemini-2.5-flash`, `gemini-2.0-flash`, `claude-3-5-haiku`, `qwen-2.5-coder`, `llama-3.3`), injetando `{}` para prevenir rejeições fatais de parâmetros HTTP 400 Bad Request nos 3 runtimes.
- 🧠 **Tokens de Contexto de Sessão Ativa & Aviso de Risco de Cache**: Adicionado parâmetro `--session-context-tokens` à CLI e à ferramenta MCP. Emite aviso proativo de **ALTO RISCO DE CACHE** quando o contexto da sessão excede 30.000 tokens.
- 💻 **CLI TypeScript `reasoning-effort`**: Suporte completo nativo a comando CLI, equivalente ao Python e Rust.
- 🧪 **Heurísticas Adversariais Reforçadas & Bateria de 122 Testes**: Correspondência de regex reforçada para logs do Jest e Pytest (garantindo `deep_logic` e `skip_llm=false` onde `AssertionError` contém nomes de módulos). 100% de aprovação em 122 testes (73 Python, 25 Rust, 24 TypeScript).
- 🌐 **OpenRouter & Melhorias de Provedor**: Fallback do OpenRouter atualizado para `google/gemini-2.5-flash` com config direta de provedor.

---

## v0.1.5 — Agosto de 2026

- ⚡ **Governança Dinâmica de Esforço de Raciocínio Astra-Jev**: Pioneiro de Vechen (@miu21590). Modula o esforço de raciocínio por geração em <500 µs local / 70 ms remoto.
- 🌐 **Modelos Frontier 2026 & Compilação de Dialetos**: Mapeamento completo de parâmetros de provedor para OpenAI, Anthropic, Gemini, DeepSeek, Qwen, Kimi, Xiaomi MiMo.
- 🛡️ **Proteções de Modelo Zero-Falha**: Detecta automaticamente modelos de passe único direto (`gpt-5.6-luna`, `gemini-3.8-live`) para prevenir HTTP 400.
- 🧠 **Avisos de Prompt Cache (KV Cache)**: Recomendações de segurança de cache para sessões com 100k+ tokens.
- 🔌 **Ferramenta MCP Universal & Subcomando CLI**: Ferramenta MCP `jev_modulate_reasoning_effort` + CLI `jev-harness reasoning-effort`.
- 🧪 **Bateria de 94 Testes**: 100% de taxa de aprovação (Python 62, Rust 18, TypeScript 14).

---

## v0.1.4 — Julho de 2026

- 🎨 **Padronização de Badges**: Todos os badges do PyPI, npm e Crates.io padronizados.
- 🔐 **Publicação Confiável npm via OIDC**: Migrado para OpenID Connect com proveniência Sigstore. Sem tokens com expiração.
- ⚡ **Unificação de CLI Multi-Runtime**: Subcomandos padronizados entre Python, TypeScript e Rust.
- 🧪 **Bateria de 82 Testes**: 100% de aprovação (Python 54, TypeScript 13, Rust 15).
- 📦 **Sincronização Tri-Registro**: Sync entre Crates.io, npm e PyPI com CD automatizado.
- 🛡️ **Hardening Multi-Plataforma**: Python 3.9–3.13, Node 18–22, Rust stable.
