# Guia de Manutenção e Evolução do Sistema

Este documento fornece orientações para manter seu Assistente Inbox Zero funcionando de forma otimizada e como evoluí-lo com novas funcionalidades.

---

## Índice

1. [Manutenção Preventiva](#manutenção-preventiva)
2. [Monitoramento do Sistema](#monitoramento-do-sistema)
3. [Renovação de Credenciais](#renovação-de-credenciais)
4. [Backup e Recuperação](#backup-e-recuperação)
5. [Evolução do Sistema](#evolução-do-sistema)
6. [Boas Práticas](#boas-práticas)

---

## Manutenção Preventiva

### Checklist Semanal

Execute estas verificações toda semana para garantir o funcionamento contínuo:

| Verificação | Como Fazer | Frequência |
|-------------|------------|------------|
| Testar resposta do bot | Envie `/ajuda` no Telegram | Semanal |
| Verificar rotinas | Confira se briefing matinal chegou | Diária |
| Checar integrações | OpenClaw → Integrations → Status | Semanal |
| Revisar logs de erro | OpenClaw → Logs | Semanal |
| Verificar quota do Gemini | Google AI Studio → Usage | Semanal |

### Checklist Mensal

| Verificação | Como Fazer | Frequência |
|-------------|------------|------------|
| Atualizar prompts | Revisar e otimizar prompts | Mensal |
| Limpar rascunhos antigos | Gmail → Rascunhos | Mensal |
| Revisar rotinas | Ajustar horários se necessário | Mensal |
| Verificar tokens OAuth | Reconectar se necessário | Mensal |

---

## Monitoramento do Sistema

### Indicadores de Saúde

Monitore estes indicadores para identificar problemas antes que afetem o uso:

#### 1. Taxa de Resposta do Bot

**Saudável:** Bot responde em menos de 5 segundos
**Atenção:** Respostas entre 5-15 segundos
**Crítico:** Respostas acima de 15 segundos ou sem resposta

**Ação se crítico:**
1. Verificar status do OpenClaw
2. Verificar conexão do webhook
3. Verificar quota do Gemini

---

#### 2. Execução de Rotinas

**Saudável:** Rotinas executam no horário programado
**Atenção:** Rotinas atrasam mais de 5 minutos
**Crítico:** Rotinas não executam

**Ação se crítico:**
1. Verificar se rotina está habilitada
2. Verificar timezone configurado
3. Verificar logs de erro

---

#### 3. Integrações

**Saudável:** Todas as integrações mostram "Connected"
**Atenção:** Alguma integração mostra "Warning"
**Crítico:** Alguma integração mostra "Disconnected"

**Ação se crítico:**
1. Reconectar a integração afetada
2. Verificar se credenciais expiraram
3. Reautorizar OAuth se necessário

---

### Logs e Diagnóstico

#### Onde Encontrar Logs

| Tipo de Log | Localização |
|-------------|-------------|
| Logs do OpenClaw | OpenClaw → Logs |
| Logs do Telegram | BotFather → /mybots → Bot Settings |
| Logs do Gemini | Google AI Studio → Activity |
| Logs do Gmail | Google Admin Console (se aplicável) |

#### Interpretando Erros Comuns

| Erro | Significado | Solução |
|------|-------------|---------|
| `401 Unauthorized` | Token inválido ou expirado | Renovar credenciais |
| `429 Too Many Requests` | Quota excedida | Aguardar reset ou aumentar quota |
| `500 Internal Server Error` | Erro no servidor | Aguardar e tentar novamente |
| `Webhook timeout` | Conexão lenta | Verificar rede |
| `Invalid API Key` | API Key incorreta | Verificar e atualizar key |

---

## Renovação de Credenciais

### Quando Renovar

| Credencial | Validade Típica | Sinal de Expiração |
|------------|-----------------|-------------------|
| Token do Telegram Bot | Não expira | Erro "Unauthorized" |
| OAuth Gmail | 6 meses - 1 ano | Erro ao acessar emails |
| OAuth Calendar | 6 meses - 1 ano | Erro ao acessar agenda |
| API Key Gemini | Não expira | Erro "Invalid API Key" |

### Como Renovar Cada Credencial

#### Token do Telegram Bot

1. Abra o Telegram e acesse @BotFather
2. Envie `/mybots`
3. Selecione seu bot
4. Clique em "API Token" → "Revoke current token"
5. Copie o novo token
6. Atualize no OpenClaw → Integrations → Telegram

---

#### OAuth do Gmail

1. Acesse OpenClaw → Integrations → Gmail
2. Clique em "Disconnect" ou "Desconectar"
3. Clique em "Connect" ou "Conectar"
4. Autorize novamente com sua conta Google
5. Confirme os escopos solicitados

---

#### OAuth do Google Calendar

1. Acesse OpenClaw → Integrations → Google Calendar
2. Clique em "Disconnect" ou "Desconectar"
3. Clique em "Connect" ou "Conectar"
4. Autorize novamente com sua conta Google
5. Selecione o calendário correto

---

#### API Key do Gemini

1. Acesse https://aistudio.google.com
2. Vá em "Get API Key"
3. Crie uma nova API Key (ou use existente)
4. Copie a key
5. Atualize no OpenClaw → Integrations → Gemini

---

## Backup e Recuperação

### O que Fazer Backup

| Item | Importância | Como Fazer Backup |
|------|-------------|-------------------|
| Configuração do agente | Alta | Exportar YAML do OpenClaw |
| Prompts personalizados | Alta | Copiar para documento |
| Configuração de rotinas | Alta | Exportar YAML do OpenClaw |
| Comandos personalizados | Média | Copiar para documento |
| Token do Telegram | Média | Guardar em local seguro |

### Procedimento de Backup

#### 1. Exportar Configuração do Agente

```yaml
# Salve este arquivo como backup-agente.yaml
agent:
  name: "Assistente Inbox Zero"
  model: "gemini-1.5-flash"
  integrations:
    - gmail
    - google_calendar
    - telegram
  # ... resto da configuração
```

#### 2. Salvar Prompts

Copie todos os prompts personalizados para um documento:

```markdown
# Backup de Prompts - [DATA]

## Prompt de Resumo de Email
[conteúdo do prompt]

## Prompt de Sugestão de Resposta
[conteúdo do prompt]

## Prompt de Extração de Tarefas
[conteúdo do prompt]
```

#### 3. Salvar Configuração de Rotinas

```yaml
# Salve este arquivo como backup-rotinas.yaml
triggers:
  - name: "Rotina Matinal"
    schedule: "0 8 * * 1-5"
    # ... configuração completa
```

### Procedimento de Recuperação

Se precisar reconfigurar o sistema do zero:

1. **Criar nova conta no OpenClaw** (se necessário)
2. **Criar novo agente** com o nome original
3. **Importar configuração** do backup YAML
4. **Reconectar integrações** (Gmail, Calendar, Telegram)
5. **Restaurar prompts** personalizados
6. **Recriar rotinas** a partir do backup
7. **Testar** todas as funcionalidades

---

## Evolução do Sistema

### Novas Integrações Sugeridas

Considere expandir seu assistente com estas integrações:

#### Slack

**Benefício:** Receber notificações no Slack além do Telegram

```yaml
integrations:
  - slack:
      webhook_url: "https://hooks.slack.com/..."
      channel: "#produtividade"
```

---

#### Trello / Notion

**Benefício:** Criar tarefas automaticamente a partir de emails

```yaml
integrations:
  - trello:
      api_key: "${TRELLO_API_KEY}"
      board_id: "seu_board_id"
```

---

#### Google Tasks

**Benefício:** Sincronizar tarefas extraídas com Google Tasks

```yaml
integrations:
  - google_tasks:
      oauth: true
      default_list: "Inbox Zero"
```

---

### Novas Rotinas Sugeridas

#### Relatório Semanal

```yaml
triggers:
  - name: "Relatório Semanal"
    schedule: "0 18 * * 5"  # Sexta às 18h
    actions:
      - summarize_week_emails
      - summarize_week_meetings
      - generate_weekly_report
      - send_via_telegram
```

---

#### Lembrete de Aniversários

```yaml
triggers:
  - name: "Lembrete de Aniversários"
    schedule: "0 8 * * *"  # Todo dia às 8h
    actions:
      - check_calendar_birthdays
      - send_reminder_if_found
```

---

#### Limpeza de Emails Antigos

```yaml
triggers:
  - name: "Limpeza Semanal"
    schedule: "0 22 * * 0"  # Domingo às 22h
    actions:
      - archive_old_newsletters
      - summarize_archived
      - send_report
```

---

### Novos Comandos Personalizados

#### Comando: Modo Foco

```yaml
custom_commands:
  - trigger: "modo foco"
    action: "enable_focus_mode"
    description: "Silencia notificações por 2 horas"
    parameters:
      duration: 120  # minutos
```

---

#### Comando: Relatório de Produtividade

```yaml
custom_commands:
  - trigger: "produtividade"
    action: "generate_productivity_report"
    description: "Gera relatório de emails processados e reuniões"
```

---

#### Comando: Busca Avançada

```yaml
custom_commands:
  - trigger: "buscar emails de"
    action: "advanced_email_search"
    description: "Busca emails por remetente, data ou assunto"
    parameters:
      - sender
      - date_range
      - subject_contains
```

---

### Melhorias nos Prompts

#### Prompt Mais Contextual

Adicione contexto sobre seu trabalho para respostas mais relevantes:

```markdown
Você é um assistente pessoal para [SEU CARGO] na área de [SUA ÁREA].

Contexto adicional:
- Principais clientes: [LISTA]
- Projetos atuais: [LISTA]
- Prioridades do trimestre: [LISTA]

Use este contexto para priorizar emails e sugerir ações mais relevantes.
```

---

#### Prompt com Personalidade

Ajuste o tom do assistente:

```markdown
Diretrizes de comunicação:
- Tom: [Formal / Casual / Profissional amigável]
- Uso de emojis: [Sim / Não / Moderado]
- Comprimento das respostas: [Conciso / Detalhado / Adaptativo]
- Idioma: Português brasileiro
```

---

## Boas Práticas

### Para Manutenção

1. **Monitore regularmente:** Verifique o sistema pelo menos uma vez por semana
2. **Documente mudanças:** Anote qualquer alteração feita nas configurações
3. **Teste após mudanças:** Sempre teste após modificar prompts ou rotinas
4. **Mantenha backups:** Atualize backups mensalmente

### Para Evolução

1. **Evolua gradualmente:** Adicione uma funcionalidade por vez
2. **Teste antes de usar:** Valide novas integrações em ambiente de teste
3. **Colete feedback:** Anote o que funciona e o que pode melhorar

### Para Segurança

1. **Proteja credenciais:** Nunca compartilhe tokens ou API keys
2. **Revise permissões:** Periodicamente verifique escopos OAuth
3. **Monitore acessos:** Verifique logs de acesso às suas contas
4. **Atualize senhas:** Troque senhas das contas Google periodicamente

---

## Cronograma de Manutenção Sugerido

| Frequência | Atividade |
|------------|-----------|
| **Diária** | Verificar se briefing matinal chegou |
| **Semanal** | Testar comandos principais, revisar logs |
| **Mensal** | Verificar integrações, atualizar prompts, fazer backup |
| **Trimestral** | Revisar rotinas, avaliar novas funcionalidades |
| **Anual** | Renovar credenciais OAuth, revisar arquitetura |

---

## Recursos Adicionais

### Documentação Oficial

- **OpenClaw:** https://docs.openclaw.io
- **Gemini:** https://ai.google.dev/docs
- **Gmail API:** https://developers.google.com/gmail/api
- **Calendar API:** https://developers.google.com/calendar/api
- **Telegram Bot API:** https://core.telegram.org/bots/api

### Suporte

- **Email:** support@openclaw.io
- **Chat:** Disponível no painel do OpenClaw

---

*Validates: Requirements 14.5*
