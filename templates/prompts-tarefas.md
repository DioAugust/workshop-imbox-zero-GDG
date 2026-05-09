# Prompts para Extração de Tarefas de Emails

## Visão Geral

Este documento contém templates de prompts otimizados para extrair tarefas e action items de emails. Os prompts estão estruturados para identificar tarefas explícitas e implícitas, categorizá-las por tipo e urgência, e apresentá-las em formato de checklist pronto para ação.

**Objetivo:** Fornecer prompts prontos para uso que identificam e listam todas as tarefas contidas em emails, incluindo aquelas que não são explicitamente mencionadas como tarefas.

**Quando usar:** Após completar a configuração do Módulo 6 (Sugestão de Próximos Passos).

---

## Índice de Prompts

| Categoria | Prompt | Descrição |
|-----------|--------|-----------|
| **Principal** | Extração Completa de Tarefas | Prompt otimizado para identificar todas as tarefas |
| **Especializado** | Tarefas Implícitas | Foco em tarefas não explicitamente mencionadas |
| **Especializado** | Tarefas com Prazos | Extração com foco em deadlines |
| **Consolidado** | Tarefas de Múltiplos Emails | Lista consolidada de vários emails |
| **Categorizado** | Tarefas por Tipo | Agrupamento por categoria de ação |

---

## Prompt Principal: Extração Completa de Tarefas

### Prompt Otimizado

Este é o prompt principal para extrair todas as tarefas e action items de um email, conforme especificado nos requisitos do workshop.

```markdown
Analise o seguinte email e extraia TODAS as tarefas ou ações, incluindo as implícitas.

### Processo de Análise:

1. **Identifique tarefas EXPLÍCITAS:**
   - Solicitações diretas ("preciso que você...", "por favor, envie...")
   - Pedidos de ação ("confirme", "revise", "aprove")
   - Convites para reuniões ou eventos

2. **Identifique tarefas IMPLÍCITAS:**
   - Perguntas que requerem resposta
   - Informações que precisam ser verificadas
   - Decisões que precisam ser tomadas
   - Follow-ups necessários
   - Compromissos mencionados indiretamente

3. **Para cada tarefa, determine:**
   - Descrição clara da tarefa
   - Prazo sugerido (se mencionado ou inferível)
   - Categoria (tarefa/reunião/follow-up/decisão)
   - Prioridade (alta/média/baixa)

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Formato de Resposta:

📧 **Email analisado:**
De: [remetente]
Assunto: [assunto]

---

## ✅ Checklist de Tarefas Extraídas

### 🔴 Prioridade Alta
- [ ] **[Tarefa 1]**
  - 📁 Categoria: [tarefa/reunião/follow-up/decisão]
  - ⏰ Prazo: [data/hora ou "não especificado"]
  - 💡 Contexto: [breve contexto da tarefa]

### 🟡 Prioridade Média
- [ ] **[Tarefa 2]**
  - 📁 Categoria: [categoria]
  - ⏰ Prazo: [prazo]
  - 💡 Contexto: [contexto]

### 🟢 Prioridade Baixa
- [ ] **[Tarefa 3]**
  - 📁 Categoria: [categoria]
  - ⏰ Prazo: [prazo]
  - 💡 Contexto: [contexto]

---

📊 **Resumo:**
- Total de tarefas: [N]
- Tarefas explícitas: [N]
- Tarefas implícitas: [N]
- Prazo mais urgente: [data/hora]
```

### Diretrizes para Identificação de Tarefas

O prompt inclui as seguintes diretrizes internas para garantir qualidade:

```markdown
### Diretrizes para Identificação de Tarefas:

1. **Indicadores de Tarefas EXPLÍCITAS:**
   - Verbos de ação: "envie", "confirme", "revise", "aprove", "prepare"
   - Solicitações diretas: "preciso que", "poderia", "por favor"
   - Prazos mencionados: "até amanhã", "esta semana", "urgente"
   - Perguntas que requerem ação: "você pode...?", "seria possível...?"

2. **Indicadores de Tarefas IMPLÍCITAS:**
   - Perguntas abertas que precisam de resposta
   - Informações que requerem verificação ou validação
   - Menções a reuniões ou eventos futuros
   - Referências a documentos que precisam ser revisados
   - Expectativas não declaradas explicitamente
   - Compromissos assumidos em conversas anteriores

3. **Categorização de Tarefas:**
   - **Tarefa:** Ação concreta a ser executada (enviar documento, fazer ligação)
   - **Reunião:** Participação em encontro presencial ou virtual
   - **Follow-up:** Acompanhamento de assunto pendente
   - **Decisão:** Escolha ou aprovação necessária

4. **Classificação de Prioridade:**
   - 🔴 **Alta:** Palavras "urgente", "ASAP", prazos hoje/amanhã, impacto em outros
   - 🟡 **Média:** Prazos esta semana, solicitações de resposta, tarefas importantes
   - 🟢 **Baixa:** Sem prazo definido, informativos, tarefas opcionais

5. **Inferência de Prazos:**
   - Se mencionado explicitamente, use o prazo indicado
   - Se "urgente" ou "ASAP", sugira "Hoje"
   - Se "em breve" ou "quando possível", sugira "Esta semana"
   - Se não houver indicação, marque como "Não especificado"
```

### Formato de Checklist de Saída

O checklist gerado deve seguir exatamente este formato:

| Campo | Ícone | Conteúdo | Obrigatório |
|-------|-------|----------|-------------|
| **Checkbox** | [ ] | Marcador de tarefa pendente | ✅ |
| **Descrição** | - | Descrição clara e acionável | ✅ |
| **Categoria** | 📁 | tarefa/reunião/follow-up/decisão | ✅ |
| **Prazo** | ⏰ | Data/hora ou "não especificado" | ✅ |
| **Contexto** | 💡 | Breve explicação do contexto | ✅ |
| **Prioridade** | 🔴🟡🟢 | Agrupamento visual por urgência | ✅ |

---

## Exemplos de Extração de Tarefas

### Exemplo 1: Email com Múltiplas Tarefas Explícitas

**Email original:**
```
De: carla.mendes@empresa.com
Assunto: Preparação para Reunião de Q2
Data: 15/01/2024, 09:00

Bom dia João,

Para a reunião de planejamento do Q2 na próxima segunda-feira às 10h, 
preciso que você:

1. Prepare o relatório de resultados do Q1 até sexta-feira
2. Revise a proposta de metas que enviei ontem
3. Confirme sua participação na reunião

Também seria bom se você pudesse trazer sugestões de melhorias 
para o processo de vendas.

Obrigada,
Carla
Gerente de Projetos
```

**Tarefas extraídas:**

```
📧 **Email analisado:**
De: Carla Mendes <carla.mendes@empresa.com>
Assunto: Preparação para Reunião de Q2

---

## ✅ Checklist de Tarefas Extraídas

### 🔴 Prioridade Alta
- [ ] **Preparar relatório de resultados do Q1**
  - 📁 Categoria: Tarefa
  - ⏰ Prazo: Sexta-feira (17/01/2024)
  - 💡 Contexto: Necessário para reunião de planejamento Q2

- [ ] **Revisar proposta de metas enviada por Carla**
  - 📁 Categoria: Decisão
  - ⏰ Prazo: Antes da reunião (20/01/2024)
  - 💡 Contexto: Documento enviado ontem, precisa de feedback

### 🟡 Prioridade Média
- [ ] **Confirmar participação na reunião de Q2**
  - 📁 Categoria: Reunião
  - ⏰ Prazo: O mais breve possível
  - 💡 Contexto: Reunião segunda-feira 10h

- [ ] **Preparar sugestões de melhorias para processo de vendas**
  - 📁 Categoria: Tarefa
  - ⏰ Prazo: Antes da reunião (20/01/2024)
  - 💡 Contexto: Solicitação opcional, mas valorizada

### 🟢 Prioridade Baixa
- [ ] **Participar da reunião de planejamento Q2**
  - 📁 Categoria: Reunião
  - ⏰ Prazo: Segunda-feira, 20/01/2024, 10h
  - 💡 Contexto: Reunião de planejamento trimestral

---

📊 **Resumo:**
- Total de tarefas: 5
- Tarefas explícitas: 4
- Tarefas implícitas: 1 (participar da reunião)
- Prazo mais urgente: Sexta-feira (17/01/2024)
```

**Por que esta extração é boa:**
- ✅ Identificou todas as 4 tarefas explícitas
- ✅ Identificou 1 tarefa implícita (participar da reunião)
- ✅ Categorizou corretamente cada tarefa
- ✅ Inferiu prazos quando não explícitos
- ✅ Priorizou adequadamente por urgência

---

### Exemplo 2: Email com Tarefas Implícitas

**Email original:**
```
De: roberto.silva@cliente.com
Assunto: Dúvidas sobre o projeto
Data: 15/01/2024, 14:30

João,

Estive analisando a proposta e tenho algumas considerações.

O orçamento está dentro do esperado, mas gostaria de entender 
melhor a metodologia de trabalho. Como vocês garantem a qualidade 
das entregas?

Também notei que o prazo de 60 dias pode ser apertado considerando 
nosso calendário interno. Seria possível flexibilizar?

Por fim, meu diretor quer participar da próxima reunião de 
alinhamento. Quando podemos agendar?

Aguardo seu retorno.

Roberto
```

**Tarefas extraídas:**

```
📧 **Email analisado:**
De: Roberto Silva <roberto.silva@cliente.com>
Assunto: Dúvidas sobre o projeto

---

## ✅ Checklist de Tarefas Extraídas

### 🔴 Prioridade Alta
- [ ] **Responder sobre metodologia de garantia de qualidade**
  - 📁 Categoria: Follow-up
  - ⏰ Prazo: Hoje ou amanhã (cliente aguardando)
  - 💡 Contexto: Roberto quer entender processo de QA antes de aprovar

- [ ] **Avaliar possibilidade de flexibilizar prazo de 60 dias**
  - 📁 Categoria: Decisão
  - ⏰ Prazo: Junto com resposta ao cliente
  - 💡 Contexto: Cliente indica que prazo pode ser problema

### 🟡 Prioridade Média
- [ ] **Agendar reunião de alinhamento com diretor do cliente**
  - 📁 Categoria: Reunião
  - ⏰ Prazo: Esta semana (propor datas)
  - 💡 Contexto: Diretor do Roberto quer participar

- [ ] **Preparar explicação detalhada da metodologia de trabalho**
  - 📁 Categoria: Tarefa
  - ⏰ Prazo: Antes da próxima reunião
  - 💡 Contexto: Material de apoio para resposta e reunião

### 🟢 Prioridade Baixa
- [ ] **Verificar calendário interno do cliente para ajuste de prazo**
  - 📁 Categoria: Follow-up
  - ⏰ Prazo: Durante negociação
  - 💡 Contexto: Entender restrições do cliente para propor alternativa

---

📊 **Resumo:**
- Total de tarefas: 5
- Tarefas explícitas: 0
- Tarefas implícitas: 5
- Prazo mais urgente: Hoje/Amanhã (resposta ao cliente)
```

**Por que esta extração é boa:**
- ✅ Identificou que TODAS as tarefas são implícitas
- ✅ Transformou perguntas em ações concretas
- ✅ Reconheceu a urgência implícita ("aguardo seu retorno")
- ✅ Identificou stakeholder adicional (diretor)
- ✅ Criou tarefas acionáveis a partir de considerações vagas

---

### Exemplo 3: Email Informativo com Tarefas Ocultas

**Email original:**
```
De: rh@empresa.com
Assunto: Atualização de Benefícios 2024
Data: 15/01/2024, 08:00

Prezados colaboradores,

Informamos que a partir de fevereiro teremos novos benefícios 
disponíveis:

- Plano de saúde com cobertura ampliada
- Vale-alimentação reajustado em 10%
- Novo convênio com academia

Para aderir aos novos benefícios, acesse o portal RH até 
31/01/2024 e atualize suas preferências.

Dúvidas podem ser enviadas para rh@empresa.com.

Atenciosamente,
Equipe de RH
```

**Tarefas extraídas:**

```
📧 **Email analisado:**
De: RH <rh@empresa.com>
Assunto: Atualização de Benefícios 2024

---

## ✅ Checklist de Tarefas Extraídas

### 🟡 Prioridade Média
- [ ] **Acessar portal RH e atualizar preferências de benefícios**
  - 📁 Categoria: Tarefa
  - ⏰ Prazo: Até 31/01/2024
  - 💡 Contexto: Necessário para aderir aos novos benefícios

- [ ] **Avaliar novos benefícios disponíveis**
  - 📁 Categoria: Decisão
  - ⏰ Prazo: Antes de 31/01/2024
  - 💡 Contexto: Plano de saúde ampliado, VA +10%, convênio academia

### 🟢 Prioridade Baixa
- [ ] **Enviar dúvidas ao RH se necessário**
  - 📁 Categoria: Follow-up
  - ⏰ Prazo: Antes de 31/01/2024
  - 💡 Contexto: Contato: rh@empresa.com

---

📊 **Resumo:**
- Total de tarefas: 3
- Tarefas explícitas: 1 (acessar portal)
- Tarefas implícitas: 2 (avaliar benefícios, tirar dúvidas)
- Prazo mais urgente: 31/01/2024
```

**Por que esta extração é boa:**
- ✅ Identificou tarefa explícita com prazo claro
- ✅ Criou tarefa de decisão (avaliar benefícios)
- ✅ Não criou urgência falsa (email informativo)
- ✅ Manteve prazo real mencionado no email

---

### Exemplo 4: Email de Thread com Contexto Histórico

**Email original:**
```
De: ana.costa@parceiro.com
Assunto: RE: RE: Contrato de Parceria
Data: 15/01/2024, 16:00

João,

Perfeito, então ficamos assim:
- Vocês enviam a versão final do contrato
- Nosso jurídico revisa em até 5 dias úteis
- Agendamos assinatura para a semana seguinte

Só preciso que você me confirme o valor final, pois vi que 
houve uma alteração na última versão.

Ah, e não esquece de incluir a cláusula de confidencialidade 
que discutimos na call de ontem.

Abraços,
Ana
```

**Tarefas extraídas:**

```
📧 **Email analisado:**
De: Ana Costa <ana.costa@parceiro.com>
Assunto: RE: RE: Contrato de Parceria

---

## ✅ Checklist de Tarefas Extraídas

### 🔴 Prioridade Alta
- [ ] **Enviar versão final do contrato para Ana**
  - 📁 Categoria: Tarefa
  - ⏰ Prazo: O mais breve possível (processo aguardando)
  - 💡 Contexto: Próximo passo acordado para fechar parceria

- [ ] **Confirmar valor final do contrato**
  - 📁 Categoria: Follow-up
  - ⏰ Prazo: Junto com envio do contrato
  - 💡 Contexto: Ana notou alteração e precisa de confirmação

- [ ] **Incluir cláusula de confidencialidade no contrato**
  - 📁 Categoria: Tarefa
  - ⏰ Prazo: Antes de enviar versão final
  - 💡 Contexto: Discutido na call de ontem, não pode esquecer

### 🟡 Prioridade Média
- [ ] **Agendar assinatura do contrato**
  - 📁 Categoria: Reunião
  - ⏰ Prazo: Após revisão jurídica (~2 semanas)
  - 💡 Contexto: Semana seguinte à revisão do jurídico deles

### 🟢 Prioridade Baixa
- [ ] **Acompanhar revisão jurídica do parceiro**
  - 📁 Categoria: Follow-up
  - ⏰ Prazo: Em 5 dias úteis
  - 💡 Contexto: Prazo informado por Ana para revisão

---

📊 **Resumo:**
- Total de tarefas: 5
- Tarefas explícitas: 3
- Tarefas implícitas: 2
- Prazo mais urgente: Imediato (envio do contrato)
```

**Por que esta extração é boa:**
- ✅ Capturou o fluxo de trabalho acordado
- ✅ Identificou tarefa crítica mencionada casualmente ("não esquece")
- ✅ Criou follow-up para acompanhamento futuro
- ✅ Reconheceu dependências entre tarefas

---

## Prompt Especializado: Identificação de Tarefas Implícitas

### Prompt para Tarefas Implícitas

Use este prompt quando precisar de foco especial em tarefas não explícitas:

```markdown
Analise o email abaixo com foco em identificar tarefas IMPLÍCITAS.

### O que são Tarefas Implícitas:
Tarefas implícitas são ações necessárias que NÃO são solicitadas 
diretamente, mas que podem ser inferidas do contexto do email.

### Tipos de Tarefas Implícitas:

1. **Perguntas que requerem ação:**
   - Perguntas abertas → Pesquisar e responder
   - Pedidos de opinião → Analisar e posicionar-se
   - Solicitações de informação → Buscar dados

2. **Expectativas não declaradas:**
   - "Aguardo retorno" → Responder ao email
   - "Fico no aguardo" → Dar posicionamento
   - "Me avise" → Comunicar quando concluído

3. **Compromissos mencionados:**
   - Reuniões citadas → Preparar-se, confirmar presença
   - Documentos referenciados → Revisar, comentar
   - Projetos mencionados → Verificar status, atualizar

4. **Contexto que demanda ação:**
   - Problemas relatados → Investigar, resolver
   - Mudanças anunciadas → Adaptar-se, comunicar equipe
   - Oportunidades mencionadas → Avaliar, decidir

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Formato de Resposta:

📧 **Email analisado:**
De: [remetente]
Assunto: [assunto]

---

## 🔍 Tarefas Implícitas Identificadas

### Tarefa Implícita 1
- **Ação necessária:** [descrição da tarefa]
- **Indicador no email:** "[trecho que indica a tarefa]"
- **Por que é implícita:** [explicação]
- **Categoria:** [tarefa/reunião/follow-up/decisão]
- **Prioridade sugerida:** [alta/média/baixa]
- **Prazo sugerido:** [prazo inferido]

### Tarefa Implícita 2
[mesmo formato...]

---

📊 **Análise:**
- Total de tarefas implícitas: [N]
- Risco de não executar: [descrição do impacto]
```

---

## Prompt para Tarefas de Múltiplos Emails

### Lista Consolidada de Tarefas

Use este prompt para extrair e consolidar tarefas de vários emails:

```markdown
Analise os seguintes emails e extraia TODAS as tarefas em uma lista consolidada.

Emails para processar:
---
{{emails_list}}
---

### Instruções de Consolidação:

1. **Agrupe tarefas similares** de diferentes emails
2. **Identifique dependências** entre tarefas
3. **Ordene por prioridade** e prazo
4. **Destaque conflitos** de prazo ou recursos

### Formato de Resposta:

# 📋 Lista Consolidada de Tarefas

**Período analisado:** [data inicial] - [data final]
**Emails processados:** [N] emails
**Total de tarefas:** [N] tarefas

---

## 🔴 Prioridade Alta ([N] tarefas)

| # | Tarefa | Origem | Prazo | Categoria |
|---|--------|--------|-------|-----------|
| 1 | [descrição] | Email de [remetente] | [prazo] | [categoria] |
| 2 | [descrição] | Email de [remetente] | [prazo] | [categoria] |

## 🟡 Prioridade Média ([N] tarefas)

| # | Tarefa | Origem | Prazo | Categoria |
|---|--------|--------|-------|-----------|
| 3 | [descrição] | Email de [remetente] | [prazo] | [categoria] |

## 🟢 Prioridade Baixa ([N] tarefas)

| # | Tarefa | Origem | Prazo | Categoria |
|---|--------|--------|-------|-----------|
| 4 | [descrição] | Email de [remetente] | [prazo] | [categoria] |

---

## ⚠️ Alertas

### Conflitos de Prazo
- [Tarefa X] e [Tarefa Y] têm mesmo prazo mas demandam [tempo]

### Dependências Identificadas
- [Tarefa A] depende de [Tarefa B]

### Tarefas Relacionadas
- [Tarefa 1] e [Tarefa 3] são do mesmo projeto/cliente

---

## 📅 Visão por Prazo

### Hoje
- [ ] [Tarefa] - [remetente]

### Amanhã
- [ ] [Tarefa] - [remetente]

### Esta Semana
- [ ] [Tarefa] - [remetente]

### Próxima Semana
- [ ] [Tarefa] - [remetente]

### Sem Prazo Definido
- [ ] [Tarefa] - [remetente]
```

---

## Prompt para Tarefas por Categoria

### Agrupamento por Tipo de Ação

```markdown
Analise o email e agrupe as tarefas por CATEGORIA:

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Formato de Resposta:

# 📁 Tarefas por Categoria

## 📝 Tarefas (ações concretas)
- [ ] [Tarefa 1] - Prazo: [prazo]
- [ ] [Tarefa 2] - Prazo: [prazo]

## 📅 Reuniões (participações necessárias)
- [ ] [Reunião 1] - Data: [data/hora]
- [ ] [Reunião 2] - Data: [data/hora]

## 🔄 Follow-ups (acompanhamentos)
- [ ] [Follow-up 1] - Prazo: [prazo]
- [ ] [Follow-up 2] - Prazo: [prazo]

## ✅ Decisões (escolhas necessárias)
- [ ] [Decisão 1] - Prazo: [prazo]
- [ ] [Decisão 2] - Prazo: [prazo]

---

📊 **Distribuição:**
- Tarefas: [N]
- Reuniões: [N]
- Follow-ups: [N]
- Decisões: [N]
```

---

## Comandos para Solicitar Extração de Tarefas

### Tabela de Comandos

| Comando | Ação | Exemplo |
|---------|------|---------|
| `/tarefas` | Extrai tarefas do email selecionado | `/tarefas` |
| `/tarefas implícitas` | Foco em tarefas não explícitas | `/tarefas implícitas` |
| `/tarefas lista` | Consolida de múltiplos emails | `/tarefas lista` |
| `/tarefas categoria` | Agrupa por tipo | `/tarefas categoria` |
| `/tarefas urgentes` | Apenas prioridade alta | `/tarefas urgentes` |
| `/tarefas hoje` | Tarefas com prazo hoje | `/tarefas hoje` |

### Exemplos de Uso em Linguagem Natural

```
"Quais tarefas tenho neste email?"
"Extraia os action items do email do João"
"O que preciso fazer baseado neste email?"
"Liste todas as tarefas dos meus emails não lidos"
"Quais são as tarefas implícitas nesta mensagem?"
"Agrupe as tarefas por categoria"
"Quais tarefas são urgentes?"
```

---

## Integração com Ferramentas de Produtividade

### Exportação para Ferramentas Externas

O assistente pode formatar as tarefas extraídas para integração com ferramentas de produtividade:

#### Formato para Todoist/Notion

```markdown
Formate as tarefas extraídas para importação no [Todoist/Notion]:

### Formato Todoist:
- [ ] Tarefa @projeto #label p1 📅 2024-01-20

### Formato Notion:
| Tarefa | Status | Prazo | Prioridade | Projeto |
|--------|--------|-------|------------|---------|
| [descrição] | To Do | [data] | [P1/P2/P3] | [projeto] |
```

#### Formato para Google Tasks

```markdown
Formate as tarefas para Google Tasks:

Tarefa: [descrição]
Data de vencimento: [DD/MM/AAAA]
Notas: Origem: Email de [remetente] - [assunto]
```

---

## Boas Práticas

### Para melhores resultados na extração:

1. **Processe emails individualmente** para maior precisão
2. **Use o prompt de tarefas implícitas** para emails vagos
3. **Consolide periodicamente** para visão geral
4. **Revise as prioridades** sugeridas conforme seu contexto
5. **Atualize prazos** quando tiver mais informações

### Limitações a considerar:

| Aspecto | Limitação | Recomendação |
|---------|-----------|--------------|
| Contexto | Não conhece histórico completo | Forneça contexto adicional se necessário |
| Prioridade | Baseada apenas no email | Ajuste conforme sua realidade |
| Prazos | Inferidos podem ser imprecisos | Confirme prazos críticos |
| Implícitas | Pode haver falsos positivos | Revise antes de adicionar à lista |

---

## Próximos Passos

Após dominar a extração de tarefas:

1. ✅ Pratique com emails reais de diferentes tipos
2. 📚 Explore a integração com Google Calendar (Módulo 7)
3. 🔧 Configure rotinas automáticas de extração (Módulo 9)
4. 📱 Use comandos de chat para extração rápida (Módulo 10)

---

*Validates: Requirements 9.1, 9.2, 9.4*
