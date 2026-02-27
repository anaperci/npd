# Fase 5: Build

> Construir o sistema.
> Tempo estimado: 1-4 horas (depende da complexidade)

## Objetivo

Construir o produto usando Claude Code com o máximo de produtividade. Task → Do → Verify.

---

## Passo a Passo

### 5.1 — Ativar Plan Mode Primeiro (5 min)

**SEMPRE comece com Plan Mode** antes de construir algo complexo.

```
Mude para Plan Mode (Shift+Tab no terminal ou botão na GUI).

Leia docs/prd.md e docs/architecture.md.
Crie um plano detalhado de implementação com:
- Ordem de construção (o que fazer primeiro)
- Dependências entre features
- Estimativa de tempo por feature
- Pontos de risco

Salve como docs/implementation-plan.md
```

> 💡 **Regra de Ouro NPD:** 1 minuto de planejamento = 10 minutos economizados no build.

### 5.2 — Build Feature por Feature (bulk do tempo)

Mude para **Bypass Permissions** e construa feature por feature:

```
Baseado no docs/implementation-plan.md, comece pela Feature 1.

Para cada feature:
1. Implemente o código
2. Faça screenshot/teste pra verificar
3. Corrija problemas encontrados
4. Só passe pra próxima quando esta estiver funcionando

Use shadcn/ui para componentes de UI.
Mantenha o código limpo e organizado.
```

### 5.3 — Loop de Verificação (contínuo)

O segredo da qualidade é o loop **Task → Do → Verify**:

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  TASK    │────→│   DO     │────→│  VERIFY  │
│ (pedir)  │     │(construir)│     │(checar)  │
└──────────┘     └──────────┘     └────┬─────┘
      ↑                                │
      └────────────── se falhou ───────┘
```

**Para frontend:** Screenshot loop (Claude tira screenshot, compara, ajusta)
**Para backend:** Testes automatizados (Claude roda testes, verifica, corrige)
**Para APIs:** Curl/fetch loop (Claude chama endpoint, verifica resposta)

### 5.4 — Paralelizar com Subagentes (quando fizer sentido)

Se tem features independentes, use subagentes:

```
Preciso construir 3 features independentes em paralelo:
1. Página de Login (auth com Supabase)
2. Dashboard principal (leitura de dados)
3. Página de configurações (CRUD de perfil)

Spin up 3 subagentes, um pra cada feature.
Use Sonnet 4.5 nos subagentes pra economizar tokens.
Quando todos terminarem, integre os resultados.
```

### 5.5 — Context Management (durante o build)

Monitor de contexto — faça isso regularmente:

```bash
# Verificar uso de contexto
/context

# Compactar quando passar de 70%
/compact

# Limpar e começar fresh se mudar de assunto
/clear
```

**Regras de context management:**
- Fale de forma densa e objetiva (menos tokens = melhor)
- Se a qualidade cair, compacte ou inicie nova sessão
- Não cole APIs inteiras — peça pro Claude buscar o que precisa
- Use skills em vez de repetir instruções

---

## Modos do Claude Code

| Modo | Quando usar |
|------|-------------|
| **Plan Mode** | ANTES de qualquer build complexo |
| **Ask Before Edits** | Código de produção crítico |
| **Edit Automatically** | Build normal, sem criar arquivos novos |
| **Bypass Permissions** | Build rápido, prototipação, desenvolvimento ativo |

---

## Skills Úteis no Build

| Skill | Uso |
|-------|-----|
| `design-from-screenshot` | Criar páginas a partir de referência visual |
| `setup-project` | Configurar dependências e estrutura |
| Skills customizadas | Crie skills pra tarefas que você repete |

### Como criar uma skill customizada:

```
Crie uma skill em .claude/skills/ chamada [nome-da-skill].md
Baseado no que acabamos de fazer manualmente:
1. Documente o processo passo a passo
2. Crie scripts auxiliares se necessário
3. Teste com uma nova instância de Claude Code

A skill deve ter:
- Front matter (name, description, allowed_tools)
- Objetivo
- Inputs esperados
- Processo (checklist)
- Output esperado
```

---

## Entregável

✅ Produto funcional rodando localmente com todas as features do MVP.

---

## Ferramentas desta fase

| Ferramenta | Uso |
|------------|-----|
| Claude Code (Bypass Mode) | Build principal |
| Claude Code (Plan Mode) | Planejamento antes de features complexas |
| shadcn/ui | Componentes de UI |
| Subagentes (Sonnet 4.5) | Paralelização |
| `/context`, `/compact` | Gestão de contexto |
| Skills customizadas | Automação de tarefas repetitivas |

---

## ⚠️ Cuidados

- **Não publique apps vibe-coded sem revisão de segurança** (Fase 6)
- **Faça commits frequentes** — `git add . && git commit -m "feat: [feature]"`
- **Peça pro Claude limpar arquivos temporários** periodicamente
- **Se a qualidade cair**, compacte o contexto ou abra nova sessão

---

## Próximo passo

✅ MVP funcional → [Fase 6: Test & Review](06-test-review.md)
