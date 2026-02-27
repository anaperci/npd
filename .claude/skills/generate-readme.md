---
name: generate-readme
description: Gera README.md profissional para o GitHub baseado nos docs do projeto.
---

# Skill: Generate README

## Objetivo
Gerar um README.md profissional e completo para publicação no GitHub.

## Inputs esperados
- `docs/prd.md` (visão geral e features)
- `docs/architecture.md` (stack e estrutura)
- Opcionalmente: screenshots do app

## Processo

1. **Ler docs** — PRD e Architecture
2. **Extrair informações** — Nome, descrição, stack, estrutura, features
3. **Gerar README** com as seções abaixo
4. **Salvar** — `README.md` na raiz do projeto

## Estrutura do README

```markdown
# Nome do Projeto

> Descrição em uma frase

## Sobre
[Parágrafo expandindo a descrição]

## Screenshots
[Se disponível]

## Stack
[Tabela com tecnologias]

## Como Rodar

### Pré-requisitos
[Lista]

### Instalação
[Comandos passo a passo]

### Variáveis de Ambiente
[Lista de env vars necessárias — SEM VALORES]

## Estrutura de Pastas
[Árvore simplificada]

## Funcionalidades
[Lista das features principais]

## Licença
[Tipo de licença]
```

## Output
📄 `README.md` na raiz do projeto

## Regras
- NUNCA incluir valores de variáveis de ambiente
- NUNCA incluir API keys ou secrets
- Manter conciso (não ultrapassar 200 linhas)
- Incluir badges de status quando CI/CD estiver configurado
