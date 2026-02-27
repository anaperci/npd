---
description: Regras de workflow do NPD Framework
globs: ["**/*"]
---

# Workflow NPD

## Loop Principal: Task → Do → Verify
- Entenda a task completamente antes de agir
- Se complexo, use Plan Mode primeiro
- Implemente
- Verifique (screenshot, teste, curl)
- Se falhou, corrija e re-verifique
- Se passou, commit e próxima task

## Commits
- Faça commits frequentes
- Formato: `tipo: descrição curta`
- Tipos: feat, fix, docs, style, refactor, test, chore

## Context Management
- Monitore /context regularmente
- /compact quando > 70%
- /clear ao mudar de assunto
- Fale denso e objetivo (menos tokens = melhor)

## Regras de Segurança
- NUNCA exponha API keys
- NUNCA delete arquivos sem confirmar
- SEMPRE .env.local no .gitignore
- SEMPRE sanitize inputs do usuário
