# 🚦 Referência dos Gates

<p align="center">
  <a href="Gates-Reference"><b>🇬🇧 English</b></a> | <b>🇧🇷 Português</b>
</p>

---

O Jev Harness expõe **5 gates de decisão semântica** — cada um é uma função tipada e não-autoregressiva disponível em 3 interfaces: **pipe CLI**, **MCP tool** e **SDK nativo** (Python / TypeScript / Rust).

Todos os gates compartilham o mesmo contrato:
- **Entrada:** Strings brutas (logs de erro, descrições de tarefas, evidências)
- **Saída:** Objeto de resposta tipado com pontuações de confiança calibradas
- **Exit code:** `0` (ação determinística segura) | `1` (LLM ou humano necessário) | `2` (erro de invocação)

---

## Gate 1: `triage_test_failure` — Triagem de Falha de Teste

O gate mais utilizado. Analisa a saída bruta de falha de teste/build e a classifica em uma categoria acionável.

### Categorias de Decisão

| Categoria | `skip_llm` | Exit | Descrição | Exemplo |
|:---|:---|:---|:---|:---|
| `ENV_MISSING` | `true` | `0` | Pacote não instalado ou variável de ambiente ausente | `ModuleNotFoundError: No module named 'scipy'` |
| `FLAKY_TRANSIENT` | `true` | `0` | Falha não-determinística — retry provavelmente terá sucesso | `ECONNREFUSED`, porta ocupada, timeout de rede |
| `TRIVIAL_ASSERTION` | `true` | `0` | Divergência simples de valor detectável por regex | Off-by-one, diferença de formatação de string |
| `DEEP_LOGIC` | `false` | `1` | Bug algorítmico genuíno que requer reasoning | `RecursionError`, `SegmentationFault`, race condition multi-arquivo |
| `CIRCULAR_FAILURE` | `false` | `1` | Mesma correção tentada 2+ vezes sem progresso | Abortar trajetória, notificar usuário |

### Objeto de Resposta

```python
@dataclass
class TriageResult:
    category: str           # ENV_MISSING | FLAKY_TRANSIENT | TRIVIAL_ASSERTION | DEEP_LOGIC | CIRCULAR_FAILURE
    confidence: float       # 0.0–1.0 pontuação calibrada
    skip_llm: bool          # True = execute correção determinística; False = chame LLM
    skip_probability: float # 0.0–1.0 probabilidade de skip seguro
    severity_score: float   # 1.0 (menor) – 4.0 (crítico)
    action_recommendation: str  # Comando shell exato ou instrução LLM
```

### Uso via CLI

```bash
# Pipe diretamente do seu test runner (recomendado)
pytest 2>&1 | jev-harness test-gate

# Analisar um arquivo de log salvo
jev-harness test-gate --log error.log

# Saída JSON legível por máquina
jev-harness test-gate --log error.log --json

# TypeScript (npx)
npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate

# Rust
cargo test 2>&1 | jev test-gate
```

### Exemplo de Saída

```
--- JEV TEST TRIAGE VERDICT ---
Category:         ENV_MISSING
Confidence:       92.0%
Skip LLM Call:    YES (Save Tokens!)
Skip Probability: 96.0%
Severity Score:   1.0 / 4.0
Recommendation:   AUTO-ACTION: Install missing dependency or check environment
                  configuration (Do NOT call LLM).
--------------------------------
Exit code: 0
```

### MCP Tool

```json
{
  "tool": "jev_triage_test_failure",
  "arguments": {
    "error_output": "ModuleNotFoundError: No module named 'scipy'\n...",
    "session_context_tokens": 45000
  }
}
```

### Python SDK

```python
from jev_harness import triage_test_failure, JevClient

client = JevClient()
result = triage_test_failure(raw_traceback, client=client)

if result.skip_llm:
    print(f"Corrija deterministicamente: {result.action_recommendation}")
    # ex.: "pip install scipy"
else:
    chamar_llm_fronteira(erro_filtrado=result.action_recommendation)
```

---

## Gate 2: `should_abort_trajectory` — Quebrador de Doom Loop

Avalia se o plano proposto pelo agente está repetindo um caminho anteriormente falho. Previne loops de desastre circulares que queimam 200.000+ tokens.

### Gatilhos de Abort

O gate recomenda abort (`should_abort=true`, exit `1`) quando:
- A ação proposta coincide com uma tentativa anteriormente falha com ≥ 75% de similaridade semântica
- O mesmo padrão de erro ocorreu ≥ 2 vezes no histórico
- O plano proposto contradiz resultados bem-sucedidos verificados no histórico

### Objeto de Resposta

```python
@dataclass
class AbortDecision:
    should_abort: bool          # True = pare e notifique o usuário
    confidence: float           # 0.0–1.0
    reasoning_summary: str      # Explicação legível do motivo
    suggested_alternative: str  # Sugestão de abordagem alternativa (se abort)
```

### Uso via CLI

```bash
jev-harness abort-check \
  --plan "Tentar novamente reescrever todo o schema do banco sem backup" \
  --history "Tentativa 1 falhou com timeout. Tentativa 2 falhou com erro de chave estrangeira circular."
```

### Exemplo de Saída

```
--- JEV TRAJECTORY GUARD ---
Should Abort:    YES
Confidence:      91.0%
Reason:          O plano proposto é semanticamente idêntico a duas tentativas
                 anteriores falhas. Loop de desastre circular detectado.
Alternative:     Realinhe com o usuário. Considere migração em etapas com deferral de FK.
----------------------------
Exit code: 1
```

---

## Gate 3: `route_model_tier` — Roteador Inteligente de Modelos

Seleciona o tier de modelo mais econômico capaz de realizar a tarefa, prevenindo gastos desnecessários com fronteira.

### Tiers de Roteamento

| Tier | Modelo | Caso de Uso | Custo |
|:---|:---|:---|:---|
| `DETERMINISTIC` | Script local / bash | Correção de typo, formatação, `git status`, renomeação simples | \$0,00 |
| `FAST_SYSTEM1` | Gemini 3.8 Flash / Qwen Omni Flash | Feature simples, complexidade moderada | \$0,002/chamada |
| `BALANCED` | Gemini 3.5 Pro / DeepSeek V4-Pro | Implementação de feature padrão | \$0,05/chamada |
| `HEAVY_SYSTEM2` | Claude Fable 5.1 / GPT-6 Astra | Arquitetura profunda, race conditions multi-arquivo | \$1,00+/chamada |

### Uso via CLI

```bash
# Tarefa simples → DETERMINISTIC
jev-harness route --task "Corrigir typo no docstring e reformatar com black"
# → TIER: DETERMINISTIC | Model: Script Python/Bash Direto (0 Tokens LLM)

# Tarefa complexa → HEAVY_SYSTEM2
jev-harness route --task "Refatorar árvore de supervisão de atores distribuídos em 14 módulos"
# → TIER: HEAVY_SYSTEM2 | Model: Claude Fable 5.1 / GPT-6 Astra (~$10,00/1M entrada)
```

---

## Gate 4: `verify_step_completion` — Verificação de Step

Verificação calibrada e baseada em evidências de se os critérios de sucesso de um step foram atendidos. Previne que agentes reivindiquem conclusão falsamente.

### Uso via CLI

```bash
jev-harness verify \
  --criteria "Deve exportar função format_date e passar todos os 10 testes unitários" \
  --output "Todos os 10 testes unitários passaram em 0.02s. format_date exportada em index.ts."
# → VERIFICADO: true | Confiança: 97.0%
```

### Objeto de Resposta

```python
@dataclass
class VerificationResult:
    verified: bool          # True = critérios atendidos; False = não atendidos
    confidence: float       # 0.0–1.0
    gaps: list[str]         # Critérios específicos não atendidos (se verified=False)
    evidence_summary: str   # Quais evidências foram encontradas
```

---

## Gate 5: `modulate_reasoning_effort` — Astra-Jev

Governa dinamicamente o esforço de reasoning por geração para modelos de fronteira. Compila parâmetros de API específicos por provedor para eliminar latência de CoT desnecessária.

→ Veja a página dedicada [Astra-Jev](Astra-Jev-(PT-BR)) para documentação completa.

### Referência Rápida

```bash
# Avaliar tarefa para DeepSeek
jev-harness reasoning-effort \
  --context "git status e verificar arquivos alterados" \
  --target-provider deepseek --json
# → {"effort": "low", "provider_params": {"extra_body": {"thinking": {"type": "enabled"}}, "reasoning_effort": "low"}}
```

---

## Cross-Gate: Protocolo Canônico de Decisão do Agente

Injete estas regras no system prompt de qualquer agente para impor comportamento ótimo em tokens:

```
PROTOCOLO OBRIGATÓRIO — Governança de Tokens Jev Harness:

1. TRIAGEM ZERO-LLM: Antes de chamar qualquer LLM de fronteira em falha de teste/build,
   execute `jev-harness test-gate` (ou MCP tool `jev_triage_test_failure`).
   Se skip_llm=true (exit 0): execute action_recommendation diretamente. Sem chamada LLM.
   Se skip_llm=false (exit 1): encaminhe APENAS o action_recommendation filtrado
   ao modelo de fronteira — NÃO o traceback bruto completo.

2. CIRCUIT BREAKER: Se qualquer operação falhar 2 vezes consecutivas, DEVE executar
   `jev-harness abort-check` (ou `jev_should_abort_trajectory`).
   Se should_abort=true (exit 1): PARE. Notifique o usuário. Peça direção.
   Nunca queime tokens em uma 3ª tentativa idêntica.

3. MODULAÇÃO DE REASONING (Astra-Jev): Para operações mecânicas
   (comandos git, leituras de arquivo, formatação, edições simples):
   chame `jev_modulate_reasoning_effort` e injete os provider_params retornados
   na chamada de API para desabilitar ou reduzir o esforço de reasoning.
   Reserve reasoning alto/adaptativo APENAS para decisões arquiteturais e
   problemas algorítmicos complexos.
```
