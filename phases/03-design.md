# Fase 3: Design & UX

> Definir como vai PARECER e FUNCIONAR.
> Tempo estimado: 20-40 minutos

## Objetivo

Criar o design visual do produto usando referências, componentes prontos e o screenshot loop do Claude Code.

---

## Passo a Passo

### 3.1 — Encontrar Referência Visual (5 min)

Escolha **1 site de referência** que tenha o visual que você quer:

**Onde buscar:**
- [godly.website](https://godly.website) — Sites premiados
- [Dribbble](https://dribbble.com) — Inspiração geral
- [shadcn/ui Examples](https://ui.shadcn.com/examples) — Dashboards e apps
- Sites de concorrentes ou produtos que você admira

**Como capturar o screenshot completo:**
1. Abra o site de referência no Chrome
2. `Cmd+Shift+I` (ou `F12`) → Abrir DevTools
3. Mude dimensões para **1920x1080** (Desktop)
4. `Cmd+Shift+P` → Digite `screenshot` → **Capture full size screenshot**
5. Redimensione pra < 4MB (use [iloveimg.com](https://www.iloveimg.com/resize-image))

### 3.2 — Extrair Estilos (2 min)

No site de referência:
1. Clique direito → Inspect
2. No `<body>`, clique direito → **Copy styles**
3. Guarde os estilos copiados

### 3.3 — Gerar Design com Screenshot Loop (15-30 min)

Cole no Claude Code (modo **Bypass Permissions**):

```
[Cole o screenshot do site de referência]
[Cole os estilos CSS copiados]

Crie um site/app baseado nessa referência visual.
Use as cores, fontes e espaçamentos como base.
O conteúdo será sobre: [descreva seu projeto]

Use shadcn/ui para componentes quando possível.
Faça screenshot loop: gere → screenshot → compare → ajuste → repita
até estar pixel-perfect com a referência.
```

> 💡 **Dica NPD:** O Claude vai iterar automaticamente. A cada ciclo ele compara o screenshot gerado com a referência e faz ajustes. Normalmente 3-4 ciclos chegam em 95%+.

### 3.4 — Documentar Componentes com Storybook (Opcional)

Se o projeto for mais complexo:

```
Configure Storybook no projeto.
Crie stories para cada componente principal:
- Buttons (variantes: primary, secondary, outline)
- Cards
- Forms
- Navigation
- Modals

Use shadcn/ui como base dos componentes.
```

---

## 3 Métodos de Design

### Método 1: Screenshot Loop (Recomendado)
Dê uma referência visual → Claude replica e itera.
**Melhor para:** Sites, landing pages, apps web.

### Método 2: Voice Dump
Descreva por voz tudo que quer → Claude constrói do zero.
**Melhor para:** Dashboards internos, ferramentas simples.

### Método 3: Componentes (21st.dev)
Use componentes pré-prontos de [21st.dev](https://21st.dev).
Copie o prompt → cole no Claude Code.
**Melhor para:** Montar rápido com peças prontas.

---

## Entregável

📄 Design funcional (HTML/CSS ou componentes React)
📄 `docs/design-system.md` (cores, fontes, componentes)

---

## Ferramentas desta fase

| Ferramenta | Uso |
|------------|-----|
| Claude Code (Bypass Mode) | Gerar e iterar design |
| [shadcn/ui](https://ui.shadcn.com/docs/components) | Componentes UI prontos |
| [Storybook](https://storybook.js.org/) | Documentar componentes |
| [godly.website](https://godly.website) | Referências visuais |
| [21st.dev](https://21st.dev) | Componentes com copy prompt |
| Screenshot completo (DevTools) | Captura da referência |

---

## Próximo passo

✅ Design aprovado → [Fase 4: Setup do Ambiente](04-setup.md)
