# ⚡ Astra-Jev: Dynamic Reasoning Effort Governance

<p align="center">
  <b>🇬🇧 English</b> | <a href="Astra-Jev-(PT-BR)"><b>🇧🇷 Português</b></a>
</p>

---

> Inspired by Vechen ([@miu21590](https://x.com/miu21590)) and the groundbreaking *Astra-Codex* framework. **Astra-Jev** is Jev Harness's autonomous, per-generation reasoning effort modulation system — governed by TypeSafe Jev System One.

---

## The Problem: Reasoning Effort is Binary by Default

In 2026, virtually all frontier coding agents run their entire session with a single, fixed reasoning effort setting:

```
Session Start → [reasoning: HIGH / thinking: enabled]
    │
    ├── "git status" ← 240s CoT, $0.80 wasted
    ├── "read README.md" ← 180s CoT, $0.60 wasted  
    ├── "format code with black" ← 200s CoT, $0.70 wasted
    └── "architect consensus algorithm" ← 45s CoT, $1.50 ACTUALLY NEEDED
```

**The result:** 90%+ of reasoning budget is wasted on mechanical steps that require zero cognition.

---

## The Solution: Per-Generation Effort Evaluation

Astra-Jev evaluates the **cognitive demand** of each individual generation step in **< 500µs locally** (70ms remote), then compiles provider-specific API parameters to match:

```
                 ┌────────────────────────────────────────────────────────┐
                 │                 Autonomous Agent Loop                  │
                 └──────────────────────────┬─────────────────────────────┘
                                            │
                                  Proposed Next Action
                     ("git status", "read file", or "architect kernel")
                                            │
                                            ▼
                            ┌───────────────────────────────┐
                            │         Astra-Jev Gate        │
                            │   (Jev System One Micro-Eval) │
                            └───────────────┬───────────────┘
                                            │
           ┌────────────────────────────────┼────────────────────────────────┐
           ▼                                ▼                                ▼
   [Trivial / Mechanical]          [Standard Feature]             [Deep Architecture]
     Cognitive Depth: LOW           Cognitive Depth: MED          Cognitive Depth: HIGH
           │                                │                                │
           ▼                                ▼                                ▼
  Compile Provider Dialect       Compile Provider Dialect         Compile Provider Dialect
(e.g. enable_thinking: false)    (e.g. reasoning_effort: med)  (e.g. thinking: adaptive max)
           │                                │                                │
           ▼                                ▼                                ▼
 ⚡ 1.5s response (~0 CoT)       🎯 Balanced ~4,000 CoT           🧠 Deep 32,000 CoT
  Saves ~$0.80 (Western)          Normal pricing                   Maximum reasoning
  Saves ~240s (Chinese)           Normal thinking                  Deep exploration
```

---

## Dual ROI by Provider Ecosystem

| Provider Ecosystem | Problem | Without Astra-Jev | With Astra-Jev |
|:---|:---|:---|:---|
| **Western Frontier** (GPT-6 Astra, Claude Fable 5.1) | **Dollar Cost** (\$10/1M in, \$50/1M out) | Burns ~8,000 reasoning tokens (\$0.40–\$1.20) just to inspect `git status` | Injects `effort="low"`, burning only ~300 tokens. **Saves up to \$1.15 per mechanical generation** |
| **Chinese Frontier** (DeepSeek V4.1-Flash, Qwen 3.8 Max, Kimi-k3, MiMo) | **Latency & GPU Starvation** (tokens cheap, but internal CoT takes 3–5 minutes) | Agent enters 200–300 second internal thinking loop before trivial bash command | Disables thinking CoT or sets `effort="low"`. Response in **1.5s instead of 240s** |

---

## Provider Dialect Reference (Verified September 22, 2026)

Each provider uses a different parameter schema. Astra-Jev compiles the correct payload for each:

### OpenAI (GPT-6 Astra, o3-mini, Codex)
```json
{
  "reasoning_effort": "low" | "medium" | "high"
}
```
```bash
jev-harness reasoning-effort --context "git status" --target-provider openai --json
# → {"reasoning_effort": "low"}
```

### Anthropic (Claude Fable 5.1, Claude Opus 5)
```json
{
  "thinking": {"type": "adaptive"},
  "output_config": {"effort": "low" | "medium" | "high"}
}
```
```bash
jev-harness reasoning-effort --context "Architect Raft consensus" --target-provider anthropic --json
# → {"thinking": {"type": "adaptive"}, "output_config": {"effort": "high"}}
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
> ⚠️ **Critical:** `reasoning_content` MUST be preserved in multi-turn tool calling. Stripping it across turns corrupts tool execution in DeepSeek APIs.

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

## Direct Model Safeguard (Auto-Detection of Non-Reasoning Models)

Models that do **not** support reasoning parameters will return `HTTP 400 Bad Request` if these params are injected. Astra-Jev detects them automatically:

**Safeguarded single-pass models (verified 2026-09-22):**
- `gpt-4o`, `gpt-4o-mini`, `gpt-5.6-luna`
- `gemini-2.5-flash`, `gemini-2.0-flash`, `gemini-3.8-live`
- `claude-3-5-haiku`
- `qwen-2.5-coder`
- `llama-3.3`

When detected, Astra-Jev returns:
```json
{
  "effort": "none",
  "is_reasoning_supported": false,
  "provider_params": {},
  "warning": "Model gpt-4o does not support reasoning parameters. Returning empty params to prevent HTTP 400."
}
```

---

## Prompt Cache (KV Cache) Protection

Toggling reasoning parameters mid-session can **invalidate GPU prefix cache** on long contexts (> 100k tokens), forcing a full re-computation.

### Best Practices

1. **For mechanical steps:** Use Jev's `skip_llm=true` path to execute the shell action directly — never call the LLM at all.
2. **For related sub-steps:** Keep reasoning effort **stable** across a single complex implementation block. Don't switch from `high` to `low` and back.
3. **For new task boundaries:** It's safe to switch effort levels at natural task transitions.
4. **Monitor with:** Astra-Jev emits `HIGH CACHE RISK` advisory when `session_context_tokens > 30,000`.

```bash
# Pass current session token count for cache advisories
jev-harness reasoning-effort \
  --context "git commit -m 'fix typo'" \
  --target-provider anthropic \
  --session-context-tokens 85000
# → CACHE ADVISORY: HIGH CACHE RISK — changing reasoning effort may invalidate prefix cache
```

---

## CLI Usage

```bash
# Python CLI
jev-harness reasoning-effort --context "TASK" --target-provider PROVIDER
jev-harness reasoning-effort --context "TASK" --target-provider PROVIDER --model MODEL_ID
jev-harness reasoning-effort --context "TASK" --target-provider PROVIDER --json
jev-harness reasoning-effort --context "TASK" --target-provider PROVIDER --session-context-tokens 45000

# Alias
jev-harness astra-jev --context "TASK" --target-provider PROVIDER

# TypeScript (npx)
npx @ismaelsoilet/jev-harness reasoning-effort --context "TASK" --target-provider PROVIDER --json

# Rust
jev reasoning-effort --context "TASK" --target-provider PROVIDER --json
```

---

## Native SDK Usage

### Python
```python
from jev_harness import modulate_reasoning_effort, JevClient

client = JevClient()

effort = modulate_reasoning_effort(
    context="git diff to check changed files",
    provider="deepseek",
    model="deepseek-v4.1-flash",
    client=client,
)

print(effort.effort)          # "low"
print(effort.provider_params) # {"extra_body": {"thinking": {"type": "enabled"}}, "reasoning_effort": "low"}
print(effort.is_reasoning_supported)  # True

# Inject into your API call:
response = deepseek_client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=messages,
    **effort.provider_params,  # ← inject here
)
```

### TypeScript
```typescript
import { modulateReasoningEffort } from "@ismaelsoilet/jev-harness";

const effort = await modulateReasoningEffort("git status and check changed files", "anthropic");
console.log(effort.effort);          // "low"
console.log(effort.providerParams);  // { thinking: { type: "adaptive" }, output_config: { effort: "low" } }

const response = await anthropic.messages.create({
  model: "claude-fable-5.1",
  messages,
  ...effort.providerParams,  // ← inject here
});
```

### Rust
```rust
use jev_harness::gates::modulate_reasoning_effort;

let effort = modulate_reasoning_effort(
    "Architect distributed consensus protocol",
    "openai",
    Some("gpt-6-astra"),
    None,
).await?;

println!("Effort: {}", effort.effort);           // "high"
println!("Params: {:?}", effort.provider_params); // {"reasoning_effort": "high"}
```

---

## MCP Tool

```json
{
  "tool": "jev_modulate_reasoning_effort",
  "arguments": {
    "context": "git status and verify recent commit changes",
    "target_provider": "deepseek",
    "model": "deepseek-v4.1-flash",
    "session_context_tokens": 25000
  }
}
```

**Response:**
```json
{
  "effort": "low",
  "is_reasoning_supported": true,
  "provider_params": {
    "extra_body": {"thinking": {"type": "enabled"}},
    "reasoning_effort": "low"
  },
  "cache_safe_recommendation": "Safe — context below 30k token threshold",
  "estimated_savings_usd": 0.82
}
```
