# Prompts para Resumo Inteligente de Emails

## Visão Geral

Este documento contém templates de prompts otimizados para gerar resumos inteligentes de emails. Os prompts estão estruturados para produzir resumos concisos (até 3 frases) com formato padronizado que facilita a leitura rápida e tomada de decisão.

**Objetivo:** Fornecer prompts prontos para uso que geram resumos estruturados de emails com identificação de remetente, assunto principal e ações requeridas.

**Quando usar:** Após completar a configuração do Módulo 4 (Resumo Inteligente de Emails).

---

## Índice de Prompts

| Categoria | Prompt | Descrição |
|-----------|--------|-----------|
| **Principal** | Resumo Estruturado Completo | Prompt otimizado para resumo em até 3 frases |
| **Variações** | Resumo Executivo | Versão ultra-concisa (1 frase) |
| **Variações** | Resumo Detalhado | Versão expandida com contexto adicional |
| **Múltiplos** | Lista Consolidada | Resumo de múltiplos emails |
| **Especializado** | Resumo com Urgência | Inclui classificação de prioridade |
| **Especializado** | Resumo para Ação | Foco em tarefas e próximos passos |

---

## Prompt Principal: Resumo Estruturado Completo

### Prompt Otimizado

Este é o prompt principal para gerar resumos de emails em até 3 frases, conforme especificado nos requisitos do workshop.

```markdown
Analise o seguinte email e forneça um resumo estruturado:

1. **Resumo em até 3 frases** - Capture a essência principal da mensagem
2. **Remetente e contexto** - Quem enviou e qual sua relação/cargo (se disponível)
3. **Ação requerida** - O que o destinatário precisa fazer (se houver)
4. **Nível de urgência** - Classifique como: alto/médio/baixo

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

Responda EXATAMENTE no formato estruturado abaixo:

📧 **De:** [nome do remetente] <[email]>
📋 **Assunto:** [assunto original]
📝 **Resumo:** [resumo em até 3 frases curtas e objetivas]
⚡ **Ação:** [ação requerida ou "Nenhuma ação necessária"]
🔔 **Urgência:** [🔴 Alta | 🟡 Média | 🟢 Baixa]
```

### Diretrizes para o Resumo

O prompt inclui as seguintes diretrizes internas para garantir qualidade:

```markdown
### Diretrizes para Geração do Resumo:

1. **Limite de 3 frases:**
   - Cada frase deve ser curta e direta
   - Evite conjunções excessivas que alonguem as frases
   - Priorize informação sobre estilo

2. **O que INCLUIR no resumo:**
   - Propósito principal do email
   - Decisões ou conclusões mencionadas
   - Dados importantes (datas, valores, nomes de projetos)
   - Contexto necessário para entender a mensagem

3. **O que EXCLUIR do resumo:**
   - Saudações e despedidas
   - Assinaturas e disclaimers
   - Informações redundantes
   - Texto de preenchimento ("espero que esteja bem", etc.)

4. **Identificação de Ações:**
   - Procure verbos de solicitação: "preciso", "poderia", "favor", "confirme"
   - Identifique prazos explícitos ou implícitos
   - Note pedidos de resposta ou confirmação
   - Se não houver ação clara, indique "Nenhuma ação necessária"

5. **Classificação de Urgência:**
   - 🔴 Alta: Palavras "urgente", "ASAP", prazos hoje/amanhã, remetente VIP
   - 🟡 Média: Prazos esta semana, solicitações de resposta
   - 🟢 Baixa: Informativos, newsletters, sem prazo definido
```

### Formato Estruturado de Saída

O resumo gerado deve seguir exatamente este formato:

| Campo | Ícone | Conteúdo | Obrigatório |
|-------|-------|----------|-------------|
| **De** | 📧 | Nome e email do remetente | ✅ |
| **Assunto** | 📋 | Linha de assunto original | ✅ |
| **Resumo** | 📝 | Resumo em até 3 frases | ✅ |
| **Ação** | ⚡ | Ação requerida ou "Nenhuma ação necessária" | ✅ |
| **Urgência** | 🔔 | Classificação com emoji colorido | ✅ |

---

## Exemplos de Resumos Bem Formatados

### Exemplo 1: Email de Solicitação de Reunião

**Email original:**
```
De: carla.mendes@empresa.com
Assunto: Alinhamento Q2 - Disponibilidade
Data: 15/01/2024, 10:30

Oi Pedro,

Precisamos fazer um alinhamento sobre as metas do Q2. Vi que você 
tem agenda apertada essa semana, mas seria importante conversarmos 
antes da apresentação para a diretoria na próxima segunda.

Você teria disponibilidade quinta ou sexta, preferencialmente pela 
manhã? A reunião deve durar cerca de 1 hora.

Por favor, me confirme até amanhã para eu reservar a sala.

Obrigada,
Carla
Gerente de Projetos
```

**Resumo gerado:**
```
📧 **De:** Carla Mendes <carla.mendes@empresa.com>
📋 **Assunto:** Alinhamento Q2 - Disponibilidade
📝 **Resumo:** Carla solicita reunião de alinhamento sobre metas do Q2 
   antes da apresentação à diretoria na segunda. Preferência por 
   quinta ou sexta pela manhã, duração de 1 hora.
⚡ **Ação:** Confirmar disponibilidade até amanhã
🔔 **Urgência:** 🟡 Média
```

**Por que este resumo é bom:**
- ✅ Exatamente 2 frases no resumo
- ✅ Captura o propósito (alinhamento Q2)
- ✅ Menciona o contexto (apresentação à diretoria)
- ✅ Inclui preferências de horário
- ✅ Ação clara com prazo
- ✅ Urgência média (prazo amanhã, mas não crítico)

---

### Exemplo 2: Email Urgente com Prazo Crítico

**Email original:**
```
De: ricardo.lima@empresa.com
Assunto: URGENTE - Assinatura de Contrato
Data: 15/01/2024, 14:45

João,

O cliente ABC precisa do contrato assinado HOJE até às 17h para 
fechar o acordo dentro do trimestre. Já validei com o jurídico 
e está tudo ok.

O documento está anexo. Preciso que você:
1. Revise a cláusula 5 (ajustamos conforme pedido)
2. Assine digitalmente
3. Me devolva por email

Se tiver qualquer dúvida, me liga que resolvo na hora.

Urgente mesmo!
Ricardo
Diretor Comercial
```

**Resumo gerado:**
```
📧 **De:** Ricardo Lima <ricardo.lima@empresa.com>
📋 **Assunto:** URGENTE - Assinatura de Contrato
📝 **Resumo:** Cliente ABC precisa do contrato assinado hoje até 17h 
   para fechar acordo no trimestre. Documento validado pelo jurídico, 
   cláusula 5 ajustada conforme solicitado anteriormente.
⚡ **Ação:** Revisar cláusula 5, assinar digitalmente e devolver até 17h HOJE
🔔 **Urgência:** 🔴 Alta
```

**Por que este resumo é bom:**
- ✅ 2 frases capturando toda informação essencial
- ✅ Prazo crítico destacado (hoje 17h)
- ✅ Contexto do cliente e trimestre
- ✅ Ação detalhada com múltiplos passos
- ✅ Urgência alta corretamente identificada

---

### Exemplo 3: Email Informativo (Sem Ação)

**Email original:**
```
De: ti@empresa.com
Assunto: Atualização do Sistema - Concluída
Data: 15/01/2024, 08:00

Prezados,

Informamos que a atualização do sistema de gestão foi concluída 
com sucesso às 23h de ontem. Todas as funcionalidades estão 
operando normalmente.

Principais melhorias implementadas:
- Novo módulo de relatórios
- Correção de bugs reportados
- Melhoria de performance em 30%

Caso encontrem alguma inconsistência, favor reportar ao suporte.

Atenciosamente,
Equipe de TI
```

**Resumo gerado:**
```
📧 **De:** Equipe de TI <ti@empresa.com>
📋 **Assunto:** Atualização do Sistema - Concluída
📝 **Resumo:** Atualização do sistema de gestão concluída com sucesso. 
   Novidades incluem módulo de relatórios, correções de bugs e 
   melhoria de 30% na performance.
⚡ **Ação:** Nenhuma ação necessária (reportar ao suporte apenas se houver problemas)
🔔 **Urgência:** 🟢 Baixa
```

**Por que este resumo é bom:**
- ✅ 2 frases objetivas
- ✅ Captura as melhorias principais
- ✅ Ação corretamente identificada como opcional
- ✅ Urgência baixa (informativo)

---

### Exemplo 4: Email de Proposta Comercial

**Email original:**
```
De: maria.santos@empresaabc.com
Assunto: RE: Projeto de Expansão - Próximos Passos
Data: 15/01/2024, 16:20

Olá João,

Espero que esteja bem! Estou entrando em contato para dar continuidade 
à nossa conversa da semana passada sobre o projeto de expansão.

Após analisar internamente com a equipe financeira, chegamos à conclusão 
de que podemos avançar com a proposta que você apresentou, mas precisamos 
de alguns ajustes no cronograma. Especificamente, gostaríamos de adiar o 
início da fase 2 em duas semanas para alinhar com nosso ciclo orçamentário.

Além disso, seria possível agendar uma call para quinta-feira às 14h para 
discutirmos os detalhes? Preciso da sua confirmação até amanhã para 
reservar a sala de reunião.

Aguardo seu retorno.

Abraços,
Maria Santos
Diretora de Operações
Empresa ABC
```

**Resumo gerado:**
```
📧 **De:** Maria Santos <maria.santos@empresaabc.com>
📋 **Assunto:** RE: Projeto de Expansão - Próximos Passos
📝 **Resumo:** Proposta aprovada com ajuste no cronograma: fase 2 adiada 
   em 2 semanas para alinhar com ciclo orçamentário. Maria solicita 
   reunião quinta-feira às 14h para discutir detalhes.
⚡ **Ação:** Confirmar disponibilidade para call quinta 14h até amanhã
🔔 **Urgência:** 🟡 Média
```

**Por que este resumo é bom:**
- ✅ 2 frases que capturam decisão e próximo passo
- ✅ Informação sobre aprovação e ajuste
- ✅ Detalhes específicos (2 semanas, quinta 14h)
- ✅ Ação clara com prazo

---

### Exemplo 5: Email de Thread (Múltiplas Respostas)

**Email original:**
```
De: fernanda.costa@empresa.com
Assunto: RE: RE: Proposta Comercial - Cliente XYZ
Data: 15/01/2024, 11:00

Perfeito, então ficamos assim:
- Valor: R$ 75.000
- Prazo: 60 dias
- Condições: 50% entrada + 50% na entrega

Vou preparar a versão final e envio até amanhã para vocês 
revisarem antes de mandar ao cliente.

Abs,
Fernanda
```

**Resumo gerado:**
```
📧 **De:** Fernanda Costa <fernanda.costa@empresa.com>
📋 **Assunto:** Proposta Comercial - Cliente XYZ (thread)
📝 **Resumo:** Proposta finalizada: R$ 75.000, prazo de 60 dias, 
   pagamento 50% entrada e 50% na entrega. Fernanda enviará 
   versão final amanhã para revisão antes do envio ao cliente.
⚡ **Ação:** Aguardar versão final amanhã para revisão
🔔 **Urgência:** 🟢 Baixa
```

**Por que este resumo é bom:**
- ✅ 2 frases com todos os dados comerciais
- ✅ Valores e condições claramente listados
- ✅ Próximo passo identificado (aguardar)
- ✅ Assunto limpo (removeu RE: RE:)

---

## Variações do Prompt

### Variação 1: Resumo Executivo (Ultra-Conciso)

Para quando você precisa de resumos ainda mais curtos:

```markdown
Analise o email e forneça um resumo EXECUTIVO em UMA única frase.

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

Formato de resposta:
📧 **{{from}}** | 📋 **{{subject}}**
📝 [Uma frase capturando o essencial + ação se houver]
```

**Exemplo de saída:**
```
📧 **Ricardo Lima** | 📋 **URGENTE - Assinatura de Contrato**
📝 Contrato do cliente ABC precisa ser revisado e assinado até 17h de hoje.
```

---

### Variação 2: Resumo Detalhado (Expandido)

Para quando você precisa de mais contexto:

```markdown
Analise o email e forneça um resumo DETALHADO:

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

Formato de resposta:

📧 **De:** [remetente completo com cargo se disponível]
📋 **Assunto:** [assunto]
📅 **Data:** [data formatada]

📝 **Resumo:**
[Parágrafo de 3-5 frases com contexto completo]

⚡ **Ações Requeridas:**
- [Ação 1 com prazo se houver]
- [Ação 2 com prazo se houver]
- [Ou "Nenhuma ação necessária"]

🔔 **Urgência:** [🔴 Alta | 🟡 Média | 🟢 Baixa]
💡 **Contexto Adicional:** [Informações relevantes para resposta]
```

---

### Variação 3: Resumo Focado em Ação

Para quando o foco é identificar tarefas:

```markdown
Analise o email e extraia TODAS as ações e tarefas:

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

Formato de resposta:

📧 **De:** [remetente]
📋 **Assunto:** [assunto]

✅ **Tarefas Identificadas:**
1. [ ] [Tarefa 1] - Prazo: [data/hora ou "não especificado"]
2. [ ] [Tarefa 2] - Prazo: [data/hora ou "não especificado"]

🔔 **Prioridade Geral:** [🔴 Alta | 🟡 Média | 🟢 Baixa]
⏰ **Prazo Mais Urgente:** [data/hora da tarefa mais urgente]
```

---

## Template: Lista Consolidada de Emails

Este template é utilizado quando você precisa processar e apresentar múltiplos emails de uma vez. O formato consolidado permite uma visão rápida de toda a caixa de entrada, facilitando a priorização e tomada de decisão.

**Objetivo:** Apresentar múltiplos emails de forma organizada, com resumos individuais e um painel executivo que destaca as ações prioritárias.

**Quando usar:** 
- Ao solicitar resumo de emails não lidos
- Na rotina matinal de revisão de emails
- Quando precisar de uma visão geral da caixa de entrada

---

### Formato de Apresentação de Múltiplos Emails

O formato consolidado segue uma estrutura de três partes:

| Parte | Conteúdo | Propósito |
|-------|----------|-----------|
| **Cabeçalho** | Contagem e filtros aplicados | Contexto da listagem |
| **Lista de Emails** | Resumo individual de cada email | Detalhes por email |
| **Painel Executivo** | Estatísticas e ações prioritárias | Visão geral e próximos passos |

#### Estrutura do Cabeçalho

```markdown
# 📬 Resumo de Emails

**Período:** [data/hora inicial] - [data/hora final]
**Filtro:** [não lidos | todos | remetente específico | etc.]
**Total encontrado:** [N] emails
```

#### Estrutura de Cada Email na Lista

```markdown
---
### 📧 Email [N] de [Total]

| Campo | Valor |
|-------|-------|
| **De** | [Nome] <[email]> |
| **Assunto** | [Linha de assunto] |
| **Data** | [DD/MM/AAAA HH:MM] |
| **Urgência** | [🔴 Alta / 🟡 Média / 🟢 Baixa] |

**📝 Resumo:**
[Resumo em até 3 frases curtas e objetivas]

**⚡ Ação Requerida:**
[Descrição da ação ou "Nenhuma ação necessária"]

---
```

#### Estrutura do Painel Executivo

```markdown
---

## 📊 Painel Executivo

### Estatísticas
| Métrica | Quantidade |
|---------|------------|
| Total de emails | [N] |
| Requerem ação | [N] |
| Urgência alta | [N] 🔴 |
| Urgência média | [N] 🟡 |
| Urgência baixa | [N] 🟢 |
| Informativos | [N] |

### 🎯 Ações Prioritárias (ordenadas por urgência)

1. 🔴 **[Ação 1]** - Prazo: [prazo] - Remetente: [nome]
2. 🔴 **[Ação 2]** - Prazo: [prazo] - Remetente: [nome]
3. 🟡 **[Ação 3]** - Prazo: [prazo] - Remetente: [nome]

### ⏰ Prazos Críticos
- **Hoje:** [N] ações
- **Amanhã:** [N] ações
- **Esta semana:** [N] ações
```

---

### Prompt Completo para Lista Consolidada

```markdown
Analise os seguintes emails e forneça uma lista consolidada de resumos.

Emails para processar:
---
{{emails_list}}
---

### Instruções de Formatação:

1. **Para cada email**, forneça:
   - Remetente (nome e email)
   - Assunto original
   - Data de recebimento
   - Resumo em até 3 frases
   - Ação requerida (se houver)
   - Classificação de urgência (🔴 Alta, 🟡 Média, 🟢 Baixa)

2. **Critérios de Urgência:**
   - 🔴 Alta: Palavras "urgente", "ASAP", prazos hoje/amanhã, remetentes VIP
   - 🟡 Média: Prazos esta semana, solicitações de resposta
   - 🟢 Baixa: Informativos, newsletters, sem prazo definido

3. **Ao final**, forneça um Painel Executivo com:
   - Estatísticas gerais (total, por urgência, requerem ação)
   - Lista de ações prioritárias ordenadas por urgência
   - Prazos críticos agrupados por período

### Formato de Resposta:

# 📬 Resumo de Emails

**Período:** [extrair das datas dos emails]
**Total:** {{total}} emails

---
### 📧 Email 1 de {{total}}

| Campo | Valor |
|-------|-------|
| **De** | [remetente] |
| **Assunto** | [assunto] |
| **Data** | [data] |
| **Urgência** | [emoji + nível] |

**📝 Resumo:**
[resumo em até 3 frases]

**⚡ Ação Requerida:**
[ação ou "Nenhuma ação necessária"]

---

[Repetir para cada email...]

---

## 📊 Painel Executivo

### Estatísticas
| Métrica | Quantidade |
|---------|------------|
| Total de emails | [N] |
| Requerem ação | [N] |
| Urgência alta | [N] 🔴 |
| Urgência média | [N] 🟡 |
| Urgência baixa | [N] 🟢 |

### 🎯 Ações Prioritárias
1. [emoji] **[Ação]** - Prazo: [prazo] - De: [remetente]
2. [emoji] **[Ação]** - Prazo: [prazo] - De: [remetente]
3. [emoji] **[Ação]** - Prazo: [prazo] - De: [remetente]
```

---

### Exemplo Completo de Lista Consolidada

Abaixo está um exemplo real de como a lista consolidada deve ser apresentada:

```markdown
# 📬 Resumo de Emails

**Período:** 15/01/2024 08:00 - 15/01/2024 17:00
**Filtro:** Não lidos
**Total:** 5 emails

---
### 📧 Email 1 de 5

| Campo | Valor |
|-------|-------|
| **De** | Ricardo Lima <ricardo.lima@empresa.com> |
| **Assunto** | URGENTE - Assinatura de Contrato ABC |
| **Data** | 15/01/2024 14:45 |
| **Urgência** | 🔴 Alta |

**📝 Resumo:**
Cliente ABC precisa do contrato assinado hoje até 17h para fechar acordo no trimestre. Documento já validado pelo jurídico. Cláusula 5 foi ajustada conforme solicitação anterior.

**⚡ Ação Requerida:**
Revisar cláusula 5, assinar digitalmente e devolver por email até 17h HOJE

---
### 📧 Email 2 de 5

| Campo | Valor |
|-------|-------|
| **De** | Carla Mendes <carla.mendes@empresa.com> |
| **Assunto** | Alinhamento Q2 - Disponibilidade |
| **Data** | 15/01/2024 10:30 |
| **Urgência** | 🟡 Média |

**📝 Resumo:**
Carla solicita reunião de alinhamento sobre metas do Q2 antes da apresentação à diretoria na segunda-feira. Preferência por quinta ou sexta pela manhã, duração de 1 hora.

**⚡ Ação Requerida:**
Confirmar disponibilidade para reunião até amanhã (16/01)

---
### 📧 Email 3 de 5

| Campo | Valor |
|-------|-------|
| **De** | Maria Santos <maria.santos@clientexyz.com> |
| **Assunto** | RE: Proposta Comercial - Feedback |
| **Data** | 15/01/2024 11:20 |
| **Urgência** | 🟡 Média |

**📝 Resumo:**
Maria aprovou a proposta comercial com ajuste no cronograma: fase 2 adiada em 2 semanas para alinhar com ciclo orçamentário. Solicita call quinta-feira às 14h para discutir detalhes finais.

**⚡ Ação Requerida:**
Confirmar disponibilidade para call quinta 14h até amanhã

---
### 📧 Email 4 de 5

| Campo | Valor |
|-------|-------|
| **De** | Equipe de TI <ti@empresa.com> |
| **Assunto** | Atualização do Sistema - Concluída |
| **Data** | 15/01/2024 08:00 |
| **Urgência** | 🟢 Baixa |

**📝 Resumo:**
Atualização do sistema de gestão concluída com sucesso às 23h de ontem. Novidades incluem módulo de relatórios, correções de bugs e melhoria de 30% na performance.

**⚡ Ação Requerida:**
Nenhuma ação necessária (reportar ao suporte apenas se houver problemas)

---
### 📧 Email 5 de 5

| Campo | Valor |
|-------|-------|
| **De** | Newsletter Tech <news@techdigest.com> |
| **Assunto** | [Tech Digest] Tendências de IA para 2024 |
| **Data** | 15/01/2024 07:30 |
| **Urgência** | 🟢 Baixa |

**📝 Resumo:**
Newsletter semanal com artigos sobre tendências de IA, incluindo análise de novos modelos de linguagem e casos de uso em produtividade empresarial.

**⚡ Ação Requerida:**
Nenhuma ação necessária (leitura opcional)

---

## 📊 Painel Executivo

### Estatísticas
| Métrica | Quantidade |
|---------|------------|
| Total de emails | 5 |
| Requerem ação | 3 |
| Urgência alta | 1 🔴 |
| Urgência média | 2 🟡 |
| Urgência baixa | 2 🟢 |
| Informativos | 2 |

### 🎯 Ações Prioritárias

1. 🔴 **Revisar e assinar contrato ABC** - Prazo: Hoje 17h - De: Ricardo Lima
2. 🟡 **Confirmar disponibilidade para reunião Q2** - Prazo: Amanhã - De: Carla Mendes
3. 🟡 **Confirmar call sobre proposta** - Prazo: Amanhã - De: Maria Santos

### ⏰ Prazos Críticos
- **Hoje:** 1 ação (contrato ABC)
- **Amanhã:** 2 ações (confirmações de reunião)
- **Esta semana:** 0 ações adicionais
```

---

### Variações do Template de Lista Consolidada

#### Variação 1: Lista Compacta (Visão Rápida)

Para quando você precisa de uma visão ainda mais resumida:

```markdown
Analise os emails e forneça uma lista COMPACTA:

Emails:
---
{{emails_list}}
---

Formato de resposta (uma linha por email):

# 📬 Emails Não Lidos ({{total}})

| # | Urgência | De | Assunto | Ação |
|---|----------|-----|---------|------|
| 1 | 🔴 | [nome] | [assunto resumido] | [ação curta] |
| 2 | 🟡 | [nome] | [assunto resumido] | [ação curta] |
| 3 | 🟢 | [nome] | [assunto resumido] | - |

**🎯 Foco imediato:** [ação mais urgente em uma frase]
```

**Exemplo de saída compacta:**

```markdown
# 📬 Emails Não Lidos (5)

| # | Urgência | De | Assunto | Ação |
|---|----------|-----|---------|------|
| 1 | 🔴 | Ricardo Lima | Contrato ABC - Assinatura | Assinar até 17h |
| 2 | 🟡 | Carla Mendes | Alinhamento Q2 | Confirmar reunião |
| 3 | 🟡 | Maria Santos | Proposta - Feedback | Confirmar call |
| 4 | 🟢 | Equipe TI | Sistema atualizado | - |
| 5 | 🟢 | Newsletter | Tendências IA 2024 | - |

**🎯 Foco imediato:** Assinar contrato ABC até 17h (Ricardo Lima)
```

#### Variação 2: Lista por Categoria

Para organizar emails por tipo:

```markdown
Analise os emails e agrupe por CATEGORIA:

Emails:
---
{{emails_list}}
---

Formato de resposta:

# 📬 Emails por Categoria

## 🔴 Urgentes ({{count}})
[lista de emails urgentes]

## 📋 Requerem Resposta ({{count}})
[lista de emails que precisam de resposta]

## 📅 Relacionados a Reuniões ({{count}})
[lista de emails sobre reuniões/agenda]

## 📰 Informativos ({{count}})
[lista de newsletters e informativos]

## 🎯 Próximos Passos
1. [ação prioritária]
2. [segunda ação]
```

#### Variação 3: Lista por Remetente

Para agrupar emails do mesmo remetente:

```markdown
Analise os emails e agrupe por REMETENTE:

Emails:
---
{{emails_list}}
---

Formato de resposta:

# 📬 Emails por Remetente

## 👤 [Nome do Remetente 1] ({{count}} emails)
- [Assunto 1] - [urgência] - [ação]
- [Assunto 2] - [urgência] - [ação]

## 👤 [Nome do Remetente 2] ({{count}} emails)
- [Assunto 1] - [urgência] - [ação]

## 📊 Resumo
- **Remetentes únicos:** [N]
- **Remetente mais ativo:** [nome] ([N] emails)
```

---

### Comandos para Solicitar Lista Consolidada

| Comando | Descrição | Exemplo |
|---------|-----------|---------|
| `/emails` | Lista padrão de não lidos | `/emails` |
| `/emails compacto` | Visão compacta em tabela | `/emails compacto` |
| `/emails categoria` | Agrupado por tipo | `/emails categoria` |
| `/emails remetente` | Agrupado por pessoa | `/emails remetente` |
| `/emails hoje` | Apenas emails de hoje | `/emails hoje` |
| `/emails urgentes` | Apenas urgência alta | `/emails urgentes` |

### Exemplos de Uso em Linguagem Natural

```
"Mostre meus emails não lidos"
"Resuma os emails de hoje em formato compacto"
"Liste os emails urgentes que preciso responder"
"Agrupe meus emails por remetente"
"Quais emails precisam de ação imediata?"
"Dê uma visão geral da minha caixa de entrada"
```

---

*Validates: Requirements 7.5*

---

## Comandos para Solicitar Resumos

### Tabela de Comandos

| Comando | Tipo de Resumo | Exemplo |
|---------|----------------|---------|
| `/resumo` | Padrão (3 frases) | `/resumo` |
| `/resumo executivo` | Ultra-conciso (1 frase) | `/resumo executivo` |
| `/resumo detalhado` | Expandido com contexto | `/resumo detalhado` |
| `/resumo acoes` | Focado em tarefas | `/resumo acoes` |
| `/resumo lista` | Múltiplos emails | `/resumo lista` |

### Exemplos de Uso em Linguagem Natural

```
"Resuma meus emails não lidos"
"Faça um resumo executivo dos emails de hoje"
"Resuma os últimos 5 emails com foco nas ações"
"Dê um resumo detalhado do email do Ricardo"
"Liste e resuma todos os emails urgentes"
```

---

## Personalização do Formato de Resumo

Esta seção ensina como personalizar os prompts de resumo para atender às suas preferências pessoais e diferentes contextos de uso. Você aprenderá a ajustar o formato, tamanho, foco e tom dos resumos gerados.

**Objetivo:** Permitir que cada usuário configure o assistente de acordo com seu estilo de trabalho e necessidades específicas.

**Quando usar:** Após dominar o prompt principal, experimente as variações para encontrar o formato ideal para você.

---

### Variações de Formato de Resumo

O assistente suporta três formatos principais de resumo, cada um otimizado para diferentes situações:

| Formato | Tamanho | Melhor Para | Tempo de Leitura |
|---------|---------|-------------|------------------|
| **Curto** | 1 frase | Triagem rápida, muitos emails | ~5 segundos |
| **Padrão** | 2-3 frases | Uso diário, equilíbrio | ~15 segundos |
| **Detalhado** | 4-6 frases | Emails complexos, contexto completo | ~30 segundos |
| **Executivo** | 1 frase + bullet points | Decisões rápidas, gestores | ~10 segundos |

---

### Formato Curto (Uma Frase)

**Quando usar:**
- Triagem inicial de muitos emails
- Verificação rápida da caixa de entrada
- Emails simples ou informativos

**Prompt para Formato Curto:**

```markdown
Analise o email e forneça um resumo ULTRA-CONCISO em UMA única frase.

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Regras para Resumo Curto:
1. MÁXIMO de 1 frase (até 25 palavras)
2. Capture APENAS a informação mais importante
3. Se houver ação, inclua no formato: "[resumo] - Ação: [ação]"
4. Omita saudações, contexto secundário e detalhes

### Formato de Resposta:
📧 **{{from}}** | 📋 **{{subject}}**
📝 [Uma frase capturando o essencial]
⚡ [Ação em até 5 palavras ou "—"]
🔔 [🔴/🟡/🟢]
```

**Exemplo de Saída - Formato Curto:**

```
📧 **Ricardo Lima** | 📋 **URGENTE - Contrato ABC**
📝 Contrato precisa ser assinado hoje até 17h para fechar acordo do trimestre.
⚡ Assinar até 17h
🔔 🔴
```

**Comparação com Formato Padrão:**

| Aspecto | Curto | Padrão |
|---------|-------|--------|
| Frases | 1 | 2-3 |
| Detalhes | Mínimos | Moderados |
| Contexto | Omitido | Incluído |
| Ideal para | Triagem | Processamento |

---

### Formato Detalhado (Expandido)

**Quando usar:**
- Emails complexos com múltiplos assuntos
- Threads longas que precisam de contexto
- Decisões importantes que requerem análise
- Emails de clientes ou stakeholders importantes

**Prompt para Formato Detalhado:**

```markdown
Analise o email e forneça um resumo DETALHADO com contexto completo.

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Regras para Resumo Detalhado:
1. Resumo em 4-6 frases com contexto completo
2. Inclua TODAS as informações relevantes
3. Mencione pessoas, datas, valores e projetos citados
4. Identifique o histórico/contexto da conversa se disponível
5. Liste TODAS as ações, mesmo as implícitas

### Formato de Resposta:

📧 **De:** [Nome completo] <[email]>
   **Cargo/Empresa:** [se disponível]
📋 **Assunto:** [assunto original]
📅 **Data:** [DD/MM/AAAA HH:MM]

📝 **Resumo Completo:**
[Parágrafo de 4-6 frases cobrindo:]
- Contexto e histórico da conversa
- Propósito principal do email
- Detalhes importantes (datas, valores, nomes)
- Decisões ou conclusões mencionadas
- Implicações ou próximos passos sugeridos

⚡ **Ações Requeridas:**
1. [Ação principal] - Prazo: [prazo]
2. [Ação secundária] - Prazo: [prazo]
3. [Ou "Nenhuma ação necessária"]

👥 **Pessoas Mencionadas:**
- [Nome 1] - [contexto]
- [Nome 2] - [contexto]

📊 **Dados Importantes:**
- [Valores, datas, métricas mencionadas]

🔔 **Urgência:** [🔴 Alta | 🟡 Média | 🟢 Baixa]
💡 **Contexto para Resposta:** [Informações úteis para elaborar resposta]
```

**Exemplo de Saída - Formato Detalhado:**

```markdown
📧 **De:** Maria Santos <maria.santos@clientexyz.com>
   **Cargo/Empresa:** Diretora de Operações - Cliente XYZ
📋 **Assunto:** RE: Projeto de Expansão - Próximos Passos
📅 **Data:** 15/01/2024 16:20

📝 **Resumo Completo:**
Maria está dando continuidade à conversa da semana passada sobre o projeto 
de expansão. Após análise interna com a equipe financeira, a proposta foi 
aprovada com um ajuste no cronograma: a fase 2 será adiada em duas semanas 
para alinhar com o ciclo orçamentário da empresa. Maria solicita uma call 
para quinta-feira às 14h para discutir os detalhes finais da implementação. 
A confirmação é necessária até amanhã para reserva de sala.

⚡ **Ações Requeridas:**
1. Confirmar disponibilidade para call quinta 14h - Prazo: Amanhã (16/01)
2. Preparar ajustes no cronograma da fase 2 - Prazo: Antes da call
3. Revisar proposta original para discussão - Prazo: Quinta-feira

👥 **Pessoas Mencionadas:**
- Maria Santos - Diretora de Operações, tomadora de decisão
- Equipe financeira (não nomeada) - Validou a proposta

📊 **Dados Importantes:**
- Adiamento: 2 semanas na fase 2
- Motivo: Alinhamento com ciclo orçamentário
- Reunião proposta: Quinta-feira, 14h

🔔 **Urgência:** 🟡 Média
💡 **Contexto para Resposta:** Proposta foi aprovada, tom positivo. 
   Confirmar disponibilidade e demonstrar flexibilidade com o ajuste 
   de cronograma solicitado.
```

---

### Formato Executivo (Para Gestores)

**Quando usar:**
- Gestores com pouco tempo
- Tomada de decisão rápida
- Briefings e relatórios
- Emails que requerem apenas sim/não

**Prompt para Formato Executivo:**

```markdown
Analise o email e forneça um resumo EXECUTIVO otimizado para tomada de decisão.

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Regras para Resumo Executivo:
1. Uma frase de HEADLINE capturando a essência
2. Bullet points com informações-chave (máximo 4)
3. Decisão/Ação necessária destacada
4. Recomendação quando aplicável
5. Formato escaneável em 10 segundos

### Formato de Resposta:

## 📧 [REMETENTE] - [ASSUNTO RESUMIDO]

**🎯 HEADLINE:** [Uma frase impactante com a mensagem principal]

**📌 PONTOS-CHAVE:**
• [Ponto 1 - mais importante]
• [Ponto 2]
• [Ponto 3]
• [Ponto 4 - se necessário]

**⚡ DECISÃO NECESSÁRIA:**
[Descrição clara da decisão ou ação requerida]

**⏰ PRAZO:** [Data/hora ou "Sem prazo definido"]

**💡 RECOMENDAÇÃO:** [Sua sugestão de ação, se aplicável]

**🔔 URGÊNCIA:** [🔴 CRÍTICO | 🟡 IMPORTANTE | 🟢 INFORMATIVO]
```

**Exemplo de Saída - Formato Executivo:**

```markdown
## 📧 RICARDO LIMA - CONTRATO ABC

**🎯 HEADLINE:** Contrato do cliente ABC precisa de assinatura HOJE até 17h para fechar acordo do trimestre.

**📌 PONTOS-CHAVE:**
• Contrato já validado pelo jurídico
• Cláusula 5 ajustada conforme solicitação anterior
• Impacto: Fechamento do trimestre
• Documento em anexo pronto para assinatura

**⚡ DECISÃO NECESSÁRIA:**
Revisar cláusula 5 e assinar digitalmente

**⏰ PRAZO:** Hoje, 17h (CRÍTICO)

**💡 RECOMENDAÇÃO:** Priorizar imediatamente - impacto em meta trimestral

**🔔 URGÊNCIA:** 🔴 CRÍTICO
```

---

### Comparativo dos Formatos

| Característica | Curto | Padrão | Detalhado | Executivo |
|----------------|-------|--------|-----------|-----------|
| **Frases** | 1 | 2-3 | 4-6 | 1 + bullets |
| **Tempo leitura** | 5s | 15s | 30s | 10s |
| **Contexto** | Mínimo | Moderado | Completo | Essencial |
| **Ações** | Principal | Todas | Todas + implícitas | Decisão única |
| **Pessoas** | Não | Remetente | Todas | Não |
| **Dados** | Não | Principais | Todos | Críticos |
| **Ideal para** | Triagem | Dia a dia | Análise | Decisões |

---

### Ajustando o Prompt para Preferências Pessoais

Você pode personalizar qualquer prompt ajustando os seguintes aspectos:

#### 1. Ajustando o Tamanho do Resumo

Adicione uma das seguintes instruções ao seu prompt:

| Preferência | Instrução para Adicionar |
|-------------|--------------------------|
| Ultra-curto | `"Resumo em NO MÁXIMO 1 frase de até 20 palavras"` |
| Curto | `"Resumo em NO MÁXIMO 2 frases curtas"` |
| Padrão | `"Resumo em 2-3 frases objetivas"` |
| Expandido | `"Resumo em 4-5 frases com contexto adicional"` |
| Completo | `"Resumo detalhado em 5-7 frases cobrindo todos os aspectos"` |

**Exemplo de personalização:**

```markdown
### Minhas Preferências de Tamanho:
- Para emails de newsletter: "Resumo em 1 frase apenas"
- Para emails de clientes: "Resumo em 3-4 frases com contexto"
- Para emails internos: "Resumo em 2 frases diretas"
```

#### 2. Ajustando o Foco do Resumo

Escolha o que priorizar no resumo:

| Foco | Instrução para Adicionar |
|------|--------------------------|
| **Ações** | `"Priorize identificação de tarefas, prazos e responsáveis"` |
| **Decisões** | `"Destaque decisões tomadas, pendentes e suas implicações"` |
| **Dados** | `"Inclua todos os números, datas, valores e métricas mencionados"` |
| **Pessoas** | `"Mencione todas as pessoas citadas e seus papéis"` |
| **Contexto** | `"Forneça contexto histórico e background da conversa"` |
| **Riscos** | `"Identifique riscos, problemas e pontos de atenção"` |

**Exemplo de personalização por foco:**

```markdown
### Meu Foco Preferido:
Adicione ao prompt:
"Ao gerar o resumo, PRIORIZE:
1. Ações que EU preciso tomar
2. Prazos e datas importantes
3. Valores financeiros mencionados
4. Decisões que dependem de mim"
```

#### 3. Ajustando o Tom da Linguagem

| Tom | Instrução para Adicionar |
|-----|--------------------------|
| **Formal** | `"Use linguagem formal e profissional, evite contrações"` |
| **Casual** | `"Use linguagem direta e informal, como conversa entre colegas"` |
| **Técnico** | `"Mantenha termos técnicos e jargões da área quando relevantes"` |
| **Simplificado** | `"Use linguagem simples, evite jargões e termos técnicos"` |
| **Objetivo** | `"Seja extremamente direto, sem floreios ou contexto desnecessário"` |

**Exemplo de personalização de tom:**

```markdown
### Meu Tom Preferido:
"Use linguagem direta e profissional. Evite formalidades 
excessivas como 'prezado' ou 'atenciosamente'. Seja objetivo 
mas não robótico."
```

#### 4. Ajustando a Classificação de Urgência

Personalize os critérios de urgência para sua realidade:

```markdown
### Meus Critérios de Urgência:

🔴 **Alta (Vermelho):**
- Emails do meu gestor direto
- Menção de "urgente", "ASAP", "crítico"
- Prazos para hoje ou amanhã
- Clientes VIP: [lista de domínios/nomes]
- Assuntos contendo: [palavras-chave específicas]

🟡 **Média (Amarelo):**
- Prazos para esta semana
- Solicitações de resposta ou confirmação
- Emails de colegas de equipe
- Assuntos de projetos ativos

🟢 **Baixa (Verde):**
- Newsletters e informativos
- Emails de marketing
- Convites para eventos opcionais
- Atualizações de sistema
```

#### 5. Personalizando Remetentes VIP

Adicione tratamento especial para remetentes importantes:

```markdown
### Remetentes VIP (sempre urgência alta):
- CEO: joao.silva@empresa.com
- Meu gestor: maria.santos@empresa.com
- Cliente principal: *@clientevip.com
- Diretoria: *@diretoria.empresa.com

### Remetentes para Ignorar (sempre urgência baixa):
- Newsletters: *@newsletter.*
- Marketing: marketing@*
- Notificações: noreply@*
```

---

### Criando Seu Prompt Personalizado

Siga este template para criar um prompt totalmente personalizado:

```markdown
Você é meu assistente pessoal de emails. Analise o email abaixo 
seguindo MINHAS preferências pessoais.

### MINHAS PREFERÊNCIAS:

**Tamanho do Resumo:** [escolha: 1 frase / 2-3 frases / 4-5 frases]

**Foco Principal:** [escolha: ações / decisões / dados / contexto]

**Tom:** [escolha: formal / casual / técnico / objetivo]

**Formato de Saída:** [escolha: curto / padrão / detalhado / executivo]

**Remetentes VIP (sempre urgência alta):**
- [liste seus remetentes importantes]

**Palavras-chave de Urgência:**
- [liste palavras que indicam urgência para você]

**Informações que SEMPRE quero ver:**
- [liste o que é importante para você]

**Informações que posso IGNORAR:**
- [liste o que não é relevante]

---

Email para analisar:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

Gere o resumo seguindo minhas preferências acima.
```

---

### Exemplos de Prompts Personalizados por Perfil

#### Perfil: Gestor de Projetos

```markdown
### Preferências - Gestor de Projetos:

**Foco:** Prazos, entregas, bloqueios e dependências
**Formato:** Executivo com bullet points
**Urgência Alta:** Menção de "bloqueado", "atrasado", "risco"

Ao resumir, SEMPRE inclua:
- Status do projeto/tarefa mencionado
- Impacto em cronograma
- Dependências identificadas
- Próximos passos claros

Ao resumir, IGNORE:
- Detalhes técnicos de implementação
- Discussões de design
- Contexto histórico extenso
```

#### Perfil: Desenvolvedor

```markdown
### Preferências - Desenvolvedor:

**Foco:** Requisitos técnicos, bugs, especificações
**Formato:** Detalhado para emails técnicos, curto para administrativos
**Urgência Alta:** "bug em produção", "deploy", "incidente"

Ao resumir, SEMPRE inclua:
- Requisitos técnicos específicos
- Ambiente afetado (dev/staging/prod)
- Links para tickets/PRs mencionados
- Código ou configurações citadas

Ao resumir, IGNORE:
- Formalidades e saudações
- Contexto de negócio extenso
- Discussões não-técnicas
```

#### Perfil: Executivo/Diretor

```markdown
### Preferências - Executivo:

**Foco:** Decisões, impacto financeiro, riscos estratégicos
**Formato:** Executivo ultra-conciso
**Urgência Alta:** Valores acima de R$50.000, menção de "board", "investidor"

Ao resumir, SEMPRE inclua:
- Decisão necessária (sim/não/valor)
- Impacto financeiro
- Risco se não agir
- Recomendação clara

Ao resumir, IGNORE:
- Detalhes operacionais
- Histórico de discussões
- Informações técnicas
```

#### Perfil: Atendimento ao Cliente

```markdown
### Preferências - Atendimento:

**Foco:** Problema do cliente, sentimento, urgência de resolução
**Formato:** Padrão com destaque para tom do cliente
**Urgência Alta:** "reclamação", "cancelar", "insatisfeito", clientes premium

Ao resumir, SEMPRE inclua:
- Problema específico relatado
- Tom/sentimento do cliente (irritado/neutro/satisfeito)
- Histórico de interações se mencionado
- Expectativa do cliente

Ao resumir, IGNORE:
- Assinaturas e disclaimers
- Informações de contato repetidas
```

---

### Salvando Suas Preferências

Para não precisar repetir suas preferências a cada uso, você pode:

1. **Incluir no System Prompt do Agente:**
   Adicione suas preferências no prompt principal do assistente no OpenClaw.

2. **Criar Comandos Personalizados:**
   Configure comandos como `/resumo-rapido`, `/resumo-completo` com diferentes configurações.

3. **Usar Variáveis de Contexto:**
   Armazene preferências em variáveis que o agente consulta automaticamente.

**Exemplo de System Prompt com Preferências:**

```markdown
Você é meu assistente de emails. SEMPRE siga estas preferências:

FORMATO PADRÃO: 2-3 frases
TOM: Profissional mas direto
FOCO: Ações e prazos

REMETENTES VIP (urgência alta automática):
- *@diretoria.empresa.com
- cliente.importante@clientevip.com

CLASSIFICAÇÃO DE URGÊNCIA:
- 🔴 Alta: VIPs, "urgente", prazos hoje/amanhã
- 🟡 Média: Prazos esta semana, pedidos de resposta
- 🟢 Baixa: Informativos, newsletters

Quando eu pedir resumo sem especificar formato, use o PADRÃO.
Quando eu disser "resumo rápido", use formato CURTO.
Quando eu disser "resumo completo", use formato DETALHADO.
```

---

### Testando Suas Personalizações

Após configurar suas preferências, teste com diferentes tipos de email:

| Tipo de Email | O que Verificar |
|---------------|-----------------|
| Email urgente | Urgência classificada corretamente? |
| Email longo | Resumo no tamanho desejado? |
| Email de VIP | Tratamento especial aplicado? |
| Newsletter | Classificada como baixa urgência? |
| Email técnico | Foco correto nos detalhes? |

**Checklist de Validação:**

- [ ] Tamanho do resumo está conforme preferência
- [ ] Tom da linguagem está adequado
- [ ] Foco está nos elementos importantes para mim
- [ ] Urgência está sendo classificada corretamente
- [ ] Remetentes VIP estão sendo priorizados
- [ ] Informações irrelevantes estão sendo omitidas

---

*Validates: Requirements 7.6*

---

## Tratamento de Casos Especiais

### Emails Muito Longos

```markdown
Para emails com mais de 500 palavras:
1. Identifique as seções principais
2. Resuma cada seção em uma frase
3. Consolide em no máximo 3 frases finais
4. Priorize informações acionáveis
```

### Emails com Anexos

```markdown
Quando o email mencionar anexos:
- Indique no resumo: "[Contém anexo: tipo do anexo]"
- Se a ação envolver o anexo, especifique
```

**Exemplo:**
```
📝 **Resumo:** Contrato para assinatura em anexo. Cláusula 5 foi 
   ajustada conforme solicitado. [Contém anexo: PDF]
⚡ **Ação:** Revisar anexo e assinar digitalmente
```

### Emails em Inglês

```markdown
Para emails em inglês:
- Gere o resumo em português
- Mantenha termos técnicos em inglês se necessário
- Traduza a ação requerida
```

### Emails Sem Conteúdo Claro

```markdown
Para emails vagos ou sem propósito claro:
📝 **Resumo:** Email sem propósito claro identificado. 
   [Descreva o que foi possível extrair]
⚡ **Ação:** Considerar solicitar esclarecimento ao remetente
```

---

## Métricas de Qualidade do Resumo

### Checklist de Validação

Use este checklist para verificar se o resumo está bem formatado:

- [ ] Resumo tem no máximo 3 frases
- [ ] Remetente está identificado corretamente
- [ ] Assunto está presente
- [ ] Ação está clara (ou "Nenhuma ação necessária")
- [ ] Urgência está classificada
- [ ] Formato usa os emojis corretos
- [ ] Informações essenciais foram capturadas
- [ ] Nenhuma informação irrelevante foi incluída

### Indicadores de Bom Resumo

| Indicador | Descrição |
|-----------|-----------|
| **Completude** | Captura todas as informações essenciais |
| **Concisão** | Não excede 3 frases |
| **Clareza** | Fácil de entender sem ler o original |
| **Acionabilidade** | Ação clara e específica |
| **Consistência** | Formato padronizado |

---

## Troubleshooting

### Resumos Muito Longos

**Problema:** Resumos com mais de 3 frases

**Solução:** Adicione ao prompt:
```
IMPORTANTE: O resumo DEVE ter NO MÁXIMO 3 frases curtas. 
Se precisar de mais espaço, priorize informações acionáveis.
```

### Ações Não Identificadas

**Problema:** Emails com pedidos marcados como "sem ação"

**Solução:** Melhore as instruções de identificação:
```
Procure por ações mesmo quando implícitas:
- Perguntas que esperam resposta
- Menções a "aguardo", "preciso", "favor"
- Qualquer solicitação de feedback ou confirmação
```

### Formato Inconsistente

**Problema:** Às vezes usa emojis, às vezes não

**Solução:** Reforce o formato exato:
```
SEMPRE use EXATAMENTE este formato, sem variações:
📧 **De:** ...
📋 **Assunto:** ...
📝 **Resumo:** ...
⚡ **Ação:** ...
🔔 **Urgência:** ...
```

---

## Próximos Passos

Após dominar os prompts de resumo:

1. ✅ Pratique com seus emails reais
2. 📚 Prossiga para o **Módulo 5: Proposta de Respostas**
3. 🔧 Personalize os prompts conforme sua necessidade

---

*Validates: Requirements 7.1, 7.2, 7.4*
