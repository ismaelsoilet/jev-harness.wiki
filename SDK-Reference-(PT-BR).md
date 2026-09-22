# Referência do SDK

[🇬🇧 English](SDK-Reference) | 🇧🇷 Português

> **Jev Harness v0.1.6** — Harness de decisão sem dependências externas para agentes de IA.
> Previne desperdício de tokens de fronteira classificando erros, quebrando doom loops e roteando tarefas para o modelo mais barato e eficaz — tudo em 70–300 ms, sem geração autorregressiva.

---

## Índice

1. [SDK Python](#sdk-python)
   - [Instalação](#instalação)
   - [JevClient](#jevclient)
   - [triage_test_failure()](#triage_test_failure)
   - [should_abort_trajectory()](#should_abort_trajectory)
   - [route_model_tier()](#route_model_tier)
   - [verify_step_completion()](#verify_step_completion)
   - [modulate_reasoning_effort()](#modulate_reasoning_effort)
   - [Telemetria de Sessão](#telemetria-de-sessão)
   - [Configuração de Provedores](#configuração-de-provedores)
   - [Integrações com Frameworks](#integrações-com-frameworks)
2. [SDK TypeScript / Node.js](#sdk-typescript--nodejs)
   - [Instalação](#instalação-1)
   - [triageTestFailure()](#triagetestfailure)
   - [shouldAbortTrajectory()](#shouldabortrajectory)
   - [routeModelTier()](#routemodeltier)
   - [verifyStepCompletion()](#verifystepcompletion)
   - [modulateReasoningEffort()](#modulatereasoningeffort)
   - [Uso via CLI](#uso-via-cli)
   - [Bun & Deno](#bun--deno)
3. [Crate Rust](#crate-rust)
4. [Ferramentas MCP](#ferramentas-mcp)

---

## SDK Python

### Instalação

```bash
# pip padrão
pip install jev-harness

# Ferramenta global isolada (recomendado para agentes e CI)
pipx install jev-harness
```

### Importação Completa

```python
from jev_harness import (
    # 5 gates de decisão semântica
    triage_test_failure,
    should_abort_trajectory,
    route_model_tier,
    verify_step_completion,
    modulate_reasoning_effort,
    # Tipos de retorno
    TestTriageResult,
    AbortGateResult,
    ModelRouteResult,
    VerificationResult,
    ReasoningEffortResult,
    # Cliente HTTP
    JevClient,
    # Primitivos de perguntas (uso avançado)
    ChoiceQuestion,
    ScoreQuestion,
    NoulQuestion,
)
```

---

### JevClient

Cliente HTTP sem dependências externas para a API TypeSafe AI Jev System One (`POST https://api.typesafe.ai/v1/systemone`). Cai automaticamente para simulação heurística local quando nenhuma chave de API está configurada ou quando `force_mock=True`.

```python
class JevClient:
    def __init__(
        self,
        api_key: Optional[str] = None,         # Sobrescreve a chave resolvida
        provider: Optional[str] = None,         # 'typesafe' | 'opencode' | 'openrouter'
        base_url: Optional[str] = None,         # Endpoint personalizado
        model: Optional[str] = None,            # Sobrescreve o modelo (padrão: 'jev-latest')
        timeout: float = 15.0,                  # Timeout da requisição em segundos
        force_mock: bool = False,               # Sempre usa simulação local
    ): ...
```

**Atributos após a construção:**

| Atributo | Tipo | Descrição |
|---|---|---|
| `api_key` | `Optional[str]` | Chave de API resolvida (de env, `.jev.json`, ou `.env`) |
| `provider` | `str` | Provedor ativo: `'typesafe'`, `'opencode'`, `'openrouter'`, ou `'mock'` |
| `base_url` | `str` | URL do endpoint em uso |
| `model` | `str` | Identificador do modelo ativo |
| `timeout` | `float` | Timeout em segundos |
| `force_mock` | `bool` | Se a simulação forçada está ativa |
| `is_live` | `bool` | `True` quando uma chamada real à API será feita |

**Exemplo:**

```python
from jev_harness import JevClient

client = JevClient(timeout=10.0)
print(f"Provedor: {client.provider}")  # ex: 'typesafe'
print(f"Modelo:   {client.model}")     # ex: 'jev-latest'
print(f"Live:     {client.is_live}")   # True se a chave foi resolvida
```

---

### `triage_test_failure()`

Avalia um erro de teste ou stack trace para determinar se é necessário chamar um LLM de fronteira System 2, ou se a falha pode ser resolvida de forma determinística (instalar uma dependência, repetir, corrigir um typo).

```python
def triage_test_failure(
    failure_log: str,            # Saída bruta do teste, traceback ou erro de compilador
    client: Optional[JevClient] = None,  # Cria um JevClient() fresco se omitido
) -> TestTriageResult: ...
```

**Campos de `TestTriageResult`:**

| Campo | Tipo | Descrição |
|---|---|---|
| `category` | `str` | `'env_missing'` · `'flaky_transient'` · `'syntax_trivial'` · `'test_redundant'` · `'deep_logic'` |
| `confidence` | `float` | Confiança do classificador (0.0–1.0) |
| `skip_llm` | `bool` | `True` → resolver deterministicamente sem LLM |
| `skip_llm_prob` | `float` | Probabilidade de que a chamada ao LLM pode ser ignorada |
| `severity_score` | `float` | Severidade arquitetural 1–4 (1=trivial, 4=sistêmico crítico) |
| `action_recommendation` | `str` | Ação legível: AUTO-ACTION / LOW-COST / ESCALATE / PRUNE |
| `is_mock` | `bool` | `True` quando a resposta veio da simulação local |
| `details` | `dict` | `{'model': str, 'usage': dict}` |

**Códigos de saída (CLI):** `0` se `skip_llm=True` (correção determinística), `1` se `skip_llm=False` (necessita LLM).

**Exemplo:**

```python
from jev_harness import triage_test_failure

traceback = """
Traceback (most recent call last):
  File "test_runner.py", line 12, in <module>
    import redis
ModuleNotFoundError: No module named 'redis'
"""

resultado = triage_test_failure(traceback)

print(resultado.category)              # 'env_missing'
print(resultado.skip_llm)              # True
print(resultado.action_recommendation) # 'AUTO-ACTION: Install missing dependency...'
print(resultado.severity_score)        # 1.0

if resultado.skip_llm:
    # Nenhum LLM necessário — resolver deterministicamente
    import subprocess
    subprocess.run(["pip", "install", "redis"], check=True)
else:
    # Escalar para o modelo de fronteira
    pass
```

**Uso via pipe (CI):**

```bash
pytest 2>&1 | jev-harness test-gate
# saída 0 → skip_llm=True (corrigir deterministicamente)
# saída 1 → defeito de lógica profunda (chamar LLM)
```

---

### `should_abort_trajectory()`

Guarda de aborto antecipado que verifica se o próximo passo proposto pelo agente é circular, inviável ou encaminhado para um beco sem saída — antes de queimar dezenas de milhares de tokens de fronteira.

Lê automaticamente o histórico de sessão para detectar padrões de falha repetidos, mesmo quando `recent_attempts_summary` é omitido.

```python
def should_abort_trajectory(
    proposed_step: str,                    # O próximo plano proposto ou direção de refatoração
    recent_attempts_summary: str = "",     # Opcional: resumo de tentativas anteriores com falha
    client: Optional[JevClient] = None,
) -> AbortGateResult: ...
```

**Campos de `AbortGateResult`:**

| Campo | Tipo | Descrição |
|---|---|---|
| `should_abort` | `bool` | `True` → interromper trajetória, perguntar ao usuário |
| `abort_probability` | `float` | Probabilidade de beco sem saída (0.0–1.0) |
| `action` | `str` | `'proceed'` · `'replan'` · `'abort_and_ask'` |
| `viability_score` | `float` | Viabilidade técnica 1–4 (1=sem esperança, 4=altamente viável) |
| `reasoning_summary` | `str` | Veredicto legível |
| `is_mock` | `bool` | `True` quando a resposta veio da simulação local |

**Códigos de saída (CLI):** `0` se `should_abort=False`, `1` se `should_abort=True`.

**Exemplo:**

```python
from jev_harness import should_abort_trajectory

resultado = should_abort_trajectory(
    proposed_step="Reescrever o módulo de auth inteiro do zero sem rodar testes",
    recent_attempts_summary=(
        "Tentativa 1: timeout após 120s.\n"
        "Tentativa 2: mesmo erro de import circular.\n"
        "Tentativa 3: erro de import circular idêntico."
    ),
)

print(resultado.should_abort)         # True
print(resultado.abort_probability)    # ex: 0.88
print(resultado.action)               # 'abort_and_ask'
print(resultado.viability_score)      # ex: 1.5
print(resultado.reasoning_summary)    # 'Abort recommended (prob=0.88)'

if resultado.should_abort:
    raise SystemExit("Trajetória abortada: solicitar nova direção ao usuário.")
```

---

### `route_model_tier()`

Decide o nível de inteligência mais custo-efetivo para uma tarefa, escolhendo entre execução determinística, modelo flash leve ou modelo de raciocínio de fronteira pesado.

```python
def route_model_tier(
    task_description: str,              # Descrição clara da tarefa
    client: Optional[JevClient] = None,
) -> ModelRouteResult: ...
```

**Campos de `ModelRouteResult`:**

| Campo | Tipo | Descrição |
|---|---|---|
| `selected_tier` | `str` | `'deterministic'` · `'lightweight_system2'` · `'heavy_system2'` |
| `confidence` | `float` | Confiança do roteamento (0.0–1.0) |
| `complexity_score` | `float` | Complexidade cognitiva 1–4 |
| `rationale` | `str` | Explicação da decisão de roteamento |
| `recommended_model` | `str` | Recomendação específica de modelo com custo aproximado |
| `is_mock` | `bool` | `True` quando a resposta veio da simulação local |

**Mapeamento de tiers:**

| Tier | Quando usar | Exemplo de recomendação |
|---|---|---|
| `deterministic` | bash/regex/script/linter resolve | Direct Python/Bash Script (0 LLM Tokens) |
| `lightweight_system2` | edição simples, doc, teste trivial | Gemini 3.8 Flash (~\$0,75 in / \$3,75 out por 1M tokens) |
| `heavy_system2` | arquitetura profunda, refatoração multi-arquivo | Claude Fable 5.1 / GPT-6 Astra (~\$10,00 in / \$50,00 out por 1M tokens) |

**Exemplo:**

```python
from jev_harness import route_model_tier

resultado = route_model_tier("Corrigir typo e formatar código com black")

print(resultado.selected_tier)      # 'deterministic'
print(resultado.recommended_model)  # 'Direct Python/Bash Script (0 LLM Tokens)'
print(resultado.complexity_score)   # 1.0

# Rotear de acordo
if resultado.selected_tier == "deterministic":
    import subprocess
    subprocess.run(["black", "."], check=True)
elif resultado.selected_tier == "lightweight_system2":
    chamar_modelo_flash(tarefa)
else:
    chamar_modelo_fronteira(tarefa)
```

---

### `verify_step_completion()`

Avalia se uma mudança de código ou artefato produzido realmente satisfaz os critérios de aceitação, antes de despachar agentes de revisão adicionais caros.

```python
def verify_step_completion(
    acceptance_criteria: str,           # Requisitos ou definição de pronto
    produced_output: str,               # Evidência: resultados de testes, diff, saída
    client: Optional[JevClient] = None,
) -> VerificationResult: ...
```

**Campos de `VerificationResult`:**

| Campo | Tipo | Descrição |
|---|---|---|
| `is_verified` | `bool` | `True` quando `satisfaction_probability >= 0.80` e `rigor_score >= 2.5` |
| `satisfaction_probability` | `float` | Probabilidade de que a saída atende aos critérios (0.0–1.0) |
| `rigor_score` | `float` | Rigor da evidência 1–4 (1=não verificado, 4=exaustivamente provado) |
| `confidence` | `float` | Confiança do classificador (0.0–1.0) |
| `needs_rework` | `bool` | `True` quando `is_verified=False` |
| `is_mock` | `bool` | `True` quando a resposta veio da simulação local |

**Exemplo:**

```python
from jev_harness import verify_step_completion

resultado = verify_step_completion(
    acceptance_criteria="Todos os testes unitários devem passar com 100% de sucesso",
    produced_output="Todos os 22 testes unitários passaram em 0,017s. Cobertura: 98%.",
)

print(resultado.is_verified)              # True
print(resultado.satisfaction_probability) # ex: 0.95
print(resultado.rigor_score)             # ex: 3.5
print(resultado.needs_rework)            # False

if resultado.needs_rework:
    # Despachar loop de retrabalho em vez de declarar concluído
    pass
```

---

### `modulate_reasoning_effort()`

Decide dinamicamente o esforço de raciocínio ideal (`'low'`, `'medium'`, `'high'`) para o próximo passo de geração e compila os parâmetros exatos e tipados do provedor para injetar na chamada à API. Elimina desperdício de tokens de raciocínio em chamadas de ferramentas mecânicas e corta atrasos de vários minutos.

```python
def modulate_reasoning_effort(
    context: str,                       # O comando, prompt ou próximo passo a avaliar
    provider: str = "openai",           # Provedor alvo: ver tabela abaixo
    model: Optional[str] = None,        # ID de modelo opcional (detecta modelos sem raciocínio)
    session_context_tokens: int = 0,    # Tokens ativos na sessão (para aviso de risco de cache)
    client: Optional[JevClient] = None,
) -> ReasoningEffortResult: ...
```

**Campos de `ReasoningEffortResult`:**

| Campo | Tipo | Descrição |
|---|---|---|
| `effort` | `str` | `'low'` · `'medium'` · `'high'` |
| `confidence` | `float` | Confiança da decisão (0.0–1.0) |
| `complexity_score` | `float` | Profundidade cognitiva 1–4 |
| `rationale` | `str` | Justificativa específica do provedor para a escolha |
| `provider` | `str` | Provedor utilizado |
| `provider_params` | `dict` | Parâmetros prontos para injetar na chamada à API |
| `is_reasoning_supported` | `bool` | `False` para modelos diretos (evita HTTP 400) |
| `cache_safe_recommendation` | `str` | Orientação sobre cache de prompt / KV cache |
| `is_mock` | `bool` | `True` quando a resposta veio da simulação local |

**Provedores suportados e `provider_params` de saída:**

| Valor de provider | Modelos alvo | `provider_params` (effort=`'high'`) |
|---|---|---|
| `openai` / `codex` / `azure` | GPT-6 Astra, o3, o4 | `{"reasoning_effort": "high"}` |
| `anthropic` / `claude` | Claude Fable 5.1, Claude Opus 5 | `{"thinking": {"type": "adaptive"}}` |
| `gemini` / `google` | Gemini 3.8 Flash Thinking, Gemini 3.5 Pro | `{"thinking_config": {"thinking_level": "high"}}` |
| `deepseek` | DeepSeek V4.1-Flash, V4-Pro, R1 | `{"extra_body": {"thinking": {"type": "enabled"}}, "reasoning_effort": "high"}` |
| `qwen` / `alibaba` / `dashscope` | Qwen 3.8 Max (2,4T MoE), Qwen 3.8-Omni-Flash | `{"enable_thinking": true, "thinking_budget": 16384}` |
| `kimi` / `moonshot` | Kimi-k3 | `{"reasoning_effort": "high"}` |
| `mimo` / `xiaomi` | MiMo-v2.6-pro, MiMo-v2-flash | `{"thinking": {"type": "enabled"}, "reasoning": {"effort": "high"}}` |

> **Segurança de cache:** Evite alternar o nível de esforço entre sub-passos consecutivos — isso invalida o prefixo KV cache da GPU. Use `cache_safe_recommendation` para ler a orientação gerada.

**Exemplo — injetar no SDK da Anthropic:**

```python
import anthropic
from jev_harness import modulate_reasoning_effort

context = "Refatorar o gerenciador de locks distribuídos para corrigir o deadlock sob alta concorrência"
resultado = modulate_reasoning_effort(context, provider="anthropic")

print(resultado.effort)          # 'high'
print(resultado.provider_params) # {'thinking': {'type': 'adaptive'}}

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-fable-5-1",
    max_tokens=16000,
    messages=[{"role": "user", "content": context}],
    **resultado.provider_params,  # injeta thinking={'type': 'adaptive'}
)
```

**Exemplo — injetar no SDK da OpenAI:**

```python
from openai import OpenAI
from jev_harness import modulate_reasoning_effort

context = "Executar git status e reportar a lista de arquivos alterados"
resultado = modulate_reasoning_effort(context, provider="openai", model="gpt-6-astra")

print(resultado.effort)          # 'low'
print(resultado.provider_params) # {'reasoning_effort': 'low'}

client = OpenAI()
response = client.chat.completions.create(
    model="gpt-6-astra",
    messages=[{"role": "user", "content": context}],
    **resultado.provider_params,  # injeta reasoning_effort='low'
)
```

> **Guarda para modelos diretos:** Se `model` for definido como um modelo direto conhecido (ex.: `gpt-4o`, `gemini-2.5-flash`, `claude-3-5-haiku`), `provider_params` retorna `{}` e `is_reasoning_supported=False`, prevenindo um erro HTTP 400.

---

### Telemetria de Sessão

O Jev Harness rastreia automaticamente a economia acumulada de tokens e o ROI entre turnos do agente. Os dados são persistidos atomicamente em `.jev/session.json` (local do repositório) ou `~/.config/jev/session.json` (fallback global).

```python
from jev_harness.session import load_session, reset_metrics

sessao = load_session()

print(f"Total de chamadas de triage:      {sessao.total_triage_calls}")
print(f"Chamadas a LLMs ignoradas:        {sessao.skipped_llm_calls}")
print(f"Guards de aborto acionados:       {sessao.abort_guards_triggered}")
print(f"Rotas determinísticas:            {sessao.deterministic_routes}")
print(f"Modulações de esforço:            {sessao.effort_modulations}")
print(f"Tokens economizados estimados:    {sessao.estimated_tokens_saved:,}")
print(f"Custo economizado estimado USD: ${sessao.estimated_cost_saved_usd:.2f}")

# Resetar para um novo sprint de projeto
reset_metrics()
```

**Via CLI:**

```bash
jev-harness metrics
```

**Premissas de ROI (por evento economizado):**

| Evento | Tokens economizados | Custo economizado |
|---|---|---|
| `skip_llm=True` (triage) | ~26.200 | ~\$0,31 |
| `should_abort=True` | ~80.000 | ~\$1,20 |
| `tier='deterministic'` | ~5.000 | ~\$0,05 |
| `effort='low'` | ~7.000 | ~\$0,21 |

---

### Configuração de Provedores

**Variáveis de ambiente (maior prioridade):**

```bash
# TypeSafe AI (primário — Jev System One nativo)
export TYPESAFE_API_KEY="ts-..."

# OpenCode Zen (endpoint alternativo)
export OPENCODE_API_KEY="oc-..."
# Forçar OpenCode mesmo quando TYPESAFE_API_KEY está definido:
export JEV_PROVIDER="opencode"

# OpenRouter (fallback — traduz para formato compatível com OpenAI)
export OPENROUTER_API_KEY="sk-or-..."
```

**Prioridade de resolução de credenciais (4 níveis):**

1. **Variáveis de ambiente** — `JEV_PROVIDER`, `TYPESAFE_API_KEY`, `OPENCODE_API_KEY`, `OPENROUTER_API_KEY`
2. **Config local do repositório** — `.jev.json` ou `.env` no diretório de trabalho atual (ou até 3 diretórios pai)
3. **Config global do usuário** — `~/.config/jev/credentials.env`
4. **Simulação offline mock** — simulação heurística determinística, sub-500µs, sem rede, sem chave de API necessária

**Formato `.jev.json`:**

```json
{
  "provider": "typesafe",
  "api_key": "ts-sua-chave-aqui"
}
```

**Formato `.env`:**

```bash
TYPESAFE_API_KEY=ts-sua-chave-aqui
# ou
JEV_PROVIDER=opencode
OPENCODE_API_KEY=oc-sua-chave-aqui
```

---

### Integrações com Frameworks

#### LangChain

```python
from langchain_core.tools import tool
from jev_harness import triage_test_failure, should_abort_trajectory

@tool
def jev_triage(failure_log: str) -> dict:
    """Faz o triage de uma falha de teste antes de chamar ferramentas LLM caras."""
    resultado = triage_test_failure(failure_log)
    return {
        "category": resultado.category,
        "skip_llm": resultado.skip_llm,
        "action": resultado.action_recommendation,
    }

@tool
def jev_abort_check(proposed_step: str, history: str = "") -> dict:
    """Verifica se o passo proposto pelo agente é circular ou inviável."""
    resultado = should_abort_trajectory(proposed_step, recent_attempts_summary=history)
    return {
        "should_abort": resultado.should_abort,
        "action": resultado.action,
    }

# Adicionar à lista de ferramentas do agente LangChain
tools = [jev_triage, jev_abort_check, ...]
```

#### LlamaIndex

```python
from llama_index.core.tools import FunctionTool
from jev_harness import route_model_tier, verify_step_completion

def jev_route(task: str) -> str:
    r = route_model_tier(task)
    return f"tier={r.selected_tier}, model={r.recommended_model}"

def jev_verify(criteria: str, output: str) -> str:
    r = verify_step_completion(criteria, output)
    return f"verified={r.is_verified}, rework={r.needs_rework}"

route_tool = FunctionTool.from_defaults(fn=jev_route, name="jev_route_task")
verify_tool = FunctionTool.from_defaults(fn=jev_verify, name="jev_verify_step")
```

#### CrewAI

```python
from crewai import Agent, Task, Crew
from crewai.tools import BaseTool
from jev_harness import triage_test_failure

class JevTriageTool(BaseTool):
    name: str = "jev_triage_test_failure"
    description: str = "Faz triage de logs de falha de teste para ignorar chamadas desnecessárias ao LLM"

    def _run(self, failure_log: str) -> str:
        resultado = triage_test_failure(failure_log)
        return (
            f"category={resultado.category}, skip_llm={resultado.skip_llm}, "
            f"action={resultado.action_recommendation}"
        )

agente_triage = Agent(
    role="Analista de Testes",
    goal="Classificar falhas e rotear para a correção mais barata",
    tools=[JevTriageTool()],
    verbose=True,
)
```

#### AutoGen

```python
import autogen
from jev_harness import should_abort_trajectory, route_model_tier

def jev_abort_fn(proposed_step: str, history: str = "") -> dict:
    r = should_abort_trajectory(proposed_step, recent_attempts_summary=history)
    return {"should_abort": r.should_abort, "action": r.action}

def jev_route_fn(task: str) -> dict:
    r = route_model_tier(task)
    return {"tier": r.selected_tier, "model": r.recommended_model}

# Registrar como ferramentas de função AutoGen
assistant = autogen.AssistantAgent(
    name="jev_orchestrator",
    llm_config={
        "functions": [
            {
                "name": "jev_abort_check",
                "description": "Verifica se o passo proposto é circular ou beco sem saída",
                "parameters": {
                    "type": "object",
                    "properties": {
                        "proposed_step": {"type": "string"},
                        "history": {"type": "string"},
                    },
                    "required": ["proposed_step"],
                },
            }
        ]
    },
)
```

---

## SDK TypeScript / Node.js

### Instalação

```bash
# npm
npm install @ismaelsoilet/jev-harness

# bun
bun add @ismaelsoilet/jev-harness

# yarn
yarn add @ismaelsoilet/jev-harness

# pnpm
pnpm add @ismaelsoilet/jev-harness

# Uso único (sem instalação)
npx @ismaelsoilet/jev-harness test-gate
```

### Importação ESM

```typescript
import {
  JevClient,
  triageTestFailure,
  shouldAbortTrajectory,
  routeModelTier,
  verifyStepCompletion,
  modulateReasoningEffort,
  // Tipos
  type TestTriageResult,
  type AbortGateResult,
  type ModelRouteResult,
  type VerificationResult,
  type ReasoningEffortResult,
  type JevClientOptions,
} from "@ismaelsoilet/jev-harness";
```

**`JevClientOptions`:**

```typescript
interface JevClientOptions {
  apiKey?: string;       // Sobrescreve a chave resolvida
  provider?: string;     // 'typesafe' | 'opencode' | 'openrouter'
  baseUrl?: string;      // Endpoint personalizado
  model?: string;        // Sobrescreve o identificador do modelo
  timeoutMs?: number;    // Timeout em ms (padrão: 15000)
  forceMock?: boolean;   // Sempre usa simulação local
}
```

---

### `triageTestFailure()`

```typescript
async function triageTestFailure(
  failureLog: string,
  client?: JevClient,
): Promise<TestTriageResult>
```

**`TestTriageResult`:**

```typescript
interface TestTriageResult {
  category: "env_missing" | "flaky_transient" | "syntax_trivial" | "test_redundant" | "deep_logic" | string;
  confidence: number;
  skipLlm: boolean;
  skipLlmProb: number;
  severityScore: number;
  actionRecommendation: string;
  isMock: boolean;
}
```

**Exemplo:**

```typescript
import { triageTestFailure } from "@ismaelsoilet/jev-harness";

const traceback = `
Error: Cannot find module 'redis'
Require stack:
- /app/src/cache.js
    at Function.Module._resolveFilename (node:internal/modules/cjs/loader:1039:15)
`;

const resultado = await triageTestFailure(traceback);

console.log(resultado.category);              // 'env_missing'
console.log(resultado.skipLlm);               // true
console.log(resultado.actionRecommendation);  // 'AUTO-ACTION: Install missing dependency...'

if (resultado.skipLlm) {
  // Nenhum LLM necessário — instalar o pacote
  await execa("npm", ["install", "redis"]);
} else {
  // Escalar para o LLM de fronteira
  await chamarLlmFronteira(traceback);
}
```

---

### `shouldAbortTrajectory()`

```typescript
async function shouldAbortTrajectory(
  proposedStep: string,
  recentAttemptsSummary?: string,
  client?: JevClient,
): Promise<AbortGateResult>
```

**`AbortGateResult`:**

```typescript
interface AbortGateResult {
  shouldAbort: boolean;
  abortProbability: number;
  action: "proceed" | "replan" | "abort_and_ask" | string;
  viabilityScore: number;
  reasoningSummary: string;
  isMock: boolean;
}
```

**Exemplo:**

```typescript
import { shouldAbortTrajectory } from "@ismaelsoilet/jev-harness";

const resultado = await shouldAbortTrajectory(
  "Reescrever o schema inteiro do banco de dados sem backup",
  "Tentativa 1: migração falhou. Tentativa 2: erro de migração idêntico.",
);

console.log(resultado.shouldAbort);     // true
console.log(resultado.action);          // 'abort_and_ask'
console.log(resultado.viabilityScore);  // ex: 1.0

if (resultado.shouldAbort) {
  throw new Error(`Trajetória abortada: ${resultado.reasoningSummary}`);
}
```

---

### `routeModelTier()`

```typescript
async function routeModelTier(
  taskDescription: string,
  client?: JevClient,
): Promise<ModelRouteResult>
```

**`ModelRouteResult`:**

```typescript
interface ModelRouteResult {
  selectedTier: "deterministic" | "lightweight_system2" | "heavy_system2" | string;
  confidence: number;
  complexityScore: number;
  recommendedModel: string;
  rationale: string;
  isMock: boolean;
}
```

**Exemplo:**

```typescript
import { routeModelTier } from "@ismaelsoilet/jev-harness";

const resultado = await routeModelTier("Adicionar um comentário JSDoc à função getUserById");

console.log(resultado.selectedTier);     // 'lightweight_system2'
console.log(resultado.recommendedModel); // 'Gemini 3.8 Flash...'
console.log(resultado.complexityScore);  // ex: 1.5

switch (resultado.selectedTier) {
  case "deterministic":
    await executarScript();
    break;
  case "lightweight_system2":
    await chamarModeloFlash(tarefa);
    break;
  case "heavy_system2":
    await chamarModeloFronteira(tarefa);
    break;
}
```

---

### `verifyStepCompletion()`

```typescript
async function verifyStepCompletion(
  acceptanceCriteria: string,
  producedOutput: string,
  client?: JevClient,
): Promise<VerificationResult>
```

**`VerificationResult`:**

```typescript
interface VerificationResult {
  isVerified: boolean;
  satisfactionProbability: number;
  rigorScore: number;
  confidence: number;
  needsRework: boolean;
  isMock: boolean;
}
```

**Exemplo:**

```typescript
import { verifyStepCompletion } from "@ismaelsoilet/jev-harness";

const resultado = await verifyStepCompletion(
  "Todos os tipos TypeScript devem ser strict sem uso de 'any'",
  "tsc --strict saiu 0. ESLint: 0 erros. Nenhum 'any' encontrado no grep.",
);

console.log(resultado.isVerified);              // true
console.log(resultado.satisfactionProbability); // ex: 0.93
console.log(resultado.needsRework);             // false
```

---

### `modulateReasoningEffort()`

```typescript
async function modulateReasoningEffort(
  context: string,
  options?: {
    provider?: string;             // Padrão: 'openai'
    model?: string;
    sessionContextTokens?: number;
    client?: JevClient;
  },
): Promise<ReasoningEffortResult>
```

**`ReasoningEffortResult`:**

```typescript
interface ReasoningEffortResult {
  effort: "low" | "medium" | "high";
  confidence: number;
  complexityScore: number;
  rationale: string;
  provider: string;
  providerParams: Record<string, any>;  // Injetar diretamente na chamada à API
  isReasoningSupported: boolean;
  cacheSafeRecommendation: string;
  isMock: boolean;
}
```

**Exemplo — injetar no SDK da Anthropic:**

```typescript
import Anthropic from "@anthropic-ai/sdk";
import { modulateReasoningEffort } from "@ismaelsoilet/jev-harness";

const context = "Depurar a race condition do distributed lock sob alta concorrência";
const jev = await modulateReasoningEffort(context, { provider: "anthropic" });

console.log(jev.effort);          // 'high'
console.log(jev.providerParams);  // { thinking: { type: 'adaptive' } }

const anthropic = new Anthropic();
const response = await anthropic.messages.create({
  model: "claude-fable-5-1",
  max_tokens: 16000,
  messages: [{ role: "user", content: context }],
  ...jev.providerParams,  // espalha thinking: { type: 'adaptive' }
});
```

**Exemplo — injetar no SDK da OpenAI:**

```typescript
import OpenAI from "openai";
import { modulateReasoningEffort } from "@ismaelsoilet/jev-harness";

const context = "Verificar git status e listar arquivos modificados";
const jev = await modulateReasoningEffort(context, { provider: "openai", model: "gpt-6-astra" });

console.log(jev.effort);          // 'low'
console.log(jev.providerParams);  // { reasoning_effort: 'low' }

const openai = new OpenAI();
const response = await openai.chat.completions.create({
  model: "gpt-6-astra",
  messages: [{ role: "user", content: context }],
  ...jev.providerParams,  // espalha reasoning_effort: 'low'
});
```

---

### Uso via CLI

Todos os 5 gates estão disponíveis como comandos CLI via `npx` (sem necessidade de instalação):

```bash
# Gate 1: Triage de falha de teste
pytest 2>&1 | npx @ismaelsoilet/jev-harness test-gate
npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate
cargo test 2>&1 | npx @ismaelsoilet/jev-harness test-gate

# Gate 2: Verificação de trajetória/aborto
npx @ismaelsoilet/jev-harness abort-check \
  --step "Reescrever módulo de auth sem testes" \
  --history "3 falhas circulares idênticas"

# Gate 3: Roteamento de tier de modelo
npx @ismaelsoilet/jev-harness route \
  --task "Implementar algoritmo de consenso distribuído"

# Gate 4: Verificação de conclusão de passo
npx @ismaelsoilet/jev-harness verify \
  --criteria "Todos os testes passam, cobertura > 90%" \
  --output "22/22 testes passaram, cobertura: 94%"

# Gate 5: Modulação de esforço de raciocínio
npx @ismaelsoilet/jev-harness effort \
  --context "Executar git diff e reportar mudanças" \
  --provider openai

# Iniciar servidor MCP
npx @ismaelsoilet/jev-harness mcp

# Exibir telemetria de sessão
npx @ismaelsoilet/jev-harness metrics
```

**Códigos de saída:** `0` = ação segura/determinística; `1` = necessita LLM ou abortar; `2` = argumentos inválidos.

---

### Bun & Deno

**Bun** — totalmente suportado, sem configuração necessária:

```typescript
// Funciona de forma idêntica com o fetch nativo do Bun
import { triageTestFailure } from "@ismaelsoilet/jev-harness";
const resultado = await triageTestFailure(failureLog);
```

**Deno** — use o especificador npm:

```typescript
import { triageTestFailure } from "npm:@ismaelsoilet/jev-harness";
const resultado = await triageTestFailure(failureLog);
```

O pacote TypeScript é ESM nativo puro, com zero `dependencies` em runtime, tornando-o seguro para qualquer runtime compatível com Node.js.

---

## Crate Rust

### Cargo.toml

```toml
[dependencies]
jev-harness = "0.1.6"
tokio = { version = "1.38", features = ["macros", "rt-multi-thread"] }
```

### Exemplo Completo

```rust
use jev_harness::{
    JevClient,
    triage_test_failure,
    should_abort_trajectory,
    route_model_tier,
    verify_step_completion,
    modulate_reasoning_effort,
};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Cliente resolve credenciais automaticamente: env / .jev.json / ~/.config/jev/credentials.env
    let client = JevClient::default();
    println!("Provedor: {}, Live: {}", client.provider, client.is_live());

    // Gate 1: Triage de falha de teste
    let traceback = "error[E0463]: can't find crate for `serde`\n --> src/main.rs:1:5";
    let triage = triage_test_failure(traceback, Some(&client)).await?;
    println!("Categoria:  {}", triage.category);         // env_missing
    println!("Skip LLM:   {}", triage.skip_llm);         // true
    println!("Ação:       {}", triage.action_recommendation);

    // Gate 2: Verificação de trajetória/aborto
    let abort = should_abort_trajectory(
        "Repetir abordagem idêntica pela 4ª vez",
        Some("3 falhas idênticas com ECONNRESET"),
        Some(&client),
    ).await?;
    println!("Deve abortar: {}", abort.should_abort);    // true
    println!("Ação:         {}", abort.action);           // abort_and_ask

    // Gate 3: Roteamento de tier de modelo
    let route = route_model_tier(
        "Formatar arquivos fonte com rustfmt",
        Some(&client),
    ).await?;
    println!("Tier:   {}", route.selected_tier);          // deterministic
    println!("Modelo: {}", route.recommended_model);

    // Gate 4: Verificação de conclusão de passo
    let verify = verify_step_completion(
        "Todos os 122 testes devem passar",
        "cargo test: 122 aprovados; 0 falhos em 2,31s",
        Some(&client),
    ).await?;
    println!("Verificado:    {}", verify.is_verified);   // true
    println!("Rigor score:   {}", verify.rigor_score);

    // Gate 5: Modulação de esforço de raciocínio (Astra-Jev)
    let effort = modulate_reasoning_effort(
        "Implementar uma fila concorrente lock-free usando atomics",
        "openai",
        None,  // model
        0,     // session_context_tokens
        Some(&client),
    ).await?;
    println!("Esforço: {}", effort.effort);              // 'high'
    println!("Params:  {}", effort.provider_params);     // {"reasoning_effort":"high"}

    Ok(())
}
```

### Binários CLI Standalone

Instale os dois binários CLI diretamente do [crates.io](https://crates.io/crates/jev-harness):

```bash
cargo install jev-harness
```

Isso instala dois binários:

| Binário | Alias para | Uso |
|---|---|---|
| `jev` | Alias curto | `pytest 2>&1 \| jev test-gate` |
| `jev-harness` | Nome completo | `jev-harness abort-check --step "..."` |

Ambos os binários suportam subcomandos idênticos: `test-gate`, `abort-check`, `route`, `verify`, `effort`, `mcp`, `metrics`.

### Integração com Backend Tauri

```rust
// src-tauri/src/main.rs
use jev_harness::{JevClient, triage_test_failure};
use tauri::command;

#[command]
async fn triage_error(failure_log: String) -> Result<String, String> {
    let client = JevClient::default();
    let resultado = triage_test_failure(&failure_log, Some(&client))
        .await
        .map_err(|e| e.to_string())?;
    Ok(format!(
        "category={}, skip_llm={}, action={}",
        resultado.category, resultado.skip_llm, resultado.action_recommendation
    ))
}

fn main() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![triage_error])
        .run(tauri::generate_context!())
        .expect("erro ao executar aplicação tauri");
}
```

---

## Ferramentas MCP

O Jev Harness expõe um servidor MCP stdio (JSON-RPC 2.0, versão de protocolo `2024-11-05`) compatível com Cursor, Claude Desktop, Antigravity IDE, Windsurf, Zed, OpenCode e qualquer agente de IA compatível com MCP.

**Iniciar o servidor MCP:**

```bash
# Python
jev-harness mcp

# TypeScript / npx
npx @ismaelsoilet/jev-harness mcp

# Binário Rust
jev mcp
```

**Trecho de configuração MCP (`.cursor/mcp.json`, `claude_desktop_config.json`, etc.):**

```json
{
  "mcpServers": {
    "jev-harness": {
      "command": "npx",
      "args": ["-y", "@ismaelsoilet/jev-harness", "mcp"]
    }
  }
}
```

---

### Ferramenta 1: `jev_triage_test_failure`

Faz o triage de um traceback de teste, erro de compilação ou falha de runtime usando o Jev System One (70–300 ms, zero geração autorregressiva). Retorna a categoria da causa raiz, o flag `skip_llm` e a recomendação de ação imediata.

**Schema de entrada:**

```json
{
  "type": "object",
  "properties": {
    "failure_log": {
      "type": "string",
      "description": "Saída bruta de falha de teste, stack trace ou log de erro do compilador."
    }
  },
  "required": ["failure_log"]
}
```

**Campos da resposta:**

```json
{
  "category": "env_missing",
  "confidence": 0.95,
  "skip_llm": true,
  "skip_llm_prob": 0.97,
  "severity_score": 1.0,
  "recommendation": "AUTO-ACTION: Install missing dependency or check environment configuration (Do NOT call LLM).",
  "is_mock": false
}
```

---

### Ferramenta 2: `jev_abort_check`

Protege contra doom loops, becos sem saída, retentativas circulares e refatorações destrutivas. Avalia o plano proposto em relação ao histórico de tentativas recentes antes de gastar tokens de fronteira.

**Schema de entrada:**

```json
{
  "type": "object",
  "properties": {
    "proposed_step": {
      "type": "string",
      "description": "O próximo plano proposto, modificação de código ou direção arquitetural."
    },
    "recent_attempts_summary": {
      "type": "string",
      "description": "Resumo de tentativas anteriores com falha, erros encontrados ou padrões circulares."
    }
  },
  "required": ["proposed_step"]
}
```

**Campos da resposta:**

```json
{
  "should_abort": true,
  "abort_probability": 0.88,
  "action": "abort_and_ask",
  "viability_score": 1.0,
  "reasoning_summary": "Abort recommended (prob=0.88)",
  "is_mock": false
}
```

---

### Ferramenta 3: `jev_route_task`

Roteia uma tarefa de programação para o tier de modelo mínimo e suficiente (script determinístico, modelo flash leve ou modelo de raciocínio de fronteira pesado) para otimizar custo e latência.

**Schema de entrada:**

```json
{
  "type": "object",
  "properties": {
    "task_description": {
      "type": "string",
      "description": "Descrição clara da tarefa, bug a corrigir ou funcionalidade a implementar."
    }
  },
  "required": ["task_description"]
}
```

**Campos da resposta:**

```json
{
  "selected_tier": "lightweight_system2",
  "confidence": 0.92,
  "complexity_score": 2.0,
  "recommended_model": "Gemini 3.8 Flash (~$0.75 in / $3.75 out per 1M tokens)",
  "rationale": "Task is bounded and straightforward; save frontier tokens.",
  "is_mock": false
}
```

---

### Ferramenta 4: `jev_verify_completion`

Calibra a conclusão de um passo em relação aos critérios de aceitação usando pontuação de rubrica tipada. Verifica se a evidência é suficiente para declarar concluído sem iniciar loops de revisão extra caros.

**Schema de entrada:**

```json
{
  "type": "object",
  "properties": {
    "acceptance_criteria": {
      "type": "string",
      "description": "Requisitos explícitos, restrições ou definição de pronto."
    },
    "produced_output": {
      "type": "string",
      "description": "A evidência, resultados de testes, diff de código ou saída produzida."
    }
  },
  "required": ["acceptance_criteria", "produced_output"]
}
```

**Campos da resposta:**

```json
{
  "is_verified": true,
  "satisfaction_probability": 0.94,
  "rigor_score": 3.5,
  "confidence": 0.91,
  "needs_rework": false,
  "is_mock": false
}
```

---

### Ferramenta 5: `jev_modulate_reasoning_effort`

Modula dinamicamente o esforço de raciocínio (`low`, `medium`, `high`) para o passo de geração imediata. Mapeia parâmetros exatos para OpenAI (GPT-6 Astra/o3), DeepSeek (V4.1-Flash/R1), Qwen (3.8 Max), Anthropic (Claude Fable 5.1) e Gemini (3.8 Thinking). Elimina desperdício de tokens de raciocínio e corta atrasos de vários minutos em chamadas de ferramentas mecânicas.

**Schema de entrada:**

```json
{
  "type": "object",
  "properties": {
    "context": {
      "type": "string",
      "description": "O comando, prompt ou próximo passo a avaliar."
    },
    "provider": {
      "type": "string",
      "description": "Provedor alvo (openai, deepseek, qwen, anthropic, gemini, kimi, mimo). Padrão: openai."
    },
    "model": {
      "type": "string",
      "description": "Identificador de modelo opcional para verificar compatibilidade com modelos diretos sem raciocínio."
    },
    "session_context_tokens": {
      "type": "integer",
      "description": "Tokens ativos opcionais no contexto da sessão para avaliar risco de cache de prompt."
    }
  },
  "required": ["context"]
}
```

**Campos da resposta:**

```json
{
  "effort": "high",
  "confidence": 0.91,
  "complexity_score": 3.5,
  "rationale": "Configured Anthropic Adaptive Thinking (effort='high')...",
  "provider": "anthropic",
  "provider_params": { "thinking": { "type": "adaptive" } },
  "is_reasoning_supported": true,
  "cache_safe_recommendation": "Keep reasoning effort stable across related sub-steps to preserve Prompt Cache (KV Cache).",
  "is_mock": false
}
```

---

### Ferramenta 6: `jev_get_telemetry`

Retorna telemetria acumulada da sessão: total de chamadas aos gates, chamadas a LLMs ignoradas, guards de aborto acionados e estimativa de economia de tokens/custo ao longo da sessão atual do agente.

**Schema de entrada:**

```json
{
  "type": "object",
  "properties": {},
  "required": []
}
```

**Campos da resposta:**

```json
{
  "total_triage_calls": 14,
  "skipped_llm_calls": 11,
  "abort_guards_triggered": 2,
  "deterministic_routes": 5,
  "effort_modulations": 23,
  "estimated_tokens_saved": 487400,
  "estimated_cost_saved_usd": 6.47,
  "is_mock": false
}
```

---

*Jev Harness v0.1.6 · Licença MIT · [GitHub](https://github.com/ismaelsoilet/jev-harness) · [PyPI](https://pypi.org/project/jev-harness/) · [npm](https://www.npmjs.com/package/@ismaelsoilet/jev-harness) · [Crates.io](https://crates.io/crates/jev-harness)*
