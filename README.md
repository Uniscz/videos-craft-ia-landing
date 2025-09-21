# Videos Craft IA - Landing Page

Landing page otimizada para conversão com sistema de pagamento Asaas e download seguro de PDF.

## 🚀 Funcionalidades

- **Landing Page Premium**: Design otimizado para conversão
- **Checkout Asaas**: Integração direta com link de checkout
- **Página de Obrigado**: Verificação automática de pagamento
- **Download Seguro**: Links temporários assinados com expiração de 48h
- **Webhook Automático**: Confirmação de pagamento via webhook do Asaas
- **Sem Email**: Sistema funciona apenas com payment.id

## 🛠️ Tecnologias

- **Frontend**: React + Vite + Tailwind CSS
- **Backend**: Vercel Functions (API Routes)
- **Storage**: Vercel KV (Redis)
- **Pagamento**: Asaas
- **Deploy**: Vercel

## 📋 Pré-requisitos

- Node.js 18+
- Conta no Vercel
- Conta no Asaas
- Vercel KV configurado

## ⚙️ Configuração

### 1. Clone o repositório

```bash
git clone https://github.com/Uniscz/videos-craft-ia-landing.git
cd videos-craft-ia-landing
```

### 2. Instale as dependências

```bash
npm install --legacy-peer-deps
```

### 3. Configure as variáveis de ambiente

Copie `.env.example` para `.env` e configure:

```bash
# Configurações do Asaas
ASAAS_WEBHOOK_TOKEN=seu-token-webhook-asaas

# Configurações do KV Storage (Vercel KV)
KV_REST_API_URL=https://sua-kv-url.kv.vercel-storage.com
KV_REST_API_TOKEN=seu-token-kv

# Chave secreta para assinatura de tokens de download
DOWNLOAD_SECRET=sua-chave-secreta-super-segura

# URL base do site
NEXT_PUBLIC_BASE_URL=https://seu-site.vercel.app
```

### 4. Configure o Asaas

1. **Link de Checkout**: Já configurado como `https://www.asaas.com/c/sf24e6hym93upjk6`
2. **URL de Redirecionamento**: `https://seu-site.vercel.app/#/obrigado?pid={payment.id}`
3. **Webhook URL**: `https://seu-site.vercel.app/api/webhook-asaas`
4. **Eventos do Webhook**:
   - `PAYMENT_CONFIRMED`
   - `PAYMENT_RECEIVED`
   - `PAYMENT_REFUNDED`
   - `PAYMENT_CANCELLED`

## 🚀 Deploy

### Deploy no Vercel

1. Conecte seu repositório GitHub ao Vercel
2. Configure as variáveis de ambiente no painel do Vercel
3. Configure o Vercel KV
4. Faça o deploy

### Deploy Manual

```bash
# Build do projeto
npm run build

# Deploy via Vercel CLI
vercel --prod
```

## 📁 Estrutura do Projeto

```
/
├── api/
│   ├── webhook-asaas.js           # Webhook do Asaas
│   ├── payment-status/[pid].js    # Verificação de pagamento
│   └── download.js                # Download seguro
├── src/
│   ├── components/
│   │   ├── ObrigadoPage.jsx       # Página de obrigado
│   │   └── ...
│   ├── LandingPremium.jsx         # Landing page principal
│   └── AppEnhanced.jsx            # Roteamento
├── public/
│   └── CursoIA.pdf               # PDF do curso
└── CONFIGURACAO.md               # Documentação detalhada
```

## 🔄 Fluxo do Sistema

1. **Landing Page** → Usuário clica "Comprar agora"
2. **Checkout Asaas** → Usuário efetua pagamento
3. **Webhook** → Asaas confirma pagamento e salva no KV
4. **Redirecionamento** → Para `/#/obrigado?pid={payment.id}`
5. **Verificação** → Página verifica status do pagamento
6. **Download** → Link temporário é liberado por 48h

## 🔒 Segurança

- **Tokens Assinados**: HMAC SHA-256 para links de download
- **Expiração**: Links expiram automaticamente em 48 horas
- **Validação**: Webhook valida token do Asaas
- **Sem Dados Pessoais**: Sistema não armazena emails

## 🧪 Testando

### Teste Local

```bash
npm run dev
```

### Teste de Webhook

```bash
curl -X POST https://seu-site.vercel.app/api/webhook-asaas \
  -H "Content-Type: application/json" \
  -H "asaas-access-token: seu-token" \
  -d '{
    "event": "PAYMENT_CONFIRMED",
    "payment": {
      "id": "pay_test_123",
      "value": 119.90,
      "status": "CONFIRMED"
    }
  }'
```

## 📞 Suporte

Para dúvidas sobre configuração, consulte:
- [CONFIGURACAO.md](./CONFIGURACAO.md) - Documentação completa
- [Documentação do Asaas](https://docs.asaas.com/)
- [Documentação do Vercel](https://vercel.com/docs)

## 📄 Licença

Este projeto é privado e proprietário.

---

**Videos Craft IA** - Curso de Criação de Vídeos com Inteligência Artificial
