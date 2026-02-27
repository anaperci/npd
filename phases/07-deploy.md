# Fase 7: Deploy & Scale

> Colocar no ar e escalar.
> Tempo estimado: 15-30 minutos

## Objetivo

Publicar o produto na internet. Configurar domínio, CI/CD e monitoramento básico.

---

## Passo a Passo

### 7.1 — Escolher Plataforma de Deploy (2 min)

| Tipo de Projeto | Plataforma | Custo Inicial |
|----------------|------------|---------------|
| Site estático / Landing Page | **Netlify** | Grátis |
| App Next.js / React | **Vercel** | Grátis |
| API / Backend / Workers IA | **Modal** | $5 crédito grátis |
| Full Stack (tudo junto) | **Vercel + Supabase** | Grátis |

### 7.2 — Deploy Automático (5-10 min)

**Opção A: Netlify (sites e apps simples)**
```
Faça deploy deste projeto no Netlify.
1. Crie o build
2. Configure as variáveis de ambiente do .env.local
3. Deploy e me dê a URL

Se precisar de GitHub, crie o repo e push primeiro.
```

**Opção B: Vercel (Next.js)**
```
Faça deploy no Vercel.
1. Push pro GitHub se ainda não fez
2. Conecte o repo ao Vercel
3. Configure variáveis de ambiente
4. Deploy e me dê a URL
```

**Opção C: Modal (APIs e workers)**
```
Faça deploy das APIs/workers no Modal.
1. Configure o token do Modal
2. Crie os endpoints necessários
3. Deploy e me dê as URLs dos endpoints
```

### 7.3 — Configurar Domínio Personalizado (5 min)

```
Configure o domínio personalizado [seu-dominio.com].
1. Adicione o domínio na plataforma de deploy
2. Configure os DNS records necessários
3. Ative HTTPS automático
```

> ⚠️ **Segurança NPD:** Use URLs longas e não-óbvias. Não use subdomínios previsíveis como `app.seusite.com`. Bots escaneiam ranges de DNS constantemente.

### 7.4 — Configurar CI/CD com GitHub Actions (5 min)

```
Crie um workflow de GitHub Actions que:
1. Roda os testes automaticamente em cada push
2. Faz deploy automático na branch main
3. Bloqueia merge se testes falharem

Salve em .github/workflows/deploy.yml
```

### 7.5 — Gerar README Final (3 min)

```
Atualize o README.md do projeto com:
- URL de produção
- Como contribuir
- Como rodar localmente
- Variáveis de ambiente necessárias (sem valores!)
- Status do build (badge do GitHub Actions)
```

### 7.6 — Monitoramento Básico (Opcional)

Para projetos em produção real:

```
Configure monitoramento básico:
- Uptime check (UptimeRobot - grátis)
- Error tracking (Sentry - grátis tier)
- Analytics (Plausible ou Vercel Analytics)
```

---

## Checklist de Deploy

- [ ] App funcionando na URL de produção
- [ ] HTTPS ativo
- [ ] Variáveis de ambiente configuradas no deploy
- [ ] `.env.local` NÃO está no repositório
- [ ] CI/CD rodando (testes + auto-deploy)
- [ ] README.md atualizado com URL de produção
- [ ] Domínio personalizado (se aplicável)
- [ ] Backup do banco de dados configurado (se aplicável)

---

## Entregável

- ✅ App live na internet
- ✅ CI/CD configurado
- ✅ README.md final
- 🔗 URL de produção

---

## Ferramentas desta fase

| Ferramenta | Uso |
|------------|-----|
| Netlify | Deploy de sites |
| Vercel | Deploy de apps Next.js |
| Modal | Deploy de APIs/workers |
| GitHub Actions | CI/CD |
| Skill: `deploy-netlify` | Deploy automatizado |
| Skill: `deploy-modal` | Deploy de API automatizado |
| Skill: `generate-readme` | README profissional |

---

## 🎉 Parabéns!

Você completou o ciclo NPD completo:

```
Discovery → Arquitetura → Design → Setup → Build → Test → Deploy
   ✅          ✅          ✅       ✅      ✅      ✅      ✅
```

---

## Próximos passos (pós-deploy)

- 📊 Monitorar uso e feedback dos usuários
- 🔄 Iterar com base no feedback (volte pra Fase 1 com novos requisitos)
- 📈 Escalar (otimizar performance, adicionar features)
- 🔒 Auditoria de segurança periódica
- 💰 Monetizar (se aplicável)
