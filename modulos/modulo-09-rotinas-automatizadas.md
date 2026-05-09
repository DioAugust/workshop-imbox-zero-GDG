# Módulo 9: Rotinas Automatizadas

## Visão Geral

| Informação | Detalhe |
|------------|---------|
| **Duração estimada** | 30-45 minutos |
| **Objetivo** | Configurar rotinas que executam automaticamente sem intervenção |
| **Resultado esperado** | Rotinas matinais, de resumo diário e follow-up funcionando |
| **Pré-requisitos** | Módulos 1 a 8 concluídos, Gmail e Calendar integrados |

---

## O que são Rotinas Automatizadas?

Até agora, você interagiu com o assistente de forma **reativa**: você envia um comando e ele responde. Agora vamos dar um passo além e configurar **rotinas automatizadas** que executam **sem sua intervenção**.

Uma rotina automatizada é uma sequência de ações que o assistente executa automaticamente quando um **trigger** (gatilho) é acionado. Isso significa que você pode:

- ✅ **Receber briefing matinal** automaticamente às 8h
- ✅ **Obter resumo da agenda** no início de cada dia
- ✅ **Ser lembrado de follow-ups** de emails não respondidos
- ✅ **Automatizar tarefas repetitivas** que você faz diariamente
- ✅ **Manter-se organizado** sem precisar lembrar de verificar emails

**Analogia:** É como ter um assistente que já sabe sua rotina e executa tarefas antes mesmo de você pedir. Ele chega antes de você, prepara o café, organiza os documentos do dia e deixa tudo pronto para quando você começar a trabalhar.

---

## Conceitos Fundamentais

Antes de configurar suas rotinas, é importante entender os conceitos básicos:

### Triggers (Gatilhos)

Um **trigger** é o evento que dispara a execução de uma rotina. No OpenClaw, existem três tipos principais:

| Tipo de Trigger | Descrição | Exemplo |
|-----------------|-----------|---------|
| **Schedule** | Executa em horário programado | "Todos os dias às 8h" |
| **Event** | Executa quando algo acontece | "Quando um email chegar" |
| **Manual** | Executa quando você solicita | "Quando eu digitar /briefing" |

### Actions (Ações)

Uma **action** é uma tarefa que o assistente executa como parte da rotina:

| Ação | Descrição | Uso Comum |
|------|-----------|-----------|
| `fetch_emails` | Busca emails não lidos | Rotina matinal |
| `generate_summary` | Gera resumo de conteúdo | Briefing diário |
| `check_calendar` | Consulta eventos da agenda | Resumo do dia |
| `send_message` | Envia mensagem via Telegram | Notificações |
| `check_pending_emails` | Verifica emails sem resposta | Follow-up |

### Fluxo de uma Rotina Automatizada

```
┌─────────────────────────────────────────────────────────────────┐
│              FLUXO DE ROTINA AUTOMATIZADA                       │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │   Trigger   │
    │  (Gatilho)  │
    └──────┬──────┘
           │
           │ 1. Horário programado chegou
           ▼
    ┌─────────────┐
    │  OpenClaw   │
    │   inicia    │
    │   rotina    │
    └──────┬──────┘
           │
           │ 2. Executa ações em sequência
           ▼
    ┌─────────────┐
    │   Ação 1    │──► fetch_emails
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │   Ação 2    │──► generate_summary
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │   Ação 3    │──► send_message
    └──────┬──────┘
           │
           │ 3. Notifica resultado
           ▼
    ┌─────────────┐
    │    Você     │
    │  (Telegram) │
    └─────────────┘
```

---

## Cron Expressions: Agendando Rotinas

Para agendar rotinas em horários específicos, o OpenClaw utiliza **cron expressions** - um formato padrão para definir agendamentos.

### Estrutura de uma Cron Expression

Uma cron expression tem 5 campos separados por espaços:

```
┌───────────── minuto (0 - 59)
│ ┌───────────── hora (0 - 23)
│ │ ┌───────────── dia do mês (1 - 31)
│ │ │ ┌───────────── mês (1 - 12)
│ │ │ │ ┌───────────── dia da semana (0 - 6) (Domingo = 0)
│ │ │ │ │
│ │ │ │ │
* * * * *
```

### Tabela de Referência Rápida

| Campo | Valores Permitidos | Caracteres Especiais |
|-------|-------------------|---------------------|
| Minuto | 0-59 | * , - / |
| Hora | 0-23 | * , - / |
| Dia do mês | 1-31 | * , - / |
| Mês | 1-12 | * , - / |
| Dia da semana | 0-6 (Dom=0) | * , - / |

### Caracteres Especiais

| Caractere | Significado | Exemplo |
|-----------|-------------|---------|
| `*` | Qualquer valor | `* * * * *` = todo minuto |
| `,` | Lista de valores | `1,15` = dia 1 e 15 |
| `-` | Intervalo | `1-5` = segunda a sexta |
| `/` | Incremento | `*/15` = a cada 15 |

### Exemplos Práticos de Cron Expressions

| Cron Expression | Descrição | Uso Recomendado |
|-----------------|-----------|-----------------|
| `0 8 * * 1-5` | 08:00, segunda a sexta | ☀️ Rotina matinal |
| `0 17 * * 1-5` | 17:00, segunda a sexta | 🌅 Rotina de fim de dia |
| `30 12 * * *` | 12:30, todos os dias | 🍽️ Lembrete de almoço |
| `0 9 * * 1` | 09:00, toda segunda | 📅 Planejamento semanal |
| `0 18 * * 5` | 18:00, toda sexta | 📊 Resumo da semana |
| `*/30 9-18 * * 1-5` | A cada 30 min, 9h-18h, seg-sex | 🔔 Verificação frequente |
| `0 8,14 * * *` | 08:00 e 14:00, todos os dias | 📧 Verificação de emails |
| `0 0 1 * *` | Meia-noite, dia 1 de cada mês | 📆 Rotina mensal |

### Diagrama Visual de Cron

```
Exemplo: "0 8 * * 1-5" (08:00, segunda a sexta)

    ┌─── Minuto: 0 (exatamente no minuto 0)
    │
    │ ┌─── Hora: 8 (às 8 horas)
    │ │
    │ │ ┌─── Dia do mês: * (qualquer dia)
    │ │ │
    │ │ │ ┌─── Mês: * (qualquer mês)
    │ │ │ │
    │ │ │ │ ┌─── Dia da semana: 1-5 (seg a sex)
    │ │ │ │ │
    0 8 * * 1-5

    Resultado: Executa às 08:00 de segunda a sexta-feira
```

### Ferramenta de Validação

Você pode validar suas cron expressions usando ferramentas online:
- https://crontab.guru/ - Explica cron expressions em linguagem natural
- https://crontab.cronhub.io/ - Visualiza próximas execuções

---

## Configurando Triggers no OpenClaw

### Estrutura de Configuração YAML

No OpenClaw, as rotinas são configuradas em formato YAML. Aqui está a estrutura básica:

```yaml
triggers:
  - name: "Nome da Rotina"
    schedule: "CRON_EXPRESSION"
    timezone: "America/Sao_Paulo"
    enabled: true
    actions:
      - action_1
      - action_2
      - action_3
```

### Campos da Configuração

| Campo | Obrigatório | Descrição |
|-------|-------------|-----------|
| `name` | ✅ Sim | Nome identificador da rotina |
| `schedule` | ✅ Sim | Cron expression do agendamento |
| `timezone` | ✅ Sim | Fuso horário (ex: America/Sao_Paulo) |
| `enabled` | ❌ Não | Se a rotina está ativa (padrão: true) |
| `actions` | ✅ Sim | Lista de ações a executar |

### Exemplo Completo de Configuração

```yaml
triggers:
  # Rotina Matinal - Briefing do dia
  - name: "Rotina Matinal"
    schedule: "0 8 * * 1-5"  # 08:00, seg-sex
    timezone: "America/Sao_Paulo"
    enabled: true
    actions:
      - fetch_unread_emails
      - generate_summary
      - fetch_today_events
      - send_briefing
      
  # Rotina de Follow-up - Emails pendentes
  - name: "Rotina Follow-up"
    schedule: "0 17 * * 1-5"  # 17:00, seg-sex
    timezone: "America/Sao_Paulo"
    enabled: true
    actions:
      - check_pending_emails
      - generate_followup_list
      - send_reminder
      
  # Alerta de Reunião - 15 min antes
  - name: "Alerta de Reunião"
    event: "calendar.event.upcoming"
    condition: "event.start - now <= 15min"
    enabled: true
    actions:
      - send_meeting_reminder
```

---

## Passo a Passo: Configurando sua Primeira Rotina

### Passo 1: Acessar Configurações de Automação

1. Faça login no OpenClaw: https://openclaw.io
2. No menu lateral, clique em **"Agents"**
3. Selecione seu agente **"Assistente Inbox Zero"**
4. Acesse a aba **"Automations"** ou **"Triggers"**

---

### Passo 2: Criar Nova Rotina

1. Clique em **"+ New Automation"** ou **"+ Add Trigger"**
2. Preencha os campos básicos:

| Campo | Valor Sugerido |
|-------|----------------|
| Nome | Rotina Matinal |
| Descrição | Briefing diário com emails e agenda |
| Tipo | Schedule (Agendado) |

---

### Passo 3: Configurar o Agendamento

1. No campo **Schedule**, insira a cron expression:
   ```
   0 8 * * 1-5
   ```

2. Selecione o **Timezone**:
   ```
   America/Sao_Paulo
   ```

3. O sistema mostrará uma prévia:
   ```
   ✅ Próximas execuções:
   - Segunda, 20/01 às 08:00
   - Terça, 21/01 às 08:00
   - Quarta, 22/01 às 08:00
   ```

---

### Passo 4: Definir as Ações

Adicione as ações na ordem de execução:

| Ordem | Ação | Descrição |
|-------|------|-----------|
| 1 | `fetch_unread_emails` | Busca emails não lidos |
| 2 | `generate_summary` | Gera resumo dos emails |
| 3 | `fetch_today_events` | Busca eventos do dia |
| 4 | `send_briefing` | Envia briefing via Telegram |

---

### Passo 5: Salvar e Ativar

1. Clique em **"Save"** para salvar a configuração
2. Verifique se o toggle **"Enabled"** está ativado
3. A rotina aparecerá na lista com status **"Active"**

---

### Passo 6: Testar a Rotina

Para testar sem esperar o horário programado:

1. Na lista de rotinas, localize sua rotina
2. Clique no botão **"Run Now"** ou **"Test"**
3. Aguarde a execução
4. Verifique se recebeu a mensagem no Telegram

**Exemplo de mensagem recebida:**

```
☀️ **Bom dia! Seu briefing de hoje**

📅 Segunda-feira, 20 de Janeiro de 2024

---

📧 **Emails não lidos: 5**

1. 📌 **Cliente ABC** - Aprovação de proposta
   ⚡ Ação: Responder com aprovação

2. 📌 **Maria Santos** - Alinhamento de projeto
   🗓️ Menciona reunião

3. 📌 **Newsletter** - Novidades da semana
   📋 Informativo

[Ver mais 2 emails...]

---

📅 **Agenda de hoje: 3 eventos**

🕘 09:00 - Daily Standup (30 min)
🕙 10:30 - Revisão de Sprint (1h)
🕐 14:00 - 1:1 com Gestor (1h)

⏰ Próximo compromisso em 45 minutos

---

💡 **Sugestões:**
- Responder email do Cliente ABC (urgente)
- Preparar pauta para 1:1

Tenha um ótimo dia! 🚀
```

---

## Tipos de Rotinas Recomendadas

### 1. Rotina Matinal (Briefing do Dia)

**Objetivo:** Começar o dia informado sobre emails e compromissos.

**Configuração:**

```yaml
name: "Rotina Matinal"
schedule: "0 8 * * 1-5"  # 08:00, seg-sex
timezone: "America/Sao_Paulo"
actions:
  - fetch_unread_emails
  - generate_summary
  - fetch_today_events
  - send_briefing
```

**O que você recebe:**
- Resumo dos emails não lidos
- Lista de compromissos do dia
- Sugestões de ações prioritárias

---

### 2. Rotina de Resumo Diário (Fim do Dia)

**Objetivo:** Revisar o que foi feito e preparar o dia seguinte.

**Configuração:**

```yaml
name: "Resumo Diário"
schedule: "0 18 * * 1-5"  # 18:00, seg-sex
timezone: "America/Sao_Paulo"
actions:
  - fetch_today_activity
  - check_pending_tasks
  - fetch_tomorrow_events
  - send_daily_summary
```

**O que você recebe:**
- Resumo de emails processados
- Tarefas pendentes
- Prévia da agenda de amanhã

---

### 3. Rotina de Follow-up

**Objetivo:** Lembrar de emails que precisam de resposta.

**Configuração:**

```yaml
name: "Rotina Follow-up"
schedule: "0 17 * * 1-5"  # 17:00, seg-sex
timezone: "America/Sao_Paulo"
actions:
  - check_pending_emails
  - filter_old_emails:
      days: 3  # Emails sem resposta há mais de 3 dias
  - generate_followup_list
  - send_reminder
```

**O que você recebe:**
- Lista de emails enviados sem resposta
- Sugestões de follow-up
- Opção de enviar lembretes

**Exemplo de mensagem:**

```
📬 **Follow-up de Emails Pendentes**

Você tem 3 emails enviados há mais de 3 dias sem resposta:

1. 📧 **Para: cliente@empresa.com**
   📋 Assunto: Proposta Comercial
   📅 Enviado: 15/01 (5 dias atrás)
   💡 Sugestão: Enviar lembrete gentil

2. 📧 **Para: fornecedor@empresa.com**
   📋 Assunto: Cotação de Serviços
   📅 Enviado: 16/01 (4 dias atrás)
   💡 Sugestão: Ligar para confirmar recebimento

3. 📧 **Para: parceiro@empresa.com**
   📋 Assunto: Reunião de Alinhamento
   📅 Enviado: 17/01 (3 dias atrás)
   💡 Sugestão: Reenviar com nova proposta de data

---

Quer que eu prepare rascunhos de follow-up?
```

---

### 4. Alerta de Reunião

**Objetivo:** Ser lembrado antes de reuniões importantes.

**Configuração:**

```yaml
name: "Alerta de Reunião"
event: "calendar.event.upcoming"
condition: "event.start - now <= 15min"
actions:
  - fetch_event_details
  - send_meeting_reminder
```

**O que você recebe:**
- Lembrete 15 minutos antes
- Detalhes da reunião
- Link de acesso (se houver)

---

## Fluxos Visuais das Rotinas

### Fluxo da Rotina Matinal

```
┌─────────────────────────────────────────────────────────────────┐
│                    ROTINA MATINAL (08:00)                       │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │  Trigger    │
    │   08:00     │
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │   Buscar    │
    │   emails    │
    │  não lidos  │
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │   Gerar     │
    │   resumo    │
    │  dos emails │
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │   Buscar    │
    │   eventos   │
    │   do dia    │
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │  Montar     │
    │  briefing   │
    │  completo   │
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │   Enviar    │
    │    via      │
    │  Telegram   │
    └─────────────┘
```

### Fluxo da Rotina de Follow-up

```
┌─────────────────────────────────────────────────────────────────┐
│                  ROTINA FOLLOW-UP (17:00)                       │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │  Trigger    │
    │   17:00     │
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │   Buscar    │
    │   emails    │
    │  enviados   │
    └──────┬──────┘
           │
           ▼
    ┌─────────────────┐
    │    Filtrar      │
    │  sem resposta   │
    │   > 3 dias      │
    └────────┬────────┘
             │
             ▼
      ┌──────────────┐
      │  Há emails   │
      │  pendentes?  │
      └──────┬───────┘
             │
        ┌────┴────┐
        │         │
       Sim       Não
        │         │
        ▼         ▼
    ┌───────┐  ┌───────┐
    │ Gerar │  │ Nada  │
    │ lista │  │ a     │
    │follow │  │ fazer │
    │  up   │  └───────┘
    └───┬───┘
        │
        ▼
    ┌─────────────┐
    │   Enviar    │
    │  lembrete   │
    │  Telegram   │
    └─────────────┘
```

---

## Personalizando suas Rotinas

### Ajustando Horários

Você pode personalizar os horários de acordo com sua rotina:

| Perfil | Rotina Matinal | Follow-up | Resumo |
|--------|----------------|-----------|--------|
| **Madrugador** | 06:00 | 15:00 | 17:00 |
| **Padrão** | 08:00 | 17:00 | 18:00 |
| **Noturno** | 10:00 | 19:00 | 21:00 |

### Ajustando Frequência

| Necessidade | Cron Expression | Descrição |
|-------------|-----------------|-----------|
| Apenas dias úteis | `0 8 * * 1-5` | Seg a Sex |
| Todos os dias | `0 8 * * *` | Incluindo fim de semana |
| Duas vezes ao dia | `0 8,14 * * 1-5` | 08:00 e 14:00 |
| A cada 2 horas | `0 */2 * * 1-5` | Durante horário comercial |

### Ajustando Conteúdo

Você pode personalizar o que cada rotina inclui:

```yaml
# Rotina minimalista (apenas essencial)
actions:
  - fetch_unread_emails:
      limit: 5
      priority: high
  - send_briefing:
      format: compact

# Rotina completa (todos os detalhes)
actions:
  - fetch_unread_emails:
      limit: 20
  - generate_summary:
      include_action_items: true
  - fetch_today_events:
      include_details: true
  - fetch_pending_tasks
  - send_briefing:
      format: detailed
```

---

## Comandos Manuais para Rotinas

Além da execução automática, você pode acionar rotinas manualmente:

| Comando | Ação |
|---------|------|
| `/briefing` | Executa rotina matinal agora |
| `/followup` | Verifica emails pendentes |
| `/resumo` | Gera resumo do dia |
| `/agenda` | Mostra eventos de hoje |

**Exemplo de uso:**

```
👤 Você: /briefing

🤖 Assistente:
☀️ **Briefing sob demanda**

[Mesmo conteúdo da rotina matinal...]
```

---

## Monitorando suas Rotinas

### Verificando Status

No painel do OpenClaw, você pode ver:

| Informação | Onde Encontrar |
|------------|----------------|
| Última execução | Lista de rotinas |
| Próxima execução | Detalhes da rotina |
| Histórico | Aba "Logs" ou "History" |
| Erros | Aba "Errors" ou notificações |

### Logs de Execução

Cada execução gera um log que você pode consultar:

```
[2024-01-20 08:00:01] Rotina Matinal - Iniciada
[2024-01-20 08:00:02] fetch_unread_emails - 5 emails encontrados
[2024-01-20 08:00:05] generate_summary - Resumo gerado
[2024-01-20 08:00:07] fetch_today_events - 3 eventos encontrados
[2024-01-20 08:00:08] send_briefing - Mensagem enviada
[2024-01-20 08:00:08] Rotina Matinal - Concluída com sucesso
```

---

## Tratamento de Falhas em Rotinas

Quando uma rotina automatizada falha, o sistema **notifica você automaticamente** com informações detalhadas para que você possa diagnosticar e resolver o problema rapidamente. Esta seção explica como funciona o sistema de notificação de erros e como interpretar as mensagens recebidas.

### Como o Sistema Notifica Erros

Quando qualquer rotina falha durante a execução, o assistente envia **imediatamente** uma notificação via Telegram contendo:

1. **Identificação da rotina** que falhou
2. **Tipo de erro** que ocorreu
3. **Detalhes suficientes** para diagnóstico

```
┌─────────────────────────────────────────────────────────────────┐
│              FLUXO DE NOTIFICAÇÃO DE ERRO                       │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │   Rotina    │
    │  em execução│
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │    Erro     │
    │  detectado  │
    └──────┬──────┘
           │
           ▼
    ┌─────────────────────────────────────┐
    │         Sistema captura:            │
    │  • Nome da rotina                   │
    │  • Ação que falhou                  │
    │  • Tipo/código do erro              │
    │  • Mensagem detalhada               │
    │  • Timestamp                        │
    └──────────────┬──────────────────────┘
                   │
                   ▼
    ┌─────────────────────────────────────┐
    │      Notificação formatada          │
    │      enviada via Telegram           │
    └──────────────┬──────────────────────┘
                   │
                   ▼
    ┌─────────────┐
    │    Você     │
    │  (Telegram) │
    └─────────────┘
```

---

### Formato da Mensagem de Erro

Toda notificação de erro segue um formato padronizado para facilitar o diagnóstico:

```
⚠️ **Erro na Rotina: [NOME_DA_ROTINA]**

📅 Data/Hora: [TIMESTAMP]
🔄 Execução: [NÚMERO_DA_TENTATIVA]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❌ **Tipo de Erro:** [CATEGORIA_DO_ERRO]

📋 **Detalhes:**
• Ação que falhou: [NOME_DA_AÇÃO]
• Código do erro: [CÓDIGO]
• Mensagem: [DESCRIÇÃO_DETALHADA]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💡 **Solução Sugerida:**
[PASSOS_PARA_RESOLVER]

🔗 **Ações Rápidas:**
[🔧 Ir para Configurações] [📋 Ver Logs] [🔄 Tentar Novamente]
```

### Campos da Notificação de Erro

| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| **Nome da Rotina** | Identificador da rotina que falhou | "Rotina Matinal" |
| **Data/Hora** | Momento exato da falha | "20/01/2024 08:00:05" |
| **Execução** | Número da tentativa (se retry habilitado) | "Tentativa 2 de 3" |
| **Tipo de Erro** | Categoria geral do problema | "Erro de Autenticação" |
| **Ação que falhou** | Etapa específica onde ocorreu o erro | "fetch_unread_emails" |
| **Código do erro** | Código técnico para referência | "AUTH_EXPIRED" |
| **Mensagem** | Descrição legível do problema | "Token de acesso expirado" |
| **Solução Sugerida** | Passos recomendados para resolver | "Reconecte sua conta Gmail" |

---

### Tipos de Erros e Como Resolver

#### 1. Erros de Autenticação (AUTH)

Ocorrem quando as credenciais de acesso aos serviços estão inválidas ou expiradas.

**Exemplo de notificação:**

```
⚠️ **Erro na Rotina: Rotina Matinal**

📅 Data/Hora: 20/01/2024 08:00:05
🔄 Execução: Tentativa 1 de 3

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❌ **Tipo de Erro:** Erro de Autenticação

📋 **Detalhes:**
• Ação que falhou: fetch_unread_emails
• Código do erro: AUTH_EXPIRED
• Mensagem: O token de acesso ao Gmail expirou e precisa ser renovado

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💡 **Solução Sugerida:**
1. Acesse as configurações do agente no OpenClaw
2. Vá em "Integrações" > "Gmail"
3. Clique em "Reconectar" e autorize novamente
4. Teste a conexão antes de sair

🔗 [🔧 Reconectar Gmail] [📋 Ver Logs]
```

**Códigos comuns de autenticação:**

| Código | Significado | Solução |
|--------|-------------|---------|
| `AUTH_EXPIRED` | Token expirado | Reconectar a integração |
| `AUTH_REVOKED` | Permissão revogada pelo usuário | Autorizar novamente |
| `AUTH_INVALID` | Credenciais inválidas | Verificar API key/configuração |
| `AUTH_SCOPE` | Permissões insuficientes | Reautorizar com escopos corretos |

---

#### 2. Erros de Conectividade (CONN)

Ocorrem quando há problemas de comunicação com serviços externos.

**Exemplo de notificação:**

```
⚠️ **Erro na Rotina: Rotina Follow-up**

📅 Data/Hora: 20/01/2024 17:00:12
🔄 Execução: Tentativa 3 de 3 (última)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❌ **Tipo de Erro:** Erro de Conectividade

📋 **Detalhes:**
• Ação que falhou: check_pending_emails
• Código do erro: CONN_TIMEOUT
• Mensagem: Tempo limite excedido ao conectar com Gmail API (30s)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💡 **Solução Sugerida:**
Este erro geralmente é temporário. O sistema tentou 3 vezes sem sucesso.
Aguarde alguns minutos e execute a rotina manualmente com /followup

🔗 [🔄 Executar Agora] [📋 Ver Status dos Serviços]
```

**Códigos comuns de conectividade:**

| Código | Significado | Solução |
|--------|-------------|---------|
| `CONN_TIMEOUT` | Tempo limite excedido | Aguardar e tentar novamente |
| `CONN_REFUSED` | Conexão recusada | Verificar status do serviço |
| `CONN_DNS` | Falha de resolução DNS | Verificar conectividade |
| `CONN_SSL` | Erro de certificado SSL | Contatar suporte |

---

#### 3. Erros de Rate Limiting (RATE)

Ocorrem quando o limite de requisições da API foi excedido.

**Exemplo de notificação:**

```
⚠️ **Erro na Rotina: Verificação Frequente**

📅 Data/Hora: 20/01/2024 10:30:00
🔄 Execução: Tentativa 1 de 3

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❌ **Tipo de Erro:** Limite de Requisições Excedido

📋 **Detalhes:**
• Ação que falhou: fetch_unread_emails
• Código do erro: RATE_LIMIT_EXCEEDED
• Mensagem: Limite de 100 requisições/minuto excedido. Aguarde 45 segundos.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💡 **Solução Sugerida:**
O sistema está fazendo muitas requisições. Considere:
1. Reduzir a frequência das rotinas
2. Consolidar rotinas que acessam o mesmo serviço
3. Aguardar o período de cooldown (45s)

🔗 [⏰ Agendar Retry] [⚙️ Ajustar Frequência]
```

**Códigos comuns de rate limiting:**

| Código | Significado | Solução |
|--------|-------------|---------|
| `RATE_LIMIT_EXCEEDED` | Limite de requisições excedido | Aguardar período de cooldown |
| `RATE_QUOTA_DAILY` | Cota diária esgotada | Aguardar reset (meia-noite) |
| `RATE_CONCURRENT` | Muitas requisições simultâneas | Espaçar execuções |

---

#### 4. Erros de Validação (VAL)

Ocorrem quando os dados ou configurações estão incorretos.

**Exemplo de notificação:**

```
⚠️ **Erro na Rotina: Resumo Diário**

📅 Data/Hora: 20/01/2024 18:00:03
🔄 Execução: Tentativa 1 de 1

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❌ **Tipo de Erro:** Erro de Validação

📋 **Detalhes:**
• Ação que falhou: fetch_today_events
• Código do erro: VAL_CALENDAR_ID
• Mensagem: O calendário configurado "trabalho@gmail.com" não foi encontrado

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💡 **Solução Sugerida:**
1. Verifique se o calendário ainda existe na sua conta Google
2. Acesse configurações e selecione um calendário válido
3. Ou remova a configuração de calendário específico para usar o padrão

🔗 [⚙️ Configurar Calendário] [📋 Ver Calendários Disponíveis]
```

**Códigos comuns de validação:**

| Código | Significado | Solução |
|--------|-------------|---------|
| `VAL_CALENDAR_ID` | Calendário não encontrado | Verificar/atualizar configuração |
| `VAL_EMAIL_FORMAT` | Formato de email inválido | Corrigir configuração |
| `VAL_CRON_SYNTAX` | Cron expression inválida | Corrigir agendamento |
| `VAL_MISSING_PARAM` | Parâmetro obrigatório ausente | Completar configuração |

---

#### 5. Erros de Integração (INT)

Ocorrem quando há problemas com serviços externos.

**Exemplo de notificação:**

```
⚠️ **Erro na Rotina: Rotina Matinal**

📅 Data/Hora: 20/01/2024 08:00:08
🔄 Execução: Tentativa 2 de 3

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❌ **Tipo de Erro:** Erro de Integração

📋 **Detalhes:**
• Ação que falhou: generate_summary
• Código do erro: INT_GEMINI_UNAVAILABLE
• Mensagem: O serviço Gemini está temporariamente indisponível (HTTP 503)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💡 **Solução Sugerida:**
O serviço do Google Gemini está com problemas. Isso é temporário.
O sistema tentará novamente automaticamente em 2 minutos.

🔗 [📊 Status do Gemini] [🔄 Forçar Retry]
```

**Códigos comuns de integração:**

| Código | Significado | Solução |
|--------|-------------|---------|
| `INT_GEMINI_UNAVAILABLE` | Gemini indisponível | Aguardar e retry |
| `INT_GMAIL_ERROR` | Erro na API do Gmail | Verificar status do Google |
| `INT_CALENDAR_ERROR` | Erro na API do Calendar | Verificar status do Google |
| `INT_TELEGRAM_ERROR` | Erro ao enviar mensagem | Verificar bot do Telegram |

---

### Tabela de Referência Rápida de Erros

| Categoria | Prefixo | Causa Comum | Ação Imediata |
|-----------|---------|-------------|---------------|
| Autenticação | `AUTH_` | Token expirado | Reconectar integração |
| Conectividade | `CONN_` | Rede/serviço indisponível | Aguardar e retry |
| Rate Limiting | `RATE_` | Muitas requisições | Reduzir frequência |
| Validação | `VAL_` | Configuração incorreta | Corrigir configuração |
| Integração | `INT_` | Serviço externo com problema | Verificar status |

---

### Configurando Notificações de Erro

Você pode personalizar como recebe notificações de erro:

#### Opções de Configuração

```yaml
error_notifications:
  # Habilitar/desabilitar notificações
  enabled: true
  
  # Canal de notificação
  channel: "telegram"  # telegram, email, ou ambos
  
  # Nível de detalhe
  detail_level: "full"  # minimal, standard, full
  
  # Agrupar erros repetidos
  group_similar: true
  group_window: "5min"  # Janela de agrupamento
  
  # Retry automático
  auto_retry:
    enabled: true
    max_attempts: 3
    delay_seconds: 120  # 2 minutos entre tentativas
  
  # Horário silencioso (não notificar)
  quiet_hours:
    enabled: false
    start: "22:00"
    end: "07:00"
```

#### Níveis de Detalhe

| Nível | Conteúdo | Recomendado Para |
|-------|----------|------------------|
| `minimal` | Apenas nome da rotina e tipo de erro | Usuários experientes |
| `standard` | Erro + solução sugerida | Maioria dos usuários |
| `full` | Todos os detalhes técnicos | Diagnóstico avançado |

**Exemplo de notificação minimal:**

```
⚠️ Rotina Matinal falhou: AUTH_EXPIRED
💡 Reconecte o Gmail nas configurações
```

**Exemplo de notificação standard:**

```
⚠️ **Erro na Rotina: Rotina Matinal**

❌ Erro de Autenticação: Token expirado

💡 Reconecte sua conta Gmail:
Configurações > Integrações > Gmail > Reconectar

[🔧 Ir para Configurações]
```

---

### Diagnóstico Passo a Passo

Quando receber uma notificação de erro, siga este fluxo:

```
┌─────────────────────────────────────────────────────────────────┐
│              FLUXO DE DIAGNÓSTICO DE ERROS                      │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │ Recebeu erro?   │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Identificar     │
    │ categoria       │
    │ (AUTH/CONN/etc) │
    └────────┬────────┘
             │
        ┌────┴────┬────────┬────────┬────────┐
        │         │        │        │        │
       AUTH      CONN     RATE     VAL      INT
        │         │        │        │        │
        ▼         ▼        ▼        ▼        ▼
    ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐
    │Recon- │ │Aguard-│ │Reduzir│ │Corrig-│ │Verif- │
    │ectar  │ │ar e   │ │frequ- │ │ir     │ │icar   │
    │integr.│ │retry  │ │ência  │ │config │ │status │
    └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘
        │         │        │        │        │
        └────┬────┴────────┴────────┴────────┘
             │
             ▼
    ┌─────────────────┐
    │ Testar rotina   │
    │ manualmente     │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Funcionou?      │
    └────────┬────────┘
             │
        ┌────┴────┐
        │         │
       Sim       Não
        │         │
        ▼         ▼
    ┌───────┐ ┌───────────┐
    │ Pronto│ │ Contatar  │
    │  ✓    │ │ suporte   │
    └───────┘ └───────────┘
```

#### Checklist de Diagnóstico

Use este checklist quando uma rotina falhar:

- [ ] **1. Identificar o erro**
  - Qual rotina falhou?
  - Qual ação específica causou o erro?
  - Qual é o código do erro?

- [ ] **2. Verificar causa comum**
  - É um erro de autenticação? → Reconectar
  - É um erro de conectividade? → Aguardar
  - É um erro de rate limit? → Reduzir frequência
  - É um erro de validação? → Corrigir configuração

- [ ] **3. Aplicar solução sugerida**
  - Seguir os passos da notificação
  - Usar os links de ação rápida

- [ ] **4. Testar manualmente**
  - Executar a rotina com "Run Now"
  - Verificar se o erro persiste

- [ ] **5. Verificar logs**
  - Acessar aba "Logs" no OpenClaw
  - Procurar por erros relacionados

- [ ] **6. Escalar se necessário**
  - Se o problema persistir, contatar suporte
  - Incluir código do erro e logs

---

### Histórico de Erros

O OpenClaw mantém um histórico de todos os erros para análise:

**Acessando o histórico:**
1. Acesse o painel do OpenClaw
2. Vá em **"Agents"** > Seu agente
3. Clique na aba **"Logs"** ou **"Error History"**

**Informações disponíveis:**

| Campo | Descrição |
|-------|-----------|
| Timestamp | Data e hora exata do erro |
| Rotina | Nome da rotina que falhou |
| Ação | Etapa específica que falhou |
| Código | Código técnico do erro |
| Mensagem | Descrição detalhada |
| Tentativas | Número de retries realizados |
| Resolução | Se/como foi resolvido |

**Exemplo de visualização de histórico:**

```
📋 Histórico de Erros - Últimos 7 dias

┌──────────────────┬─────────────────┬──────────────────┬────────────┐
│ Data/Hora        │ Rotina          │ Erro             │ Status     │
├──────────────────┼─────────────────┼──────────────────┼────────────┤
│ 20/01 08:00      │ Rotina Matinal  │ AUTH_EXPIRED     │ ✅ Resolvido│
│ 19/01 17:00      │ Follow-up       │ CONN_TIMEOUT     │ ✅ Auto-fix │
│ 18/01 08:00      │ Rotina Matinal  │ RATE_LIMIT       │ ✅ Auto-fix │
│ 15/01 18:00      │ Resumo Diário   │ INT_GEMINI_ERROR │ ✅ Auto-fix │
└──────────────────┴─────────────────┴──────────────────┴────────────┘

📊 Resumo: 4 erros | 3 auto-resolvidos | 1 intervenção manual
```

---

## Troubleshooting: Problemas com Rotinas

### "Rotina não executou no horário"

**Possíveis causas e soluções:**

| Causa | Solução |
|-------|---------|
| Timezone incorreto | Verificar configuração de fuso horário |
| Rotina desativada | Verificar toggle "Enabled" |
| Cron expression errada | Validar em crontab.guru |
| Serviço indisponível | Verificar status do OpenClaw |

**Verificação:**
```
1. Acesse a rotina no painel
2. Verifique "Last Run" e "Next Run"
3. Se "Next Run" estiver no passado, há um problema
4. Verifique os logs de erro
```

---

### "Rotina executou mas não recebi mensagem"

**Possíveis causas e soluções:**

| Causa | Solução |
|-------|---------|
| Bot do Telegram desconectado | Reconectar integração |
| Chat ID incorreto | Verificar configuração do bot |
| Mensagem bloqueada | Verificar se não bloqueou o bot |
| Erro na ação send_message | Verificar logs de execução |

---

### "Rotina executou com erro"

Quando uma rotina falha, você recebe uma notificação de erro automática (veja seção "Tratamento de Falhas em Rotinas" acima para detalhes completos sobre o formato e tipos de erro).

**Ação imediata:**
1. Leia a notificação de erro recebida
2. Identifique a categoria do erro pelo código
3. Siga a solução sugerida na notificação
4. Teste a rotina manualmente após corrigir

---

## Boas Práticas para Rotinas

### ✅ Faça

| Prática | Motivo |
|---------|--------|
| Comece com poucas rotinas | Evita sobrecarga de notificações |
| Teste antes de ativar | Garante funcionamento correto |
| Use horários realistas | Receba quando puder agir |
| Monitore os primeiros dias | Identifique ajustes necessários |
| Documente suas configurações | Facilita manutenção futura |

### ❌ Evite

| Prática | Motivo |
|---------|--------|
| Muitas rotinas simultâneas | Causa fadiga de notificações |
| Horários de madrugada | Notificações podem incomodar |
| Rotinas muito frequentes | Consome recursos desnecessariamente |
| Ignorar erros | Problemas podem se acumular |
| Configurações complexas demais | Dificulta manutenção |

---

## Próximos Passos

Após configurar suas rotinas automatizadas:

1. ✅ **Monitore por uma semana** - Observe se os horários e conteúdos estão adequados
2. ✅ **Ajuste conforme necessário** - Refine horários e ações baseado no uso real
3. ✅ **Explore novas rotinas** - Adicione automações conforme identificar necessidades
4. ✅ **Avance para o Módulo 10** - Configure a interface de chat e comandos personalizados

---

## Resumo do Módulo

Neste módulo você aprendeu:

| Tópico | O que você sabe fazer agora |
|--------|----------------------------|
| **Triggers** | Entender e configurar gatilhos de automação |
| **Cron Expressions** | Criar agendamentos personalizados |
| **Rotinas** | Configurar rotinas matinais, follow-up e resumo |
| **Monitoramento** | Verificar execução e resolver problemas |
| **Personalização** | Ajustar rotinas às suas necessidades |
| **Tratamento de Falhas** | Interpretar notificações de erro e diagnosticar problemas |

**Resultado:** Você agora tem um assistente que trabalha para você mesmo quando você não está interagindo com ele! 🚀

---

## Checklist de Conclusão

Antes de avançar, confirme que você:

- [ ] Entendeu o conceito de triggers e automações
- [ ] Sabe criar cron expressions para diferentes horários
- [ ] Configurou pelo menos uma rotina automatizada
- [ ] Testou a rotina e recebeu a mensagem no Telegram
- [ ] Sabe onde verificar logs e resolver problemas
- [ ] Entende o formato das notificações de erro
- [ ] Conhece os tipos de erros e como resolvê-los

**Tempo estimado para conclusão:** 30-45 minutos

---

*Próximo módulo: [Módulo 10 - Interface de Chat e Comandos](modulo-10-chat-comandos.md)*
