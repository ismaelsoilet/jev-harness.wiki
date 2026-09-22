# 🔌 Integrações

<p align="center">
  <a href="Integrations"><b>🇬🇧 English</b></a> | <b>🇧🇷 Português</b>
</p>

---

> Referência completa de configuração para integrar o **jev-harness v0.1.6** em todas as principais IDEs e agentes de IA. Cada seção contém snippets de configuração prontos para colar, regras de system prompt e instruções de setup.

---

## ⚡ Visão Geral: 4 Modos de Integração

Escolha o modo de integração que se adapta ao ambiente de execução do seu agente. Todos os modos expõem os mesmos 5 gates de decisão semântica — a diferença está apenas em *como* o agente os aciona.

```
┌───────────────────────────────────────────────────────────────────────────────┐
│                          SEU REPOSITÓRIO DE PROJETO                           │
└──────────────────────────────────────┬────────────────────────────────────────┘
                                       │
           ┌───────────────────────────┼───────────────────────────┐
           │                           │                           │
           ▼                           ▼                           ▼
  ┌─────────────────┐        ┌──────────────────┐       ┌──────────────────────┐
  │  Modo 1: MCP    │        │ Modo 2: CLI Pipe  │       │  Modo 3: SDK Nativo  │
  │   Server        │        │   (Pipe de Shell) │       │  Python/TS/Rust      │
  │                 │        │                   │       │                      │
  │ Claude Code     │        │ Pi, Oh My Pi      │       │ Loops de Agente      │
  │ Cursor IDE      │        │ Scripts Codex CLI │       │ LangChain, CrewAI    │
  │ CommandCode     │        │ pytest | jev-...  │       │ AutoGen, LlamaIndex  │
  │ Antigravity IDE │        │ npm test | jev-...│       │ Pipelines TS/Rust    │
  │ Claude Desktop  │        │ cargo test | jev  │       └──────────────────────┘
  │ Windsurf        │        └──────────────────┘
  │ Zed             │
  │ OpenCode        │        ┌──────────────────┐
  └─────────────────┘        │  Modo 4: CI/CD   │
                             │  GitHub Actions   │
                             │  pre-commit hooks │
                             │  Husky / Cargo    │
                             └──────────────────┘
```

| Modo | Melhor Para | Latência | Esforço de Setup |
|:---|:---|:---|:---|
| **MCP Server** | Agentes nativos de IDE com capacidade de tool-calling | 70–300ms (remoto) / <500µs (local) | ~30 segundos |
| **CLI Pipe** | Agentes baseados em shell, pipelines Unix-nativos | Igual | 10 segundos |
| **SDK Nativo** | Loops de agente customizados em Python / TypeScript / Rust | Igual | Minutos |
| **CI/CD** | Pre-commit hooks, GitHub Actions, gates automatizados | Igual | Minutos |

---

## 1. 🤖 Claude Code (`claude` CLI da Anthropic)

Claude Code é a ferramenta de linha de comando totalmente autônoma da Anthropic. Suporta nativamente servidores MCP via stdio e executa comandos bash em um loop sandboxed.

### Registro MCP (Recomendado)

```bash
# Registrar jev-harness via npm/npx (sem instalação prévia necessária)
claude mcp add jev-harness -- npx -y @ismaelsoilet/jev-harness mcp

# Alternativa: registrar via Python (se jev-harness estiver instalado via pip)
claude mcp add jev-harness -- jev-mcp

# Verificar o registro
claude mcp list
```

### Regras de System Prompt no CLAUDE.md

Adicione este bloco ao `CLAUDE.md` do seu projeto (ou global em `~/.claude/CLAUDE.md`):

```markdown
# Protocolo de Governança de Tokens — Jev Harness

## Regra 1 — Triagem Zero-LLM em Falhas
- NUNCA encaminhe tracebacks brutos (>20 linhas) diretamente a um modelo frontier.
- SEMPRE execute `jev-harness test-gate` ou a MCP tool `jev_triage_test_failure` primeiro.
- Se `skip_llm == true` (exit 0): execute `action_recommendation` diretamente. Sem LLM.
- Se `skip_llm == false` (exit 1): encaminhe APENAS o `action_recommendation` filtrado
  ao modelo frontier — NUNCA o traceback bruto completo.

## Regra 2 — Disjuntor em Ações Repetitivas
- Se qualquer operação falhar DUAS vezes seguidas, DEVE executar `jev-harness abort-check`
  ou a MCP tool `jev_abort_check` antes de qualquer terceira tentativa.
- Se `should_abort == true` (exit 1): PARE. Explique o beco sem saída. Peça orientação ao usuário.

## Regra 3 — Modulação de Esforço por Geração (Astra-Jev)
- Para operações mecânicas (git, leitura de arquivos, formatação, edições simples):
  chame `jev_modulate_reasoning_effort` e injete os `provider_params` retornados
  no payload raiz da chamada de API.
- Reserve reasoning alto/adaptativo APENAS para decisões arquiteturais e
  problemas algorítmicos complexos.
```

### Como Funciona Dentro do Claude Code

1. Claude Code executa um conjunto de testes e ele falha → chama `jev_triage_test_failure` via MCP.
2. Se `skip_llm == true` → Claude Code executa `action_recommendation` imediatamente (ex.: `pip install pytest-mock`) — **zero tokens frontier gastos**.
3. Para falhas repetitivas → Claude Code chama `jev_abort_check` antes de alucinar uma terceira tentativa.
4. Para cada geração → Claude Code chama `jev_modulate_reasoning_effort` e injeta os `provider_params` retornados para eliminar latência desnecessária de reasoning.

### Fallback CLI Pipe

```bash
# Se não estiver usando MCP, pipe a saída do teste diretamente
pytest 2>&1 | jev-harness test-gate
npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate

# Guard de trajetória antes de tentar novamente
jev-harness abort-check \
  --plan "Retry rewriting the database migration with forced schema reset" \
  --history "Attempt 1 timed out. Attempt 2 failed on FK constraint."
```

---

## 2. 🧠 OpenAI Codex / Astra-Codex

Os fluxos de trabalho OpenAI Codex (runners CLI, scripts autônomos e implementações Astra-Codex) operam em loops multi-turno rápidos onde o gerenciamento do esforço de reasoning é crítico.

### Regras de System Prompt (`AGENTS.md` / `CODEX.md`)

```markdown
# Protocolo de Reasoning Dinâmico Astra-Jev (OpenAI Codex)

- Module o esforço de reasoning por turno:
  - `reasoning_effort="low"` para etapas mecânicas (git status, leitura de arquivos, formatação).
  - `reasoning_effort="medium"` para implementação de features padrão.
  - `reasoning_effort="high"` APENAS para design de arquitetura e algoritmos complexos.
- Mantenha os prefixos de mensagem limpos: passe parâmetros de dialeto do provider
  no nível RAIZ da API para preservar 100% do KV-cache (GPU prefix cache).
  NUNCA injete no array de mensagens.
- Filtre falhas de teste com `jev-harness test-gate` ANTES de passar para o GPT-6 Astra.
- Verifique a viabilidade da trajetória com `jev-harness abort-check` ANTES de qualquer terceira tentativa.
```

### Modulação de Esforço por Geração (CLI)

```bash
# Consultar Astra-Jev para o nível de esforço adequado antes de chamar a API
jev-harness reasoning-effort \
  --context "Inspect git diff and identify modified imports" \
  --target-provider openai \
  --model gpt-6-astra \
  --json
# → {"reasoning_effort": "low"}

jev-harness reasoning-effort \
  --context "Design the distributed consensus module across 12 services" \
  --target-provider openai \
  --model gpt-6-astra \
  --json
# → {"reasoning_effort": "high"}
```

### Integração via Python SDK (Zero-Cache-Invalidation)

```python
from jev_harness import modulate_reasoning_effort, JevClient

client = JevClient()

# Chamado ANTES de cada etapa de geração no seu loop Codex
effort = modulate_reasoning_effort(
    context=task_step_description,
    provider="openai",
    model="gpt-6-astra",
    client=client,
)

# Injeção no payload raiz preserva 100% do KV-cache da GPU ao longo de 50+ turnos
# NUNCA mute o array de mensagens com parâmetros de reasoning!
response = openai_client.chat.completions.create(
    model="gpt-6-astra",
    messages=session_history,      # NUNCA mute o prefixo de mensagens
    **effort.provider_params        # Injeta: {"reasoning_effort": "low" | "medium" | "high"}
)
```

### Hooks por Etapa no Astra-Codex

```python
# Padrão de hook pre-step do Astra-Codex
def astra_jev_pre_step_hook(step_context: str, history: list[str]) -> dict:
    """Chamado antes de cada geração. Retorna provider_params para injetar."""

    # 1. Guard contra loops infinitos
    if len(history) >= 2:
        abort = should_abort_trajectory(
            proposed_step=step_context,
            recent_attempts_summary="\n".join(history[-3:]),
            client=client,
        )
        if abort.should_abort:
            raise TrajectoryAbortError(abort.reasoning_summary)

    # 2. Obtém o esforço de reasoning ideal
    effort = modulate_reasoning_effort(
        context=step_context,
        provider="openai",
        model="gpt-6-astra",
        client=client,
    )

    return effort.provider_params  # ex.: {"reasoning_effort": "low"}
```

### Triagem de Falhas de Teste

```bash
# Pipe direto em scripts Codex
pytest 2>&1 | jev-harness test-gate

# JSON para consumo programático
pytest 2>&1 | jev-harness test-gate --json
# → {"skip_llm": true, "recommendation": "pip install scipy", "category": "ENV_MISSING"}
```

---

## 3. 🐚 Pi & Oh My Pi

O agente de terminal minimalista de Mario Zechner (`pi`) e harnesses de shell como `oh-my-pi` são projetados para execução Unix-nativa com fluxos de trabalho compostos via pipe.

### Integração Pipe-First

```bash
# Python / Pytest
pytest 2>&1 | jev-harness test-gate

# Node.js / Jest / Vitest
npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate

# Rust / Cargo
cargo test 2>&1 | jev test-gate

# Lógica de branch semântica por código de saída:
# Saída 0 (skip_llm=true)  → Jev identificou uma correção determinística. Execute-a, sem LLM.
# Saída 1 (skip_llm=false) → Bug lógico profundo. Pi deve chamar o modelo frontier.
# Saída 2                  → Erro de invocação. Verifique a sintaxe do jev-harness.
```

### PI.md / `~/.pi_rules`

```markdown
# Regras de Execução Frugal — Pi / Oh My Pi

- Envolva TODOS os testes:
    npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate
    pytest 2>&1 | jev-harness test-gate
- Se exit 0: aplique automaticamente o comando action_recommendation.
- Se exit 1: resuma a falha de forma concisa para o modelo frontier.
- NUNCA passe tracebacks brutos >20 linhas diretamente ao modelo sem triagem.
- SEMPRE execute `jev-harness abort-check` antes de qualquer segunda tentativa de uma etapa com falha.
```

### Plugin Shell `oh-my-pi` (`~/.config/oh-my-pi/plugins/jev.sh`)

```bash
#!/usr/bin/env bash
# Guard do Jev Harness para oh-my-pi
# Faça source deste plugin para envolver todos os comandos de teste/build com triagem Jev.

jev_guard() {
  local cmd="$*"
  local output
  output=$(eval "$cmd" 2>&1)
  local raw_exit=$?

  if [ $raw_exit -ne 0 ]; then
    # Pipe do log de falha pelo jev-harness test-gate
    echo "$output" | jev-harness test-gate
    return ${PIPESTATUS[1]}
  fi

  echo "$output"
  return 0
}

# Aliases para test runners comuns
alias pytest_jev='pytest 2>&1 | jev-harness test-gate'
alias npm_test_jev='npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate'
alias cargo_test_jev='cargo test 2>&1 | jev test-gate'

# Guard de abort de trajetória
jev_abort() {
  jev-harness abort-check --plan "$1" --history "$2"
  if [ $? -eq 1 ]; then
    echo "⛔ JEV ABORT: Loop infinito detectado. Re-alinhe com o usuário antes de prosseguir."
    return 1
  fi
}
```

### Lógica de Branch Autônoma

```bash
# Exemplo completo: padrão test-and-branch do Pi
pytest 2>&1 | jev-harness test-gate --json > /tmp/jev_result.json
JEV_EXIT=$?

if [ $JEV_EXIT -eq 0 ]; then
  # skip_llm=true → execute a correção determinística
  ACTION=$(jq -r '.recommendation' /tmp/jev_result.json)
  eval "$ACTION"
elif [ $JEV_EXIT -eq 1 ]; then
  # skip_llm=false → envie o erro filtrado ao LLM
  FILTERED=$(jq -r '.recommendation' /tmp/jev_result.json)
  pi ask "Fix this error: $FILTERED"
fi
```

---

## 4. ⌨️ CommandCode

CommandCode é um assistente de codificação autônomo centrado no terminal com suporte nativo a servidores MCP e hooks de execução pré-comando.

### Configuração MCP (`.commandcode/config.json`)

```json
{
  "mcpServers": {
    "jev-harness": {
      "command": "npx",
      "args": ["-y", "@ismaelsoilet/jev-harness", "mcp"],
      "env": {
        "JEV_API_KEY": "${JEV_API_KEY}"
      }
    }
  }
}
```

> **Alternativa Python:** Substitua `"command": "npx"` e `"args"` por `"command": "jev-mcp"` e `"args": []` se o `jev-harness` estiver instalado globalmente via pip.

### Regras COMMANDCODE.md

```markdown
# Regras de Segurança e Gate de Tokens — CommandCode

## Em Todo Código de Saída Não-Zero
- Chame a MCP tool `jev_triage_test_failure` com o log bruto de falha.
- Respeite estritamente os vereditos `skip_llm` para preservar a cota frontier.
- Se skip_llm=true: execute action_recommendation imediatamente. Sem deliberação.
- Se skip_llm=false: passe APENAS o action_recommendation filtrado ao modelo.

## Na Segunda Falha Consecutiva
- Chame a MCP tool `jev_abort_check` com a próxima etapa proposta e o histórico de tentativas.
- Se should_abort=true: PARE imediatamente. Reporte a trajetória bloqueada ao usuário.
- NUNCA tente uma terceira ação idêntica sem orientação do usuário.

## Em Toda Etapa de Geração
- Chame a MCP tool `jev_modulate_reasoning_effort` com o contexto da etapa.
- Injete os `provider_params` retornados no nível raiz da chamada de API.
- Para tarefas mecânicas (git, leitura de arquivo, formatação): espere effort="low".
- Para arquitetura e bugs complexos: espere effort="high".
```

### Hook de Pré-Execução (`.commandcode/hooks.json`)

```json
{
  "hooks": {
    "pre_command": {
      "enabled": true,
      "commands": [
        {
          "match": "^(pytest|npm test|cargo test|yarn test|pnpm test)",
          "pipe_to": "jev-harness test-gate",
          "on_exit_0": "apply_recommendation",
          "on_exit_1": "forward_to_llm"
        }
      ]
    }
  }
}
```

---

## 5. 🖱️ Cursor IDE

Cursor é um fork do VS Code com integração MCP profunda e um modo agente que pode chamar tools MCP registradas diretamente da interface de chat e do Composer.

### Configuração MCP (`.cursor/mcp.json`)

Coloque na raiz do seu projeto (escopo de projeto) ou em `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "jev-harness": {
      "command": "npx",
      "args": ["-y", "@ismaelsoilet/jev-harness", "mcp"],
      "env": {
        "JEV_API_KEY": "${JEV_API_KEY}"
      }
    }
  }
}
```

> **Alternativa Python:** `"command": "jev-mcp"`, `"args": []`

### Inicialização Rápida via CLI

```bash
# Gera automaticamente .cursor/mcp.json no projeto atual
jev-harness init --cursor

# Verifica se o servidor MCP é detectável pelo Cursor
npx @ismaelsoilet/jev-harness mcp --version
```

### `.cursor/rules/jev.mdc` (Regras do Agente)

```markdown
---
description: Protocolo de Otimização de Tokens Jev Harness para o Agente Cursor
globs: ["**/*"]
alwaysApply: true
---

# Protocolo Jev Harness

Antes de gastar tokens em falhas de teste ou compilação:

1. Sempre passe a saída do teste pelo `jev-harness test-gate` ou invoque
   a MCP tool `jev_triage_test_failure`.
2. Se `skip_llm` for true: execute a ação recomendada imediatamente
   sem consultar o modelo. Zero deliberação.
3. Se uma tarefa falhar em 2 tentativas consecutivas, invoque `jev_abort_check`
   antes de propor uma terceira tentativa.
4. Se `should_abort` for true: interrompa a execução e reporte a trajetória
   bloqueada ao usuário.
5. Para cada geração envolvendo trabalho mecânico, invoque
   `jev_modulate_reasoning_effort` e injete `provider_params` no nível
   raiz da API.
```

### `.cursorrules` Alternativo (Formato Legado)

```
# Governança de Tokens Jev Harness

REGRA 1 — TRIAGEM DE FALHA DE TESTE
  Sempre chame `jev_triage_test_failure` em códigos de saída não-zero.
  Nunca encaminhe tracebacks brutos >20 linhas ao modelo frontier.
  skip_llm=true → execute action_recommendation. Sem chamada ao modelo.
  skip_llm=false → passe apenas a recomendação filtrada ao modelo.

REGRA 2 — PREVENÇÃO DE DOOM LOOP
  Após 2 tentativas com falha na mesma tarefa:
  → Chame `jev_abort_check` com a etapa proposta e o histórico.
  → Se should_abort=true: PARE. Reporte ao usuário. Não tente novamente.

REGRA 3 — MODULAÇÃO DE REASONING
  Antes de cada geração, chame `jev_modulate_reasoning_effort`.
  Injete os `provider_params` retornados no nível raiz (não em messages[]).
  Comandos git, leituras, formatação → effort="low".
  Arquitetura multi-arquivo → effort="high".
```

---

## 6. 🖥️ Claude Desktop

Claude Desktop é o aplicativo desktop nativo da Anthropic com suporte completo a tools MCP. A configuração fica no arquivo de configuração MCP global.

### Localização do Arquivo de Configuração

| SO | Caminho |
|:---|:---|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Linux | `~/.config/claude/claude_desktop_config.json` |

### `claude_desktop_config.json`

```json
{
  "mcpServers": {
    "jev-harness": {
      "command": "npx",
      "args": ["-y", "@ismaelsoilet/jev-harness", "mcp"],
      "env": {
        "JEV_API_KEY": "${JEV_API_KEY}"
      }
    }
  }
}
```

> **Alternativa Python:** `"command": "jev-mcp"`, `"args": []`

### Reinicialização Necessária

Após editar o arquivo de configuração, feche e reabra o Claude Desktop completamente. Verifique se o ícone de martelo do `jev-harness` aparece no painel de tools antes de iniciar uma sessão.

### Exemplo de Acionamento no Claude Desktop

```
"Antes de prosseguirmos com o refactoring, analise este erro com jev_triage_test_failure:
[cole o traceback aqui]"
```

O Claude Desktop invocará automaticamente a MCP tool e retornará um veredito estruturado sem queimar tokens de reasoning.

---

## 7. 🌌 Google Antigravity IDE

O Google Antigravity IDE é um ambiente de codificação agêntico com suporte nativo a MCP, hooks `PreInvocation` e um sistema de skills composável.

### Configuração MCP (`mcp_config.json`)

```json
{
  "mcpServers": {
    "jev-harness": {
      "command": "npx",
      "args": ["-y", "@ismaelsoilet/jev-harness", "mcp"],
      "env": {
        "JEV_API_KEY": "${JEV_API_KEY}"
      }
    }
  }
}
```

> **Alternativa Python:** `"command": "jev-mcp"`, `"args": []`

### `hooks.json` — Hook PreInvocation

```json
{
  "hooks": {
    "PreToolInvocation": [
      {
        "matcher": {
          "tool_name": "run_terminal_cmd",
          "command_pattern": "^(pytest|npm test|cargo test|yarn test|pnpm test|go test)"
        },
        "action": {
          "type": "pipe_output_to",
          "command": "jev-harness test-gate",
          "on_exit_0": {
            "behavior": "apply_recommendation",
            "skip_original_tool": true
          },
          "on_exit_1": {
            "behavior": "forward_recommendation_to_agent"
          }
        }
      }
    ],
    "PreGeneration": [
      {
        "action": {
          "type": "mcp_call",
          "tool": "jev_modulate_reasoning_effort",
          "arguments": {
            "context": "{{generation_context}}",
            "provider": "{{active_provider}}"
          },
          "inject_response": "provider_params"
        }
      }
    ]
  }
}
```

### Regras GEMINI.md / `.agents/rules/jev_protocol.md`

```markdown
# Economia de Tokens & Safeguards de Gate (Antigravity IDE)

## Protocolo Obrigatório
- SEMPRE faça triagem de falhas de compilador e teste usando `jev-harness test-gate`
  (CLI) ou `jev_triage_test_failure` (MCP tool) antes de qualquer chamada ao modelo.
- Respeite estritamente os vereditos `skip_llm` para preservar a cota frontier.
- Proteja trajetórias longas contra becos sem saída circulares com
  `jev-harness abort-check` ou `jev_abort_check`.

## Modulação de Reasoning
- Chame `jev_modulate_reasoning_effort` antes de cada geração não-trivial.
- Para operações bash mecânicas (git, ls, cat, format): effort="low".
- Para design arquitetural ou condições de corrida multi-arquivo: effort="high".
- Injete `provider_params` no nível raiz do payload da API — nunca dentro de messages[].
```

---

## 8. 🌊 Windsurf

Windsurf (Codeium) é uma IDE com suporte integrado a servidores MCP e um modo agêntico Cascade.

### Configuração MCP (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "jev-harness": {
      "command": "npx",
      "args": ["-y", "@ismaelsoilet/jev-harness", "mcp"],
      "env": {
        "JEV_API_KEY": "${JEV_API_KEY}"
      }
    }
  }
}
```

> **Alternativa Python:** Substitua `"command"` por `"jev-mcp"` e limpe `"args"`.

### Configuração Escopo de Projeto (`<project-root>/.windsurf/mcp.json`)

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

### `.windsurf/rules/jev-protocol.md` (Regras Cascade)

```markdown
# Regras Jev Harness para o Cascade do Windsurf

- Em qualquer falha de teste/build: chame a MCP tool `jev_triage_test_failure` primeiro.
- Se skip_llm=true: execute o comando action_recommendation imediatamente.
- Se skip_llm=false: passe a recomendação filtrada ao modelo.
- Antes de qualquer segunda tentativa: chame `jev_abort_check`.
- Antes de cada geração: chame `jev_modulate_reasoning_effort` e injete
  os provider_params retornados no nível raiz do payload da API.
```

---

## 9. ⚡ Zed Editor

Zed é um editor de código de alta performance com suporte nativo a servidores de contexto MCP, configurável nas configurações globais.

### `~/.config/zed/settings.json` — Bloco `context_servers`

```json
{
  "context_servers": {
    "jev-harness": {
      "command": {
        "path": "npx",
        "args": ["-y", "@ismaelsoilet/jev-harness", "mcp"],
        "env": {
          "JEV_API_KEY": "${JEV_API_KEY}"
        }
      },
      "settings": {}
    }
  },
  "assistant": {
    "default_model": {
      "provider": "anthropic",
      "model": "claude-fable-5.1"
    }
  }
}
```

> **Alternativa Python:** Defina `"path": "jev-mcp"` e `"args": []`.

### Override por Projeto (`.zed/settings.json`)

```json
{
  "context_servers": {
    "jev-harness": {
      "command": {
        "path": "npx",
        "args": ["-y", "@ismaelsoilet/jev-harness", "mcp"]
      }
    }
  }
}
```

### Integração com Slash Commands do Zed

Após o registro, invoque as tools Jev diretamente do painel de assistente do Zed:

```
/mcp jev-harness jev_triage_test_failure {"failure_log": "ModuleNotFoundError: No module named 'scipy'"}
```

---

## 10. 🟢 OpenCode

OpenCode é um assistente de codificação com IA baseado em terminal com suporte a MCP e um provider de tier gratuito integrado (OpenCode Zen) alimentado por modelos avançados de código aberto.

### Configuração MCP (`.opencode/config.json` ou `opencode.json`)

```json
{
  "mcp": {
    "servers": {
      "jev-harness": {
        "type": "local",
        "command": ["npx", "-y", "@ismaelsoilet/jev-harness", "mcp"],
        "env": {
          "JEV_API_KEY": "${JEV_API_KEY}"
        }
      }
    }
  }
}
```

> **Alternativa Python:** `"command": ["jev-mcp"]`

### Configuração Global (`~/.config/opencode/config.json`)

```json
{
  "mcp": {
    "servers": {
      "jev-harness": {
        "type": "local",
        "command": ["npx", "-y", "@ismaelsoilet/jev-harness", "mcp"]
      }
    }
  },
  "provider": {
    "default": "opencode-zen"
  }
}
```

### Integração com OpenCode Zen (Tier Gratuito)

OpenCode Zen é o provider gratuito integrado do OpenCode. O Jev Harness é totalmente compatível:

```json
{
  "providers": {
    "opencode-zen": {
      "base_url": "https://zen.opencode.ai/v1",
      "api_key": "${OPENCODE_ZEN_API_KEY}"
    }
  },
  "mcp": {
    "servers": {
      "jev-harness": {
        "type": "local",
        "command": ["npx", "-y", "@ismaelsoilet/jev-harness", "mcp"]
      }
    }
  }
}
```

### Regras OPENCODE.md

```markdown
# Regras de Gate de Tokens Jev Harness — OpenCode

- Em todo código de saída não-zero: invoque `jev_triage_test_failure` antes do LLM.
- Se skip_llm=true: execute automaticamente action_recommendation sem chamada ao modelo.
- Após 2 tentativas com falha: invoque `jev_abort_check`. Pare se should_abort=true.
- Antes de cada geração: invoque `jev_modulate_reasoning_effort` e
  injete provider_params no nível raiz do payload.
```

---

## 🛠️ Inventário de Tools MCP

Todas as 5 MCP tools expostas por `jev-harness mcp` (JSON-RPC 2.0 via stdio):

| Nome da Tool | Propósito | Entradas Principais | Saídas Principais |
|:---|:---|:---|:---|
| `jev_triage_test_failure` | Faz triagem de traceback de teste, erro de compilação ou falha de runtime usando o Jev System One. Retorna se deve pular o LLM frontier e uma recomendação de ação exata. | `failure_log: string` | `skip_llm: bool`, `category: string`, `recommendation: string`, `confidence: float` |
| `jev_abort_check` | Protege contra doom loops e becos sem saída. Avalia a próxima etapa proposta em relação ao histórico de tentativas recentes antes de queimar tokens em uma terceira tentativa. | `proposed_step: string`, `recent_attempts_summary?: string` | `should_abort: bool`, `reasoning_summary: string`, `suggested_alternative: string` |
| `jev_route_task` | Roteia uma tarefa de programação para o tier de modelo minimamente suficiente (script determinístico, modelo flash rápido ou modelo frontier pesado) para otimizar custo e latência. | `task_description: string` | `selected_tier: string`, `recommended_model: string`, `complexity_score: float` |
| `jev_verify_completion` | Verificação calibrada e baseada em evidências de se os critérios de aceitação de uma etapa foram satisfeitos. Evita alegações falsas de conclusão sem lançar loops de revisão caros. | `acceptance_criteria: string`, `produced_output: string` | `is_verified: bool`, `confidence: float`, `needs_rework: bool` |
| `jev_modulate_reasoning_effort` | Modula dinamicamente o esforço de reasoning por geração (low / medium / high) e compila parâmetros de API específicos do provider para OpenAI, Anthropic, DeepSeek, Gemini, Qwen, Kimi e MiMo. | `context: string`, `provider?: string`, `model?: string`, `session_context_tokens?: int` | `effort: string`, `provider_params: object`, `is_reasoning_supported: bool`, `cache_safe_recommendation: string` |

### Detalhes do Protocolo MCP

```
Transporte:    stdio (JSON-RPC 2.0)
Protocolo:     MCP 2024-11-05
Nome do serv.: jev-harness
Versão:        0.1.6
Ponto de entrada: npx -y @ismaelsoilet/jev-harness mcp
                  jev-mcp  (CLI Python)
                  jev mcp  (CLI Rust)
```

### Exemplo de Chamada de Tool (JSON-RPC bruto)

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "jev_triage_test_failure",
    "arguments": {
      "failure_log": "ModuleNotFoundError: No module named 'scipy'\n  File 'test_analysis.py', line 3, in <module>\n    import scipy"
    }
  }
}
```

**Resposta:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [{
      "type": "text",
      "text": "{\n  \"category\": \"ENV_MISSING\",\n  \"confidence\": 0.97,\n  \"skip_llm\": true,\n  \"skip_llm_prob\": 0.96,\n  \"severity_score\": 1.0,\n  \"recommendation\": \"pip install scipy\",\n  \"is_mock\": false\n}"
    }],
    "isError": false
  }
}
```

---

## 🚦 Códigos de Saída Semânticos

Todos os comandos CLI seguem o contrato Unix de códigos de saída semânticos:

| Código de Saída | Nome | Significado | Ação do Agente |
|:---:|:---|:---|:---|
| `0` | **DETERMINISTIC_SAFE** | `skip_llm = true`. Jev identificou uma correção determinística (pacote ausente, transiente instável, asserção trivial). O campo `action_recommendation` contém o comando shell exato a executar. | **Execute `action_recommendation` imediatamente. NÃO chame o LLM frontier.** |
| `1` | **LLM_REQUIRED / ABORT** | `skip_llm = false` (defeito lógico profundo), OU `should_abort = true` (doom loop detectado). O modelo frontier é genuinamente necessário — ou a trajetória deve ser interrompida totalmente. | **Encaminhe `action_recommendation` (filtrado) ao modelo frontier. OU interrompa e notifique o usuário.** |
| `2` | **INVOCATION_ERROR** | Erro de sintaxe, argumento obrigatório ausente ou invocação CLI inválida. | **Corrija a sintaxe do comando jev-harness. Não tente novamente a tarefa original.** |

### Exemplos

```bash
# Saída 0: pacote ausente — corrija deterministicamente
pytest 2>&1 | jev-harness test-gate
# stdout: {"skip_llm": true, "recommendation": "pip install scipy", "category": "ENV_MISSING"}
# exit: 0

# Saída 1: bug lógico profundo — encaminhe ao LLM
pytest 2>&1 | jev-harness test-gate
# stdout: {"skip_llm": false, "recommendation": "Genuine recursion error in...", "category": "DEEP_LOGIC"}
# exit: 1

# Saída 1: doom loop detectado — interrompa
jev-harness abort-check --plan "Retry migration" --history "Failed twice: FK constraint"
# stdout: {"should_abort": true, "reasoning_summary": "Identical plan failed 2 times"}
# exit: 1

# Saída 2: erro de sintaxe
jev-harness test-gate --invalid-flag
# stderr: Error: unknown option '--invalid-flag'
# exit: 2
```

---

## 🧠 Protocolo de Decisão do Agente

Copie e cole estas 3 regras diretamente no system prompt do seu agente, `AGENTS.md`, `CLAUDE.md`, `CODEX.md` ou arquivo de configuração equivalente. Elas impõem comportamento otimizado de tokens em todos os agentes suportados.

```
╔══════════════════════════════════════════════════════════════════════════════╗
║       PROTOCOLO OBRIGATÓRIO — Governança de Tokens Jev Harness v0.1.6       ║
╚══════════════════════════════════════════════════════════════════════════════╝

REGRA 1 — TRIAGEM ZERO-LLM EM FALHAS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Antes de chamar QUALQUER LLM frontier em uma falha de teste, build ou compilador:

  → Execute: jev-harness test-gate  (CLI)
    OU: chame a MCP tool jev_triage_test_failure

  SE skip_llm = true  (exit 0):
    Execute action_recommendation como comando shell. Imediatamente. Zero tokens.
  SE skip_llm = false (exit 1):
    Encaminhe APENAS o action_recommendation filtrado ao modelo frontier.
    NUNCA passe o traceback bruto (>20 linhas) diretamente.

REGRA 2 — DISJUNTOR EM AÇÕES REPETITIVAS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Se QUALQUER operação falhar DUAS vezes seguidas:

  → Execute: jev-harness abort-check --plan "..." --history "..."
    OU: chame a MCP tool jev_abort_check

  SE should_abort = true (exit 1):
    PARE IMEDIATAMENTE.
    Explique o beco sem saída claramente ao usuário.
    Peça orientação sobre a direção a seguir.
    NUNCA tente uma 3ª ação idêntica sem aprovação explícita do usuário.

REGRA 3 — MODULAÇÃO DE REASONING POR GERAÇÃO (ASTRA-JEV)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Antes de cada geração LLM não-trivial:

  → Chame a MCP tool jev_modulate_reasoning_effort
    Argumentos: {context: "<descrição da próxima etapa>", provider: "<seu_provider>"}

  Injete os provider_params retornados no NÍVEL RAIZ DO PAYLOAD DA API.
  NUNCA injete no array messages[] (quebra o KV-cache).

  Etapas mecânicas  (git, ls, cat, format, rename): effort="low"  → economiza ~$0,80/chamada
  Features padrão   (implementar, testar, revisar):  effort="medium"
  Arquitetura       (design, refactor multi-arquivo): effort="high"
```

### Snippets de System Prompt por Provider

#### Para Claude Code (`CLAUDE.md`)

```markdown
# Protocolo Jev Harness para Claude Code
- Faça triagem de erros de teste com `jev-harness test-gate` ou MCP `jev_triage_test_failure`.
- Quando skip_llm=true: execute o comando determinístico imediatamente. Sem deliberação.
- Previna doom loops: execute `jev_abort_check` antes de qualquer segunda tentativa de etapa com falha.
- Para operações bash mecânicas: use `jev_modulate_reasoning_effort` com effort="low".
```

#### Para OpenAI Codex / Astra-Codex (`CODEX.md` / `AGENTS.md`)

```markdown
# Protocolo de Reasoning Dinâmico Astra-Jev
- Module o esforço de reasoning por turno via jev_modulate_reasoning_effort.
- reasoning_effort="low" para inspeção mecânica; "high" para arquitetura.
- Mantenha prefixos de mensagem limpos: passe params do provider no nível raiz (KV-cache).
- Filtre falhas de teste com jev-harness test-gate antes de passar ao GPT-6 Astra.
```

#### Para Pi & Oh My Pi (`PI.md` / `~/.pi_rules`)

```markdown
# Regras Frugais — Pi / Oh My Pi
- Envolva todos os testes: npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate
- Se exit 0: aplique action_recommendation automaticamente. Sem chamada ao LLM.
- Se exit 1: resuma a falha apenas para o modelo frontier.
- NUNCA passe tracebacks brutos >20 linhas ao modelo.
```

#### Para CommandCode (`COMMANDCODE.md`)

```markdown
# Segurança e Gate de Tokens — CommandCode
- Chame jev_triage_test_failure em todos os códigos de saída não-zero.
- Respeite vereditos skip_llm para preservar a cota.
- Interrompa loops repetitivos quando jev_abort_check retornar should_abort=true.
- Module o reasoning com jev_modulate_reasoning_effort antes de cada geração.
```

#### Para Cursor (`.cursor/rules/jev.mdc`)

```markdown
---
alwaysApply: true
---
# Protocolo de Otimização de Tokens Jev
1. Pipe a saída de teste pelo jev_triage_test_failure antes de gastar tokens.
2. skip_llm=true → execute action_recommendation. Sem chamada ao modelo.
3. Após 2 falhas → jev_abort_check. should_abort=true → PARE e reporte.
4. Toda geração → jev_modulate_reasoning_effort. Injete provider_params no nível raiz.
```

#### Para Google Antigravity IDE (`GEMINI.md` / `.agents/rules/`)

```markdown
# Economia de Tokens & Safeguards de Gate — Antigravity IDE
- Sempre faça triagem de falhas de compilador e teste com jev-harness test-gate.
- Respeite estritamente vereditos skip_llm para preservar a cota frontier.
- Proteja trajetórias longas com jev-harness abort-check.
- Module o esforço de reasoning por geração com jev_modulate_reasoning_effort.
```

---

## 🌐 Configuração de Provider

### TypeSafe AI (Provider Principal)

O Jev System One da TypeSafe AI é o backend nativo para todas as decisões semânticas.

```bash
# Definir a chave de API (variável de ambiente)
export JEV_API_KEY="sua_chave_typesafe_aqui"

# Ou em arquivo .env
JEV_API_KEY=sua_chave_typesafe_aqui
```

```python
# Python SDK
from jev_harness import JevClient

client = JevClient(api_key="sua_chave_typesafe_aqui")
# Ou: client = JevClient()  # lê JEV_API_KEY do ambiente
```

**Preços (verificado em 2026-09-22):**

| Tier | Entrada | Saída | Latência |
|:---|:---|:---|:---|
| Jev System One | \$0,042 / 1M tokens | \$0,00 (não-autoregressivo) | 70–300ms |

### OpenCode Zen (Tier Gratuito)

OpenCode Zen é o provider gratuito integrado do OpenCode. Use-o para executar avaliações dos gates Jev a custo zero em desenvolvimento:

```bash
export JEV_PROVIDER=opencode-zen
export JEV_BASE_URL=https://zen.opencode.ai/v1
export JEV_API_KEY=sua_chave_opencode_zen
```

```json
{
  "jev": {
    "provider": "opencode-zen",
    "base_url": "https://zen.opencode.ai/v1",
    "api_key": "${OPENCODE_ZEN_API_KEY}"
  }
}
```

### Adaptador OpenRouter

Use o OpenRouter para rotear as avaliações Jev por centenas de modelos:

```bash
export JEV_PROVIDER=openrouter
export JEV_BASE_URL=https://openrouter.ai/api/v1
export JEV_API_KEY=sua_chave_openrouter

# Testar a conexão OpenRouter
jev-harness test-gate --log /dev/null --json
```

```python
from jev_harness import JevClient

client = JevClient(
    provider="openrouter",
    base_url="https://openrouter.ai/api/v1",
    api_key="sua_chave_openrouter",
)
```

### Modo Offline / Air-Gapped

O Jev Harness roda inteiramente de forma local quando nenhuma chave de API está definida ou quando a rede está indisponível:

```bash
# Nenhuma chave de API necessária — simulação heurística local ativa automaticamente
# Latência: <500µs | Custo: R$0,00 | Seguro para CI: nunca trava
unset JEV_API_KEY
pytest 2>&1 | jev-harness test-gate
```

---

## 🔁 Modo 4: CI/CD & Git Hooks

### GitHub Actions (`.github/workflows/ci.yml`)

```yaml
name: CI com Jev Gate Guard

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configurar Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Instalar dependências
        run: pip install jev-harness

      - name: Executar Testes com Jev Gate Guard
        env:
          JEV_API_KEY: ${{ secrets.JEV_API_KEY }}
        run: |
          pytest 2>&1 | jev-harness test-gate
          # exit 0 → correção determinística aplicada
          # exit 1 → falha genuína, CI corretamente falha
```

### Hook Pre-Commit (`.pre-commit-config.yaml`)

```yaml
repos:
  - repo: https://github.com/ismaelsoilet/jev-harness
    rev: v0.1.6
    hooks:
      - id: jev-test-gate
        name: Jev Test Gate Guard
        description: Faz triagem de falhas de teste antes do commit — bloqueia em bugs lógicos profundos
        language: python
        stages: [pre-push]
```

### Husky (Projetos Node.js)

```json
{
  "husky": {
    "hooks": {
      "pre-push": "npm test 2>&1 | npx @ismaelsoilet/jev-harness test-gate"
    }
  }
}
```

### Cargo Pre-Push (Rust)

```bash
# .cargo/config.toml — alias para conveniência
[alias]
test-gate = "test 2>&1 | jev test-gate"
```

---

## 🔗 Páginas Relacionadas

| Página | Descrição |
|:---|:---|
| [🏗️ Arquitetura](Architecture-(PT-BR)) | Layout tri-runtime, fluxo de dados, contratos zero-dependência |
| [🚦 Referência de Gates](Gates-Reference-(PT-BR)) | Todos os 5 gates semânticos: entradas, saídas, códigos de saída, exemplos |
| [⚡ Astra-Jev](Astra-Jev-(PT-BR)) | Governança de esforço de reasoning dinâmico para modelos frontier de 2026 |
| [📦 Referência SDK](SDK-Reference-(PT-BR)) | Documentação da API em Python, TypeScript e Rust |
| [🔁 CI/CD & Git Hooks](CI-CD-and-Git-Hooks-(PT-BR)) | Guia completo de integração CI/CD |
| [📋 Changelog](Changelog) | Notas de versão e histórico de releases |

---

*jev-harness v0.1.6 — Licença MIT — [GitHub](https://github.com/ismaelsoilet/jev-harness) · [PyPI](https://pypi.org/project/jev-harness/) · [npm](https://www.npmjs.com/package/@ismaelsoilet/jev-harness) · [crates.io](https://crates.io/crates/jev-harness)*
