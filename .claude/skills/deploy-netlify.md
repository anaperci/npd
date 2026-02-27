---
name: deploy-netlify
description: Deploy automático no Netlify. Configura build, env vars e publica.
---

# Skill: Deploy Netlify

## Objetivo
Fazer deploy do projeto no Netlify de forma automatizada.

## Inputs esperados
- Projeto buildável (`npm run build` funciona)
- Variáveis de ambiente definidas
- Opcionalmente: domínio personalizado

## Processo

1. **Verificar build** — Rodar `npm run build` localmente
2. **Garantir Git** — Código commitado e pushado pro GitHub
3. **Instalar Netlify CLI** (se necessário) — `npm install -g netlify-cli`
4. **Login** — `netlify login`
5. **Criar site** — `netlify init` ou `netlify deploy`
6. **Configurar env vars** — Via dashboard ou CLI
7. **Deploy** — `netlify deploy --prod`
8. **Verificar** — Acessar URL e testar funcionalidades
9. **Domínio** (se solicitado) — Configurar DNS

## Deploy via GitHub (recomendado)

```bash
# Conectar repo ao Netlify
netlify init

# Configurar build command e publish directory
# Build: npm run build
# Publish: dist/ ou .next/ ou out/

# Push = deploy automático
git push origin main
```

## Output
- 🔗 URL do site em produção
- ✅ Deploy funcionando

## Regras
- Verificar que `.env.local` NÃO está no repo
- Configurar env vars no dashboard do Netlify
- Testar a URL de produção após deploy
- HTTPS deve estar ativo automaticamente
