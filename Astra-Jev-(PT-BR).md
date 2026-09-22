# ⚡ Astra-Jev: Governança Dinâmica de Esforço de Reasoning

<p align="center">
  <a href="Astra-Jev"><b>🇬🇧 English</b></a> | <b>🇧🇷 Português</b>
</p>

---

> Inspirado por Vechen ([@miu21590](https://x.com/miu21590)) e o revolucionário framework *Astra-Codex*. **Astra-Jev** é o sistema de modulação autônoma de esforço de reasoning por geração do Jev Harness — governado pelo TypeSafe Jev System One.

---

## O Problema: Esforço de Reasoning é Binário por Padrão

Em 2026, praticamente todos os agentes de codificação de fronteira executam toda a sessão com uma única configuração fixa de esforço de reasoning:

```
Início da Sessão → [reasoning: HIGH / thinking: enabled]
    │
    ├── "git status" ← 240s de CoT, $0,80 desperdiçado
    ├── "ler README.md" ← 180s de CoT, $0,60 desperdiçado  
    ├── "formatar código com black" ← 200s de CoT, $0,70 desperdiçado
    └── "arquitetar algoritmo de consenso" ← 45s de CoT, $1,50 REALMENTE NECESSÁRIO
```

**O resultado:** 90%+ do orçamento de reasoning é desperdiçado em steps mecânicos que requerem zero cognição.

---

## A Solução: Avaliação de Esforço por Geração

O Astra-Jev avalia a **demanda cognitiva** de cada step de geração individual em **< 500µs localmente** (70ms remoto), então compila parâmetros de API específicos por provedor para corresponder:

```
                 ┌────────────────────────────────────────────────────────┐
                 │              Loop do Agente Autônomo                   │
                 └──────────────────────────┬─────────────────────────────┘
                                            │
                                 Próxima Ação Proposta
                    ("git status", "ler arquivo", ou "arquitetar kernel")
                                            │
                                            ▼
                            ┌───────────────────────────────┐
                            │         Gate Astra-Jev        │
                            │   (Micro-Avaliação System One)│
                            └───────────────┬───────────────┘
                                            │
           ┌────────────────────────────────┼────────────────────────────────┐
           ▼                                ▼                                ▼
  [Trivial / Mecânico]           [Feature Padrão]              [Arquitetura Profunda]
   Profundidade Cognitiva: LOW    Profundidade Cog.: MED        Profundidade Cog.: HIGH
           │                                │                                │
           ▼                                ▼                                ▼
  Dialeto de Provedor           Dialeto de Provedor            Dialeto de Provedor
(enable_thinking: false)        (reasoning_effort: med)     (thinking: adaptive max)
           │                                │                                │
           ▼                                ▼                                ▼
 ⚡ 1,5s resposta (~0 CoT)      🎯 ~4.000 CoT balanceado       🧠 CoT Profundo 32.000
  Economiza ~$0,80 (Ocidental)   Preço normal                   Reasoning máximo
  Economiza ~240s (Chinês)       Thinking normal                Exploração profunda
```

---

## ROI Duplo por Ecossistema de Provedor

| Ecossistema de Provedor | Problema | Sem Astra-Jev | Com Astra-Jev |
|:---|:---|:---|:---|
| **Fronteira Ocidental** (GPT-6 Astra, Claude Fable 5.1) | **Custo em Dólares** (\$10/1M entrada, \$50/1M saída) | Queima ~8.000 tokens de reasoning (\$0,40–\$1,20) só para inspecionar `git status` | Injeta `effort="low"`, queimando apenas ~300 tokens. **Economiza até \$1,15 por geração mecânica** |
| **Fronteira Chinesa** (DeepSeek V4.1-Flash, Qwen 3.8 Max, Kimi-k3, MiMo) | **Latência & Fome de GPU** (tokens baratos, mas CoT interno leva 3–5 minutos) | Agente entra em loop de thinking interno de 200–300 segundos antes de comando bash trivial | Desabilita CoT de thinking ou define `effort="low"`. Resposta em **1,5s em vez de 240s** |

---

## Referência de Dialeto de Provedor (Verificado em 22/09/2026)

### OpenAI (GPT-6 Astra, o3-mini, Codex)
```json
{
  "reasoning_effort": "low" | "medium" | "high"
}
```

### Anthropic (Claude Fable 5.1, Claude Opus 5)
```json
{
  "thinking": {"type": "adaptive"},
  "output_config": {"effort": "low" | "medium" | "high"}
}
```

### DeepSeek (V4.1-Flash, V4-Pro, R1)
```json
{
  "extra_body": {
    "thinking": {"type": "enabled"}
  },
  "reasoning_effort": "low" | "medium" | "high"
}
```
> ⚠️ **Crítico:** `reasoning_content` DEVE ser preservado no tool calling multi-turno. Removê-lo entre turnos corrompe a execução de tools nas APIs DeepSeek.

### Google Gemini (3.8 Flash Thinking, 3.5 Pro)
```json
{
  "thinking_config": {
    "thinking_level": "none" | "low" | "medium" | "high"
  }
}
```

### Alibaba Qwen (3.8 Max, 3.8 Omni Flash)
```json
{
  "enable_thinking": false | true,
  "thinking_budget": 0 | 4096 | 16384 | 32768
}
```

### Moonshot (Kimi-k3)
```json
{
  "extra_body": {"thinking": false | true}
}
```

### Xiaomi (MiMo v2.6-Pro, v2-Flash)
```json
{
  "thinking": {"type": "disabled" | "enabled"}
}
```

---

## Salvaguarda para Modelos Diretos (Auto-Detecção de Modelos Não-Reasoning)

Modelos que **não** suportam parâmetros de reasoning retornarão `HTTP 400 Bad Request` se esses params forem injetados. O Astra-Jev os detecta automaticamente:

**Modelos single-pass com salvaguarda (verificado 22/09/2026):**
- `gpt-4o`, `gpt-4o-mini`, `gpt-5.6-luna`
- `gemini-2.5-flash`, `gemini-2.0-flash`, `gemini-3.8-live`
- `claude-3-5-haiku`
- `qwen-2.5-coder`
- `llama-3.3`

Quando detectado, o Astra-Jev retorna:
```json
{
  "effort": "none",
  "is_reasoning_supported": false,
  "provider_params": {},
  "warning": "Modelo gpt-4o não suporta parâmetros de reasoning. Retornando params vazios para evitar HTTP 400."
}
```

---

## Proteção de Prompt Cache (KV Cache)

Alternar parâmetros de reasoning no meio da sessão pode **invalidar o GPU prefix cache** em contextos longos (> 100k tokens), forçando recomputação completa.

### Melhores Práticas

1. **Para steps mecânicos:** Use o caminho `skip_llm=true` do Jev para executar a ação shell diretamente — nunca chame o LLM.
2. **Para sub-steps relacionados:** Mantenha o esforço de reasoning **estável** em um bloco de implementação complexo. Não alterne entre `high` e `low` e de volta.
3. **Para novas fronteiras de tarefa:** É seguro mudar os níveis de esforço em transições naturais de tarefa.
4. **Monitorar com:** O Astra-Jev emite aviso `HIGH CACHE RISK` quando `session_context_tokens > 30.000`.

```bash
# Passe a contagem atual de tokens da sessão para avisos de cache
jev-harness reasoning-effort \
  --context "git commit -m 'corrigir typo'" \
  --target-provider anthropic \
  --session-context-tokens 85000
# → AVISO DE CACHE: ALTO RISCO DE CACHE — alterar esforço de reasoning pode invalidar o prefix cache
```

---

## Uso via CLI

```bash
# CLI Python
jev-harness reasoning-effort --context "TAREFA" --target-provider PROVEDOR
jev-harness reasoning-effort --context "TAREFA" --target-provider PROVEDOR --model ID_MODELO
jev-harness reasoning-effort --context "TAREFA" --target-provider PROVEDOR --json

# Alias
jev-harness astra-jev --context "TAREFA" --target-provider PROVEDOR

# TypeScript (npx)
npx @ismaelsoilet/jev-harness reasoning-effort --context "TAREFA" --target-provider PROVEDOR --json

# Rust
jev reasoning-effort --context "TAREFA" --target-provider PROVEDOR --json
```

---

## Uso via SDK Nativo

### Python
```python
from jev_harness import modulate_reasoning_effort, JevClient

client = JevClient()

esforço = modulate_reasoning_effort(
    context="git diff para verificar arquivos alterados",
    provider="deepseek",
    model="deepseek-v4.1-flash",
    client=client,
)

print(esforço.effort)          # "low"
print(esforço.provider_params) # {"extra_body": {"thinking": {"type": "enabled"}}, "reasoning_effort": "low"}

# Injete na sua chamada de API:
resposta = deepseek_client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=mensagens,
    **esforço.provider_params,  # ← injete aqui
)
```

### TypeScript
```typescript
import { modulateReasoningEffort } from "@ismaelsoilet/jev-harness";

const esforco = await modulateReasoningEffort("git status e verificar arquivos alterados", "anthropic");
console.log(esforco.effort);          // "low"
console.log(esforco.providerParams);  // { thinking: { type: "adaptive" }, output_config: { effort: "low" } }

const resposta = await anthropic.messages.create({
  model: "claude-fable-5.1",
  messages,
  ...esforco.providerParams,  // ← injete aqui
});
```

### Rust
```rust
use jev_harness::gates::modulate_reasoning_effort;

let esforco = modulate_reasoning_effort(
    "Arquitetar protocolo de consenso distribuído",
    "openai",
    Some("gpt-6-astra"),
    None,
).await?;

println!("Esforço: {}", esforco.effort);           // "high"
println!("Params: {:?}", esforco.provider_params); // {"reasoning_effort": "high"}
```

---

## MCP Tool

```json
{
  "tool": "jev_modulate_reasoning_effort",
  "arguments": {
    "context": "git status e verificar alterações do commit recente",
    "target_provider": "deepseek",
    "model": "deepseek-v4.1-flash",
    "session_context_tokens": 25000
  }
}
```

**Resposta:**
```json
{
  "effort": "low",
  "is_reasoning_supported": true,
  "provider_params": {
    "extra_body": {"thinking": {"type": "enabled"}},
    "reasoning_effort": "low"
  },
  "cache_safe_recommendation": "Seguro — contexto abaixo do limite de 30k tokens",
  "estimated_savings_usd": 0.82
}
```
