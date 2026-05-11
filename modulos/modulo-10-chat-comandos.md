# Módulo 10: Comandos Avançados e Personalização do Chat

## Visão Geral

| Informação | Detalhe |
|------------|---------|
| **Duração estimada** | 30-45 minutos |
| **Objetivo** | Dominar comandos avançados e personalizar a interação via chat |
| **Resultado esperado** | Uso fluente do assistente com comandos naturais e personalizados |
| **Pré-requisitos** | Módulos 1 a 9 concluídos, Telegram Bot funcionando |

---

## Recapitulando: Seu Bot Já Está Configurado!

No **Módulo 1**, você já configurou:
- ✅ Bot criado no Telegram via BotFather
- ✅ Token obtido e configurado no OpenClaw
- ✅ Webhook conectado
- ✅ Bot vinculado ao agente

Agora vamos **dominar o uso** do seu assistente e **personalizar** a experiência!

---

## Como Funciona a Comunicação

```
┌─────────────────────────────────────────────────────────────────┐
│              FLUXO DE COMUNICAÇÃO VIA TELEGRAM                  │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │    Você     │
    │ (Telegram)  │
    └──────┬──────┘
           │
           │ 1. Envia mensagem
           ▼
    ┌─────────────┐
    │  Telegram   │
    │   Server    │
    └──────┬──────┘
           │
           │ 2. Webhook envia para OpenClaw
           ▼
    ┌─────────────┐
    │  OpenClaw   │
    │   Engine    │
    └──────┬──────┘
           │
           │ 3. Processa com Gemini
           ▼
    ┌─────────────┐
    │   Gemini    │
    │     IA      │
    └──────┬──────┘
           │
           │ 4. Executa ações (Gmail, Calendar)
           ▼
    ┌─────────────┐
    │  OpenClaw   │
    │  responde   │
    └──────┬──────┘
           │
           │ 5. Envia resposta
           ▼
    ┌─────────────┐
    │    Você     │
    │ (Telegram)  │
    └─────────────┘
```

### O que é um Webhook?

Um **Webhook** é uma URL especial que o Telegram usa para enviar mensagens ao OpenClaw. Funciona assim:

1. Você envia mensagem no Telegram
2. O Telegram detecta a mensagem
3. O Telegram faz uma requisição HTTP para o webhook do OpenClaw
4. O OpenClaw processa e responde

**Analogia:** O webhook é como um "endereço de entrega" onde o Telegram sabe enviar suas mensagens para o OpenClaw processar.

---

## Lista de Comandos Suportados

Seu assistente entende tanto comandos formais (com `/`) quanto linguagem natural.

### Comandos Formais

| Comando | Descrição | Exemplo de Uso |
|---------|-----------|----------------|
| `/start` | Inicia a conversa com o bot | `/start` |
| `/emails` | Lista emails não lidos | `/emails` |
| `/resumo` | Gera resumo do dia (emails + agenda) | `/resumo` |
| `/agenda` | Mostra compromissos de hoje | `/agenda` |
| `/ajuda` | Exibe lista de comandos | `/ajuda` |
| `/briefing` | Executa rotina matinal sob demanda | `/briefing` |
| `/followup` | Verifica emails pendentes de resposta | `/followup` |

---

### Comandos em Linguagem Natural

Você também pode conversar naturalmente com seu assistente:

#### Para Emails

| O que você quer | Como pedir |
|-----------------|------------|
| Ver emails não lidos | "Mostre meus emails" |
| | "Quais emails eu tenho?" |
| | "Tem algum email novo?" |
| Resumir um email | "Resuma o email do João" |
| | "O que diz o email da Maria?" |
| Responder email | "Responda o email do cliente" |
| | "Prepare uma resposta para o fornecedor" |
| Buscar email específico | "Procure emails sobre o projeto X" |
| | "Encontre emails do mês passado" |

#### Para Agenda

| O que você quer | Como pedir |
|-----------------|------------|
| Ver agenda do dia | "O que tenho hoje?" |
| | "Quais são meus compromissos?" |
| | "Como está minha agenda?" |
| Ver agenda de amanhã | "O que tenho amanhã?" |
| | "Agenda de amanhã" |
| Agendar reunião | "Agende reunião com Maria às 14h" |
| | "Marque uma call para sexta às 10h" |
| Verificar disponibilidade | "Estou livre às 15h?" |
| | "Tenho algum compromisso às 11h?" |

#### Para Tarefas e Ações

| O que você quer | Como pedir |
|-----------------|------------|
| Extrair tarefas de email | "Quais tarefas tem no email do chefe?" |
| | "O que preciso fazer baseado nesse email?" |
| Ver pendências | "O que está pendente?" |
| | "Quais emails preciso responder?" |
| Priorizar ações | "O que é mais urgente hoje?" |
| | "Por onde devo começar?" |

#### Para Rotinas

| O que você quer | Como pedir |
|-----------------|------------|
| Briefing do dia | "Me dê o briefing de hoje" |
| | "Como está meu dia?" |
| Resumo de fim de dia | "Faça um resumo do dia" |
| | "O que fiz hoje?" |
| Follow-up | "Quais emails não foram respondidos?" |
| | "Preciso fazer follow-up em algo?" |

---

## Exemplos de Conversas Completas

### Exemplo 1: Verificando Emails pela Manhã

```
👤 Você: Bom dia! O que tenho de novo?

🤖 Assistente:
☀️ Bom dia! Aqui está seu resumo:

📧 **5 emails não lidos:**

1. 📌 **Cliente ABC** - Aprovação de proposta
   ⚡ Aguardando sua resposta

2. 📌 **Maria Santos** - Alinhamento de projeto
   🗓️ Menciona reunião amanhã

3. 📌 **RH** - Aviso de férias
   📋 Informativo

4. 📌 **Newsletter Tech** - Novidades da semana
   📋 Pode ler depois

5. 📌 **Fornecedor XYZ** - Cotação solicitada
   ⚡ Prazo: hoje

📅 **Agenda de hoje:**
🕘 09:00 - Daily (30 min)
🕐 14:00 - Reunião com cliente (1h)

💡 Sugestão: Responda primeiro o email do Fornecedor XYZ (prazo hoje).

Quer que eu detalhe algum email?
```

---

### Exemplo 2: Respondendo um Email

```
👤 Você: Responda o email do Cliente ABC

🤖 Assistente:
📧 **Email do Cliente ABC**

**Assunto:** Aprovação de proposta comercial
**Resumo:** Cliente pede confirmação da proposta enviada na semana passada e pergunta sobre prazo de início.

Preparei 3 opções de resposta:

**1️⃣ Formal:**
"Prezado Cliente ABC, confirmamos o recebimento e aprovação da proposta. O início está previsto para a próxima segunda-feira. Permanecemos à disposição."

**2️⃣ Neutro:**
"Olá! Proposta aprovada. Podemos começar na segunda-feira. Qualquer dúvida, estou à disposição."

**3️⃣ Direto:**
"Aprovado! Início na segunda. Confirma?"

Qual opção você prefere? (Digite 1, 2 ou 3)
```

```
👤 Você: 2

🤖 Assistente:
✅ Rascunho criado com a opção 2.

📝 **Prévia:**
Para: cliente@abc.com
Assunto: Re: Aprovação de proposta comercial

"Olá! Proposta aprovada. Podemos começar na segunda-feira. Qualquer dúvida, estou à disposição."

Deseja:
• ✉️ Enviar agora
• ✏️ Editar antes de enviar
• 🗑️ Descartar

O que prefere?
```

---

### Exemplo 3: Agendando uma Reunião

```
👤 Você: Agende reunião com Maria amanhã às 14h

🤖 Assistente:
📅 Verificando sua agenda para amanhã às 14h...

✅ Horário disponível!

Vou criar o seguinte evento:

📌 **Reunião com Maria**
📅 Amanhã, 15/01/2024
🕐 14:00 - 15:00 (1 hora)
👥 Participante: Maria

Deseja:
• Adicionar descrição?
• Alterar duração?
• Incluir link de videoconferência?

Ou posso criar assim mesmo?
```

```
👤 Você: Adicione link do Google Meet

🤖 Assistente:
✅ Evento criado com sucesso!

📌 **Reunião com Maria**
📅 Amanhã, 15/01/2024
🕐 14:00 - 15:00
🔗 meet.google.com/abc-defg-hij

Convite enviado para Maria.

Lembrete: Você receberá notificação 15 minutos antes.
```

---

### Exemplo 4: Extraindo Tarefas de Email

```
👤 Você: Quais tarefas tem no email do chefe?

🤖 Assistente:
📧 Analisando email de **Carlos Silva (Chefe)**...

**Assunto:** Preparação para reunião de diretoria

📋 **Tarefas identificadas:**

1. ✅ **Preparar relatório mensal**
   📅 Prazo: Sexta-feira
   ⚡ Prioridade: Alta

2. ✅ **Revisar números do Q4**
   📅 Prazo: Quinta-feira
   ⚡ Prioridade: Alta

3. ✅ **Confirmar presença na reunião**
   📅 Prazo: Hoje
   ⚡ Prioridade: Urgente

4. ✅ **Enviar apresentação para revisão**
   📅 Prazo: Sexta-feira
   ⚡ Prioridade: Média

💡 **Sugestão de ordem:**
1. Confirmar presença (urgente)
2. Revisar números do Q4
3. Preparar relatório
4. Enviar apresentação

Quer que eu adicione essas tarefas à sua agenda?
```

---

## Confirmação de Operações Destrutivas

Seu assistente sempre pedirá confirmação antes de executar ações que modificam dados:

### Ações que Requerem Confirmação

| Ação | Por que confirmar |
|------|-------------------|
| Enviar email | Não pode ser desfeito |
| Criar evento | Pode enviar convites |
| Deletar email | Perda de dados |
| Modificar evento | Afeta participantes |
| Marcar como lido | Pode perder de vista |

### Exemplo de Confirmação

```
👤 Você: Envie o email para o cliente

🤖 Assistente:
⚠️ **Confirmação necessária**

Você está prestes a enviar:

📧 **Para:** cliente@empresa.com
📋 **Assunto:** Re: Proposta comercial
📝 **Conteúdo:** "Olá! Proposta aprovada..."

Esta ação não pode ser desfeita.

✅ Confirmar envio?
❌ Cancelar?
```

---

## Criando Comandos Personalizados

Você pode ensinar seu assistente a reconhecer comandos específicos para suas necessidades.

### Passo 1: Acessar Configurações do Agente

1. No OpenClaw, vá em **"Agents"**
2. Selecione **"Assistente Inbox Zero"**
3. Acesse a aba **"Commands"** ou **"Custom Instructions"**

---

### Passo 2: Adicionar Comando Personalizado

Exemplo de comando personalizado:

```yaml
custom_commands:
  - trigger: "relatório semanal"
    action: "generate_weekly_report"
    description: "Gera relatório com resumo de emails e reuniões da semana"
    
  - trigger: "modo foco"
    action: "enable_focus_mode"
    description: "Silencia notificações por 2 horas"
    
  - trigger: "prioridades"
    action: "list_priorities"
    description: "Lista as 5 tarefas mais urgentes"
```

---

### Passo 3: Testar Comando Personalizado

No Telegram, digite:
```
relatório semanal
```

O assistente executará a ação configurada.

---

## Tratamento de Comandos Ambíguos

Quando seu assistente não entende claramente o que você quer, ele pedirá clarificação:

### Exemplo de Clarificação

```
👤 Você: Mande para o João

🤖 Assistente:
🤔 Preciso de mais informações:

Encontrei 2 "João" nos seus contatos:
1. João Silva (joao.silva@empresa.com)
2. João Santos (joao.santos@cliente.com)

Para qual João você quer enviar?

Também preciso saber:
• O que você quer enviar? (email, convite, mensagem)
• Qual o assunto/conteúdo?
```

---

## Verificação: Chat Está Funcionando?

Use este checklist para confirmar que tudo está configurado:

### ✅ Checklist de Validação

- [ ] Criei bot no Telegram via BotFather
- [ ] Copiei e guardei o token do bot
- [ ] Configurei integração Telegram no OpenClaw
- [ ] Webhook foi configurado com sucesso
- [ ] Vinculei o bot ao meu agente
- [ ] Testei comando `/start` e recebi resposta
- [ ] Testei comando `/emails` 
- [ ] Testei comando `/agenda`
- [ ] Testei comando em linguagem natural
- [ ] Confirmação de ações destrutivas está funcionando

---

## Troubleshooting: Problemas Comuns

### 🤖 Problemas com o Bot

#### "Bot não responde às mensagens"

**Sintomas:**
- Mensagem enviada mas sem resposta
- Apenas um ✓ (enviado) mas não dois ✓✓ (entregue)

**Soluções:**

1. **Verificar se o bot está ativo:**
   - No BotFather, envie `/mybots`
   - Selecione seu bot e verifique o status

2. **Verificar token no OpenClaw:**
   - Acesse Integrations → Telegram
   - Confirme que o token está correto
   - Reconecte se necessário

3. **Verificar webhook:**
   - No OpenClaw, verifique se o webhook está "Active"
   - Se estiver "Error", clique para ver detalhes

4. **Testar webhook manualmente:**
   - No BotFather, envie `/setwebhook`
   - Verifique se a URL está correta

---

#### "Erro: Webhook not set"

**Sintomas:**
- Mensagem de erro no OpenClaw
- Bot criado mas não conectado

**Soluções:**

1. **Reconectar integração:**
   - Desconecte o Telegram no OpenClaw
   - Conecte novamente com o token

2. **Verificar URL do webhook:**
   - A URL deve ser HTTPS (não HTTP)
   - Deve estar acessível publicamente

3. **Verificar se o token é válido:**
   - No BotFather, use `/token` para gerar novo token
   - Atualize no OpenClaw

---

#### "Bot responde com erro ou mensagem genérica"

**Sintomas:**
- Respostas como "Desculpe, não entendi"
- Erros de processamento

**Soluções:**

1. **Verificar integração com Gemini:**
   - O Gemini precisa estar configurado e funcionando
   - Teste o Gemini diretamente no OpenClaw

2. **Verificar integrações Gmail/Calendar:**
   - Se pedir emails e der erro, verifique integração Gmail
   - Se pedir agenda e der erro, verifique integração Calendar

3. **Verificar logs no OpenClaw:**
   - Acesse "Logs" no menu lateral
   - Procure erros relacionados ao Telegram

---

### 🔑 Problemas com Token

#### "Token inválido" ou "Unauthorized"

**Sintomas:**
- Erro ao salvar configuração
- Mensagem "401 Unauthorized"

**Soluções:**

1. **Verificar se copiou o token completo:**
   - O token tem formato: `123456789:ABCdefGHI...`
   - Deve incluir os números E a parte após os dois pontos

2. **Gerar novo token:**
   - No BotFather, envie `/mybots`
   - Selecione seu bot → "API Token" → "Revoke current token"
   - Copie o novo token e atualize no OpenClaw

3. **Verificar se não há espaços:**
   - Cole o token em um editor de texto
   - Remova espaços antes e depois
   - Copie novamente

---

### 🌐 Problemas de Conectividade

#### "Webhook timeout" ou "Connection refused"

**Sintomas:**
- Mensagens demoram muito para ter resposta
- Erro de timeout nos logs

**Soluções:**

1. **Verificar status do OpenClaw:**
   - Acesse https://status.openclaw.io (se disponível)
   - Pode haver manutenção programada

2. **Aguardar e tentar novamente:**
   - Problemas de rede são geralmente temporários
   - Tente novamente em alguns minutos

3. **Verificar sua conexão:**
   - Teste outros sites/apps
   - Reinicie o roteador se necessário

---

### 📞 Ainda com Problemas?

Se nenhuma das soluções acima resolveu seu problema:

1. **Documente o erro:**
   - Screenshot da mensagem de erro
   - Token usado (apenas os primeiros caracteres)
   - Passos que levaram ao erro

2. **Recursos de ajuda:**
   - Documentação Telegram Bots: https://core.telegram.org/bots
   - Documentação OpenClaw: https://docs.openclaw.io
   - BotFather: @BotFather no Telegram

3. **Durante o workshop:**
   - Levante a mão para o instrutor
   - Use o chat de suporte da sessão

---

## Boas Práticas de Uso

### Dicas para Melhor Experiência

1. **Seja específico:** "Mostre emails do João de ontem" é melhor que "emails"

2. **Use contexto:** "Responda esse email" funciona se você acabou de ver um email

3. **Confirme ações importantes:** Sempre revise antes de enviar emails

4. **Aproveite as sugestões:** O assistente oferece opções - use-as!

5. **Feedback ajuda:** Se uma resposta não foi boa, diga "não era isso" e reformule

### Comandos Rápidos do Dia a Dia

| Situação | Comando Rápido |
|----------|----------------|
| Início do dia | `/briefing` |
| Verificar emails | `/emails` |
| Ver agenda | `/agenda` |
| Fim do dia | `/resumo` |
| Pendências | `/followup` |

---

## Próximos Passos

Parabéns! Você completou a configuração da interface de chat. Agora você pode:

1. **Usar o assistente diariamente** via Telegram
2. **Receber notificações** das rotinas automatizadas
3. **Processar emails** de qualquer lugar
4. **Gerenciar agenda** pelo celular

No **Módulo Final (Projeto Integrado)**, vamos:
- Revisar todas as funcionalidades
- Testar o sistema completo
- Personalizar para suas necessidades específicas

---

## Resumo do Módulo

| Item | Status |
|------|--------|
| Bot do Telegram criado | ✅ |
| Token obtido e guardado | ✅ |
| Webhook configurado no OpenClaw | ✅ |
| Bot vinculado ao agente | ✅ |
| Comandos formais testados | ✅ |
| Linguagem natural testada | ✅ |
| Confirmação de ações funcionando | ✅ |

**Parabéns!** Você completou o Módulo 10 e agora tem um assistente acessível via Telegram!

---

## Referências Rápidas

- **BotFather:** @BotFather no Telegram
- **Documentação Telegram Bots:** https://core.telegram.org/bots
- **OpenClaw:** https://openclaw.io
- **Documentação OpenClaw:** https://docs.openclaw.io

---

*Validates: Requirements 13.1, 13.2, 13.3, 13.4, 13.5, 13.6*
