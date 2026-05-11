# Comandos Suportados - Referência Rápida

Este documento serve como referência completa de todos os comandos suportados pelo seu Assistente Inbox Zero. Você pode interagir usando **comandos formais** (com `/`) ou **linguagem natural**.

---

## Índice

1. [Comandos Formais](#comandos-formais)
2. [Comandos em Linguagem Natural](#comandos-em-linguagem-natural)
3. [Exemplos Práticos](#exemplos-práticos)
4. [Dicas de Uso](#dicas-de-uso)

---

## Comandos Formais

Os comandos formais começam com `/` e são processados imediatamente pelo assistente.

### `/start` - Iniciar Interação

| Informação | Detalhe |
|------------|---------|
| **Função** | Inicia a conversa com o assistente |
| **Quando usar** | Primeira interação ou para reiniciar o contexto |
| **Resposta esperada** | Mensagem de boas-vindas com instruções básicas |

**Exemplo de uso:**
```
/start
```

**Resposta típica:**
```
👋 Olá! Sou seu Assistente Inbox Zero.

Posso ajudar você a:
📧 Gerenciar seus emails
📅 Organizar sua agenda
✅ Identificar tarefas pendentes

Digite /ajuda para ver todos os comandos disponíveis.
```

---

### `/emails` - Listar Emails Não Lidos

| Informação | Detalhe |
|------------|---------|
| **Função** | Lista emails não lidos com resumo |
| **Quando usar** | Para verificar novos emails rapidamente |
| **Resposta esperada** | Lista consolidada de emails com resumos |

**Exemplo de uso:**
```
/emails
```

**Resposta típica:**
```
📧 Você tem 3 emails não lidos:

1. 📌 **João Silva** - Proposta de parceria
   📝 Propõe reunião para discutir colaboração no projeto X
   ⚡ Ação: Responder com disponibilidade

2. 📌 **Maria Santos** - Relatório mensal
   📝 Envia relatório de vendas de dezembro
   📋 Informativo - sem ação necessária

3. 📌 **Suporte TI** - Manutenção programada
   📝 Aviso de manutenção no sistema amanhã às 22h
   📋 Informativo

Quer que eu detalhe algum email?
```

---

### `/resumo` - Resumo do Dia

| Informação | Detalhe |
|------------|---------|
| **Função** | Gera resumo consolidado de emails e agenda |
| **Quando usar** | Para ter visão geral do dia |
| **Resposta esperada** | Briefing completo com emails e compromissos |

**Exemplo de uso:**
```
/resumo
```

**Resposta típica:**
```
☀️ **Resumo do seu dia - 15/01/2024**

📧 **Emails:**
• 5 não lidos (2 urgentes)
• 3 aguardando resposta há mais de 2 dias

📅 **Agenda:**
• 09:00 - Daily standup (30 min)
• 11:00 - Reunião com cliente ABC (1h)
• 15:00 - Review de projeto (45 min)

⏰ **Horários livres:**
• 10:00 - 11:00
• 12:00 - 15:00
• 16:00 em diante

💡 **Sugestão:** Aproveite o horário das 10h para responder os emails urgentes.
```

---

### `/agenda` - Ver Agenda de Hoje

| Informação | Detalhe |
|------------|---------|
| **Função** | Mostra compromissos do dia atual |
| **Quando usar** | Para verificar sua agenda rapidamente |
| **Resposta esperada** | Lista de eventos com horários |

**Exemplo de uso:**
```
/agenda
```

**Resposta típica:**
```
📅 **Sua agenda para hoje (15/01/2024):**

🕘 09:00 - 09:30 | Daily standup
   📍 Google Meet

🕚 11:00 - 12:00 | Reunião com cliente ABC
   📍 Sala de reuniões 3
   👥 João, Maria, Carlos

🕒 15:00 - 15:45 | Review de projeto
   📍 Online - Zoom

✅ Total: 3 compromissos
⏰ Próximo: Daily standup em 45 minutos
```

---

### `/ajuda` - Lista de Comandos

| Informação | Detalhe |
|------------|---------|
| **Função** | Exibe todos os comandos disponíveis |
| **Quando usar** | Quando precisar de orientação |
| **Resposta esperada** | Lista completa de comandos com descrições |

**Exemplo de uso:**
```
/ajuda
```

**Resposta típica:**
```
📚 **Comandos Disponíveis:**

**Básicos:**
/start - Iniciar conversa
/ajuda - Esta lista de comandos

**Emails:**
/emails - Ver emails não lidos
/briefing - Briefing matinal completo

**Agenda:**
/agenda - Compromissos de hoje
/resumo - Resumo do dia (emails + agenda)

**Rotinas:**
/followup - Emails pendentes de resposta

💡 Você também pode usar linguagem natural!
Exemplo: "Mostre meus emails" ou "O que tenho hoje?"
```

---

### Comandos Adicionais

| Comando | Descrição | Exemplo |
|---------|-----------|---------|
| `/briefing` | Executa rotina matinal sob demanda | `/briefing` |
| `/followup` | Lista emails pendentes de resposta | `/followup` |

---

## Comandos em Linguagem Natural

Além dos comandos formais, você pode conversar naturalmente com seu assistente. Abaixo estão exemplos organizados por categoria.

### 📧 Comandos para Emails

#### Ver Emails

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Ver emails não lidos | "Mostre meus emails" |
| | "Quais emails eu tenho?" |
| | "Tem algum email novo?" |
| | "Emails não lidos" |
| | "Novos emails" |

#### Resumir Emails

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Resumir um email específico | "Resuma o email do João" |
| | "O que diz o email da Maria?" |
| | "Me conta sobre o email do cliente" |
| | "Qual o assunto do email do chefe?" |

#### Responder Emails

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Preparar resposta | "Responda o email do cliente" |
| | "Prepare uma resposta para o fornecedor" |
| | "Quero responder o email do João" |
| | "Me ajude a responder esse email" |

#### Buscar Emails

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Buscar por assunto/pessoa | "Procure emails sobre o projeto X" |
| | "Encontre emails do mês passado" |
| | "Busque emails da Maria" |
| | "Emails sobre orçamento" |

---

### 📅 Comandos para Agenda

#### Ver Agenda

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Agenda de hoje | "O que tenho hoje?" |
| | "Quais são meus compromissos?" |
| | "Como está minha agenda?" |
| | "Meus eventos de hoje" |

#### Agenda de Outros Dias

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Agenda de amanhã | "O que tenho amanhã?" |
| | "Agenda de amanhã" |
| | "Compromissos de amanhã" |
| Agenda da semana | "Como está minha semana?" |
| | "Agenda da semana" |

#### Agendar Reuniões

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Criar evento | "Agende reunião com Maria às 14h" |
| | "Marque uma call para sexta às 10h" |
| | "Crie um evento amanhã às 9h" |
| | "Adicione reunião com cliente às 15h" |

#### Verificar Disponibilidade

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Checar horário livre | "Estou livre às 15h?" |
| | "Tenho algum compromisso às 11h?" |
| | "Posso marcar reunião às 14h?" |
| | "Qual meu próximo horário livre?" |

---

### ✅ Comandos para Tarefas e Ações

#### Extrair Tarefas

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Tarefas de um email | "Quais tarefas tem no email do chefe?" |
| | "O que preciso fazer baseado nesse email?" |
| | "Extraia as ações do último email" |
| | "Liste as tarefas mencionadas" |

#### Ver Pendências

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Emails pendentes | "O que está pendente?" |
| | "Quais emails preciso responder?" |
| | "Emails sem resposta" |
| | "Pendências de email" |

#### Priorização

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Identificar urgências | "O que é mais urgente hoje?" |
| | "Por onde devo começar?" |
| | "Quais são minhas prioridades?" |
| | "O que é mais importante agora?" |

---

### 🔄 Comandos para Rotinas

#### Briefing e Resumos

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Briefing matinal | "Me dê o briefing de hoje" |
| | "Como está meu dia?" |
| | "Resumo da manhã" |
| | "Briefing" |

#### Resumo de Fim de Dia

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Resumo do dia | "Faça um resumo do dia" |
| | "O que fiz hoje?" |
| | "Resumo de produtividade" |
| | "Como foi meu dia?" |

#### Follow-up

| O que você quer | Formas de pedir |
|-----------------|-----------------|
| Verificar pendências | "Quais emails não foram respondidos?" |
| | "Preciso fazer follow-up em algo?" |
| | "Emails aguardando resposta" |
| | "Follow-ups pendentes" |

---

## Exemplos Práticos

### Exemplo 1: Início do Dia de Trabalho

```
👤 Você: Bom dia! Como está meu dia?

🤖 Assistente:
☀️ Bom dia! Aqui está seu briefing:

📧 **Emails (7 não lidos):**
• 2 urgentes (cliente e chefe)
• 3 informativos
• 2 newsletters

📅 **Agenda:**
🕘 09:00 - Daily (30 min)
🕚 11:00 - 1:1 com gestor (1h)
🕒 14:00 - Apresentação para cliente (2h)

⚡ **Ações sugeridas:**
1. Responder email urgente do cliente antes da daily
2. Preparar pontos para 1:1
3. Revisar apresentação antes das 14h

Quer que eu detalhe algum email urgente?
```

---

### Exemplo 2: Verificando Emails Específicos

```
👤 Você: O que diz o email do cliente?

🤖 Assistente:
📧 **Email do Cliente ABC**

**De:** joao@clienteabc.com
**Assunto:** Aprovação de proposta - URGENTE
**Recebido:** Hoje às 07:45

📝 **Resumo:**
O cliente João solicita confirmação da proposta comercial enviada na semana passada. Ele menciona que precisa da resposta até hoje às 12h para incluir no orçamento do trimestre.

⚡ **Ação necessária:** Responder com confirmação ou ajustes até 12h

Quer que eu prepare uma resposta?
```

---

### Exemplo 3: Agendando uma Reunião

```
👤 Você: Agende reunião com a equipe de vendas amanhã às 10h

🤖 Assistente:
📅 Verificando sua agenda para amanhã às 10h...

✅ Horário disponível!

Vou criar o seguinte evento:

📌 **Reunião com equipe de vendas**
📅 Amanhã, 16/01/2024
🕙 10:00 - 11:00 (1 hora)

Preciso de mais informações:
• Adicionar participantes específicos?
• Incluir link de videoconferência?
• Adicionar descrição ou pauta?

Ou posso criar assim mesmo?
```

```
👤 Você: Adicione link do Meet e inclua João e Maria

🤖 Assistente:
✅ Evento criado com sucesso!

📌 **Reunião com equipe de vendas**
📅 Amanhã, 16/01/2024
🕙 10:00 - 11:00
👥 João, Maria
🔗 meet.google.com/xyz-abc-123

Convites enviados para os participantes.
```

---

### Exemplo 4: Extraindo Tarefas de Email

```
👤 Você: Quais tarefas tem no email do chefe?

🤖 Assistente:
📧 Analisando email de **Carlos (Chefe)**...

**Assunto:** Preparação para reunião de diretoria

📋 **Tarefas identificadas:**

1. ✅ **Preparar relatório mensal de vendas**
   📅 Prazo: Sexta-feira, 19/01
   ⚡ Prioridade: Alta

2. ✅ **Revisar números do Q4**
   📅 Prazo: Quinta-feira, 18/01
   ⚡ Prioridade: Alta

3. ✅ **Confirmar presença na reunião de diretoria**
   📅 Prazo: Hoje
   ⚡ Prioridade: Urgente

4. ✅ **Enviar apresentação para revisão**
   📅 Prazo: Sexta-feira, 19/01
   ⚡ Prioridade: Média

💡 **Ordem sugerida:**
1. Confirmar presença (urgente - hoje)
2. Revisar números do Q4 (quinta)
3. Preparar relatório (sexta)
4. Enviar apresentação (sexta)

Quer que eu adicione essas tarefas à sua agenda?
```

---

## Dicas de Uso

### ✨ Melhores Práticas

| Dica | Exemplo |
|------|---------|
| **Seja específico** | "Mostre emails do João de ontem" em vez de "emails" |
| **Use contexto** | "Responda esse email" funciona se você acabou de ver um email |
| **Confirme ações importantes** | Sempre revise antes de enviar emails |
| **Aproveite sugestões** | O assistente oferece opções - use-as! |
| **Dê feedback** | Se uma resposta não foi boa, diga "não era isso" |

### 🚀 Atalhos do Dia a Dia

| Situação | Comando Rápido |
|----------|----------------|
| Início do dia | `/briefing` ou "Como está meu dia?" |
| Verificar emails | `/emails` ou "Novos emails" |
| Ver agenda | `/agenda` ou "O que tenho hoje?" |
| Fim do dia | `/resumo` ou "Resumo do dia" |
| Pendências | `/followup` ou "O que está pendente?" |

### ⚠️ Comandos que Pedem Confirmação

O assistente sempre pedirá confirmação antes de:

| Ação | Por quê |
|------|---------|
| ✉️ Enviar email | Não pode ser desfeito |
| 📅 Criar evento | Pode enviar convites |
| 🗑️ Deletar email | Perda de dados |
| ✏️ Modificar evento | Afeta participantes |

### 🔄 Quando o Assistente Não Entende

Se o assistente não entender seu comando, ele pedirá clarificação:

```
👤 Você: Mande para o João

🤖 Assistente:
🤔 Preciso de mais informações:

Encontrei 2 "João" nos seus contatos:
1. João Silva (joao.silva@empresa.com)
2. João Santos (joao.santos@cliente.com)

Para qual João você quer enviar?

Também preciso saber:
• O que você quer enviar? (email, convite)
• Qual o assunto/conteúdo?
```

---

## Referência Rápida - Tabela Completa

| Categoria | Comando Formal | Linguagem Natural |
|-----------|----------------|-------------------|
| **Iniciar** | `/start` | "Olá", "Oi" |
| **Ajuda** | `/ajuda` | "Me ajude", "O que você faz?" |
| **Emails** | `/emails` | "Mostre meus emails", "Emails novos" |
| **Resumo** | `/resumo` | "Resumo do dia", "Como está meu dia?" |
| **Agenda** | `/agenda` | "Meus compromissos", "O que tenho hoje?" |
| **Briefing** | `/briefing` | "Briefing", "Resumo da manhã" |
| **Follow-up** | `/followup` | "Pendências", "Emails sem resposta" |

---

*Validates: Requirements 13.1, 13.2*
