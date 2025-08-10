# SaaS Gestão Confeitaria 7.0

Sistema completo de gestão para confeitarias com autenticação Supabase e integração Stripe.

## 🚀 Deploy Instructions

### 1. Configurar Variáveis de Ambiente

#### Frontend (Netlify)
Adicione as seguintes variáveis no painel do Netlify:

```
VITE_SUPABASE_URL=https://czoerseacaqicmolualy.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImN6b2Vyc2VhY2FxaWNtb2x1YWx5Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTQ3OTAxMDksImV4cCI6MjA3MDM2NjEwOX0.q8kMT_dZrBAiy8EB2QBi7AcrKavKDQRSegxBqVz0cDA
VITE_SUPABASE_FUNCTIONS_URL=https://czoerseacaqicmolualy.supabase.co/functions/v1
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_51Rt8pCB1cuFGKX9I3b7x7HykxRsCoY42gCUxENl9EwYyTTXq2356MsHRjo8IejZXfch5q8RFzpRwzDPNvasifLOr00PJG0yQAA
```

#### Backend (Supabase Functions)
No painel do Supabase, vá em Settings > Edge Functions e adicione:

```
STRIPE_SECRET_KEY=sk_test_... (sua chave secreta do Stripe)
```

### 2. Deploy da Edge Function

```bash
# Instalar Supabase CLI
npm install -g supabase

# Login no Supabase
supabase login

# Deploy da função
supabase functions deploy check-subscription --project-ref czoerseacaqicmolualy
```

### 3. Deploy do Frontend

#### Opção 1: Deploy Manual no Netlify
1. Faça build do projeto: `npm run build`
2. Arraste a pasta `dist` para o Netlify
3. Configure as variáveis de ambiente no painel do Netlify

#### Opção 2: Deploy via Git
1. Conecte seu repositório ao Netlify
2. Configure as variáveis de ambiente
3. O deploy será automático

### 4. Configurar Database

Execute as migrações no Supabase:
1. Vá no painel do Supabase > SQL Editor
2. Execute o conteúdo do arquivo `supabase/migrations/create_confeitaria_tables.sql`

## 🛠️ Desenvolvimento Local

1. Clone o repositório
2. Copie `.env.example` para `.env` e configure as variáveis
3. Instale dependências: `npm install`
4. Execute: `npm run dev`

## 📋 Funcionalidades

- ✅ Landing page com integração Stripe
- ✅ Sistema de autenticação completo
- ✅ Verificação de assinatura via Edge Function
- ✅ Dashboard com gestão de:
  - 📦 Pedidos (CRUD completo)
  - 👥 Clientes (CRUD completo)
  - 🎂 Produtos (CRUD completo)
- ✅ Busca em tempo real
- ✅ Interface responsiva
- ✅ Proteção de rotas baseada em assinatura

## 🔐 Segurança

- Row Level Security (RLS) habilitado em todas as tabelas
- Políticas de acesso baseadas no usuário autenticado
- Chaves secretas apenas no backend
- Verificação de assinatura server-side

## 💳 Stripe Integration

- Price ID: `price_1RuOijB1cuFGKX9IiXufwpJU`
- Payment Link: `https://buy.stripe.com/test_dRmeVcfyGeKJ6np0lEefC03`
- Verificação de assinatura via API do Stripe

## 📱 Tecnologias

- **Frontend**: React + TypeScript + Vite + Tailwind CSS
- **Backend**: Supabase (Auth + Database + Edge Functions)
- **Pagamentos**: Stripe
- **Deploy**: Netlify (Frontend) + Supabase (Backend)
- **Icons**: Lucide React