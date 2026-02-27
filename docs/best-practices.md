# ⚡ Boas Práticas & Economia de Tokens

> Como tirar o máximo do Claude Code gastando o mínimo.

---

## 1. Gestão de Contexto (Context Management)

O Claude Code tem uma janela de contexto de ~200K tokens. Quanto mais suja ela fica, pior a qualidade das respostas.

### Regras de Ouro

| Regra | O que fazer |
|-------|-------------|
| **Regra dos 100K** | Passou de 100K tokens usados → termine a task → `/clear` |
| **Desative Auto-Compact** | `/config` → AutoCompact → `false`. Prefira controle manual. |
| **Compact manual** | Use `/compact` quando sentir que a qualidade caiu |
| **Monitore sempre** | `/context` regularmente pra ver quanto já consumiu |
| **Export antes de limpar** | `/export` salva toda a conversa (clipboard ou arquivo) |

### Por que desativar Auto-Compact?

O auto-compact cria um buffer de ~33K tokens e compacta automaticamente. O problema é que ele compacta no momento que nem sempre é ideal — pode perder contexto importante no meio de uma task. Controlando manualmente, você decide quando é seguro compactar.

### Fluxo de Limpeza Seguro

```
Terminou a task?
  ├── SIM → /clear → Nova sessão limpa
  └── NÃO mas contexto alto → /compact → Continua

Perdeu tudo / bugou?
  └── /export → Salva conversa → Abre nova janela → Cola contexto
```

### O Comando `/export` — Seu Seguro Contra Perda

O `/export` funciona SEMPRE, mesmo com 0% de tokens restantes (é um comando da IDE, não da LLM). Duas opções:
- **Copiar pro clipboard** → Colar em nova sessão
- **Salvar como arquivo** → Fica na pasta do projeto

> 💡 Nada é perdido no Claude Code. Todas as suas conversas ficam salvas em `~/.claude/` no seu computador. Sessões, planos, hooks — tudo fica lá.

---

## 2. Economia de Tokens — A Melhor Forma de Economizar é Não Gastar

### Estratégia 1: Use o Modelo Certo pra Cada Task

Nem toda task precisa do Opus. Use modelos menores para tarefas determinísticas (bem definidas, sem ambiguidade):

| Tipo de Task | Modelo | Por quê |
|-------------|--------|---------|
| Planejamento complexo, arquitetura | **Opus** | Precisa de raciocínio profundo |
| Build de features, código | **Opus** | Agente principal |
| Subagentes (review, QA, pesquisa) | **Sonnet** | Tasks bem definidas, mais barato |
| Tasks super simples e repetitivas | **Haiku** | Formatação, renomear, organizar |
| Pesquisa profunda | **Claude Web** | Mais barato que no Claude Code |

**Como mudar modelo no Claude Code:**
```bash
/model                    # Ver modelo atual
/model sonnet            # Mudar pra Sonnet
/model haiku             # Mudar pra Haiku
/model opus              # Voltar pro Opus
```

### Estratégia 2: Tasks Determinísticas = Modelos Baratos

O segredo é: **quanto melhor a instrução, menor o modelo necessário**.

Uma task vaga como "melhora esse código" precisa de Opus. Uma task específica como "adicione tratamento de erro null check na função fetchUser do arquivo src/lib/api.ts" pode rodar até no Haiku.

> 💡 Escreva tasks como se estivesse delegando pra um júnior muito competente. Específico, sem ambiguidade, com contexto completo.

### Estratégia 3: LLM Local pra Tasks que Não Precisam de IA Top

Instale modelos locais com Ollama pra tarefas simples:

```bash
# Instalar Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Baixar modelo local
ollama pull llama3.1
ollama pull codellama
```

**Quando usar local:**
- Transcrição de áudio → texto
- Formatação de documentos
- Classificação simples
- Geração de dados de teste
- Processamento de textos longos

### Estratégia 4: Deep Research Fora do Claude Code

Pesquisas profundas consomem MUITOS tokens no Claude Code. Alternativa mais econômica:

1. Faça a pesquisa no **Claude Web** (claude.ai) ou **Perplexity**
2. Salve os resultados em arquivo (ex: `docs/research/tema.md`)
3. Importe pro Claude Code quando precisar

```
# No Claude Code, quando precisar do research:
Leia o arquivo docs/research/analise-concorrentes.md e use
essas informações pra [sua task aqui].
```

### Estratégia 5: Skills São Mais Baratas que Repetição

Cada vez que você repete uma instrução, gasta tokens. Uma skill gasta ~60 tokens (só o front matter é carregado no contexto).

**Regra NPD:** Se você deu a mesma instrução 3 vezes → crie uma skill.

```
┌──────────────────┐     ┌──────────────────┐
│ Repetir instrução│     │   Criar skill    │
│  (toda vez)      │     │   (uma vez)      │
│                  │     │                  │
│  ~500 tokens     │     │  ~60 tokens      │
│  por repetição   │     │  pra sempre      │
└──────────────────┘     └──────────────────┘
```

### Estratégia 6: Skills > MCPs (Sempre)

MCPs carregam schemas pesados no contexto (5K-20K tokens cada). Skills carregam só o front matter (~60 tokens).

**Workflow recomendado:**
1. Teste a ideia com MCP (rápido de instalar)
2. Se funcionar, converta pra Skill (eficiente)
3. Remova o MCP quando não precisar mais

---

## 3. Configuração Global — Configure Uma Vez, Use Sempre

### Permissões Globais (`~/.claude/settings.json`)

Configure permissões gerais pra não ter que autorizar toda vez que abre projeto novo:

```json
{
  "permissions": {
    "allow": [
      "bash(npm:*)",
      "bash(npx:*)",
      "bash(git:*)",
      "bash(node:*)",
      "bash(cat:*)",
      "bash(ls:*)",
      "bash(mkdir:*)",
      "bash(cp:*)",
      "bash(mv:*)",
      "bash(python:*)",
      "bash(pip:*)"
    ]
  }
}
```

### CLAUDE.md Global (`~/.claude/CLAUDE.md`)

Regras que valem pra TODOS os projetos:

```markdown
# Global Rules

## Linguagem
- Sempre responda em português do Brasil
- Código e commits em inglês

## Workflow
- Sempre Plan Mode antes de builds complexos
- Task → Do → Verify
- Commits frequentes com mensagens descritivas

## Segurança
- NUNCA exponha API keys
- .env no .gitignore sempre
```

---

## 4. Efeito Composto — Tijolinhos que Constroem a Pirâmide

Cada skill, template e configuração que você cria é um tijolinho. Com o tempo, seu ambiente fica tão otimizado que tarefas que levavam horas passam a levar minutos.

```
Semana 1: Cria skill de gerar PRD
Semana 2: Cria skill de gerar arquitetura (usa o PRD como input)
Semana 3: Cria skill de setup de projeto (usa a arquitetura como input)
Semana 4: Cria skill de deploy (usa o setup como input)
...
Mês 3: Um comando gera um projeto completo do zero ao deploy.
```

**Regra NPD:** Não anote pra fazer depois. Se é uma tarefa que a IA pode fazer agora, mande ela fazer agora. A anotação virou execução.

---

## 5. Onde Ficam Seus Dados

Tudo no Claude Code é local. Nada é perdido.

```
~/.claude/
├── CLAUDE.md              # Regras globais
├── settings.json          # Configurações globais
├── data/
│   ├── sessions/          # Todas as conversas (TODAS)
│   ├── plans/             # Planos gerados
│   └── hooks/             # Hooks executados
├── skills/                # Skills globais
└── memory.md              # Memória persistente
```

> 💡 Suas conversas ficam em `~/.claude/data/sessions/`. São milhares de arquivos JSON. Você pode criar painéis, relatórios e análises a partir deles.

---

## 6. Resumo — Checklist de Economia

- [ ] Auto-Compact desativado
- [ ] Regra dos 100K: `/clear` após tasks longas
- [ ] `/export` antes de limpar sessões importantes
- [ ] Subagentes rodando em Sonnet (não Opus)
- [ ] Tasks determinísticas em modelos menores
- [ ] Deep Research feito no Claude Web, não no Claude Code
- [ ] Skills criadas pra instruções repetitivas
- [ ] MCPs convertidos pra Skills quando estabilizam
- [ ] Permissões globais configuradas em `~/.claude/settings.json`
- [ ] CLAUDE.md global configurado
- [ ] LLM local instalada pra tarefas simples (opcional)
