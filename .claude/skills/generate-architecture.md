---
name: generate-architecture
description: Gera documento de arquitetura técnica a partir do PRD. Salva em docs/architecture.md.
---

# Skill: Generate Architecture

## Objetivo
Definir a arquitetura técnica completa do projeto baseada no PRD.

## Inputs esperados
- `docs/prd.md` existente e validado
- Opcionalmente: preferências de stack do usuário

## Processo

1. **Ler o PRD** — `docs/prd.md`
2. **Avaliar complexidade** — MVP rápido, App completo, ou SaaS full?
3. **Selecionar stack** — Baseado na complexidade e preferências
4. **Preencher template** — Usar `templates/architecture-template.md`
5. **Definir schema do DB** — Tabelas, relações, RLS
6. **Mapear endpoints** — CRUD + endpoints especiais
7. **Listar variáveis de ambiente** — Sem valores, só nomes
8. **Salvar** — `docs/architecture.md`

## Stacks Default NPD

### MVP Rápido (1-2 dias)
- Frontend: HTML + Tailwind + shadcn/ui
- Backend: Supabase (DB + Auth + Storage)
- Deploy: Netlify

### App Completo (1-2 semanas)
- Frontend: Next.js + Tailwind + shadcn/ui
- Backend: Supabase + API Routes
- Auth: Supabase Auth
- Deploy: Vercel

### SaaS Full (2-4 semanas)
- Frontend: Next.js + Tailwind + shadcn/ui
- Backend: Next.js API + Supabase
- Auth: Clerk ou Supabase Auth
- Payments: Stripe
- Deploy: Vercel + Modal

## Output
📄 `docs/architecture.md` — Documento de arquitetura completo

## Regras
- Sempre justificar escolhas de stack na tabela de decisões
- Schema do DB com SQL real (não pseudocódigo)
- Não usar tecnologias obscuras — priorizar ecossistema documentado
