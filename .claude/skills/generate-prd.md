---
name: generate-prd
description: Gera PRD (Product Requirements Document) a partir de voice dump ou briefing textual. Salva em docs/prd.md.
---

# Skill: Generate PRD

## Objetivo
Transformar um briefing (voice dump ou texto) em um PRD completo e acionável.

## Inputs esperados
- Voice dump transcrito OU briefing textual do usuário
- Opcionalmente: URLs de produtos de referência

## Processo

1. **Analisar o input** — Extrair: o que é, pra quem, que problema resolve, funcionalidades mencionadas
2. **Preencher o template** — Usar `templates/prd-template.md` como base
3. **Completar gaps** — Se algo está vago, pergunte ao usuário (máximo 3 perguntas)
4. **Priorizar features** — Separar MVP (Alta) de nice-to-have (Média/Baixa)
5. **Salvar** — `docs/prd.md`
6. **Confirmar** — Mostrar resumo ao usuário e pedir validação

## Output
📄 `docs/prd.md` — PRD completo seguindo o template NPD

## Regras
- Máximo 3 perguntas de clarificação
- Se o usuário não mencionou IA, não force integração de IA
- Features MVP: máximo 5-7 (manter escopo controlado)
- Linguagem clara e direta (sem jargão desnecessário)
