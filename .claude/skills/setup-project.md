---
name: setup-project
description: Configura projeto completo baseado no documento de arquitetura. Instala deps, cria estrutura, configura ambiente.
---

# Skill: Setup Project

## Objetivo
Configurar o projeto completo para desenvolvimento, pronto para rodar localmente.

## Inputs esperados
- `docs/architecture.md` existente
- Opcionalmente: preferências específicas do usuário

## Processo

1. **Ler arquitetura** — `docs/architecture.md`
2. **Inicializar projeto** — `npx create-next-app@latest` ou equivalente
3. **Instalar dependências** — Baseado na stack definida
4. **Configurar shadcn/ui** — `npx shadcn@latest init`
5. **Criar estrutura de pastas** — Conforme architecture.md
6. **Configurar .env.local** — Template com variáveis necessárias (sem valores)
7. **Configurar .claude/** — Copiar agents, rules e settings do NPD
8. **Criar CLAUDE.md** — Baseado no template NPD, customizado pro projeto
9. **Git init + primeiro commit** — Setup inicial
10. **Verificar** — `npm run dev` deve funcionar

## Checklist de Validação

- [ ] `npm run dev` roda sem erros
- [ ] CLAUDE.md existe e está configurado
- [ ] `.claude/` com agents, rules e settings
- [ ] `.env.local` com template de variáveis
- [ ] `.gitignore` configurado
- [ ] shadcn/ui inicializado
- [ ] Estrutura de pastas conforme arquitetura
- [ ] Primeiro commit feito

## Output
✅ Projeto rodando localmente, pronto para o Build (Fase 5)

## Regras
- Não inventar dependências além do que está na arquitetura
- Usar versões estáveis (não canary/beta)
- .env.local no .gitignore obrigatoriamente
- Testar que o projeto roda antes de finalizar
