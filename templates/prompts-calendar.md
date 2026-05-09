# Prompts para Consulta de Agenda (Google Calendar)

## Visão Geral

Este documento contém templates de prompts para interagir com o Google Calendar através do assistente de IA. Os prompts estão organizados por funcionalidade e incluem o formato esperado de resposta para cada operação.

**Objetivo:** Fornecer prompts prontos para uso que permitem consultar eventos, verificar disponibilidade, detectar conflitos e gerenciar sua agenda de forma eficiente.

**Quando usar:** Após completar a configuração do Módulo 7 (Integração com Google Calendar).

---

## Índice de Prompts

| Categoria | Prompt | Descrição |
|-----------|--------|-----------|
| **Listagem** | Listar eventos do dia | Exibe todos os compromissos de hoje |
| **Listagem** | Agenda da semana | Visão geral dos próximos 7 dias |
| **Consulta** | Detalhes de evento | Informações completas de um evento específico |
| **Disponibilidade** | Verificar horário livre | Consulta se um horário está disponível |
| **Disponibilidade** | Sugerir horários | Encontra slots livres para reunião |
| **Conflitos** | Detectar sobreposições | Identifica conflitos na agenda |
| **Resumo** | Briefing diário | Resumo executivo do dia |

---

## Prompts de Listagem

### Prompt 1: Listar Eventos do Dia

**Comando para o assistente:**
```
Quais são meus compromissos de hoje?
```

**Variações aceitas:**
- "Qual minha agenda de hoje?"
- "O que tenho agendado para hoje?"
- "Mostre meus eventos de hoje"
- "Minha agenda do dia"
- "/agenda"

**Prompt interno do sistema:**
```markdown
Busque todos os eventos do calendário do usuário para o dia atual.

Para cada evento, forneça:
1. Horário de início e término
2. Título do evento
3. Local (se disponível)
4. Participantes (se houver)
5. Status (confirmado/tentativo)

Ordene por horário de início.
Destaque eventos que estão próximos de começar.
Se não houver eventos, informe que a agenda está livre.
```

**Formato esperado de resposta:**

```
📅 **Sua agenda de hoje** (Segunda-feira, 20/01/2024)

---

🕘 **09:00 - 10:00** | Daily Standup
   📍 Sala de Reuniões Virtual (Google Meet)
   👥 Equipe de Desenvolvimento (5 participantes)
   ✅ Confirmado

🕙 **10:30 - 11:30** | Revisão de Sprint
   📍 Sala 3 - Escritório
   👥 Ana, Carlos, Maria
   ✅ Confirmado

🕐 **14:00 - 15:00** | 1:1 com Gestor
   📍 Google Meet
   👥 João Silva (gestor)
   ✅ Confirmado

🕓 **16:00 - 17:00** | Apresentação de Resultados
   📍 Auditório Principal
   👥 Diretoria (8 participantes)
   ⏳ Tentativo

---

📊 **Resumo do dia:**
- Total de eventos: 4
- Tempo em reuniões: 4 horas
- Horários livres: 11:30-14:00, 15:00-16:00, após 17:00

💡 **Próximo evento:** Daily Standup em 30 minutos
```

**Campos da resposta:**

| Campo | Descrição | Obrigatório |
|-------|-----------|-------------|
| Data | Data completa do dia consultado | ✅ |
| Horário | Início e término do evento | ✅ |
| Título | Nome do evento | ✅ |
| Local | Localização física ou link virtual | Se disponível |
| Participantes | Lista de convidados | Se disponível |
| Status | Confirmado/Tentativo/Cancelado | ✅ |
| Resumo | Estatísticas do dia | ✅ |
| Próximo evento | Destaque do evento mais próximo | ✅ |

---

### Prompt 2: Agenda da Semana

**Comando para o assistente:**
```
Mostre minha agenda da semana
```

**Variações aceitas:**
- "O que tenho esta semana?"
- "Meus compromissos dos próximos dias"
- "Agenda semanal"
- "Eventos da semana"
- "/agenda semana"

**Prompt interno do sistema:**
```markdown
Busque todos os eventos do calendário para os próximos 7 dias.

Agrupe os eventos por dia.
Para cada dia, forneça:
1. Data e dia da semana
2. Quantidade de eventos
3. Lista resumida de eventos (horário + título)

Destaque dias com muitos compromissos.
Identifique dias livres ou com poucos eventos.
```

**Formato esperado de resposta:**

```
📅 **Sua agenda da semana** (20/01 - 26/01/2024)

---

### Segunda-feira, 20/01 (Hoje) - 4 eventos
🔴 Dia cheio

| Horário | Evento |
|---------|--------|
| 09:00 | Daily Standup |
| 10:30 | Revisão de Sprint |
| 14:00 | 1:1 com Gestor |
| 16:00 | Apresentação de Resultados |

---

### Terça-feira, 21/01 - 2 eventos
🟡 Dia moderado

| Horário | Evento |
|---------|--------|
| 09:00 | Daily Standup |
| 15:00 | Reunião com Cliente ABC |

---

### Quarta-feira, 22/01 - 3 eventos
🟡 Dia moderado

| Horário | Evento |
|---------|--------|
| 09:00 | Daily Standup |
| 11:00 | Planning de Sprint |
| 14:00 | Workshop de IA |

---

### Quinta-feira, 23/01 - 1 evento
🟢 Dia tranquilo

| Horário | Evento |
|---------|--------|
| 09:00 | Daily Standup |

---

### Sexta-feira, 24/01 - 2 eventos
🟡 Dia moderado

| Horário | Evento |
|---------|--------|
| 09:00 | Daily Standup |
| 16:00 | Happy Hour da Equipe |

---

### Sábado, 25/01 - Sem eventos
🟢 Dia livre

---

### Domingo, 26/01 - Sem eventos
🟢 Dia livre

---

📊 **Resumo da semana:**
- Total de eventos: 12
- Dias mais ocupados: Segunda (4), Quarta (3)
- Dias livres: Sábado, Domingo
- Tempo total em reuniões: ~14 horas
```

---

## Prompts de Consulta

### Prompt 3: Detalhes de Evento Específico

**Comando para o assistente:**
```
Me conte mais sobre a reunião das 14h
```

**Variações aceitas:**
- "Detalhes do evento das 14h"
- "O que é a reunião com [nome]?"
- "Informações sobre [nome do evento]"
- "Quem participa da reunião de amanhã?"

**Prompt interno do sistema:**
```markdown
Busque informações detalhadas do evento especificado.

Forneça:
1. Título completo
2. Data e horário (início e término)
3. Duração
4. Local ou link de acesso
5. Descrição/pauta (se disponível)
6. Organizador
7. Lista completa de participantes com status de resposta
8. Anexos ou links relacionados
9. Lembretes configurados
```

**Formato esperado de resposta:**

```
📋 **Detalhes do Evento**

---

**📌 Título:** 1:1 com Gestor

**📅 Data:** Segunda-feira, 20/01/2024
**🕐 Horário:** 14:00 - 15:00 (1 hora)

**📍 Local:** Google Meet
🔗 Link: https://meet.google.com/abc-defg-hij

---

**📝 Descrição/Pauta:**
```
Pauta da reunião:
1. Revisão de metas do trimestre
2. Feedback sobre projetos em andamento
3. Discussão sobre desenvolvimento de carreira
4. Próximos passos e ações
```

---

**👤 Organizador:** João Silva <joao.silva@empresa.com>

**👥 Participantes:**

| Nome | Email | Status |
|------|-------|--------|
| João Silva | joao.silva@empresa.com | ✅ Organizador |
| Você | seu.email@empresa.com | ✅ Confirmado |

---

**🔔 Lembretes:**
- 30 minutos antes (notificação)
- 10 minutos antes (email)

**📎 Anexos:** Nenhum

---

💡 **Sugestão:** Prepare seus pontos de discussão antes da reunião.
```

---

## Prompts de Disponibilidade

### Prompt 4: Verificar Horário Livre

**Comando para o assistente:**
```
Estou livre amanhã às 14h?
```

**Variações aceitas:**
- "Tenho algo às 15h de quarta?"
- "O horário das 10h está disponível?"
- "Posso agendar algo para sexta às 9h?"
- "Verificar disponibilidade para [data/hora]"

**Prompt interno do sistema:**
```markdown
Verifique a disponibilidade do usuário no horário especificado.

Consulte a agenda usando freebusy para o período solicitado.

Se LIVRE:
- Confirme que o horário está disponível
- Mostre eventos antes e depois (contexto)
- Ofereça criar um evento

Se OCUPADO:
- Informe qual evento ocupa o horário
- Sugira horários alternativos próximos
- Mostre a duração do conflito
```

**Formato esperado de resposta (horário livre):**

```
✅ **Horário disponível!**

Você está **livre** amanhã (21/01) às 14:00.

---

**📅 Contexto da sua agenda:**

| Horário | Status |
|---------|--------|
| 12:00 - 13:00 | 🍽️ Almoço (bloqueado) |
| **14:00 - 15:00** | ✅ **LIVRE** |
| 15:00 - 16:00 | 📅 Reunião com Cliente |

---

💡 Quer que eu agende algo para este horário?
```

**Formato esperado de resposta (horário ocupado):**

```
❌ **Horário ocupado**

Você tem um compromisso amanhã (21/01) às 14:00:

📅 **Reunião de Alinhamento**
🕐 14:00 - 15:30
👥 Equipe de Produto

---

**🔄 Horários alternativos disponíveis:**

| Horário | Duração disponível |
|---------|-------------------|
| 11:00 - 12:00 | 1 hora |
| 15:30 - 17:00 | 1h30 |
| 17:00 - 18:00 | 1 hora |

---

💡 Quer que eu sugira um desses horários alternativos?
```

---

### Prompt 5: Sugerir Horários para Reunião

**Comando para o assistente:**
```
Encontre horários livres para uma reunião de 1 hora esta semana
```

**Variações aceitas:**
- "Quando posso agendar uma reunião de 30 minutos?"
- "Sugira horários para call com cliente"
- "Preciso de 2 horas livres, quando tenho?"
- "Melhores horários para reunião amanhã"

**Prompt interno do sistema:**
```markdown
Analise a agenda do usuário e encontre slots disponíveis.

Parâmetros:
- Duração solicitada da reunião
- Período de busca (hoje, amanhã, semana)
- Horário comercial padrão (09:00 - 18:00)

Para cada slot sugerido, forneça:
1. Data e horário
2. Duração disponível
3. Contexto (eventos antes/depois)
4. Qualidade do slot (ideal, bom, possível)

Priorize:
- Horários no meio da manhã ou tarde
- Slots com buffer antes e depois
- Dias com menos compromissos
```

**Formato esperado de resposta:**

```
🔍 **Horários disponíveis para reunião de 1 hora**

Período: Esta semana (20/01 - 24/01)

---

### ⭐ Horários Ideais (com buffer)

| Data | Horário | Contexto |
|------|---------|----------|
| Ter, 21/01 | 10:00 - 11:00 | Após Daily, antes do almoço |
| Qui, 23/01 | 14:00 - 15:00 | Tarde livre, sem conflitos |
| Qui, 23/01 | 15:00 - 16:00 | Continuação da tarde livre |

---

### 👍 Horários Bons

| Data | Horário | Contexto |
|------|---------|----------|
| Ter, 21/01 | 16:00 - 17:00 | Final do dia |
| Qua, 22/01 | 09:00 - 10:00 | Início do dia, antes do Daily |
| Sex, 24/01 | 10:00 - 11:00 | Manhã tranquila |

---

### ⚠️ Horários Possíveis (apertados)

| Data | Horário | Contexto |
|------|---------|----------|
| Seg, 20/01 | 11:30 - 12:30 | Entre reuniões, pode apertar |
| Qua, 22/01 | 15:00 - 16:00 | Após workshop, pode estar cansado |

---

📊 **Resumo:**
- Melhor dia: Quinta-feira (mais flexibilidade)
- Melhor horário: 14:00 - 15:00 de quinta
- Total de slots encontrados: 8

💡 Quer que eu agende em algum desses horários?
```

---

## Prompts de Detecção de Conflitos

### Prompt 6: Detectar Sobreposições na Agenda

**Comando para o assistente:**
```
Tenho conflitos na minha agenda?
```

**Variações aceitas:**
- "Verificar sobreposições de horário"
- "Há eventos conflitantes?"
- "Minha agenda tem problemas?"
- "Detectar conflitos esta semana"

**Prompt interno do sistema:**
```markdown
Analise a agenda do usuário em busca de conflitos.

Tipos de conflitos a detectar:
1. Sobreposição total (eventos no mesmo horário)
2. Sobreposição parcial (eventos que se cruzam)
3. Eventos consecutivos sem intervalo
4. Múltiplos eventos simultâneos

Para cada conflito, forneça:
1. Eventos envolvidos
2. Tipo de conflito
3. Período de sobreposição
4. Sugestão de resolução
```

**Formato esperado de resposta (com conflitos):**

```
⚠️ **Conflitos detectados na sua agenda**

Período analisado: Esta semana (20/01 - 26/01)

---

### 🔴 Conflito 1: Sobreposição Total

**Quarta-feira, 22/01**

| Evento | Horário |
|--------|---------|
| Planning de Sprint | 11:00 - 12:00 |
| Call com Fornecedor | 11:00 - 11:30 |

**Sobreposição:** 30 minutos (11:00 - 11:30)

**💡 Sugestão:** Reagendar a call com fornecedor para 10:00 ou 14:00

---

### 🟡 Conflito 2: Eventos Consecutivos

**Segunda-feira, 20/01**

| Evento | Horário |
|--------|---------|
| Revisão de Sprint | 10:30 - 11:30 |
| Almoço com Cliente | 11:30 - 13:00 |

**Problema:** Sem intervalo entre eventos

**💡 Sugestão:** Considere sair 10 minutos mais cedo da revisão

---

### 🟡 Conflito 3: Dia Sobrecarregado

**Segunda-feira, 20/01**

- 4 reuniões consecutivas
- 5+ horas em reuniões
- Sem tempo para trabalho focado

**💡 Sugestão:** Considere bloquear tempo para tarefas individuais

---

📊 **Resumo:**
- Conflitos críticos: 1
- Alertas: 2
- Dias problemáticos: Segunda, Quarta

Quer que eu ajude a resolver algum desses conflitos?
```

**Formato esperado de resposta (sem conflitos):**

```
✅ **Nenhum conflito detectado!**

Sua agenda está organizada para esta semana.

---

📊 **Análise da semana:**
- Eventos: 12
- Sobreposições: 0
- Dias equilibrados: 5/5

💡 **Dica:** Continue mantendo intervalos entre reuniões!
```

---

## Prompts de Resumo

### Prompt 7: Briefing Diário de Agenda

**Comando para o assistente:**
```
Me dê um resumo do meu dia
```

**Variações aceitas:**
- "Briefing de hoje"
- "Como está meu dia?"
- "Resumo da agenda de hoje"
- "O que me espera hoje?"
- "/briefing"

**Prompt interno do sistema:**
```markdown
Gere um resumo executivo do dia do usuário.

Inclua:
1. Visão geral (dia ocupado/tranquilo/equilibrado)
2. Compromissos principais com horários
3. Intervalos livres para trabalho focado
4. Alertas de conflitos ou sobreposições
5. Preparação sugerida para reuniões importantes
6. Tempo total em reuniões vs. tempo livre

Formato: Conciso e acionável
Tom: Profissional mas amigável
```

**Formato esperado de resposta:**

```
☀️ **Bom dia! Aqui está seu briefing de hoje**

📅 Segunda-feira, 20 de Janeiro de 2024

---

### 📊 Visão Geral

| Métrica | Valor |
|---------|-------|
| Total de eventos | 4 reuniões |
| Tempo em reuniões | 4 horas |
| Tempo livre | 4 horas |
| Classificação | 🟡 Dia moderado |

---

### 📋 Seus Compromissos

**Manhã:**
- 🕘 **09:00** Daily Standup (30 min) - Rotina
- 🕙 **10:30** Revisão de Sprint (1h) - ⚡ Importante

**Tarde:**
- 🕐 **14:00** 1:1 com Gestor (1h) - 👤 Individual
- 🕓 **16:00** Apresentação de Resultados (1h) - ⭐ Destaque

---

### ⏰ Blocos Livres para Trabalho Focado

| Horário | Duração | Sugestão |
|---------|---------|----------|
| 08:00 - 09:00 | 1h | Preparação para o dia |
| 11:30 - 14:00 | 2h30 | Almoço + trabalho focado |
| 15:00 - 16:00 | 1h | Preparar apresentação |
| 17:00+ | Flexível | Finalizar tarefas |

---

### 💡 Preparação Sugerida

**Para a Apresentação de Resultados (16:00):**
- Revisar slides e dados
- Preparar respostas para possíveis perguntas
- Chegar 5 minutos antes no auditório

**Para o 1:1 com Gestor (14:00):**
- Listar pontos de discussão
- Preparar atualizações de projetos

---

### ⚠️ Alertas

- Nenhum conflito de horário detectado
- Lembre-se: Apresentação importante às 16h

---

Tenha um ótimo dia! 🚀
```

---

## Comandos Rápidos

### Tabela de Comandos

| Comando | Ação | Exemplo |
|---------|------|---------|
| `/agenda` | Eventos de hoje | `/agenda` |
| `/agenda amanhã` | Eventos de amanhã | `/agenda amanhã` |
| `/agenda semana` | Visão semanal | `/agenda semana` |
| `/agenda [data]` | Eventos de data específica | `/agenda 25/01` |
| `/livre [horário]` | Verifica disponibilidade | `/livre 14h` |
| `/conflitos` | Detecta sobreposições | `/conflitos` |
| `/briefing` | Resumo do dia | `/briefing` |
| `/sugerir [duração]` | Sugere horários livres | `/sugerir 1h` |

---

## Tratamento de Erros

### Erro de Conexão com Google Calendar

**Mensagem de erro:**
```
⚠️ Não foi possível acessar sua agenda.

Possíveis causas:
1. Autorização OAuth expirada
2. Problema de conexão com servidores Google
3. Permissões insuficientes

Ações sugeridas:
- Tente novamente em alguns segundos
- Reconecte sua conta Google nas configurações
- Verifique sua conexão de internet
```

### Erro de Permissão

**Mensagem de erro:**
```
🔐 Permissão negada para acessar o calendário.

O assistente não tem autorização para ler sua agenda.

Para resolver:
1. Acesse as configurações do OpenClaw
2. Reconecte sua conta Google
3. Certifique-se de aprovar o escopo "calendar.readonly"

Precisa de ajuda? Consulte o guia de troubleshooting do Módulo 7.
```

### Nenhum Evento Encontrado

**Mensagem:**
```
📭 Nenhum evento encontrado para o período especificado.

Sua agenda está livre! 🎉

Sugestões:
- Verifique se está consultando o calendário correto
- Confirme a data especificada
- Aproveite o tempo livre para trabalho focado
```

### Data/Horário Não Reconhecido

**Mensagem:**
```
❓ Não consegui entender a data ou horário especificado.

Formatos aceitos:
- "hoje", "amanhã", "segunda-feira"
- "20/01", "20 de janeiro"
- "às 14h", "às 14:00"
- "próxima semana", "este mês"

Exemplo: "Qual minha agenda de amanhã às 14h?"
```

---

## Boas Práticas

### Para melhores resultados:

1. **Seja específico com datas:** "Amanhã às 14h" é melhor que "em breve"

2. **Use comandos rápidos:** `/agenda` é mais rápido que digitar a frase completa

3. **Verifique conflitos regularmente:** Use `/conflitos` no início da semana

4. **Aproveite o briefing:** Comece o dia com `/briefing` para ter visão geral

5. **Combine com emails:** Quando um email mencionar reunião, peça para verificar disponibilidade

### Limites e considerações:

| Aspecto | Limite | Observação |
|---------|--------|------------|
| Período de consulta | 30 dias | Eventos mais distantes podem não aparecer |
| Calendários | Principal | Calendários secundários podem ter acesso limitado |
| Criação de eventos | Com confirmação | Assistente sempre pede confirmação |
| Participantes | Visíveis | Apenas se você tiver permissão |

---

## Integração com Emails

O assistente pode correlacionar emails com eventos da agenda:

### Detectar Reuniões em Emails

**Comando:**
```
Este email menciona alguma reunião?
```

**O assistente irá:**
1. Analisar o email em busca de menções a reuniões
2. Verificar se já existe evento correspondente na agenda
3. Sugerir criação de evento se não existir
4. Alertar sobre possíveis conflitos

### Exemplo de Resposta:

```
📧 **Análise do email:**

O email de Maria Santos menciona:
- "Reunião de alinhamento na quinta às 10h"

📅 **Verificação na agenda:**
- Quinta-feira, 10:00: ✅ Horário livre

💡 **Sugestão:** Quer que eu crie o evento?

**Detalhes propostos:**
- Título: Reunião de Alinhamento
- Data: Quinta-feira, 23/01/2024
- Horário: 10:00 - 11:00
- Participante: Maria Santos

[Criar evento] [Modificar detalhes] [Cancelar]
```

---

## Próximos Passos

Após dominar os prompts de consulta de agenda:

1. ✅ Pratique cada tipo de consulta com sua agenda real
2. 📚 Prossiga para o **Módulo 8: Organização Inteligente de Agenda**
3. 🔧 Configure rotinas automáticas de briefing diário (Módulo 9)
4. 🔗 Integre detecção de reuniões em emails

---

*Validates: Requirements 10.2, 10.4*
