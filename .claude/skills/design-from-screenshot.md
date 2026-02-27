---
name: design-from-screenshot
description: Cria site/app a partir de screenshot de referência visual. Usa screenshot loop para iterar até pixel-perfect.
---

# Skill: Design from Screenshot

## Objetivo
Replicar e adaptar um design de referência visual para o projeto do usuário.

## Inputs esperados
- Screenshot do site de referência (imagem)
- Opcionalmente: estilos CSS copiados do site
- Descrição do conteúdo/projeto do usuário

## Processo

1. **Analisar o screenshot** — Identificar: layout, cores, fontes, espaçamentos, componentes
2. **Extrair design tokens** — Cores, border-radius, shadows, tipografia
3. **Mapear componentes** — Quais shadcn/ui components usar
4. **Construir a página** — HTML/React + Tailwind replicando o visual
5. **Screenshot loop** — Tirar screenshot → comparar com referência → ajustar
6. **Iterar** — Repetir ciclo 3-4 vezes até atingir 95%+ fidelidade
7. **Documentar** — Salvar tokens extraídos em `docs/design-system.md`

## Screenshot Loop

```
┌─────────┐     ┌──────────┐     ┌──────────┐
│ Construir│────→│Screenshot│────→│ Comparar │
│  código  │     │ da página│     │com ref.  │
└─────────┘     └──────────┘     └────┬─────┘
      ↑                               │
      └────────── ajustar ────────────┘
```

## Output
- Página funcional (HTML ou React)
- `docs/design-system.md` com tokens extraídos

## Regras
- Usar shadcn/ui sempre que possível (não reinventar componentes)
- Adaptar conteúdo, não copiar textos do site de referência
- Mínimo 3 ciclos de screenshot loop
- Mobile responsive obrigatório
