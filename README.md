# NPD — NexIA Product Development

> Framework prático de desenvolvimento de produtos com IA.
> Do zero ao deploy em 7 fases. Sem enrolação.

## 🎯 O que é o NPD?

O NPD é um framework de desenvolvimento criado pela [NexIA Lab](https://nexialab.com.br) para construir sistemas, apps e produtos digitais com IA integrada — usando **VS Code + Claude Code** como stack principal.

Inspirado no BMAD Method, mas **drasticamente mais simples**: menos perguntas, menos agentes, mais ação.

| BMAD | NPD |
|------|-----|
| 12+ agentes especializados | 3 agentes essenciais |
| 50+ workflows | 7 fases lineares |
| Curva de aprendizado alta | Abriu o VS Code? Segue o passo a passo |
| Foco em enterprise/agile | Foco em construir e entregar |

---

## 🚀 Quick Start

```bash
# 1. Clone o repositório no seu projeto
git clone https://github.com/anaperci/npd.git .npd

# 2. Copie a estrutura pro seu projeto
cp -r .npd/.claude .claude
cp .npd/templates/CLAUDE.md ./CLAUDE.md

# 3. Abra o VS Code e inicie o Claude Code
# 4. Siga a Fase 1: Discovery & PRD
```

---

## 📋 As 7 Fases do NPD

```
┌─────────────────────────────────────────────────────────┐
│                    NPD FRAMEWORK                         │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │ FASE 1   │→ │ FASE 2   │→ │ FASE 3   │              │
│  │ Discovery│  │ Arquitet.│  │ Design   │              │
│  │ & PRD    │  │ & Stack  │  │ & UX     │              │
│  └──────────┘  └──────────┘  └──────────┘              │
│       ↓                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │ FASE 4   │→ │ FASE 5   │→ │ FASE 6   │→ │ FASE 7 │ │
│  │ Setup    │  │ Build    │  │ Test &   │  │ Deploy │ │
│  │ Ambiente │  │          │  │ Review   │  │& Scale │ │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘ │
└─────────────────────────────────────────────────────────┘
```

| Fase | Nome | O que faz | Entregável | Tempo estimado |
|------|------|-----------|------------|----------------|
| 1 | [Discovery & PRD](phases/01-discovery-prd.md) | Definir O QUE construir | `docs/prd.md` | 15-30min |
| 2 | [Arquitetura & Stack](phases/02-architecture.md) | Definir COMO construir | `docs/architecture.md` | 15-30min |
| 3 | [Design & UX](phases/03-design.md) | Definir como vai PARECER | Wireframes + Design System | 20-40min |
| 4 | [Setup do Ambiente](phases/04-setup.md) | Preparar o terreno | Projeto rodando local | 10-20min |
| 5 | [Build](phases/05-build.md) | Construir o sistema | Código funcional | 1-4h |
| 6 | [Test & Review](phases/06-test-review.md) | Testar e revisar | Testes passando, código revisado | 30-60min |
| 7 | [Deploy & Scale](phases/07-deploy.md) | Colocar no ar | App live + monitoramento | 15-30min |

---

## 🛠️ Stack & Ferramentas

### Ferramentas Principais
| Ferramenta | Uso | Fase |
|------------|-----|------|
| **VS Code** | IDE principal | Todas |
| **Claude Code** | Agente de desenvolvimento | Todas |
| **Git/GitHub** | Controle de versão | Todas |

### Ferramentas por Fase

#### Fase 1-2: Planejamento
| Ferramenta | Uso |
|------------|-----|
| Claude Code (Plan Mode) | Gerar PRD e arquitetura |
| Voice Transcript | Dump de ideias por voz |

#### Fase 3: Design
| Ferramenta | Uso |
|------------|-----|
| [shadcn/ui](https://ui.shadcn.com/docs/components) | Biblioteca de componentes UI |
| [Storybook](https://storybook.js.org/) | Documentação e preview de componentes |
| [godly.website](https://godly.website) | Inspiração de design |
| [21st.dev](https://21st.dev) | Componentes prontos com copy prompt |
| Screenshot Loop | Iteração visual automática |

#### Fase 4: Setup
| Ferramenta | Uso |
|------------|-----|
| Claude Code `/init` | Gerar CLAUDE.md automático |
| `.claude/` directory | Configuração do workspace |
| Supabase | Database + Auth |
| Stripe | Pagamentos |

#### Fase 5: Build
| Ferramenta | Uso |
|------------|-----|
| Claude Code (Bypass Permissions) | Desenvolvimento rápido |
| Claude Code Skills | Automação de tarefas repetitivas |
| Claude Code Subagents | Paralelização do trabalho |

#### Fase 6: Test & Review
| Ferramenta | Uso |
|------------|-----|
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Testes E2E automatizados + revisão visual |
| Code Reviewer Agent | Revisão de código por subagente |
| QA Agent | Testes automatizados por subagente |

#### Fase 7: Deploy
| Ferramenta | Uso |
|------------|-----|
| Netlify | Deploy de sites e apps |
| Modal | Deploy de APIs e backends |
| Vercel | Deploy de apps Next.js |
| GitHub Actions | CI/CD automatizado |

---

## 📁 Estrutura do Projeto

```
seu-projeto/
├── .claude/                    # Configuração Claude Code
│   ├── agents/                 # Subagentes (researcher, reviewer, qa)
│   │   ├── researcher.md
│   │   ├── code-reviewer.md
│   │   └── qa-tester.md
│   ├── skills/                 # Skills reutilizáveis
│   ├── rules/                  # Regras do workspace
│   │   ├── workflow.md
│   │   ├── code-style.md
│   │   └── design.md
│   └── settings.json           # Permissões e hooks
├── docs/                       # Documentação do projeto
│   ├── prd.md                  # Product Requirements (Fase 1)
│   ├── architecture.md         # Arquitetura (Fase 2)
│   └── design-system.md        # Design System (Fase 3)
├── src/                        # Código fonte
├── tests/                      # Testes
├── CLAUDE.md                   # Brain do workspace
├── README.md                   # Este arquivo (gerado na Fase 4)
└── .env.local                  # Variáveis de ambiente
```

---

## 🤖 Os 3 Agentes do NPD

Diferente do BMAD que usa 12+ agentes, o NPD usa apenas **3 agentes essenciais**:

| Agente | Função | Modelo | Quando usar |
|--------|--------|--------|-------------|
| 🔍 **Researcher** | Pesquisa APIs, docs, tendências | Sonnet 4.6 | Fases 1-2 |
| 👁️ **Code Reviewer** | Revisa código com zero contexto | Sonnet 4.6 | Fase 6 |
| 🧪 **QA Tester** | Gera e roda testes automatizados | Sonnet 4.6 | Fase 6 |

O **agente principal** (Opus 4.6) faz o trabalho pesado de desenvolvimento. Os 3 subagentes existem pra economizar tokens e melhorar a qualidade.

---

## 📖 Skills Incluídas

| Skill | O que faz |
|-------|-----------|
| `generate-prd` | Gera PRD a partir de voice dump ou briefing |
| `generate-architecture` | Gera documento de arquitetura |
| `design-from-screenshot` | Cria site/app a partir de screenshot de referência |
| `generate-readme` | Gera README.md profissional pro GitHub |
| `setup-project` | Configura projeto completo (deps, env, estrutura) |
| `deploy-netlify` | Deploy automático no Netlify |
| `deploy-modal` | Deploy de API no Modal |

---

## ⚡ Filosofia NPD

1. **Menos perguntas, mais ação** — O framework assume defaults inteligentes. Você ajusta depois.
2. **Plan before build** — 1 minuto de planejamento salva 10 de desenvolvimento.
3. **Loop: Task → Do → Verify** — Sempre dê ao Claude a capacidade de verificar seu próprio trabalho.
4. **Skills > MCP** — Skills são mais token-efficient. Use MCP pra testar, converta pra skill.
5. **Paralelize quando fizer sentido** — Subagentes e work trees pra tarefas independentes.
6. **Efeito composto** — Cada skill e template criado potencializa o próximo. Tijolinho por tijolinho.
7. **Não anote, execute** — Se a IA pode fazer agora, mande fazer agora.
8. **Modelo certo pra task certa** — Nem tudo precisa do Opus. Tasks bem escritas rodam em modelos menores.

---

## 📚 Docs Complementares

| Doc | Conteúdo |
|-----|----------|
| [Boas Práticas & Economia de Tokens](docs/best-practices.md) | Context management, economia de tokens, configuração global, efeito composto |
| [Guia de Ferramentas](tools/TOOLS.md) | Todas as ferramentas do NPD com links e instruções |

---

## 📚 Referências

- [Claude Code Docs](https://code.claude.com/docs)
- [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) (inspiração)
- [shadcn/ui Components](https://ui.shadcn.com/docs/components)
- [Storybook](https://storybook.js.org/)
- [Playwright MCP](https://github.com/microsoft/playwright-mcp)

---

## 📄 Licença

**Licença Proprietária NexIA Lab** — Veja [LICENSE.md](LICENSE.md)

- ✅ Use em seus projetos pessoais e de clientes
- ✅ Adapte templates, agentes e skills
- ❌ Não redistribua, compartilhe ou comercialize o framework
- ❌ Não crie cursos/mentorias derivados

Os projetos que você criar usando o NPD são **100% seus**.

---

> Criado por **Ana | NexIA Lab** 🧠
> Framework NPD v1.0
