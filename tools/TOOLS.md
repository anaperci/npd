# 🛠️ Ferramentas NPD — Guia de Referência

> Todas as ferramentas usadas no framework NPD, organizadas por fase.

---

## Ferramentas Core (todas as fases)

### VS Code
- **O que é:** IDE (editor de código) principal
- **Download:** [code.visualstudio.com](https://code.visualstudio.com)
- **Extensão obrigatória:** Claude Code (by Anthropic)

### Claude Code
- **O que é:** Agente de IA que roda no seu computador via terminal ou VS Code
- **Requisito:** Plano Pro ($17/mês) ou superior
- **Docs:** [code.claude.com/docs](https://code.claude.com/docs)
- **Modos:** Plan Mode | Ask Before Edits | Edit Automatically | Bypass Permissions
- **Comandos úteis:** `/init`, `/context`, `/compact`, `/clear`, `/cost`, `/model`

### Git/GitHub
- **O que é:** Controle de versão e repositório de código
- **Download:** [git-scm.com](https://git-scm.com)

---

## Ferramentas de Design (Fase 3)

### shadcn/ui
- **O que é:** Biblioteca de componentes UI acessíveis e customizáveis
- **URL:** [ui.shadcn.com/docs/components](https://ui.shadcn.com/docs/components)
- **Uso no NPD:** Componentes base pra qualquer interface
- **Como instalar:** `npx shadcn@latest init` e depois `npx shadcn@latest add [componente]`

### Storybook
- **O que é:** Ferramenta pra documentar e visualizar componentes isoladamente
- **URL:** [storybook.js.org](https://storybook.js.org)
- **Uso no NPD:** Documentar componentes na Fase 3 e revisar na Fase 6
- **Como instalar:** `npx storybook@latest init`

### Sites de Referência
| Site | URL | Uso |
|------|-----|-----|
| godly.website | [godly.website](https://godly.website) | Inspiração de design premium |
| 21st.dev | [21st.dev](https://21st.dev) | Componentes com copy prompt |
| Dribbble | [dribbble.com](https://dribbble.com) | Inspiração geral |

---

## Ferramentas de Teste (Fase 6)

### Playwright MCP (Microsoft)
- **O que é:** Servidor MCP da Microsoft pra automação de browser e testes E2E
- **Repo:** [github.com/microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
- **Uso no NPD:** Testes E2E automatizados + revisão visual
- **Como instalar:**
  ```bash
  # Instalar no Claude Code
  claude mcp add playwright npx @playwright/mcp@latest

  # Com geração de código
  claude mcp add playwright npx @playwright/mcp@latest --codegen
  ```
- **Capacidades:**
  - Navegar por páginas
  - Preencher formulários
  - Clicar botões
  - Tirar screenshots
  - Gerar PDFs
  - Rodar scripts Playwright
  - Verificar acessibilidade

### Playwright CLI (alternativa token-efficient)
- **O que é:** CLI do Playwright — mais econômica em tokens que o MCP
- **Quando usar:** Se tokens são prioridade e está em coding agent (VS Code / Claude Code)
- **Instalação:** `npm install @playwright/cli`
- **Recomendação Microsoft:** Use CLI pra coding, MCP pra workflows autônomos

---

## Ferramentas de Deploy (Fase 7)

### Netlify
- **O que é:** Plataforma de deploy pra sites e apps
- **URL:** [netlify.com](https://netlify.com)
- **Melhor pra:** Sites estáticos, landing pages, SPAs
- **Custo:** Grátis (tier inicial)

### Vercel
- **O que é:** Plataforma de deploy otimizada pra Next.js
- **URL:** [vercel.com](https://vercel.com)
- **Melhor pra:** Apps Next.js, full stack
- **Custo:** Grátis (tier inicial)

### Modal
- **O que é:** Infraestrutura pra rodar APIs e workers serverless
- **URL:** [modal.com](https://modal.com)
- **Melhor pra:** APIs, backends, workers de IA, cron jobs
- **Custo:** $5 crédito grátis (dura bastante)

---

## Ferramentas de IA (integração)

### Claude API (Anthropic)
- **Docs:** [docs.anthropic.com](https://docs.anthropic.com)
- **Modelos:** Opus 4.6, Sonnet 4.5, Haiku 4.5

### Supabase
- **O que é:** Backend-as-a-service (DB + Auth + Storage + Realtime)
- **URL:** [supabase.com](https://supabase.com)
- **Custo:** Grátis (tier inicial generoso)

### Stripe
- **O que é:** Processamento de pagamentos
- **URL:** [stripe.com](https://stripe.com)
- **Dica:** Use modo sandbox pra desenvolvimento

---

## MCPs Recomendados

| MCP | Uso | Tokens |
|-----|-----|--------|
| **Playwright** (Microsoft) | Testes E2E e revisão visual | Médio |
| **Chrome DevTools** | Controlar browser | Alto |
| **Context7** | Buscar docs de APIs automaticamente | Baixo |

> ⚡ **Regra NPD:** MCPs consomem muitos tokens. Use pra testar, depois converta pra skill quando possível.

---

## Skill: generate-readme

Gera README.md profissional com base nos docs do projeto.

```
Gere um README.md profissional para o GitHub baseado em:
- docs/prd.md (visão geral e features)
- docs/architecture.md (stack e estrutura)

Inclua:
- Badge de status/build
- Descrição clara do projeto
- Screenshots (se disponível)
- Como instalar e rodar
- Stack de tecnologias
- Estrutura de pastas
- Variáveis de ambiente necessárias (sem valores!)
- Como contribuir
- Licença
```
