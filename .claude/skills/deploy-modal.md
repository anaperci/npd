---
name: deploy-modal
description: Deploy de API/workers no Modal. Configura endpoints serverless e publica.
---

# Skill: Deploy Modal

## Objetivo
Fazer deploy de APIs e workers serverless no Modal.

## Inputs esperados
- Código Python da API/worker
- Token do Modal configurado
- Opcionalmente: requisitos de GPU

## Processo

1. **Verificar Modal CLI** — `pip install modal` (se necessário)
2. **Autenticar** — `modal token new`
3. **Criar app Modal** — Estrutura básica do app
4. **Configurar endpoints** — `@modal.web_endpoint()` ou `@modal.function()`
5. **Configurar secrets** — `modal secret create` para API keys
6. **Deploy** — `modal deploy app.py`
7. **Verificar** — Testar endpoints via curl
8. **Documentar** — URLs dos endpoints no README

## Estrutura Básica Modal

```python
import modal

app = modal.App("nome-do-app")

@app.function()
@modal.web_endpoint()
def endpoint(request):
    # Lógica aqui
    return {"status": "ok"}
```

## Output
- 🔗 URLs dos endpoints em produção
- ✅ API funcionando

## Regras
- Secrets via `modal secret`, nunca hardcoded
- Testar endpoints após deploy
- Configurar timeout adequado para workers de IA
- Documentar URLs e métodos HTTP dos endpoints
