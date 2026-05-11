# Guia de Diagnóstico de Erros de Integração

Este documento fornece procedimentos passo a passo para diagnosticar e resolver problemas nas integrações do Assistente Inbox Zero.

---

## Índice

1. [Diagnóstico Geral](#diagnóstico-geral)
2. [Integração Gmail](#integração-gmail)
3. [Integração Google Calendar](#integração-google-calendar)
4. [Integração Gemini](#integração-gemini)
5. [Integração Telegram](#integração-telegram)
6. [Problemas de OAuth](#problemas-de-oauth)
7. [Ferramentas de Diagnóstico](#ferramentas-de-diagnóstico)

---

## Diagnóstico Geral

### Checklist Inicial

Antes de investigar uma integração específica, verifique:

| Verificação | Como Fazer | Status |
|-------------|------------|--------|
| Internet funcionando | Acesse qualquer site | ⬜ OK |
| OpenClaw acessível | Acesse https://openclaw.io | ⬜ OK |
| Conta logada | Verifique se está autenticado | ⬜ OK |
| Agente existe | Verifique lista de agentes | ⬜ OK |

### Fluxo de Diagnóstico

```
┌─────────────────────────────────────────────────────────────────┐
│                    FLUXO DE DIAGNÓSTICO                         │
└─────────────────────────────────────────────────────────────────┘

    Problema detectado
           │
           ▼
    ┌─────────────────┐
    │ Qual integração │
    │   está falhando?│
    └────────┬────────┘
             │
    ┌────────┼────────┬────────┬────────┐
    ▼        ▼        ▼        ▼        ▼
  Gmail   Calendar  Gemini  Telegram  Múltiplas
    │        │        │        │        │
    ▼        ▼        ▼        ▼        ▼
  Seção 2  Seção 3  Seção 4  Seção 5  Seção 6
                                      (OAuth)
```

---

## Integração Gmail

### Sintomas Comuns

| Sintoma | Possível Causa | Seção |
|---------|----------------|-------|
| "Não foi possível acessar emails" | OAuth expirado | 2.1 |
| "Erro 401 Unauthorized" | Token inválido | 2.2 |
| "Erro 403 Forbidden" | Escopos insuficientes | 2.3 |
| "Erro 429 Rate Limit" | Quota excedida | 2.4 |
| Emails não aparecem | Filtros incorretos | 2.5 |

---

### 2.1 OAuth Expirado

**Diagnóstico:**
1. Acesse OpenClaw → Integrations → Gmail
2. Verifique o status da conexão
3. Se mostrar "Disconnected" ou "Expired", o OAuth expirou

**Solução:**
1. Clique em "Disconnect" (se ainda conectado)
2. Clique em "Connect"
3. Autorize novamente com sua conta Google
4. Confirme todos os escopos solicitados
5. Teste com `/emails` no Telegram

---

### 2.2 Token Inválido

**Diagnóstico:**
1. Verifique os logs do OpenClaw
2. Procure por erros "401" ou "Unauthorized"
3. Verifique se a mensagem menciona "invalid_token"

**Solução:**
1. Acesse https://myaccount.google.com/permissions
2. Encontre "OpenClaw" na lista
3. Clique em "Remover acesso"
4. Volte ao OpenClaw e reconecte a integração
5. Autorize novamente

---

### 2.3 Escopos Insuficientes

**Diagnóstico:**
1. Verifique os logs por erros "403" ou "Forbidden"
2. A mensagem pode indicar "insufficient_scope"

**Escopos necessários:**
```
https://www.googleapis.com/auth/gmail.readonly
https://www.googleapis.com/auth/gmail.compose
https://www.googleapis.com/auth/gmail.modify
```

**Solução:**
1. Desconecte a integração Gmail
2. Reconecte e certifique-se de aceitar TODOS os escopos
3. Não desmarque nenhuma permissão durante a autorização

---

### 2.4 Quota Excedida

**Diagnóstico:**
1. Verifique os logs por erros "429"
2. A mensagem indicará "Rate Limit Exceeded"

**Limites típicos:**
- 250 requisições por minuto (usuário)
- 1.000.000 requisições por dia (projeto)

**Solução:**
1. Aguarde alguns minutos (limite por minuto)
2. Aguarde até o dia seguinte (limite diário)
3. Reduza a frequência das rotinas
4. Considere upgrade do plano Google Cloud

---

### 2.5 Emails Não Aparecem

**Diagnóstico:**
1. Verifique se há emails não lidos no Gmail
2. Teste manualmente: acesse Gmail e confirme
3. Verifique filtros configurados no assistente

**Solução:**
1. Confirme que há emails não lidos
2. Verifique se o prompt não está filtrando demais
3. Teste com um email de teste enviado para você mesmo

---

## Integração Google Calendar

### Sintomas Comuns

| Sintoma | Possível Causa | Seção |
|---------|----------------|-------|
| "Não foi possível acessar agenda" | OAuth expirado | 3.1 |
| "Erro ao criar evento" | Permissões insuficientes | 3.2 |
| Eventos não aparecem | Calendário errado | 3.3 |
| Conflitos não detectados | Freebusy não funciona | 3.4 |

---

### 3.1 OAuth Expirado

**Diagnóstico:**
1. Acesse OpenClaw → Integrations → Google Calendar
2. Verifique o status da conexão

**Solução:**
1. Desconecte a integração
2. Reconecte com sua conta Google
3. Autorize os escopos solicitados
4. Teste com `/agenda` no Telegram

---

### 3.2 Permissões Insuficientes

**Diagnóstico:**
1. Verifique se consegue ler eventos mas não criar
2. Verifique os logs por erros de permissão

**Escopos necessários:**
```
https://www.googleapis.com/auth/calendar.readonly
https://www.googleapis.com/auth/calendar.events
```

**Solução:**
1. Desconecte e reconecte a integração
2. Certifique-se de aceitar TODOS os escopos
3. Verifique se o calendário não é somente leitura

---

### 3.3 Calendário Errado Selecionado

**Diagnóstico:**
1. Verifique qual calendário está configurado no OpenClaw
2. Compare com o calendário que você usa no dia a dia

**Solução:**
1. Acesse OpenClaw → Integrations → Google Calendar
2. Verifique a configuração de calendário padrão
3. Selecione o calendário correto
4. Salve as alterações

---

### 3.4 Detecção de Conflitos Não Funciona

**Diagnóstico:**
1. Crie um evento de teste em um horário ocupado
2. Verifique se o assistente detecta o conflito

**Solução:**
1. Verifique se o escopo `calendar.events` está autorizado
2. Verifique se o calendário correto está selecionado
3. Teste a API freebusy diretamente (se possível)

---

## Integração Gemini

### Sintomas Comuns

| Sintoma | Possível Causa | Seção |
|---------|----------------|-------|
| "Erro de API Key" | Key inválida | 4.1 |
| "Quota exceeded" | Limite atingido | 4.2 |
| Respostas vazias | Configuração incorreta | 4.3 |
| Respostas lentas | Modelo sobrecarregado | 4.4 |

---

### 4.1 API Key Inválida

**Diagnóstico:**
1. Verifique os logs por "Invalid API Key"
2. Teste a key diretamente no Google AI Studio

**Solução:**
1. Acesse https://aistudio.google.com
2. Vá em "Get API Key"
3. Verifique se a key está ativa
4. Se necessário, crie uma nova key
5. Atualize no OpenClaw → Integrations → Gemini

---

### 4.2 Quota Excedida

**Diagnóstico:**
1. Verifique os logs por "429" ou "quota exceeded"
2. Acesse Google AI Studio → Usage

**Limites gratuitos típicos:**
- 60 requisições por minuto
- 1.500 requisições por dia

**Solução:**
1. Aguarde o reset da quota (minuto ou dia)
2. Reduza a frequência de uso
3. Considere upgrade para plano pago

---

### 4.3 Respostas Vazias ou Incorretas

**Diagnóstico:**
1. Teste o prompt diretamente no Google AI Studio
2. Verifique se o prompt está bem formatado

**Solução:**
1. Simplifique o prompt
2. Verifique se não há caracteres especiais problemáticos
3. Teste com um prompt simples primeiro
4. Ajuste temperature e max_tokens

---

### 4.4 Respostas Muito Lentas

**Diagnóstico:**
1. Meça o tempo de resposta
2. Verifique se é consistente ou intermitente

**Solução:**
1. Reduza o tamanho do prompt
2. Reduza max_tokens
3. Use modelo mais leve (gemini-1.5-flash vs gemini-1.5-pro)
4. Verifique sua conexão de internet

---

## Integração Telegram

### Sintomas Comuns

| Sintoma | Possível Causa | Seção |
|---------|----------------|-------|
| Bot não responde | Webhook desconectado | 5.1 |
| "Unauthorized" | Token inválido | 5.2 |
| Mensagens atrasadas | Problema de rede | 5.3 |
| Comandos não funcionam | Configuração incorreta | 5.4 |

---

### 5.1 Webhook Desconectado

**Diagnóstico:**
1. Acesse OpenClaw → Integrations → Telegram
2. Verifique o status do webhook
3. Procure por "Webhook not set" ou "Error"

**Solução:**
1. Clique em "Reconnect" ou "Reconectar"
2. Se não funcionar, desconecte e conecte novamente
3. Verifique se o token do bot é válido
4. Teste enviando `/start` no Telegram

---

### 5.2 Token Inválido

**Diagnóstico:**
1. Verifique os logs por "401 Unauthorized"
2. Teste o token no BotFather

**Solução:**
1. Acesse @BotFather no Telegram
2. Envie `/mybots`
3. Selecione seu bot
4. Clique em "API Token"
5. Se necessário, clique em "Revoke current token"
6. Copie o novo token
7. Atualize no OpenClaw

---

### 5.3 Mensagens Atrasadas

**Diagnóstico:**
1. Verifique se o atraso é consistente
2. Teste sua conexão de internet
3. Verifique status do OpenClaw

**Solução:**
1. Verifique sua conexão de internet
2. Aguarde alguns minutos (pode ser temporário)
3. Verifique https://status.openclaw.io (se disponível)
4. Reconecte a integração se persistir

---

### 5.4 Comandos Não Funcionam

**Diagnóstico:**
1. Teste `/start` - funciona?
2. Teste `/ajuda` - funciona?
3. Verifique se o agente está vinculado ao bot

**Solução:**
1. Verifique se o bot está vinculado ao agente correto
2. Verifique se os comandos estão configurados no BotFather
3. Reconecte a integração
4. Verifique logs de erro

---

## Problemas de OAuth

### Sintomas de Problemas OAuth

| Sintoma | Descrição |
|---------|-----------|
| "Access denied" | Usuário negou permissão |
| "Invalid grant" | Token expirado ou revogado |
| "Redirect URI mismatch" | Configuração incorreta |
| Loop de autorização | Não consegue completar |

---

### Diagnóstico Geral de OAuth

**Passo 1: Verificar permissões atuais**
1. Acesse https://myaccount.google.com/permissions
2. Procure por "OpenClaw" na lista
3. Verifique quais permissões estão concedidas

**Passo 2: Limpar e reconectar**
1. Remova o acesso do OpenClaw nas permissões Google
2. No OpenClaw, desconecte a integração
3. Reconecte e autorize novamente

**Passo 3: Verificar conta correta**
1. Certifique-se de estar logado na conta Google correta
2. Se tiver múltiplas contas, use modo anônimo para evitar confusão

---

### Solução para "Access Denied"

1. O usuário pode ter clicado em "Negar" durante a autorização
2. Tente novamente e clique em "Permitir" para todos os escopos
3. Se persistir, verifique se a conta tem restrições (conta corporativa)

---

### Solução para "Invalid Grant"

1. O token foi revogado ou expirou
2. Remova o acesso em https://myaccount.google.com/permissions
3. Reconecte a integração no OpenClaw
4. Autorize novamente

---

### Solução para Loop de Autorização

1. Limpe cookies do navegador
2. Use modo anônimo/privado
3. Tente em outro navegador
4. Verifique se não há bloqueadores de popup

---

## Ferramentas de Diagnóstico

### Logs do OpenClaw

**Como acessar:**
1. Acesse OpenClaw
2. Menu lateral → Logs
3. Filtre por data/hora do problema

**O que procurar:**
- Códigos de erro (401, 403, 429, 500)
- Mensagens de exceção
- Timestamps de falhas

---

### Teste de API Manual

**Testar Gemini:**
1. Acesse https://aistudio.google.com
2. Use o playground para testar prompts
3. Verifique se a API Key funciona

**Testar Gmail/Calendar:**
1. Acesse https://developers.google.com/oauthplayground
2. Selecione os escopos necessários
3. Autorize e teste chamadas de API

---

### Verificação de Status de Serviços

| Serviço | URL de Status |
|---------|---------------|
| Google Workspace | https://www.google.com/appsstatus |
| Google Cloud | https://status.cloud.google.com |
| Telegram | https://downdetector.com/status/telegram |
| OpenClaw | https://status.openclaw.io |

---

### Checklist de Diagnóstico Completo

Use este checklist quando múltiplas integrações falharem:

```
[ ] 1. Internet funcionando?
[ ] 2. OpenClaw acessível?
[ ] 3. Conta logada corretamente?
[ ] 4. Agente existe e está ativo?
[ ] 5. Todas as integrações mostram "Connected"?
[ ] 6. Tokens/API Keys são válidos?
[ ] 7. Quotas não foram excedidas?
[ ] 8. Serviços externos estão online?
[ ] 9. Logs mostram erros específicos?
[ ] 10. Problema é reproduzível?
```

---

## Quando Escalar para Suporte

Se após seguir todos os passos o problema persistir:

1. **Documente o problema:**
   - Screenshots dos erros
   - Logs relevantes (sem dados sensíveis)
   - Passos para reproduzir
   - O que já foi tentado

2. **Contate o suporte:**
   - OpenClaw: support@openclaw.io
   - Google Cloud: https://cloud.google.com/support
   - Telegram: https://telegram.org/support

3. **Informações úteis para incluir:**
   - ID do agente (se aplicável)
   - Timestamp do erro
   - Código de erro exato
   - Navegador/dispositivo usado

---

*Validates: Requirements 15.3*
