---
description: Convenções de código do NPD Framework
globs: ["**/*.{ts,tsx,js,jsx}"]
---

# Code Style NPD

## Linguagem
- TypeScript obrigatório (sem `any` exceto em último caso)
- Código em inglês, comentários podem ser em português

## Nomenclatura
- Arquivos: `kebab-case.ts` (ex: `user-profile.tsx`)
- Componentes: `PascalCase` (ex: `UserProfile`)
- Funções/variáveis: `camelCase` (ex: `getUserData`)
- Constantes: `UPPER_SNAKE_CASE` (ex: `MAX_RETRIES`)
- Types/Interfaces: `PascalCase` (ex: `UserData`)

## Estrutura de Componentes React
- Um componente por arquivo
- Props tipadas com interface dedicada
- Hooks customizados em `src/hooks/`
- Componentes UI (shadcn) em `src/components/ui/`

## Imports
- Imports absolutos quando possível (`@/components/...`)
- Agrupar: 1) libs externas, 2) componentes, 3) utils, 4) types

## CSS
- Tailwind CSS (sem CSS custom exceto variáveis globais)
- shadcn/ui como base de componentes
- Não usar `!important`

## Funções
- Funções pequenas (< 50 linhas)
- Uma responsabilidade por função
- Early return para reduzir nesting

## Error Handling
- Try/catch em chamadas externas (APIs, DB)
- Mensagens de erro descritivas
- Nunca engolir erros silenciosamente
