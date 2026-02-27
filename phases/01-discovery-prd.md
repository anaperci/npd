# Fase 1: Discovery & PRD

> Definir O QUE vai ser construído.
> Tempo estimado: 15-30 minutos

## Objetivo

Transformar sua ideia em um documento de requisitos (PRD) claro e acionável que vai guiar todo o desenvolvimento.

---

## Passo a Passo

### 1.1 — Voice Dump (5 min)

Abra o Claude Code e use a ferramenta de transcrição de voz (FN no Mac) pra despejar tudo sobre o projeto:

**O que falar:**
- O que é o produto/sistema
- Pra quem é (público-alvo)
- Que problema resolve
- Funcionalidades principais que você quer
- Referências de produtos similares (ex: "quero algo parecido com o PandaDoc")
- Restrições (orçamento, prazo, tech)

> 💡 **Dica NPD:** Não se preocupe com organização. Fale como se estivesse explicando pro seu sócio no WhatsApp. O Claude vai organizar.

### 1.2 — Gerar o PRD (5 min)

Cole o voice dump no Claude Code em **Plan Mode** e use o prompt:

```
Baseado nesse briefing, gere um PRD (Product Requirements Document) completo.
Inclua:
- Visão geral do produto
- Problema que resolve
- Público-alvo
- Funcionalidades core (MVP)
- Funcionalidades futuras (nice-to-have)
- Métricas de sucesso
- Restrições técnicas

Salve como docs/prd.md
```

### 1.3 — Revisar e Ajustar (5-15 min)

Leia o PRD gerado. Ajuste o que não faz sentido. O Claude vai te fazer perguntas inteligentes se algo estiver vago.

**Checklist de validação:**
- [ ] O problema está claro?
- [ ] As funcionalidades MVP são realistas pro prazo?
- [ ] O público-alvo está definido?
- [ ] Tem referências de produtos similares?
- [ ] As restrições técnicas estão documentadas?

---

## Entregável

📄 `docs/prd.md` — PRD completo e validado

---

## Ferramentas desta fase

| Ferramenta | Uso |
|------------|-----|
| Claude Code (Plan Mode) | Gerar e refinar o PRD |
| Voice Transcript (FN) | Dump de ideias por voz |
| Researcher Agent | Se precisar pesquisar concorrentes/APIs |

---

## Template

👉 Veja o template em [`templates/prd-template.md`](../templates/prd-template.md)

---

## Próximo passo

✅ PRD validado → [Fase 2: Arquitetura & Stack](02-architecture.md)
