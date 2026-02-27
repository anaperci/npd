# Fase 6: Test & Review

> Testar, revisar e garantir qualidade.
> Tempo estimado: 30-60 minutos

## Objetivo

Usar os subagentes de Code Review e QA + Playwright MCP pra garantir que o código está seguro, funcional e bem escrito.

---

## Passo a Passo

### 6.1 — Code Review com Subagente (10 min)

O **Code Reviewer** analisa o código com ZERO contexto (sem viés):

```
Execute o code-reviewer agent em todo o código do projeto.

O reviewer deve:
1. Analisar cada arquivo principal
2. Identificar problemas de segurança
3. Sugerir melhorias de performance
4. Verificar boas práticas
5. Retornar APENAS as mudanças necessárias

Use Sonnet 4.5 para o reviewer.
```

> 💡 **Por que zero contexto?** O reviewer não sabe POR QUE você escreveu de um jeito. Ele olha só o código. Se está confuso sem contexto, está confuso pro próximo dev também.

### 6.2 — Testes com Playwright MCP (15 min)

O **Playwright MCP** da Microsoft permite testes E2E automatizados:

```
Use o Playwright MCP para:
1. Navegar por todas as páginas do app
2. Testar todos os formulários (preencher, submeter)
3. Testar autenticação (login, logout, signup)
4. Testar fluxos críticos (pagamento, geração de conteúdo IA, etc)
5. Tirar screenshots de cada página pra revisão visual
6. Reportar qualquer erro encontrado

Salve os resultados em docs/test-results.md
```

**Setup do Playwright MCP (se ainda não fez):**

```bash
# Instalar Playwright MCP
claude mcp add playwright npx @playwright/mcp@latest

# Com geração de código de teste
claude mcp add playwright npx @playwright/mcp@latest --codegen
```

### 6.3 — QA Automatizado com Subagente (10 min)

O **QA Tester** gera e roda testes automatizados:

```
Execute o qa-tester agent no projeto.

O QA deve:
1. Gerar testes unitários para funções críticas
2. Gerar testes de integração para APIs
3. Rodar todos os testes
4. Reportar falhas com sugestões de fix
5. Retornar resultados ao agente principal

Use Sonnet 4.5 para o QA.
```

### 6.4 — Revisão Visual com Storybook (Opcional)

Se usou Storybook na Fase 3:

```
Abra o Storybook e revise cada componente:
- Todos os estados estão cobertos? (default, hover, disabled, error)
- Mobile responsive?
- Acessibilidade (aria-labels, contraste)?
```

### 6.5 — Aplicar Correções (10-20 min)

O agente principal (Opus) recebe os reports e aplica as correções:

```
Baseado nos relatórios de:
- Code Review: [resultados]
- Playwright Tests: docs/test-results.md
- QA Tests: [resultados]

Aplique todas as correções necessárias.
Priorize: Segurança > Funcionalidade > Performance > Code Style
```

### 6.6 — Security Checklist Final

**⚠️ OBRIGATÓRIO antes de ir pro Deploy:**

- [ ] Nenhuma API key exposta no código
- [ ] `.env.local` no `.gitignore`
- [ ] Autenticação funcionando corretamente
- [ ] Rate limiting nos endpoints (se aplicável)
- [ ] Inputs sanitizados (SQL injection, XSS)
- [ ] CORS configurado corretamente
- [ ] Dados sensíveis não logados no console
- [ ] HTTPS forçado no deploy

> ⚡ **Regra NPD:** Não use apps vibe-coded pra processar dados sensíveis ou pagamentos sem revisão humana de segurança.

---

## Fluxo da Fase 6

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Code Reviewer │    │  Playwright  │    │  QA Tester   │
│  (Sonnet)    │    │    MCP       │    │  (Sonnet)    │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                    │
       └───────────┬───────┴────────────────────┘
                   ▼
          ┌────────────────┐
          │  Agente Main   │
          │   (Opus 4.6)   │
          │  Aplica fixes  │
          └────────────────┘
```

---

## Entregável

- ✅ Testes passando
- ✅ Code review aplicado
- ✅ Security checklist verde
- 📄 `docs/test-results.md`

---

## Ferramentas desta fase

| Ferramenta | Uso |
|------------|-----|
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Testes E2E + revisão visual |
| Code Reviewer Agent | Revisão de código |
| QA Tester Agent | Testes automatizados |
| [Storybook](https://storybook.js.org/) | Revisão de componentes |

---

## Próximo passo

✅ Testes passando + review ok → [Fase 7: Deploy & Scale](07-deploy.md)
