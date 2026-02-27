# Fase 4: Setup do Ambiente

> Preparar o terreno. Projeto configurado e rodando local.
> Tempo estimado: 10-20 minutos

## Objetivo

Configurar o VS Code, Claude Code, estrutura de pastas, CLAUDE.md e todas as dependências do projeto.

---

## Passo a Passo

### 4.1 — Criar o Projeto (2 min)

```bash
# Crie a pasta do projeto
mkdir meu-projeto && cd meu-projeto

# Inicie o Git
git init

# Abra no VS Code
code .
```

### 4.2 — Configurar Claude Code (3 min)

Abra o terminal no VS Code e rode:

```bash
# Inicie o Claude Code
claude

# Gere o CLAUDE.md automático
/init
```

> 💡 **Dica NPD:** O `/init` analisa seu projeto e gera um CLAUDE.md inicial. Depois você customiza.

### 4.3 — Montar a Estrutura `.claude/` (5 min)

```
Crie a estrutura .claude/ do projeto baseado no NPD framework.
Inclua:
- agents/ com researcher.md, code-reviewer.md e qa-tester.md
- rules/ com as regras do projeto baseadas no docs/architecture.md
- skills/ (vazio por enquanto)
- settings.json com permissões adequadas

Use os templates do NPD como base.
```

### 4.4 — Configurar CLAUDE.md (5 min)

O CLAUDE.md é o **cérebro do seu workspace**. Ele é injetado no início de TODA conversa com Claude Code.

**Regras do CLAUDE.md:**
- ✅ Conciso e denso (200-500 linhas max)
- ✅ Regras mais importantes no TOPO (primacy bias)
- ✅ Bullet points curtos
- ❌ Não cole APIs inteiras
- ❌ Não escreva regras vagas ("be smart")
- ❌ Não ultrapasse 500 linhas

```
Atualize o CLAUDE.md com:
- Descrição do projeto (1 parágrafo)
- Stack tecnológica (do docs/architecture.md)
- Convenções de código
- Estrutura de pastas
- Regras de segurança
- Fluxo de trabalho (task → do → verify)
```

### 4.5 — Instalar Dependências (2-5 min)

Diga ao Claude Code:

```
Baseado no docs/architecture.md, instale todas as dependências
do projeto e configure o ambiente de desenvolvimento.
Garanta que o projeto roda localmente.
```

### 4.6 — Configurar MCPs Essenciais (3 min)

```bash
# Playwright MCP (testes e revisão visual)
claude mcp add playwright npx @playwright/mcp@latest

# Chrome DevTools (se precisar controlar browser)
# Seguir instruções em: https://github.com/anthropics/anthropic-quickstarts
```

### 4.7 — Gerar README.md (2 min)

Use a skill `generate-readme`:

```
Gere um README.md profissional para o projeto baseado em:
- docs/prd.md
- docs/architecture.md

Inclua: descrição, como rodar, stack, estrutura, licença.
```

---

## Checklist de Validação

- [ ] Projeto roda localmente (`npm run dev` ou equivalente)
- [ ] CLAUDE.md configurado e conciso
- [ ] `.claude/` com agents, rules e settings
- [ ] Git inicializado com primeiro commit
- [ ] Playwright MCP instalado
- [ ] README.md gerado
- [ ] Variáveis de ambiente em `.env.local`

---

## Entregável

✅ Projeto configurado, rodando local, pronto pro build.

---

## Ferramentas desta fase

| Ferramenta | Uso |
|------------|-----|
| VS Code | IDE principal |
| Claude Code `/init` | Gerar CLAUDE.md |
| Git | Controle de versão |
| Playwright MCP | Setup de testes |
| Skill: `generate-readme` | README profissional |

---

## Estrutura de Níveis do CLAUDE.md

```
🌐 Global (~/.claude/CLAUDE.md)
   → Regras para TODOS os projetos
   → Ex: "Sempre use TypeScript", "Prefira Supabase"

📁 Local (.claude/CLAUDE.md ou CLAUDE.md na raiz)
   → Regras deste projeto específico
   → Ex: stack, convenções, estrutura

🧠 Memory (MEMORY.md)
   → Notas pessoais do Claude (automático)
   → Ex: "O usuário prefere dark mode"
```

---

## Próximo passo

✅ Ambiente pronto → [Fase 5: Build](05-build.md)
