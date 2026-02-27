# CLAUDE.md — [NOME DO PROJETO]

## Projeto
[Descrição em 1-2 frases do que é o projeto]

## Stack
- Frontend: [Next.js / React / HTML+Tailwind]
- Backend: [Supabase / API Routes]
- Database: [Supabase PostgreSQL]
- Auth: [Supabase Auth / Clerk]
- IA: [Claude API / OpenAI]
- UI: shadcn/ui + Tailwind CSS
- Deploy: [Vercel / Netlify / Modal]

## Convenções
- TypeScript obrigatório
- Componentes em src/components/
- Páginas em src/app/ (App Router)
- API routes em src/app/api/
- Usar shadcn/ui para componentes de UI
- Tailwind para estilos (sem CSS custom)
- Nomes de arquivo: kebab-case
- Nomes de componente: PascalCase

## Regras Importantes
- NUNCA exponha API keys no código
- NUNCA delete arquivos sem confirmar antes
- SEMPRE faça screenshot loop ao criar UI
- SEMPRE rode testes antes de marcar feature como pronta
- Commits frequentes com mensagens descritivas

## Workflow (Task → Do → Verify)
1. Entenda a task completamente antes de começar
2. Planeje se for complexo (use Plan Mode)
3. Implemente
4. Verifique (screenshot, teste, ou curl)
5. Se falhou, corrija e volte ao passo 4
6. Se passou, commit e próxima task

## Estrutura
```
src/
├── app/          # Páginas e rotas
├── components/   # Componentes reutilizáveis
├── lib/          # Utilitários e configurações
├── hooks/        # Custom hooks
└── types/        # TypeScript types
```

## Comandos
- `npm run dev` — Desenvolvimento local
- `npm run build` — Build de produção
- `npm run test` — Rodar testes
