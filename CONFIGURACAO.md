# Configuração do Sistema de Pagamento e Download

## Visão Geral

Este sistema implementa uma landing page simples com checkout do Asaas e download seguro de PDF após confirmação de pagamento.

## Fluxo do Sistema

1. **Landing Page**: Usuário clica em "Comprar agora" → Redireciona para checkout do Asaas
2. **Checkout**: Usuário paga no Asaas
3. **Webhook**: Asaas confirma pagamento → Salva no KV storage
4. **Redirecionamento**: Asaas redireciona para `/#/obrigado?pid={payment.id}`
5. **Página Obrigado**: Verifica status do pagamento e libera download
6. **Download**: Link temporário assinado com expiração de 48h

## Configuração

### 1. Variáveis de Ambiente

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

### 2. Configuração no Asaas

1. **Link de Checkout**: `https://www.asaas.com/c/sf24e6hym93upjk6`
2. **URL de Redirecionamento**: `https://seu-site.vercel.app/#/obrigado?pid={payment.id}`
3. **Webhook URL**: `https://seu-site.vercel.app/api/webhook-asaas`
4. **Eventos do Webhook**:
   - `PAYMENT_CONFIRMED`
   - `PAYMENT_RECEIVED`
   - `PAYMENT_REFUNDED`
   - `PAYMENT_CANCELLED`

### 3. Vercel KV Storage

1. Crie um banco KV no Vercel
2. Copie as variáveis `KV_REST_API_URL` e `KV_REST_API_TOKEN`
3. Configure no arquivo `.env`

## APIs Criadas

### `/api/webhook-asaas`
- Recebe webhooks do Asaas
- Salva status do pagamento no KV
- Não requer email do cliente

### `/api/payment-status/[pid]`
- Verifica status do pagamento por ID
- Retorna link de download se confirmado
- Gera token assinado com expiração

### `/api/download`
- Download seguro do PDF
- Valida token assinado
- Expira em 48 horas

## Segurança

- **Tokens Assinados**: Links de download usam HMAC SHA-256
- **Expiração**: Links expiram em 48 horas
- **Validação**: Webhook valida token do Asaas
- **Sem Email**: Sistema funciona apenas com payment.id

## Deploy

1. Faça push para o GitHub
2. Conecte no Vercel
3. Configure as variáveis de ambiente
4. Configure o webhook no Asaas
5. Teste o fluxo completo

## Estrutura de Arquivos

```
/api/
  ├── webhook-asaas.js       # Webhook do Asaas
  ├── payment-status/[pid].js # Verificação de pagamento
  └── download.js            # Download seguro

/src/components/
  └── ObrigadoPage.jsx       # Página de obrigado

/public/
  └── CursoIA.pdf           # PDF do curso
```

## Testando

1. **Webhook**: Use `curl` para testar o webhook
2. **Pagamento**: Faça um pagamento teste no Asaas
3. **Download**: Verifique se o link é gerado corretamente
4. **Expiração**: Teste se o link expira após 48h

## Troubleshooting

- **Webhook não funciona**: Verifique token e URL
- **Download não funciona**: Verifique se PDF existe em `/public/`
- **Token inválido**: Verifique `DOWNLOAD_SECRET`
- **KV não funciona**: Verifique credenciais do Vercel KV
