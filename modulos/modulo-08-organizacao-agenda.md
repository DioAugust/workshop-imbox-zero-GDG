# Módulo 8: Organização Inteligente de Agenda

## Visão Geral

| Informação | Detalhe |
|------------|---------|
| **Duração estimada** | 30-45 minutos |
| **Objetivo** | Usar o assistente para analisar sua agenda e otimizar seu tempo |
| **Resultado esperado** | Assistente capaz de fornecer resumos executivos e sugerir melhores horários |
| **Pré-requisitos** | Módulos 1 a 7 concluídos, Google Calendar integrado e funcionando |

---

## Por que Organizar a Agenda de Forma Inteligente?

Após integrar o Google Calendar no Módulo 7, você já pode consultar e criar eventos. Agora é hora de ir além: usar a inteligência artificial para **analisar** sua agenda e **otimizar** seu tempo.

A organização inteligente de agenda permite que o assistente:

- ✅ **Analisar sua agenda diária** e fornecer um resumo executivo
- ✅ **Identificar padrões** de uso do seu tempo
- ✅ **Sugerir melhores horários** para novas reuniões
- ✅ **Encontrar blocos de tempo** para trabalho focado
- ✅ **Alertar sobre dias sobrecarregados** antes que aconteçam
- ✅ **Propor reorganização** quando detectar problemas

**Analogia:** É como ter um assistente executivo que não apenas anota seus compromissos, mas também analisa sua agenda, identifica oportunidades de otimização e sugere como aproveitar melhor seu tempo.

---

## Análise de Agenda Diária

A análise de agenda diária é uma funcionalidade que transforma uma simples lista de eventos em um **resumo executivo acionável**. Em vez de apenas ver seus compromissos, você recebe insights sobre como seu dia está estruturado.

### O que a Análise Inclui

| Aspecto | Descrição | Benefício |
|---------|-----------|-----------|
| **Visão geral** | Classificação do dia (ocupado/tranquilo/equilibrado) | Saber o que esperar |
| **Compromissos principais** | Eventos destacados por importância | Priorizar preparação |
| **Intervalos livres** | Blocos de tempo sem reuniões | Planejar trabalho focado |
| **Alertas** | Conflitos, sobreposições, dias cheios | Evitar problemas |
| **Sugestões** | Preparação para reuniões importantes | Chegar preparado |

### Fluxo da Análise de Agenda

```
┌─────────────────────────────────────────────────────────────────┐
│              FLUXO DE ANÁLISE DE AGENDA DIÁRIA                  │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │    Você     │
    │  (Comando)  │
    └──────┬──────┘
           │
           │ 1. "Me dê um resumo do meu dia"
           ▼
    ┌─────────────┐
    │ Assistente  │
    │  busca      │
    │  eventos    │
    └──────┬──────┘
           │
           │ 2. Consulta calendar.list(today)
           ▼
    ┌─────────────┐
    │   Gemini    │
    │  analisa    │
    │   dados     │
    └──────┬──────┘
           │
           │ 3. Processa eventos, calcula métricas
           ▼
    ┌─────────────┐
    │   Gera      │
    │  resumo     │
    │ executivo   │
    └──────┬──────┘
           │
           │ 4. Formata resposta com insights
           ▼
    ┌─────────────┐
    │  Resposta   │
    │ estruturada │
    └─────────────┘
```

---

## Passo a Passo: Configurando Análise de Agenda

### Passo 1: Acessar o Chat do Assistente

1. Faça login no OpenClaw: https://openclaw.io
2. No menu lateral, clique em **"Agents"**
3. Selecione seu agente **"Assistente Inbox Zero"**
4. Acesse a área de **chat/conversa**

---

### Passo 2: Solicitar Análise do Dia

Digite um dos seguintes comandos:

```
Me dê um resumo do meu dia
```

**Variações aceitas:**
- "Briefing de hoje"
- "Como está meu dia?"
- "Resumo da agenda de hoje"
- "O que me espera hoje?"
- "/briefing"

---

### Passo 3: Interpretar o Resumo Executivo

O assistente retornará um resumo estruturado. Veja como interpretar cada seção:

#### Exemplo de Resposta:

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

---

### ⚠️ Alertas

- Nenhum conflito de horário detectado
- Lembre-se: Apresentação importante às 16h

---

Tenha um ótimo dia! 🚀
```

#### Interpretando as Seções:

| Seção | O que significa | Como usar |
|-------|-----------------|-----------|
| **Visão Geral** | Métricas quantitativas do dia | Entender a carga de trabalho |
| **Compromissos** | Lista cronológica com destaques | Planejar deslocamentos e preparação |
| **Blocos Livres** | Horários sem reuniões | Alocar tarefas que exigem foco |
| **Preparação Sugerida** | Ações recomendadas | Chegar preparado para reuniões |
| **Alertas** | Problemas ou lembretes | Agir preventivamente |

---

### Passo 4: Personalizar a Análise

Você pode solicitar análises mais específicas:

#### Análise de um Dia Específico

```
Como está minha agenda de amanhã?
```

```
Resumo da minha quarta-feira
```

#### Análise da Semana

```
Me dê uma visão geral da minha semana
```

#### Foco em Reuniões Importantes

```
Quais são minhas reuniões mais importantes esta semana?
```

#### Análise de Tempo Livre

```
Quando tenho tempo livre para trabalho focado esta semana?
```

---

## Prompt Otimizado para Análise de Agenda

Para obter os melhores resultados, o assistente usa internamente um prompt estruturado. Você pode personalizar este prompt nas configurações do seu agente.

### Prompt de Análise de Agenda Diária

```markdown
Analise a agenda do dia e forneça um resumo executivo:

Eventos de hoje:
---
{{events_list}}
---

Inclua:
1. Visão geral do dia (ocupado/tranquilo/equilibrado)
2. Compromissos principais com horários
3. Intervalos livres para trabalho focado
4. Alertas de conflitos ou sobreposições
5. Sugestões de preparação para reuniões importantes

Formato: Conciso e acionável
Tom: Profissional mas amigável
Destaque: Eventos que requerem preparação especial
```

### Campos Gerados pela Análise

| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| `classification` | Tipo de dia | "ocupado", "tranquilo", "equilibrado" |
| `total_events` | Quantidade de eventos | 4 |
| `meeting_hours` | Horas em reuniões | 4.5 |
| `free_hours` | Horas livres | 3.5 |
| `free_blocks` | Lista de intervalos livres | [{start: "11:30", end: "14:00"}] |
| `alerts` | Problemas detectados | ["Conflito às 14h"] |
| `suggestions` | Recomendações | ["Preparar slides para 16h"] |

---

## Sugestão de Melhores Horários

Uma das funcionalidades mais poderosas do assistente é a capacidade de **sugerir os melhores horários** para novas reuniões, considerando sua agenda existente e preferências.

### Como Funciona a Sugestão de Horários

O assistente analisa sua agenda e identifica slots disponíveis, classificando-os por qualidade:

```
┌─────────────────────────────────────────────────────────────────┐
│              FLUXO DE SUGESTÃO DE HORÁRIOS                      │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │    Você     │
    │  (Comando)  │
    └──────┬──────┘
           │
           │ 1. "Preciso agendar reunião de 1h esta semana"
           ▼
    ┌─────────────┐
    │ Assistente  │
    │  consulta   │
    │   agenda    │
    └──────┬──────┘
           │
           │ 2. Busca eventos da semana
           ▼
    ┌─────────────┐
    │  Identifica │
    │   slots     │
    │   livres    │
    └──────┬──────┘
           │
           │ 3. Filtra por duração necessária
           ▼
    ┌─────────────┐
    │ Classifica  │
    │  qualidade  │
    │  dos slots  │
    └──────┬──────┘
           │
           │ 4. Considera preferências
           ▼
    ┌─────────────┐
    │  Apresenta  │
    │  sugestões  │
    │  ordenadas  │
    └─────────────┘
```

### Critérios de Classificação de Horários

O assistente classifica os horários sugeridos em três categorias:

| Categoria | Ícone | Critérios | Quando usar |
|-----------|-------|-----------|-------------|
| **Ideal** | ⭐ | Buffer antes/depois, horário produtivo, dia equilibrado | Reuniões importantes |
| **Bom** | 👍 | Horário disponível, sem conflitos | Reuniões regulares |
| **Possível** | ⚠️ | Apertado, final do dia, entre reuniões | Urgências |

### Fatores Considerados na Sugestão

| Fator | Peso | Descrição |
|-------|------|-----------|
| **Disponibilidade** | Alto | Horário deve estar livre |
| **Buffer** | Médio | Preferência por intervalos antes/depois |
| **Horário do dia** | Médio | Manhã e início da tarde são preferidos |
| **Carga do dia** | Médio | Dias menos ocupados são preferidos |
| **Padrões do usuário** | Baixo | Horários habituais de reunião |

---

## Passo a Passo: Solicitando Sugestões de Horários

### Passo 1: Especificar a Necessidade

Digite um comando claro especificando:
- Duração da reunião
- Período desejado (hoje, amanhã, semana)

**Exemplos de comandos:**

```
Encontre horários livres para uma reunião de 1 hora esta semana
```

```
Quando posso agendar uma call de 30 minutos amanhã?
```

```
Preciso de 2 horas livres para workshop, sugira opções
```

```
Melhores horários para reunião com cliente na quinta
```

---

### Passo 2: Analisar as Sugestões

O assistente retornará uma lista organizada de opções:

#### Exemplo de Resposta:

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

### Passo 3: Escolher e Agendar

Após analisar as sugestões, você pode:

#### Opção A: Aceitar uma sugestão

```
Agende no horário das 14h de quinta
```

#### Opção B: Pedir mais opções

```
Tem mais opções na sexta-feira?
```

#### Opção C: Especificar preferências

```
Prefiro horários de manhã, tem outras opções?
```

---

### Passo 4: Confirmar o Agendamento

O assistente sempre pedirá confirmação antes de criar o evento:

```
📅 **Criar novo evento?**

**📌 Título:** Reunião com Cliente
**📅 Data:** Quinta-feira, 23/01/2024
**🕐 Horário:** 14:00 - 15:00 (1 hora)

✅ Horário está **disponível** na sua agenda.

**Confirma a criação deste evento?**

[✅ Sim, criar] [✏️ Modificar] [❌ Cancelar]
```

---

## Configurando Preferências de Agendamento

Para obter sugestões mais alinhadas com seu estilo de trabalho, você pode configurar preferências:

### Preferências Comuns

| Preferência | Comando de Exemplo | Efeito |
|-------------|-------------------|--------|
| **Horário preferido** | "Prefiro reuniões de manhã" | Prioriza slots matutinos |
| **Duração padrão** | "Minhas reuniões geralmente duram 30 min" | Ajusta sugestões |
| **Buffer entre reuniões** | "Preciso de 15 min entre reuniões" | Considera intervalos |
| **Dias sem reunião** | "Sexta é meu dia de foco" | Evita sugestões na sexta |
| **Horário de almoço** | "Almoço das 12h às 13h" | Protege este horário |

### Exemplo de Configuração de Preferências

```
👤 Você: Configure minhas preferências de agenda:
         - Reuniões preferencialmente de manhã (9h-12h)
         - Mínimo 15 minutos entre reuniões
         - Sexta-feira é dia de foco, evitar reuniões
         - Almoço das 12h às 13h30

🤖 Assistente:
✅ **Preferências de agenda configuradas!**

Suas preferências:
| Configuração | Valor |
|--------------|-------|
| Horário preferido | 09:00 - 12:00 |
| Buffer entre reuniões | 15 minutos |
| Dia de foco | Sexta-feira |
| Horário de almoço | 12:00 - 13:30 |

Essas preferências serão consideradas nas próximas sugestões de horário.

💡 Para alterar, basta me informar as novas preferências.
```

---

## Casos de Uso Práticos

### Caso 1: Planejamento do Dia

**Cenário:** Você quer começar o dia sabendo o que te espera.

**Comando:**
```
Bom dia! Me dê o briefing de hoje
```

**Uso:** Execute este comando toda manhã para ter uma visão clara do dia.

---

### Caso 2: Encontrar Tempo para Tarefa Importante

**Cenário:** Você precisa de 2 horas de foco para finalizar um relatório.

**Comando:**
```
Preciso de 2 horas livres para trabalho focado esta semana. 
Quando seria o melhor momento?
```

**Uso:** O assistente identificará os melhores blocos de tempo livre.

---

### Caso 3: Agendar Reunião com Cliente

**Cenário:** Um cliente pediu uma reunião de 1 hora.

**Comando:**
```
Preciso agendar reunião de 1 hora com cliente ABC. 
Sugira os melhores horários para os próximos 3 dias.
```

**Uso:** Você receberá opções para propor ao cliente.

---

### Caso 4: Verificar Semana Antes de Compromissos

**Cenário:** Você quer planejar a semana no domingo à noite.

**Comando:**
```
Como está minha semana? Tenho dias muito cheios?
```

**Uso:** Identifique dias problemáticos e reorganize se necessário.

---

### Caso 5: Reagendar Reunião Conflitante

**Cenário:** Surgiu um conflito e você precisa mover uma reunião.

**Comando:**
```
Preciso mover a reunião das 14h de amanhã. 
Quais são as alternativas?
```

**Uso:** O assistente sugerirá novos horários disponíveis.

---

## Criação de Evento a Partir de Email

Uma das funcionalidades mais poderosas do assistente é a capacidade de **detectar automaticamente menções de reuniões em emails** e propor a criação de eventos no calendário. Isso elimina o trabalho manual de alternar entre email e agenda.

### Como Funciona a Detecção de Reuniões

O assistente utiliza processamento de linguagem natural para identificar quando um email menciona ou solicita uma reunião. A detecção acontece através de:

#### Palavras-Chave Detectadas

O assistente procura por termos específicos que indicam intenção de reunião:

| Categoria | Palavras-Chave | Exemplos no Email |
|-----------|----------------|-------------------|
| **Reunião direta** | reunião, meeting, encontro, call, videoconferência | "Podemos marcar uma reunião?" |
| **Agendamento** | agendar, marcar, combinar, definir horário | "Vamos agendar uma call?" |
| **Convite** | convido, gostaria de convidar, participar | "Convido você para uma reunião" |
| **Disponibilidade** | disponível, livre, quando pode | "Quando você está disponível?" |
| **Alinhamento** | alinhamento, sync, sincronização, checkpoint | "Precisamos de um alinhamento" |
| **Discussão** | discutir, conversar, falar sobre, tratar | "Podemos conversar sobre isso?" |

#### Padrões de Contexto Identificados

Além das palavras-chave, o assistente analisa padrões contextuais:

| Padrão | Descrição | Exemplo |
|--------|-----------|---------|
| **Pergunta de disponibilidade** | Frases interrogativas sobre horários | "Você tem tempo na quinta?" |
| **Proposta de horário** | Menção de datas ou horários específicos | "Que tal terça às 14h?" |
| **Solicitação de confirmação** | Pedido para confirmar presença | "Confirma sua participação?" |
| **Menção de participantes** | Referência a outras pessoas | "Vamos incluir o time de vendas" |
| **Indicação de duração** | Tempo estimado da reunião | "Será uma reunião rápida de 30 min" |
| **Local ou plataforma** | Menção de onde será | "Via Zoom", "Na sala de reuniões" |

### Fluxo de Proposta de Criação de Evento

Quando o assistente detecta uma menção de reunião em um email, ele inicia automaticamente o fluxo de proposta:

```
┌─────────────────────────────────────────────────────────────────┐
│         FLUXO DE CRIAÇÃO DE EVENTO A PARTIR DE EMAIL            │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │   Email     │
    │  recebido   │
    └──────┬──────┘
           │
           │ 1. Assistente analisa conteúdo
           ▼
    ┌─────────────┐
    │  Detecta    │
    │  menção de  │
    │  reunião?   │
    └──────┬──────┘
           │
           │ Sim
           ▼
    ┌─────────────┐
    │  Extrai     │
    │  detalhes:  │
    │  - Assunto  │
    │  - Duração  │
    │  - Pessoas  │
    │  - Data     │
    └──────┬──────┘
           │
           │ 2. Consulta agenda
           ▼
    ┌─────────────┐
    │  Verifica   │
    │  horários   │
    │  livres     │
    └──────┬──────┘
           │
           │ 3. Gera proposta
           ▼
    ┌─────────────┐
    │  Apresenta  │
    │  sugestões  │
    │  ao usuário │
    └──────┬──────┘
           │
           │ 4. Aguarda confirmação
           ▼
    ┌─────────────┐
    │  Usuário    │
    │  confirma?  │
    └──────┬──────┘
           │
           │ Sim
           ▼
    ┌─────────────┐
    │  Cria       │
    │  evento no  │
    │  Calendar   │
    └─────────────┘
```

### Informações Extraídas Automaticamente

Quando uma reunião é detectada, o assistente tenta extrair automaticamente:

| Informação | Como é Extraída | Exemplo |
|------------|-----------------|---------|
| **Título/Assunto** | Contexto do email ou assunto | "Alinhamento de Projeto X" |
| **Participantes** | Remetente + mencionados | maria@empresa.com, joao@empresa.com |
| **Duração estimada** | Menção explícita ou padrão (1h) | "30 minutos", "1 hora" |
| **Data sugerida** | Menção no email ou próximos dias | "quinta-feira", "semana que vem" |
| **Urgência** | Tom do email e palavras-chave | "urgente", "assim que possível" |
| **Plataforma** | Menção de ferramenta | "Zoom", "Google Meet", "presencial" |

---

## Passo a Passo: Criando Evento a Partir de Email

### Passo 1: Identificar Email com Menção de Reunião

Ao processar seus emails, o assistente automaticamente destaca aqueles que mencionam reuniões:

```
👤 Você: Mostre meus emails não lidos

🤖 Assistente:
📧 **Você tem 5 emails não lidos:**

1. 📌 **Maria Santos** - "Alinhamento do Projeto Alpha"
   📝 Solicita reunião para discutir próximos passos
   🗓️ **Detectada menção de reunião**
   
2. 📌 **João Silva** - "Relatório Mensal"
   📝 Envia relatório para revisão
   
3. 📌 **Cliente ABC** - "Proposta de Parceria"
   📝 Quer agendar call para apresentação
   🗓️ **Detectada menção de reunião**

4. 📌 **RH** - "Atualização de Benefícios"
   📝 Informativo sobre novos benefícios

5. 📌 **Pedro Costa** - "Dúvida técnica"
   📝 Pergunta sobre implementação

💡 2 emails mencionam reuniões. Quer que eu sugira horários?
```

---

### Passo 2: Solicitar Proposta de Evento

Você pode pedir ao assistente para criar um evento baseado no email:

**Comandos aceitos:**

```
Crie um evento baseado no email da Maria
```

```
Agende a reunião que o cliente ABC pediu
```

```
Transforme esse email em evento na minha agenda
```

```
O email menciona reunião, quando posso agendar?
```

---

### Passo 3: Revisar Proposta do Assistente

O assistente apresentará uma proposta detalhada:

```
👤 Você: Crie um evento baseado no email da Maria Santos

🤖 Assistente:
📧 **Análise do Email:**

**De:** Maria Santos <maria@empresa.com>
**Assunto:** Alinhamento do Projeto Alpha
**Trecho relevante:** "Podemos marcar uma reunião de 1 hora esta semana 
para alinhar os próximos passos do projeto?"

---

📅 **Proposta de Evento:**

| Campo | Valor Sugerido |
|-------|----------------|
| **Título** | Alinhamento do Projeto Alpha |
| **Duração** | 1 hora |
| **Participantes** | maria@empresa.com |
| **Descrição** | Discussão sobre próximos passos do projeto |

---

🕐 **Melhores Horários Disponíveis:**

| Data | Horário | Qualidade | Contexto |
|------|---------|-----------|----------|
| Ter, 21/01 | 10:00 - 11:00 | ⭐ Ideal | Manhã livre, após Daily |
| Qua, 22/01 | 14:00 - 15:00 | ⭐ Ideal | Tarde tranquila |
| Qui, 23/01 | 09:00 - 10:00 | 👍 Bom | Início do dia |
| Qui, 23/01 | 15:00 - 16:00 | 👍 Bom | Após almoço |

---

**O que você gostaria de fazer?**

1️⃣ Criar evento no horário ideal (Ter 10:00)
2️⃣ Escolher outro horário
3️⃣ Modificar detalhes do evento
4️⃣ Cancelar
```

---

### Passo 4: Confirmar ou Ajustar

#### Opção A: Aceitar Sugestão

```
👤 Você: Crie no horário ideal

🤖 Assistente:
📅 **Confirmar criação do evento?**

**📌 Título:** Alinhamento do Projeto Alpha
**📅 Data:** Terça-feira, 21/01/2024
**🕐 Horário:** 10:00 - 11:00 (1 hora)
**👥 Participantes:** maria@empresa.com
**📝 Descrição:** Discussão sobre próximos passos do projeto

✅ Horário está **disponível** na sua agenda.

[✅ Confirmar] [✏️ Editar] [❌ Cancelar]
```

#### Opção B: Escolher Outro Horário

```
👤 Você: Prefiro quinta à tarde

🤖 Assistente:
📅 **Horários disponíveis na quinta-feira à tarde:**

| Horário | Qualidade | Contexto |
|---------|-----------|----------|
| 14:00 - 15:00 | 👍 Bom | Após almoço |
| 15:00 - 16:00 | 👍 Bom | Meio da tarde |
| 16:00 - 17:00 | ⚠️ Possível | Final do dia |

Qual horário você prefere?
```

#### Opção C: Modificar Detalhes

```
👤 Você: Mude o título para "Sync Projeto Alpha" e adicione o João

🤖 Assistente:
✅ **Detalhes atualizados:**

| Campo | Valor Anterior | Novo Valor |
|-------|----------------|------------|
| Título | Alinhamento do Projeto Alpha | Sync Projeto Alpha |
| Participantes | maria@empresa.com | maria@empresa.com, joao@empresa.com |

Confirma a criação com essas alterações?
```

---

### Passo 5: Evento Criado

Após confirmação, o assistente cria o evento:

```
🤖 Assistente:
✅ **Evento criado com sucesso!**

📅 **Sync Projeto Alpha**
🗓️ Terça-feira, 21/01/2024
🕐 10:00 - 11:00
👥 maria@empresa.com, joao@empresa.com

📧 Convites enviados para os participantes.

💡 **Próximos passos sugeridos:**
- Responder o email da Maria confirmando o horário
- Preparar pauta para a reunião

Quer que eu prepare um rascunho de resposta para a Maria?
```

---

## Exemplos de Interação Completos

### Exemplo 1: Email Direto Solicitando Reunião

**Email recebido:**
```
De: cliente@empresa.com
Assunto: Apresentação da Proposta

Olá,

Gostaria de agendar uma videoconferência de 30 minutos para 
apresentar nossa proposta de parceria. Você teria disponibilidade 
na próxima semana?

Aguardo retorno.
```

**Interação:**
```
👤 Você: Processe o email do cliente sobre a proposta

🤖 Assistente:
📧 **Análise do Email:**

🗓️ **Reunião detectada!**

| Informação | Valor Extraído |
|------------|----------------|
| Solicitante | cliente@empresa.com |
| Tipo | Videoconferência |
| Duração | 30 minutos |
| Período | Próxima semana |
| Assunto | Apresentação de proposta de parceria |

📅 **Melhores horários na próxima semana:**

| Data | Horário | Qualidade |
|------|---------|-----------|
| Seg, 27/01 | 10:00 - 10:30 | ⭐ Ideal |
| Ter, 28/01 | 14:00 - 14:30 | ⭐ Ideal |
| Qua, 29/01 | 11:00 - 11:30 | 👍 Bom |

💡 Quer que eu crie o evento e prepare uma resposta para o cliente?
```

---

### Exemplo 2: Email com Data Específica

**Email recebido:**
```
De: gestor@empresa.com
Assunto: 1:1 Semanal

Vamos manter nosso 1:1 toda quinta às 15h?
Pode ser de 1 hora.
```

**Interação:**
```
👤 Você: O email do gestor pede uma reunião recorrente

🤖 Assistente:
📧 **Análise do Email:**

🗓️ **Reunião recorrente detectada!**

| Informação | Valor Extraído |
|------------|----------------|
| Tipo | 1:1 (reunião individual) |
| Frequência | Semanal |
| Dia | Quinta-feira |
| Horário | 15:00 |
| Duração | 1 hora |

📅 **Verificando disponibilidade nas próximas quintas às 15h:**

| Data | Status |
|------|--------|
| Qui, 23/01 | ✅ Disponível |
| Qui, 30/01 | ✅ Disponível |
| Qui, 06/02 | ⚠️ Conflito (Workshop) |
| Qui, 13/02 | ✅ Disponível |

⚠️ **Alerta:** Há um conflito em 06/02 com "Workshop de Vendas".

**Opções:**
1️⃣ Criar evento recorrente (ajustar manualmente o conflito)
2️⃣ Criar apenas para as datas disponíveis
3️⃣ Sugerir horário alternativo ao gestor

O que você prefere?
```

---

### Exemplo 3: Email com Múltiplos Participantes

**Email recebido:**
```
De: coordenador@empresa.com
Assunto: Kickoff do Novo Projeto

Pessoal,

Precisamos fazer o kickoff do novo projeto. Participantes: 
Ana, Bruno, Carla e eu. Sugiro 2 horas na próxima semana.

Quem organiza?
```

**Interação:**
```
👤 Você: Organize a reunião de kickoff mencionada no email

🤖 Assistente:
📧 **Análise do Email:**

🗓️ **Reunião de equipe detectada!**

| Informação | Valor Extraído |
|------------|----------------|
| Tipo | Kickoff de projeto |
| Duração | 2 horas |
| Participantes | coordenador@empresa.com, ana@empresa.com, bruno@empresa.com, carla@empresa.com |
| Período | Próxima semana |

📅 **Buscando blocos de 2 horas na próxima semana...**

| Data | Horário | Qualidade | Observação |
|------|---------|-----------|------------|
| Seg, 27/01 | 09:00 - 11:00 | ⭐ Ideal | Início de semana, todos frescos |
| Ter, 28/01 | 14:00 - 16:00 | 👍 Bom | Tarde livre |
| Qua, 29/01 | 10:00 - 12:00 | 👍 Bom | Manhã produtiva |

⚠️ **Nota:** Não tenho acesso às agendas dos outros participantes.
Recomendo confirmar disponibilidade antes de criar o evento.

**Ações disponíveis:**
1️⃣ Criar evento e enviar convites
2️⃣ Preparar email perguntando disponibilidade
3️⃣ Criar evento provisório (tentativa)

O que você prefere?
```

---

## Prompt para Detecção de Reuniões em Emails

O assistente utiliza internamente o seguinte prompt para detectar e extrair informações de reuniões:

```markdown
Analise o email abaixo e identifique se há menção ou solicitação de reunião.

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

Se houver menção de reunião, extraia:
1. Tipo de reunião (1:1, equipe, cliente, apresentação, etc.)
2. Duração estimada (se mencionada, ou sugira baseado no contexto)
3. Participantes (remetente + mencionados)
4. Data/período sugerido (se mencionado)
5. Assunto/pauta da reunião
6. Urgência (alta/média/baixa)
7. Plataforma preferida (se mencionada)

Se NÃO houver menção de reunião, responda: "Nenhuma reunião detectada"

Formato de resposta:
- meeting_detected: true/false
- meeting_type: string
- duration_minutes: number
- participants: array
- suggested_date: string ou null
- subject: string
- urgency: high/medium/low
- platform: string ou null
- confidence: high/medium/low
```

---

## Integração com Fluxo de Emails

A detecção de reuniões se integra naturalmente com o processamento de emails:

### Durante o Resumo de Emails

Quando você solicita um resumo dos emails, reuniões são destacadas:

```
👤 Você: Resumo dos meus emails de hoje

🤖 Assistente:
📧 **Resumo de 8 emails recebidos hoje:**

**📌 Ações Necessárias (3):**
1. Cliente XYZ - Aprovação de orçamento 🗓️ *Menciona reunião*
2. Equipe - Revisão de código
3. Fornecedor - Confirmação de entrega

**📋 Informativos (4):**
4. Newsletter semanal
5. Atualização de sistema
6. Convite para webinar 🗓️ *Menciona reunião*
7. Relatório automático

**⏳ Aguardando Resposta (1):**
8. Parceiro - Follow-up de proposta 🗓️ *Menciona reunião*

---

🗓️ **3 emails mencionam reuniões:**
- Cliente XYZ quer call de alinhamento
- Webinar dia 25/01 às 10h
- Parceiro sugere reunião presencial

💡 Quer que eu proponha horários para essas reuniões?
```

### Ação Rápida de Agendamento

Você pode agendar diretamente a partir do resumo:

```
👤 Você: Agende a reunião com o Cliente XYZ

🤖 Assistente:
📧 **Processando email do Cliente XYZ...**

[Fluxo de criação de evento continua...]
```

---

## Troubleshooting: Problemas com Detecção de Reuniões

### "Assistente não detectou reunião no email"

**Sintomas:**
- Email claramente pede reunião mas não foi identificado
- Ícone de calendário não aparece no resumo

**Soluções:**

1. **Verificar idioma:**
   - O assistente detecta melhor em português e inglês
   - Emails em outros idiomas podem ter menor precisão

2. **Solicitar análise explícita:**
   ```
   Analise se este email menciona reunião: [colar email]
   ```

3. **Usar palavras-chave diretas:**
   - Se você sabe que há reunião, peça diretamente:
   ```
   Crie evento baseado neste email
   ```

---

### "Informações extraídas estão incorretas"

**Sintomas:**
- Duração errada
- Participantes faltando
- Data incorreta

**Soluções:**

1. **Corrigir durante a proposta:**
   ```
   A duração é 2 horas, não 1 hora
   ```

2. **Adicionar informações:**
   ```
   Adicione também pedro@empresa.com como participante
   ```

3. **Fornecer contexto:**
   ```
   Esta reunião é sobre o projeto X, não Y
   ```

---

### "Muitos falsos positivos"

**Sintomas:**
- Emails sem reunião são marcados como tendo reunião
- Menções casuais são interpretadas como solicitações

**Soluções:**

1. **Ignorar detecção:**
   - Simplesmente não aja sobre a sugestão

2. **Feedback ao assistente:**
   ```
   Este email não pede reunião, apenas menciona uma passada
   ```

---

## Verificação: Criação de Evento a Partir de Email

Adicione estes itens ao seu checklist de validação:

### ✅ Checklist - Detecção de Reuniões

- [ ] Assistente detecta menção de reunião em emails
- [ ] Palavras-chave como "reunião", "agendar", "call" são identificadas
- [ ] Informações são extraídas corretamente (duração, participantes)
- [ ] Proposta de evento é apresentada com horários disponíveis
- [ ] Consigo modificar detalhes antes de criar o evento
- [ ] Evento é criado corretamente no Google Calendar
- [ ] Convites são enviados aos participantes

---

## Comandos Rápidos - Criação de Evento

| Comando | Ação |
|---------|------|
| `Crie evento do email de [nome]` | Cria evento baseado no email |
| `Agende a reunião mencionada` | Processa último email com reunião |
| `Transforme em evento` | Converte email atual em evento |
| `Quando posso agendar isso?` | Sugere horários para reunião do email |
| `Detecte reuniões nos emails` | Lista emails que mencionam reuniões |

---

*Validates: Requirements 11.5*

---

## Configuração Completa de Preferências de Agendamento

Para que o assistente sugira horários verdadeiramente alinhados com seu estilo de trabalho, é essencial configurar suas preferências de agendamento. Esta seção detalha todas as opções de personalização disponíveis.

### Por que Configurar Preferências?

Sem configuração, o assistente usa valores padrão que podem não refletir sua realidade:

| Aspecto | Padrão | Problema Potencial |
|---------|--------|-------------------|
| Horário de trabalho | 08:00 - 18:00 | Pode sugerir reuniões às 8h se você começa às 9h |
| Duração de reunião | 1 hora | Suas reuniões podem ser tipicamente de 30 min |
| Buffer entre reuniões | 0 minutos | Sem tempo para deslocamento ou preparação |
| Horário de almoço | Não definido | Reuniões podem ser sugeridas às 12h |
| Dias de foco | Nenhum | Reuniões em todos os dias da semana |

**Com preferências configuradas**, o assistente:
- ✅ Sugere apenas horários dentro do seu expediente
- ✅ Respeita seu horário de almoço
- ✅ Considera tempo de buffer entre reuniões
- ✅ Evita dias reservados para trabalho focado
- ✅ Usa durações padrão adequadas ao seu contexto

---

### Configurando Horários Preferidos para Reuniões

O assistente permite definir faixas de horário preferenciais para diferentes tipos de reuniões.

#### Sintaxe de Configuração

```
Configure minhas preferências de horário:
- Reuniões preferencialmente das [hora_início] às [hora_fim]
- Evitar reuniões [período/dia]
```

#### Exemplos Práticos

**Exemplo 1: Preferência por manhãs**
```
👤 Você: Configure: prefiro reuniões de manhã, entre 9h e 12h

🤖 Assistente:
✅ **Preferência de horário configurada!**

| Configuração | Valor |
|--------------|-------|
| Horário preferido | 09:00 - 12:00 |
| Prioridade | Alta para manhãs |

Nas próximas sugestões, horários matutinos serão priorizados.
```

**Exemplo 2: Diferentes preferências por tipo de reunião**
```
👤 Você: Configure minhas preferências:
         - Reuniões internas: manhã (9h-12h)
         - Reuniões com clientes: tarde (14h-17h)
         - 1:1s: início do dia (9h-10h)

🤖 Assistente:
✅ **Preferências por tipo de reunião configuradas!**

| Tipo de Reunião | Horário Preferido |
|-----------------|-------------------|
| Reuniões internas | 09:00 - 12:00 |
| Reuniões com clientes | 14:00 - 17:00 |
| 1:1s | 09:00 - 10:00 |

Ao sugerir horários, considerarei o tipo de reunião.
```

**Exemplo 3: Evitar horários específicos**
```
👤 Você: Nunca sugira reuniões entre 12h e 14h (meu horário de almoço e descanso)

🤖 Assistente:
✅ **Horário bloqueado configurado!**

| Configuração | Valor |
|--------------|-------|
| Horário bloqueado | 12:00 - 14:00 |
| Motivo | Almoço e descanso |

Este horário será excluído de todas as sugestões.
```

#### Tabela de Horários Preferidos Comuns

| Perfil | Configuração Sugerida |
|--------|----------------------|
| **Early Bird** | Reuniões das 8h às 11h, foco à tarde |
| **Night Owl** | Reuniões das 14h às 18h, foco de manhã |
| **Gestor** | 1:1s de manhã, reuniões de equipe à tarde |
| **Desenvolvedor** | Reuniões apenas das 14h às 16h, resto é foco |
| **Vendedor** | Calls com clientes das 10h às 12h e 15h às 17h |

---

### Configurando Duração Padrão de Reuniões

Defina durações padrão para que o assistente sugira horários com o tempo adequado.

#### Sintaxe de Configuração

```
Configure duração padrão de reuniões: [duração]
```

ou

```
Configure durações por tipo:
- [tipo]: [duração]
```

#### Exemplos Práticos

**Exemplo 1: Duração padrão única**
```
👤 Você: Configure: minhas reuniões geralmente duram 30 minutos

🤖 Assistente:
✅ **Duração padrão configurada!**

| Configuração | Valor |
|--------------|-------|
| Duração padrão | 30 minutos |

Ao sugerir horários, buscarei slots de 30 minutos por padrão.
Você pode especificar outra duração a qualquer momento.
```

**Exemplo 2: Durações por tipo de reunião**
```
👤 Você: Configure durações padrão:
         - Daily/Standup: 15 minutos
         - 1:1: 30 minutos
         - Reunião de equipe: 1 hora
         - Workshop/Treinamento: 2 horas
         - Apresentação para cliente: 1 hora

🤖 Assistente:
✅ **Durações por tipo configuradas!**

| Tipo de Reunião | Duração Padrão |
|-----------------|----------------|
| Daily/Standup | 15 min |
| 1:1 | 30 min |
| Reunião de equipe | 1h |
| Workshop/Treinamento | 2h |
| Apresentação para cliente | 1h |

Ao criar eventos, usarei essas durações automaticamente.
```

**Exemplo 3: Duração máxima**
```
👤 Você: Nunca sugira reuniões com mais de 1 hora

🤖 Assistente:
✅ **Limite de duração configurado!**

| Configuração | Valor |
|--------------|-------|
| Duração máxima | 1 hora |

Se uma reunião precisar de mais tempo, sugerirei dividir em sessões.
```

#### Durações Recomendadas por Contexto

| Tipo de Reunião | Duração Recomendada | Justificativa |
|-----------------|---------------------|---------------|
| Daily Standup | 15 min | Atualização rápida, em pé |
| 1:1 | 30 min | Tempo suficiente para conexão |
| Brainstorming | 45 min | Criatividade tem limite |
| Reunião de decisão | 30 min | Foco em resolver |
| Apresentação | 45-60 min | Inclui Q&A |
| Workshop | 90-120 min | Com pausas |
| Entrevista | 45-60 min | Avaliação completa |

---

### Configurando Buffer Entre Reuniões

O buffer é o tempo mínimo entre uma reunião e outra, essencial para:
- Deslocamento entre salas/locais
- Preparação para a próxima reunião
- Anotações e follow-ups da reunião anterior
- Descanso mental

#### Sintaxe de Configuração

```
Configure buffer entre reuniões: [minutos] minutos
```

#### Exemplos Práticos

**Exemplo 1: Buffer padrão**
```
👤 Você: Configure: preciso de 15 minutos entre reuniões

🤖 Assistente:
✅ **Buffer entre reuniões configurado!**

| Configuração | Valor |
|--------------|-------|
| Buffer mínimo | 15 minutos |

Ao sugerir horários, garantirei 15 min livres antes e depois.

**Exemplo:**
Se você tem reunião das 10:00-11:00, o próximo slot sugerido será a partir das 11:15.
```

**Exemplo 2: Buffer variável por contexto**
```
👤 Você: Configure buffers:
         - Entre reuniões virtuais: 10 minutos
         - Entre reuniões presenciais: 30 minutos
         - Antes de apresentações importantes: 15 minutos

🤖 Assistente:
✅ **Buffers contextuais configurados!**

| Contexto | Buffer |
|----------|--------|
| Reuniões virtuais | 10 min |
| Reuniões presenciais | 30 min |
| Antes de apresentações | 15 min |

Considerarei o tipo de reunião ao calcular intervalos.
```

**Exemplo 3: Sem buffer (não recomendado)**
```
👤 Você: Não preciso de buffer entre reuniões

🤖 Assistente:
⚠️ **Buffer removido**

| Configuração | Valor |
|--------------|-------|
| Buffer mínimo | 0 minutos |

**Atenção:** Reuniões consecutivas podem causar:
- Atrasos em cascata
- Fadiga de reuniões
- Falta de tempo para preparação

Recomendo pelo menos 5 minutos entre reuniões.
Quer manter sem buffer mesmo assim?
```

#### Recomendações de Buffer

| Cenário | Buffer Recomendado |
|---------|-------------------|
| Trabalho 100% remoto | 5-10 min |
| Híbrido (mesmo prédio) | 10-15 min |
| Presencial (locais diferentes) | 20-30 min |
| Antes de reuniões importantes | 15 min extra |
| Após reuniões longas (>1h) | 15 min extra |

---

### Configurando Horário de Trabalho

Defina seu expediente para que o assistente não sugira reuniões fora do horário.

#### Sintaxe de Configuração

```
Configure meu horário de trabalho: [hora_início] às [hora_fim], [dias]
```

#### Exemplos Práticos

**Exemplo 1: Expediente padrão**
```
👤 Você: Meu horário de trabalho é das 9h às 18h, de segunda a sexta

🤖 Assistente:
✅ **Horário de trabalho configurado!**

| Configuração | Valor |
|--------------|-------|
| Início | 09:00 |
| Fim | 18:00 |
| Dias | Segunda a Sexta |

Reuniões só serão sugeridas dentro deste horário.
```

**Exemplo 2: Horário flexível**
```
👤 Você: Configure meu horário:
         - Segunda a quinta: 8h às 17h
         - Sexta: 8h às 14h (short friday)

🤖 Assistente:
✅ **Horário flexível configurado!**

| Dia | Horário |
|-----|---------|
| Segunda | 08:00 - 17:00 |
| Terça | 08:00 - 17:00 |
| Quarta | 08:00 - 17:00 |
| Quinta | 08:00 - 17:00 |
| Sexta | 08:00 - 14:00 |
| Sábado/Domingo | Indisponível |

Sextas à tarde não terão sugestões de reunião.
```

**Exemplo 3: Trabalho em turnos**
```
👤 Você: Trabalho em turnos alternados:
         - Semanas ímpares: 6h às 14h
         - Semanas pares: 14h às 22h

🤖 Assistente:
✅ **Turnos configurados!**

| Semana | Horário |
|--------|---------|
| Ímpares | 06:00 - 14:00 |
| Pares | 14:00 - 22:00 |

⚠️ **Nota:** Precisarei que você me informe quando mudar de turno,
ou posso verificar automaticamente pela semana do ano.
```

---

### Configurando Dias de Foco (Sem Reuniões)

Reserve dias inteiros para trabalho focado, sem interrupções de reuniões.

#### Sintaxe de Configuração

```
Configure [dia] como dia de foco / sem reuniões
```

#### Exemplos Práticos

**Exemplo 1: Um dia de foco**
```
👤 Você: Sexta-feira é meu dia de foco, sem reuniões

🤖 Assistente:
✅ **Dia de foco configurado!**

| Configuração | Valor |
|--------------|-------|
| Dia de foco | Sexta-feira |
| Reuniões permitidas | Não |

Sextas-feiras serão excluídas de todas as sugestões de horário.

💡 **Dica:** Crie um evento recorrente "Dia de Foco" para que
outros também vejam sua indisponibilidade.
```

**Exemplo 2: Múltiplos períodos de foco**
```
👤 Você: Configure períodos de foco:
         - Terça de manhã (9h-12h): código
         - Quinta à tarde (14h-18h): planejamento
         - Sexta o dia todo: trabalho profundo

🤖 Assistente:
✅ **Períodos de foco configurados!**

| Período | Horário | Atividade |
|---------|---------|-----------|
| Terça manhã | 09:00 - 12:00 | Código |
| Quinta tarde | 14:00 - 18:00 | Planejamento |
| Sexta | Dia todo | Trabalho profundo |

Esses períodos serão protegidos nas sugestões de horário.
```

**Exemplo 3: Exceções para dias de foco**
```
👤 Você: Sexta é dia de foco, mas aceito reuniões urgentes com clientes

🤖 Assistente:
✅ **Dia de foco com exceção configurado!**

| Configuração | Valor |
|--------------|-------|
| Dia de foco | Sexta-feira |
| Exceção | Reuniões urgentes com clientes |

Ao sugerir horários na sexta, perguntarei se é urgente/cliente.
```

---

### Configuração Completa: Exemplo Integrado

Veja como configurar todas as preferências de uma vez:

```
👤 Você: Configure minhas preferências de agendamento completas:

**Horário de trabalho:**
- Segunda a quinta: 9h às 18h
- Sexta: 9h às 15h

**Horário de almoço:** 12h às 13h30

**Preferências de reunião:**
- Horário preferido: manhã (9h-12h)
- Duração padrão: 30 minutos
- Buffer entre reuniões: 15 minutos

**Dias especiais:**
- Quarta de manhã: foco (sem reuniões)
- Sexta: apenas reuniões internas

**Durações por tipo:**
- Daily: 15 min
- 1:1: 30 min
- Reunião de equipe: 45 min

🤖 Assistente:
✅ **Preferências completas configuradas!**

### 📋 Resumo das Suas Preferências

**Horário de Trabalho:**
| Dia | Horário | Observação |
|-----|---------|------------|
| Segunda | 09:00 - 18:00 | Normal |
| Terça | 09:00 - 18:00 | Normal |
| Quarta | 09:00 - 18:00 | Manhã = foco |
| Quinta | 09:00 - 18:00 | Normal |
| Sexta | 09:00 - 15:00 | Apenas interno |

**Bloqueios:**
| Período | Motivo |
|---------|--------|
| 12:00 - 13:30 | Almoço |
| Quarta 09:00 - 12:00 | Foco |

**Reuniões:**
| Configuração | Valor |
|--------------|-------|
| Horário preferido | 09:00 - 12:00 |
| Duração padrão | 30 min |
| Buffer | 15 min |

**Durações por Tipo:**
| Tipo | Duração |
|------|---------|
| Daily | 15 min |
| 1:1 | 30 min |
| Equipe | 45 min |

---

Suas preferências estão salvas e serão aplicadas em todas as sugestões.

💡 Para alterar qualquer configuração, basta me informar a mudança.
```

---

### Visualizando e Editando Preferências

#### Ver Preferências Atuais

```
👤 Você: Mostre minhas preferências de agendamento

🤖 Assistente:
📋 **Suas Preferências de Agendamento**

**Horário de Trabalho:**
- Segunda a Quinta: 09:00 - 18:00
- Sexta: 09:00 - 15:00

**Bloqueios:**
- Almoço: 12:00 - 13:30
- Foco: Quarta manhã

**Reuniões:**
- Horário preferido: Manhã (09:00 - 12:00)
- Duração padrão: 30 minutos
- Buffer: 15 minutos

**Durações por Tipo:**
- Daily: 15 min | 1:1: 30 min | Equipe: 45 min

💡 Para alterar, diga "Configure [preferência]: [novo valor]"
```

#### Editar Preferência Específica

```
👤 Você: Mude o buffer para 10 minutos

🤖 Assistente:
✅ **Preferência atualizada!**

| Configuração | Anterior | Novo |
|--------------|----------|------|
| Buffer | 15 min | 10 min |

Próximas sugestões usarão buffer de 10 minutos.
```

#### Resetar Preferências

```
👤 Você: Resete minhas preferências de agendamento

🤖 Assistente:
⚠️ **Confirma reset das preferências?**

Isso removerá:
- Horário de trabalho personalizado
- Bloqueios configurados
- Preferências de reunião
- Durações por tipo

Valores padrão serão restaurados.

[✅ Confirmar Reset] [❌ Cancelar]
```

---

### Comandos Rápidos para Preferências

| Comando | Ação |
|---------|------|
| `Mostre minhas preferências` | Exibe configurações atuais |
| `Configure horário: 9h-18h` | Define horário de trabalho |
| `Configure almoço: 12h-13h` | Define horário de almoço |
| `Configure buffer: 15 min` | Define intervalo entre reuniões |
| `Configure duração: 30 min` | Define duração padrão |
| `Configure foco: sexta` | Define dia sem reuniões |
| `Resete preferências` | Volta aos valores padrão |

---

### Dicas para Configuração Efetiva

#### ✅ Boas Práticas

1. **Seja realista:**
   - Configure horários que você realmente pratica
   - Não adianta configurar 8h se você nunca está disponível antes das 9h

2. **Proteja seu tempo de foco:**
   - Reserve pelo menos um período por semana sem reuniões
   - Bloqueie na agenda para que outros também vejam

3. **Considere fusos horários:**
   - Se trabalha com equipes globais, ajuste preferências
   - Deixe janelas para calls internacionais

4. **Revise periodicamente:**
   - Preferências podem mudar com novos projetos
   - Revise a cada trimestre

5. **Sincronize com a agenda:**
   - Crie eventos recorrentes para bloqueios
   - Isso ajuda outros a respeitarem seu tempo

#### ⚠️ Erros Comuns

| Erro | Problema | Solução |
|------|----------|---------|
| Buffer muito curto | Atrasos em cascata | Mínimo 5-10 min |
| Sem horário de almoço | Reuniões no almoço | Configure explicitamente |
| Muitos dias de foco | Difícil agendar | Máximo 1-2 dias/semana |
| Horário muito restrito | Poucas opções | Seja flexível em alguns dias |

---

*Validates: Requirements 11.6*

---

## Troubleshooting: Problemas Comuns

### 📊 Problemas com Análise de Agenda

#### "Análise não mostra todos os eventos"

**Sintomas:**
- Alguns eventos não aparecem no resumo
- Eventos de calendários secundários ausentes

**Soluções:**

1. **Verificar calendário consultado:**
   - O assistente acessa o calendário principal por padrão
   - Especifique: "Mostre eventos de todos os meus calendários"

2. **Verificar período:**
   - Confirme que está pedindo o dia correto
   - Use datas específicas: "Agenda de 21/01"

3. **Reconectar integração:**
   - Se persistir, reconecte o Google Calendar

---

#### "Classificação do dia parece incorreta"

**Sintomas:**
- Dia classificado como "tranquilo" mas você se sente sobrecarregado
- Métricas não refletem a realidade

**Soluções:**

1. **Considerar eventos não registrados:**
   - Tarefas e trabalho focado não aparecem como eventos
   - Adicione blocos de "tempo focado" na agenda

2. **Ajustar critérios:**
   - Informe suas preferências: "Considero mais de 3 reuniões como dia cheio"

---

### 🕐 Problemas com Sugestões de Horários

#### "Sugestões não consideram minhas preferências"

**Sintomas:**
- Horários sugeridos em momentos que você não gosta
- Não respeita seu horário de almoço

**Soluções:**

1. **Configurar preferências explicitamente:**
   ```
   Configure: prefiro reuniões de manhã, almoço das 12h às 13h
   ```

2. **Bloquear horários na agenda:**
   - Crie eventos recorrentes para horários protegidos
   - Ex: "Almoço" das 12h às 13h todos os dias

---

#### "Não encontra horários disponíveis"

**Sintomas:**
- Assistente diz que não há horários livres
- Você sabe que tem tempo disponível

**Soluções:**

1. **Ampliar período de busca:**
   ```
   Busque horários nas próximas 2 semanas
   ```

2. **Reduzir duração:**
   ```
   Preciso de apenas 30 minutos, tem opções?
   ```

3. **Verificar eventos bloqueadores:**
   - Eventos de dia inteiro podem bloquear sugestões
   - Verifique se há eventos "ocupado" escondidos

---

#### "Sugestões em horários fora do expediente"

**Sintomas:**
- Horários sugeridos às 7h ou 19h
- Finais de semana aparecem como opção

**Soluções:**

1. **Definir horário de trabalho:**
   ```
   Meu expediente é das 9h às 18h, de segunda a sexta
   ```

2. **Bloquear horários pessoais:**
   - Crie eventos recorrentes fora do expediente

---

### 🔄 Problemas de Integração

#### "Erro ao acessar agenda"

**Sintomas:**
- Mensagem de erro ao solicitar análise
- "Não foi possível acessar sua agenda"

**Soluções:**

1. **Verificar conexão:**
   - Acesse https://calendar.google.com diretamente
   - Confirme que o calendário está funcionando

2. **Reconectar OAuth:**
   - Vá em Configurações > Integrações
   - Desconecte e reconecte Google Calendar

3. **Verificar permissões:**
   - Confirme que autorizou `calendar.readonly`

---

## Verificação: Organização de Agenda Configurada?

Use este checklist para confirmar que tudo está funcionando:

### ✅ Checklist de Validação

**Análise de Agenda:**
- [ ] Solicitei briefing do dia e recebi resumo estruturado
- [ ] O resumo inclui visão geral, compromissos e blocos livres
- [ ] Alertas de conflitos são exibidos quando existem
- [ ] Sugestões de preparação aparecem para reuniões importantes

**Sugestão de Horários:**
- [ ] Solicitei sugestões de horários para reunião
- [ ] Recebi lista organizada por qualidade (ideal/bom/possível)
- [ ] Contexto de cada horário é explicado
- [ ] Consegui agendar evento a partir de uma sugestão

**Preferências:**
- [ ] Configurei minhas preferências de agendamento
- [ ] Sugestões respeitam horário de almoço
- [ ] Sugestões consideram meu horário preferido

**Integração com Emails:**
- [ ] Testei detectar reunião mencionada em email
- [ ] Assistente sugeriu horários baseado no email

---

## Comandos Rápidos de Referência

| Comando | Ação |
|---------|------|
| `/briefing` | Resumo executivo do dia |
| `/agenda` | Lista de eventos de hoje |
| `/agenda semana` | Visão geral da semana |
| `/sugerir 1h` | Sugere horários para reunião de 1h |
| `/livre amanhã` | Mostra horários livres amanhã |
| `/conflitos` | Detecta sobreposições na agenda |

---

## Boas Práticas

### ✅ Recomendações

1. **Comece o dia com briefing:**
   - Execute `/briefing` toda manhã
   - Revise alertas e prepare-se para reuniões importantes

2. **Bloqueie tempo para foco:**
   - Crie eventos de "Tempo Focado" na agenda
   - O assistente respeitará esses blocos nas sugestões

3. **Configure preferências uma vez:**
   - Defina horário de trabalho, almoço e preferências
   - As sugestões serão mais precisas

4. **Use sugestões para propor horários:**
   - Ao agendar com externos, peça sugestões primeiro
   - Proponha os horários "ideais" ao outro participante

5. **Revise a semana no domingo:**
   - Peça visão geral da semana
   - Identifique e resolva conflitos antecipadamente

### ⚠️ Limitações

| Limitação | Descrição | Alternativa |
|-----------|-----------|-------------|
| Calendários secundários | Acesso pode ser limitado | Especifique o calendário |
| Eventos privados | Detalhes podem não aparecer | Verifique configurações de privacidade |
| Fusos horários | Pode haver confusão | Especifique o fuso quando relevante |
| Preferências de outros | Não considera agenda de participantes | Use ferramentas de agendamento colaborativo |

---

## Próximos Passos

Após dominar a organização inteligente de agenda:

1. ✅ Pratique solicitar briefings diários por uma semana
2. ✅ Configure suas preferências de agendamento completas (horários, durações, buffers)
3. ✅ Defina pelo menos um dia ou período de foco semanal
4. ✅ Teste a criação de eventos a partir de emails
5. 📚 Prossiga para o **Módulo 9: Rotinas Automatizadas**
6. 🔧 Configure briefing automático toda manhã (próximo módulo)
7. 🔗 Integre análise de agenda com processamento de emails

---

*Validates: Requirements 11.1, 11.3, 11.5, 11.6*
