# Fase 2: Arquitetura & Stack

> Definir COMO vai ser construído.
> Tempo estimado: 15-30 minutos

## Objetivo

Definir a arquitetura técnica, stack de tecnologias e estrutura do projeto antes de escrever uma linha de código.

---

## Passo a Passo

### 2.1 — Gerar Arquitetura com Plan Mode (10 min)

Com o PRD da Fase 1 pronto, use o Claude Code em **Plan Mode**:

```
Leia o docs/prd.md e gere um documento de arquitetura técnica.
Inclua:
- Tech stack recomendada (frontend, backend, database, auth)
- Estrutura de pastas do projeto
- Schema do banco de dados
- Endpoints da API (se aplicável)
- Integrações externas (Stripe, Supabase, etc)
- Fluxo do usuário (user flow simplificado)

Considere:
- O projeto usa IA integrada
- Stack: VS Code + Claude Code
- Priorize simplicidade e velocidade de desenvolvimento

Salve como docs/architecture.md
```

### 2.2 — Validar Decisões Técnicas (5-10 min)

Revise as escolhas do Claude. Perguntas-chave:

- **Frontend:** React/Next.js? Astro? HTML puro?
- **Database:** Supabase? Firebase? PostgreSQL direto?
- **Auth:** Supabase Auth? Clerk? Auth.js?
- **Pagamentos:** Stripe? Precisa?
- **Deploy:** Netlify? Vercel? Modal?
- **IA:** Qual API? Claude API? OpenAI? Local?

> 💡 **Dica NPD:** Se não sabe, deixa o Claude decidir. Ele vai escolher o stack mais comum e documentado — o que facilita o desenvolvimento.

### 2.3 — Definir Integrações de IA (5 min)

Como o foco é **projetos com IA integrada**, documente:

```
- Qual modelo de IA vai usar (Claude, GPT, etc)
- Para que serve a IA no produto (geração, classificação, chat, etc)
- Endpoints de IA necessários
- Estimativa de tokens/custo
```

---

## Entregável

📄 `docs/architecture.md` — Documento de arquitetura completo

---

## Ferramentas desta fase

| Ferramenta | Uso |
|------------|-----|
| Claude Code (Plan Mode) | Gerar arquitetura |
| Researcher Agent | Pesquisar APIs e documentação |

---

## Stacks Recomendadas (NPD Defaults)

### 🟢 MVP Rápido (1-2 dias)
```
Frontend: HTML + Tailwind + shadcn/ui
Backend: Supabase (DB + Auth + Storage)
IA: Claude API
Deploy: Netlify
```

### 🟡 App Completo (1-2 semanas)
```
Frontend: Next.js + Tailwind + shadcn/ui
Backend: Supabase + API Routes
Auth: Supabase Auth
Payments: Stripe
IA: Claude API
Deploy: Vercel
```

### 🔴 SaaS Full (2-4 semanas)
```
Frontend: Next.js + Tailwind + shadcn/ui
Backend: Next.js API + Supabase
Auth: Clerk ou Supabase Auth
Payments: Stripe (subscriptions)
IA: Claude API + filas de processamento
Deploy: Vercel + Modal (para workers IA)
```

---

## Template

👉 Veja o template em [`templates/architecture-template.md`](../templates/architecture-template.md)

---

## Próximo passo

✅ Arquitetura definida → [Fase 3: Design & UX](03-design.md)
