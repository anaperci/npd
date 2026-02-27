---
description: Regras de design e UI do NPD Framework
globs: ["**/*.{tsx,jsx,css,html}"]
---

# Design Rules NPD

## UI Library
- shadcn/ui como base de componentes
- Não reinvente componentes que já existem no shadcn
- Customize via Tailwind, não via CSS override

## Responsividade
- Mobile-first sempre
- Breakpoints: sm (640), md (768), lg (1024), xl (1280)
- Testar em 3 tamanhos: mobile (375), tablet (768), desktop (1440)

## Acessibilidade
- Todos os inputs com label associado
- Imagens com alt text
- Botões com texto descritivo (não só ícone)
- Contraste mínimo WCAG AA (4.5:1 para texto)
- Focus visible em todos elementos interativos

## Screenshot Loop
- Sempre tire screenshot após criar UI
- Compare com referência visual
- Itere até estar próximo da referência (3-4 ciclos)

## Design System
- Documentar cores, fontes e espaçamentos em `docs/design-system.md`
- Usar CSS variables para tokens de design
- Manter consistência entre páginas

## Ícones
- Um set de ícones por projeto (Lucide, Phosphor, ou Heroicons)
- Não misturar sets de ícones
- Ícones devem clarificar, não decorar
