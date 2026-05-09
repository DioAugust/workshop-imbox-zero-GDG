# Prompts para Organização de Agenda

## Visão Geral

Este documento contém templates de prompts para organização inteligente de agenda, incluindo resumos diários e templates para diferentes tipos de eventos. Os prompts estão otimizados para uso com o assistente de IA integrado ao Google Calendar.

**Objetivo:** Fornecer prompts prontos para uso que permitem obter resumos executivos da agenda e criar eventos bem estruturados para diferentes contextos.

**Quando usar:** Após completar a configuração do Módulo 8 (Organização Inteligente de Agenda).

---

## Índice de Prompts

| Categoria | Prompt | Descrição |
|-----------|--------|-----------|
| **Resumo** | Briefing Diário | Resumo executivo do dia com compromissos |
| **Resumo** | Visão Semanal | Panorama da semana com métricas |
| **Evento** | Reunião de Equipe | Template para reuniões de grupo |
| **Evento** | 1:1 Individual | Template para reuniões individuais |
| **Evento** | Workshop/Treinamento | Template para sessões de aprendizado |
| **Evento** | Tempo de Foco | Template para blocos de trabalho concentrado |
| **Evento** | Reunião com Cliente | Template para reuniões externas |
| **Evento** | Entrevista | Template para processos seletivos |

---

## Prompts de Resumo de Agenda

### Prompt 1: Briefing Diário Completo

**Comando para o assistente:**
```
Me dê um briefing completo do meu dia
```

**Variações aceitas:**
- "Resumo executivo de hoje"
- "Como está meu dia?"
- "Briefing da agenda"
- "/briefing"

**Prompt interno do sistema:**
```markdown
Analise a agenda do dia e forneça um resumo executivo completo.

Eventos de hoje:
---
{{events_list}}
---

### Estrutura do Resumo:

1. **Visão Geral**
   - Classificação do dia: ocupado/tranquilo/equilibrado
   - Total de eventos e horas em reuniões
   - Tempo livre disponível

2. **Compromissos por Período**
   - Manhã (até 12h): liste eventos com horário e duração
   - Tarde (12h-18h): liste eventos com horário e duração
   - Noite (após 18h): liste eventos se houver

3. **Destaques do Dia**
   - Reuniões que requerem preparação especial
   - Eventos com participantes importantes
   - Deadlines ou entregas

4. **Blocos Livres**
   - Horários disponíveis para trabalho focado
   - Sugestões de uso para cada bloco

5. **Alertas e Lembretes**
   - Conflitos de horário (se houver)
   - Preparações necessárias
   - Materiais a levar/preparar

Formato: Estruturado com emojis para fácil leitura
Tom: Profissional e motivador
```

**Formato esperado de resposta:**

```
☀️ **Briefing de Hoje** | Segunda-feira, 20/01/2024

---

## 📊 Visão Geral

| Métrica | Valor |
|---------|-------|
| Classificação | 🟡 Dia Moderado |
| Total de eventos | 5 reuniões |
| Tempo em reuniões | 4h30 |
| Tempo livre | 3h30 |

---

## 📋 Compromissos do Dia

### 🌅 Manhã
| Horário | Evento | Duração | Tipo |
|---------|--------|---------|------|
| 09:00 | Daily Standup | 30 min | 🔄 Rotina |
| 10:00 | Revisão de Código | 1h | 👥 Equipe |
| 11:30 | 1:1 com Ana | 30 min | 👤 Individual |

### 🌤️ Tarde
| Horário | Evento | Duração | Tipo |
|---------|--------|---------|------|
| 14:00 | Planning Sprint | 1h30 | 👥 Equipe |
| 16:00 | Call com Cliente XYZ | 1h | 🤝 Externo |

---

## ⭐ Destaques

**🎯 Reunião Principal:**
- **Call com Cliente XYZ (16:00)** - Apresentação de proposta
- Preparação sugerida: Revisar slides, confirmar números

**📌 Atenção Especial:**
- Planning de Sprint define próximas 2 semanas
- 1:1 com Ana: ela pediu para discutir promoção

---

## ⏰ Blocos Livres

| Horário | Duração | Sugestão de Uso |
|---------|---------|-----------------|
| 08:00 - 09:00 | 1h | ☕ Preparação do dia, emails |
| 12:00 - 14:00 | 2h | 🍽️ Almoço + preparar apresentação |
| 17:00 - 18:00 | 1h | 📝 Finalizar tarefas, planejar amanhã |

---

## ⚠️ Alertas

- ✅ Nenhum conflito de horário
- 📎 Lembrete: Levar proposta impressa para call das 16h
- 🔔 Ana confirmou 1:1 - prepare pontos sobre promoção

---

💪 **Tenha um ótimo dia!**
```

---

### Prompt 2: Visão Semanal com Métricas

**Comando para o assistente:**
```
Me dê uma visão geral da minha semana
```

**Variações aceitas:**
- "Como está minha semana?"
- "Resumo semanal"
- "Agenda da semana"
- "/agenda semana"

**Prompt interno do sistema:**
```markdown
Analise a agenda da semana e forneça uma visão panorâmica.

Eventos da semana:
---
{{weekly_events}}
---

### Estrutura do Resumo Semanal:

1. **Métricas da Semana**
   - Total de eventos
   - Horas em reuniões
   - Dias mais/menos ocupados

2. **Visão por Dia**
   - Para cada dia: quantidade de eventos e classificação
   - Destaque eventos importantes

3. **Padrões Identificados**
   - Dias sobrecarregados
   - Oportunidades de reorganização
   - Blocos de foco disponíveis

4. **Recomendações**
   - Sugestões de otimização
   - Alertas preventivos
```

**Formato esperado de resposta:**

```
📅 **Visão Semanal** | 20/01 - 24/01/2024

---

## 📊 Métricas da Semana

| Métrica | Valor |
|---------|-------|
| Total de eventos | 18 reuniões |
| Horas em reuniões | 15h30 |
| Média diária | 3h de reuniões |
| Dia mais ocupado | Quarta (5 eventos) |
| Dia mais livre | Sexta (2 eventos) |

---

## 📆 Visão por Dia

| Dia | Eventos | Horas | Status | Destaque |
|-----|---------|-------|--------|----------|
| Seg | 5 | 4h30 | 🟡 Moderado | Call Cliente XYZ |
| Ter | 3 | 2h30 | 🟢 Tranquilo | - |
| Qua | 5 | 4h | 🔴 Cheio | Workshop IA |
| Qui | 3 | 2h30 | 🟢 Tranquilo | - |
| Sex | 2 | 2h | 🟢 Leve | Retrospectiva |

---

## 🔍 Padrões Identificados

**⚠️ Atenção:**
- Quarta-feira está sobrecarregada (5 eventos consecutivos)
- Sem intervalo para almoço na quarta

**✅ Positivo:**
- Sexta-feira livre para trabalho focado
- Manhãs de terça e quinta disponíveis

---

## 💡 Recomendações

1. **Quarta-feira:** Considere mover 1 reunião para quinta
2. **Blocos de foco:** Terça e quinta de manhã são ideais
3. **Preparação:** Workshop de IA (quarta) requer estudo prévio

---

📈 **Produtividade estimada:** 60% do tempo em reuniões, 40% disponível para trabalho focado
```

---

## Templates para Tipos de Eventos

### Template 1: Reunião de Equipe

**Quando usar:** Reuniões com múltiplos participantes da mesma equipe.

**Comando para criar:**
```
Agende reunião de equipe [título] para [data] às [hora]
```

**Estrutura do evento:**

```yaml
Título: [Nome da Reunião] - Equipe [Nome]
Duração padrão: 1 hora
Local: Sala de reuniões / Google Meet

Descrição:
---
## Pauta
1. [Tópico 1]
2. [Tópico 2]
3. [Tópico 3]

## Participantes
- @pessoa1
- @pessoa2
- @pessoa3

## Preparação Necessária
- [ ] Item 1
- [ ] Item 2

## Notas da Reunião
(A ser preenchido durante a reunião)

## Ações Definidas
(A ser preenchido após a reunião)
---

Lembretes: 30 min antes, 10 min antes
Visibilidade: Padrão (colegas podem ver)
```

**Exemplo de criação:**

```
👤 Você: Agende reunião de equipe "Planning Sprint 15" para 
         quarta às 14h com a equipe de desenvolvimento

🤖 Assistente:
📅 **Criar evento de equipe?**

**📌 Título:** Planning Sprint 15 - Equipe Desenvolvimento
**📅 Data:** Quarta-feira, 22/01/2024
**🕐 Horário:** 14:00 - 15:00 (1 hora)
**📍 Local:** Google Meet (link será gerado)
**👥 Participantes:** Equipe de Desenvolvimento

**📝 Descrição sugerida:**
```
## Pauta
1. Review do Sprint 14
2. Priorização do backlog
3. Definição de capacidade
4. Comprometimento do Sprint 15

## Preparação
- [ ] Revisar backlog atualizado
- [ ] Trazer impedimentos identificados
```

**Confirma a criação?**
```

---

### Template 2: Reunião 1:1 Individual

**Quando usar:** Reuniões individuais com gestor, mentorado ou colega.

**Comando para criar:**
```
Agende 1:1 com [pessoa] para [data] às [hora]
```

**Estrutura do evento:**

```yaml
Título: 1:1 [Seu Nome] ↔ [Nome da Pessoa]
Duração padrão: 30 minutos
Local: Sala privada / Google Meet
Recorrência: Semanal (sugerido)

Descrição:
---
## Tópicos para Discussão

### De [Seu Nome]:
- [ ] Tópico 1
- [ ] Tópico 2

### De [Nome da Pessoa]:
- [ ] (A ser adicionado)

## Feedback
- Positivo:
- Construtivo:

## Ações da Última Reunião
- [ ] Ação 1 - Status
- [ ] Ação 2 - Status

## Novas Ações
(A ser definido)
---

Lembretes: 15 min antes
Visibilidade: Privado
```

**Exemplo de criação:**

```
👤 Você: Agende 1:1 semanal com Maria às terças 10h

🤖 Assistente:
📅 **Criar evento 1:1 recorrente?**

**📌 Título:** 1:1 João ↔ Maria
**📅 Início:** Terça-feira, 21/01/2024
**🕐 Horário:** 10:00 - 10:30 (30 min)
**🔄 Recorrência:** Toda terça-feira
**📍 Local:** Google Meet
**👥 Participante:** Maria Santos

**📝 Descrição sugerida:**
```
## Tópicos para Discussão

### De João:
- [ ] 

### De Maria:
- [ ] 

## Ações Pendentes
- [ ] 
```

**Confirma a criação?**
```

---

### Template 3: Workshop ou Treinamento

**Quando usar:** Sessões de aprendizado, treinamentos ou workshops.

**Comando para criar:**
```
Agende workshop [título] para [data] às [hora], duração [X] horas
```

**Estrutura do evento:**

```yaml
Título: 🎓 Workshop: [Título do Workshop]
Duração padrão: 2-4 horas
Local: Sala ampla / Plataforma virtual

Descrição:
---
## 🎯 Objetivo
[Descrição do que os participantes aprenderão]

## 📋 Agenda
| Horário | Atividade | Duração |
|---------|-----------|---------|
| 14:00 | Abertura e contexto | 15 min |
| 14:15 | Módulo 1: [Tema] | 45 min |
| 15:00 | ☕ Intervalo | 15 min |
| 15:15 | Módulo 2: [Tema] | 45 min |
| 16:00 | Prática guiada | 30 min |
| 16:30 | Q&A e encerramento | 30 min |

## 📚 Pré-requisitos
- [ ] Ler material preparatório
- [ ] Instalar ferramentas necessárias
- [ ] Trazer laptop

## 🔗 Recursos
- Material: [link]
- Slides: [link]
- Exercícios: [link]

## 👨‍🏫 Facilitador
[Nome do facilitador]
---

Lembretes: 1 dia antes, 1 hora antes
Visibilidade: Público (para inscrições)
```

---

### Template 4: Bloco de Tempo de Foco

**Quando usar:** Reservar tempo para trabalho concentrado sem interrupções.

**Comando para criar:**
```
Bloqueie [X] horas para foco [amanhã/data] às [hora]
```

**Estrutura do evento:**

```yaml
Título: 🎯 Tempo de Foco - [Objetivo opcional]
Duração padrão: 2 horas
Local: (vazio - trabalho individual)
Mostrar como: Ocupado

Descrição:
---
## 🎯 Foco desta sessão
[Tarefa ou projeto específico]

## ✅ Objetivos
- [ ] Objetivo 1
- [ ] Objetivo 2
- [ ] Objetivo 3

## 🚫 Durante este bloco
- Notificações desativadas
- Não aceitar reuniões
- Foco total na tarefa

## 📝 Notas
(Registrar progresso)
---

Lembretes: Nenhum (evitar interrupções)
Visibilidade: Ocupado (bloqueia agenda)
```

**Exemplo de criação:**

```
👤 Você: Bloqueie 2 horas de foco amanhã às 9h para 
         finalizar relatório trimestral

🤖 Assistente:
📅 **Criar bloco de foco?**

**📌 Título:** 🎯 Tempo de Foco - Relatório Trimestral
**📅 Data:** Terça-feira, 21/01/2024
**🕐 Horário:** 09:00 - 11:00 (2 horas)
**🔒 Status:** Ocupado (bloqueia agenda)

**📝 Descrição:**
```
## 🎯 Foco desta sessão
Finalizar relatório trimestral Q4

## ✅ Objetivos
- [ ] Consolidar dados de vendas
- [ ] Revisar gráficos
- [ ] Escrever conclusões
- [ ] Formatar documento final
```

**Confirma a criação?**
```

---

### Template 5: Reunião com Cliente

**Quando usar:** Reuniões com clientes externos ou parceiros.

**Comando para criar:**
```
Agende reunião com cliente [nome] para [data] às [hora]
```

**Estrutura do evento:**

```yaml
Título: 🤝 [Empresa Cliente] - [Assunto]
Duração padrão: 1 hora
Local: Escritório do cliente / Google Meet / Zoom

Descrição:
---
## 👥 Participantes

**Nossa equipe:**
- [Nome] - [Cargo]
- [Nome] - [Cargo]

**Cliente:**
- [Nome] - [Cargo]
- [Nome] - [Cargo]

## 🎯 Objetivo da Reunião
[Descrição clara do objetivo]

## 📋 Pauta
1. Abertura e apresentações (5 min)
2. [Tópico principal] (30 min)
3. Discussão e perguntas (15 min)
4. Próximos passos (10 min)

## 📎 Materiais
- [ ] Apresentação: [link]
- [ ] Proposta: [link]
- [ ] Contrato: [link]

## ✅ Preparação
- [ ] Revisar histórico do cliente
- [ ] Confirmar participantes
- [ ] Testar equipamentos/conexão
- [ ] Preparar materiais impressos (se presencial)

## 📝 Notas da Reunião
(A ser preenchido)

## 🎯 Ações Acordadas
(A ser preenchido)
---

Lembretes: 1 dia antes, 1 hora antes, 15 min antes
Visibilidade: Privado
```

---

### Template 6: Entrevista

**Quando usar:** Entrevistas de processo seletivo (como entrevistador ou candidato).

**Comando para criar:**
```
Agende entrevista com [candidato/empresa] para [data] às [hora]
```

**Estrutura do evento:**

```yaml
Título: 🎤 Entrevista: [Nome do Candidato] - [Vaga]
Duração padrão: 45-60 minutos
Local: Sala de reuniões / Google Meet

Descrição:
---
## 👤 Candidato
- **Nome:** [Nome completo]
- **Vaga:** [Título da vaga]
- **Etapa:** [Técnica/Cultural/Final]
- **Currículo:** [link]
- **LinkedIn:** [link]

## 👥 Entrevistadores
- [Nome] - [Cargo] - Foco: [área de avaliação]
- [Nome] - [Cargo] - Foco: [área de avaliação]

## 📋 Roteiro da Entrevista
| Tempo | Atividade | Responsável |
|-------|-----------|-------------|
| 5 min | Apresentação e quebra-gelo | [Nome] |
| 20 min | Perguntas técnicas | [Nome] |
| 15 min | Perguntas comportamentais | [Nome] |
| 10 min | Perguntas do candidato | Todos |
| 5 min | Próximos passos | [Nome] |

## ❓ Perguntas Planejadas
1. [Pergunta 1]
2. [Pergunta 2]
3. [Pergunta 3]

## 📝 Avaliação
(Preencher após a entrevista)

| Critério | Nota (1-5) | Observações |
|----------|------------|-------------|
| Técnico | | |
| Comunicação | | |
| Cultural fit | | |
| Motivação | | |

**Recomendação:** [ ] Aprovar [ ] Reprovar [ ] Segunda opinião
---

Lembretes: 1 hora antes, 15 min antes
Visibilidade: Privado
```

---

## Comandos Rápidos para Eventos

### Tabela de Comandos

| Comando | Tipo de Evento | Exemplo |
|---------|----------------|---------|
| `/reuniao` | Reunião genérica | `/reuniao amanhã 14h` |
| `/equipe` | Reunião de equipe | `/equipe planning quarta 10h` |
| `/1on1` ou `/1:1` | Reunião individual | `/1on1 Maria terça 15h` |
| `/workshop` | Workshop/Treinamento | `/workshop IA sexta 14h 3h` |
| `/foco` | Tempo de foco | `/foco 2h amanhã 9h` |
| `/cliente` | Reunião com cliente | `/cliente ABC quinta 11h` |
| `/entrevista` | Entrevista | `/entrevista João Dev quinta 14h` |

---

## Boas Práticas para Eventos

### ✅ Recomendações

1. **Sempre inclua pauta:** Eventos com pauta são mais produtivos

2. **Defina duração adequada:**
   - Daily/Standup: 15-30 min
   - 1:1: 30 min
   - Reunião de equipe: 1h
   - Workshop: 2-4h

3. **Adicione buffer:** Deixe 5-10 min entre reuniões

4. **Use descrições estruturadas:** Facilita preparação e follow-up

5. **Configure lembretes apropriados:**
   - Reuniões internas: 15 min antes
   - Reuniões externas: 1 dia + 1 hora antes
   - Workshops: 1 semana + 1 dia antes

### ⚠️ Evite

| Prática | Por quê evitar | Alternativa |
|---------|----------------|-------------|
| Reuniões sem pauta | Perda de tempo | Sempre defina objetivos |
| Duração excessiva | Fadiga, improdutividade | Limite a 1h, faça pausas |
| Muitos participantes | Dificulta decisões | Convide apenas essenciais |
| Horários de almoço | Desrespeita bem-estar | Respeite 12h-13h30 |
| Sexta à tarde | Baixa produtividade | Prefira início da semana |

---

## Próximos Passos

Após dominar os templates de eventos:

1. ✅ Pratique criar diferentes tipos de eventos
2. ✅ Personalize os templates para seu contexto
3. 📚 Prossiga para o **Módulo 9: Rotinas Automatizadas**
4. 🔧 Configure briefing automático toda manhã

---

*Validates: Requirements 11.2, 11.4*
