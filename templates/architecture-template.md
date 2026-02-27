# Arquitetura — [Nome do Produto]

> Gerado pelo NPD Framework | Data: [data]

## 1. Tech Stack

| Camada | Tecnologia | Justificativa |
|--------|------------|---------------|
| Frontend | | |
| Backend | | |
| Database | | |
| Auth | | |
| Pagamentos | | |
| IA | | |
| Deploy | | |
| UI Library | shadcn/ui | Componentes acessíveis e customizáveis |
| CSS | Tailwind CSS | Utility-first, rápido de desenvolver |

## 2. Estrutura de Pastas

```
src/
├── app/              # Páginas e rotas (App Router)
│   ├── (auth)/       # Rotas de autenticação
│   ├── (dashboard)/  # Rotas do dashboard
│   ├── api/          # API routes
│   └── layout.tsx    # Layout principal
├── components/       # Componentes reutilizáveis
│   ├── ui/           # Componentes shadcn/ui
│   └── [feature]/    # Componentes por feature
├── lib/              # Utilitários
│   ├── supabase.ts   # Client do Supabase
│   ├── stripe.ts     # Client do Stripe
│   └── ai.ts         # Client de IA
├── hooks/            # Custom hooks
└── types/            # TypeScript types
```

## 3. Schema do Banco de Dados

```sql
-- Tabela: users (gerenciada pelo Supabase Auth)

-- Tabela: [entidade principal]
CREATE TABLE [nome] (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id),
  -- campos específicos
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);
```

## 4. Endpoints da API

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | /api/[resource] | Listar |
| POST | /api/[resource] | Criar |
| GET | /api/[resource]/[id] | Detalhe |
| PUT | /api/[resource]/[id] | Atualizar |
| DELETE | /api/[resource]/[id] | Deletar |
| POST | /api/ai/generate | Gerar com IA |

## 5. Fluxo do Usuário

```
Landing Page → Signup → Dashboard → [Ação principal] → Resultado
                  ↓
               Login → Dashboard
```

## 6. Integrações Externas

| Serviço | Uso | API Key necessária |
|---------|-----|--------------------|
| Supabase | DB + Auth | SUPABASE_URL, SUPABASE_ANON_KEY |
| Stripe | Pagamentos | STRIPE_PUBLIC_KEY, STRIPE_SECRET_KEY |
| Claude API | IA | ANTHROPIC_API_KEY |

## 7. Variáveis de Ambiente

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=

# IA
ANTHROPIC_API_KEY=

# App
NEXT_PUBLIC_APP_URL=
```

## 8. Decisões de Arquitetura

| Decisão | Escolha | Alternativa | Por quê |
|---------|---------|-------------|---------|
| | | | |
