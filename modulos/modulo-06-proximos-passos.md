# Módulo 6: Sugestão de Próximos Passos com IA

## Visão Geral

| Informação | Detalhe |
|------------|---------|
| **Duração estimada** | 30-45 minutos |
| **Objetivo** | Configurar o assistente para extrair action items e sugerir próximos passos |
| **Resultado esperado** | Lista de tarefas categorizadas por urgência e tipo |
| **Pré-requisitos** | Módulos 1, 2, 3, 4 e 5 concluídos, Gmail integrado |

---

## Por que Extrair Action Items com IA?

Emails frequentemente contêm tarefas implícitas que podem passar despercebidas. Uma solicitação de reunião, um pedido de informação ou uma decisão pendente podem se perder em meio ao volume de mensagens. O assistente de IA resolve esse problema identificando e organizando automaticamente todas as ações necessárias.

### O Problema

| Situação | Impacto |
|----------|---------|
| Tarefas implícitas em emails longos | Ações importantes passam despercebidas |
| Múltiplos emails com diferentes prazos | Dificuldade em priorizar |
| Falta de categorização | Mistura de tarefas, reuniões e follow-ups |
| Prazos não registrados | Compromissos perdidos |

### A Solução: Extração Inteligente de Action Items

Com o assistente configurado, você pode:

- ✅ **Identificar tarefas implícitas** em qualquer email
- ✅ **Categorizar ações** por tipo (tarefa, reunião, follow-up, decisão)
- ✅ **Priorizar por urgência** (alta, média, baixa)
- ✅ **Sugerir prazos** baseados no contexto
- ✅ **Gerar checklists** prontas para execução

**Analogia:** É como ter um assistente executivo que lê seus emails e prepara uma lista organizada de tudo que você precisa fazer.

---

## Estrutura dos Action Items

O assistente extrai e organiza as tarefas seguindo uma estrutura padronizada que facilita a priorização e execução.

### Formato Padrão de Extração

```
📧 **Email Analisado:**
De: [remetente]
Assunto: [assunto]

---

## 📋 Action Items Identificados

### 🔴 Prioridade Alta
- [ ] **[Categoria]** Descrição da tarefa
  - 📅 Prazo: [data sugerida]
  - 💡 Contexto: [informação relevante]

### 🟡 Prioridade Média
- [ ] **[Categoria]** Descrição da tarefa
  - 📅 Prazo: [data sugerida]
  - 💡 Contexto: [informação relevante]

### 🟢 Prioridade Baixa
- [ ] **[Categoria]** Descrição da tarefa
  - 📅 Prazo: [data sugerida]
  - 💡 Contexto: [informação relevante]

---

📊 **Resumo:** X tarefas identificadas (Y alta, Z média, W baixa)
```

### Categorias de Ações

O assistente classifica cada ação em uma das quatro categorias principais:

| Categoria | Ícone | Descrição | Exemplos |
|-----------|-------|-----------|----------|
| **Tarefa** | 📝 | Ação concreta a ser executada | Enviar relatório, revisar documento, preparar apresentação |
| **Reunião** | 📅 | Compromisso a ser agendado ou confirmado | Agendar call, confirmar presença, preparar pauta |
| **Follow-up** | 🔄 | Acompanhamento de algo pendente | Cobrar resposta, verificar status, retomar conversa |
| **Decisão** | ⚖️ | Escolha ou aprovação necessária | Aprovar orçamento, decidir fornecedor, validar proposta |

### Níveis de Urgência

| Urgência | Ícone | Critérios | Prazo Típico |
|----------|-------|-----------|--------------|
| **Alta** | 🔴 | Prazo explícito curto, palavras como "urgente", "ASAP", "hoje" | Até 24h |
| **Média** | 🟡 | Prazo implícito, importância moderada, sem urgência explícita | 2-7 dias |
| **Baixa** | 🟢 | Sem prazo definido, "quando puder", informativo | Mais de 7 dias |

---

## Fluxo de Extração de Action Items

Entenda como o assistente processa o email e identifica as tarefas.

### Diagrama do Fluxo

```
┌─────────────────────────────────────────────────────────────────┐
│           FLUXO DE EXTRAÇÃO DE ACTION ITEMS                      │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │      Você       │
    │    solicita     │
    │   action items  │
    └────────┬────────┘
             │
             │ 1. "Extraia tarefas do email do João"
             ▼
    ┌─────────────────┐
    │    OpenClaw     │
    │     recebe      │
    │     comando     │
    └────────┬────────┘
             │
             │ 2. Busca email via Gmail API
             ▼
    ┌─────────────────┐
    │     Gmail       │
    │    retorna      │
    │     email       │
    └────────┬────────┘
             │
             │ 3. Analisa conteúdo completo
             ▼
    ┌─────────────────┐
    │     Gemini      │
    │   identifica    │
    │ ações implícitas│
    └────────┬────────┘
             │
             │ 4. Categoriza por tipo
             ▼
    ┌─────────────────┐
    │     Gemini      │
    │   classifica    │
    │   urgência      │
    └────────┬────────┘
             │
             │ 5. Sugere prazos
             ▼
    ┌─────────────────┐
    │     Gemini      │
    │    formata      │
    │   checklist     │
    └────────┬────────┘
             │
             │ 6. Apresenta lista organizada
             ▼
    ┌─────────────────┐
    │      Você       │
    │    executa      │
    │     ações       │
    └─────────────────┘
```

### Etapas Detalhadas

#### Etapa 1: Solicitação
Você pede ao assistente para extrair tarefas. Pode ser:
- "Extraia as tarefas do email do João"
- "Quais ações preciso tomar com base nesse email?"
- "Liste os próximos passos do último email"

#### Etapa 2: Busca do Email
O OpenClaw usa a integração Gmail para buscar o email especificado.

#### Etapa 3: Análise de Conteúdo
O Gemini analisa o email completo para identificar:
- Solicitações explícitas ("por favor, envie...")
- Tarefas implícitas ("seria bom se...")
- Prazos mencionados ou inferíveis
- Contexto e relacionamentos

#### Etapa 4: Categorização
Cada ação identificada é classificada em uma categoria:
- **Tarefa**: Ação concreta a executar
- **Reunião**: Compromisso a agendar
- **Follow-up**: Acompanhamento necessário
- **Decisão**: Escolha a ser feita

#### Etapa 5: Priorização
O assistente atribui urgência baseado em:
- Prazos explícitos no email
- Palavras-chave de urgência
- Contexto do remetente
- Importância implícita

#### Etapa 6: Apresentação
As tarefas são apresentadas em formato de checklist organizada por prioridade.

---

## Passo a Passo: Configurando Extração de Action Items

Vamos configurar seu assistente para extrair e categorizar tarefas automaticamente.

### Passo 1: Acessar Configurações do Agente

1. Faça login no OpenClaw: https://openclaw.io
2. No menu lateral, clique em **"Agents"**
3. Selecione seu agente **"Assistente Inbox Zero"**
4. Procure a seção **"System Prompt"** ou **"Instruções do Sistema"**

---

### Passo 2: Adicionar Instruções de Extração de Tarefas

No System Prompt do seu agente, adicione as seguintes instruções:

```markdown
## Instruções para Extração de Action Items

Quando solicitado a extrair tarefas ou action items de um email, siga este processo:

### 1. Análise Completa do Email
Leia o email inteiro e identifique:
- Solicitações explícitas (pedidos diretos)
- Tarefas implícitas (expectativas não verbalizadas diretamente)
- Prazos mencionados ou inferíveis
- Compromissos sugeridos
- Decisões pendentes
- Acompanhamentos necessários

### 2. Categorização de Cada Ação
Classifique cada ação identificada em UMA das categorias:

📝 **Tarefa** - Ação concreta a ser executada
- Exemplos: enviar documento, revisar proposta, preparar relatório

📅 **Reunião** - Compromisso a ser agendado ou confirmado
- Exemplos: agendar call, confirmar presença, preparar pauta

🔄 **Follow-up** - Acompanhamento de algo pendente
- Exemplos: cobrar resposta, verificar status, retomar conversa

⚖️ **Decisão** - Escolha ou aprovação necessária
- Exemplos: aprovar orçamento, decidir fornecedor, validar proposta

### 3. Classificação de Urgência
Atribua urgência baseado nos seguintes critérios:

🔴 **Alta** (prazo até 24h):
- Palavras: "urgente", "ASAP", "hoje", "imediato", "crítico"
- Prazo explícito curto
- Impacto significativo se atrasado

🟡 **Média** (prazo 2-7 dias):
- Prazo implícito ou moderado
- Importância clara mas sem urgência extrema
- Palavras: "esta semana", "em breve", "quando possível"

🟢 **Baixa** (prazo > 7 dias):
- Sem prazo definido
- Palavras: "quando puder", "sem pressa", "para sua informação"
- Caráter informativo ou opcional

### 4. Sugestão de Prazos
Para cada ação, sugira um prazo baseado em:
- Prazo explícito mencionado no email
- Contexto e urgência implícita
- Boas práticas de resposta (ex: emails de cliente = 24-48h)
- Tipo de ação (reuniões precisam de antecedência)

### 5. Formato de Apresentação
Use EXATAMENTE este formato:

📧 **Email Analisado:**
De: [remetente]
Assunto: [assunto]

---

## 📋 Action Items Identificados

### 🔴 Prioridade Alta
- [ ] **[Categoria]** Descrição da tarefa
  - 📅 Prazo sugerido: [data]
  - 💡 Contexto: [informação relevante do email]

### 🟡 Prioridade Média
- [ ] **[Categoria]** Descrição da tarefa
  - 📅 Prazo sugerido: [data]
  - 💡 Contexto: [informação relevante do email]

### 🟢 Prioridade Baixa
- [ ] **[Categoria]** Descrição da tarefa
  - 📅 Prazo sugerido: [data]
  - 💡 Contexto: [informação relevante do email]

---

📊 **Resumo:** X tarefas identificadas (Y alta, Z média, W baixa)

💡 **Recomendação:** [Sugestão de por onde começar]
```

---

### Passo 3: Salvar Configurações

1. Revise as instruções adicionadas
2. Clique em **"Save"** ou **"Salvar"**
3. Aguarde a confirmação de sucesso

---

### Passo 4: Testar a Extração de Tarefas

Vamos testar se o assistente está extraindo e categorizando corretamente.

#### Teste 1: Extrair Tarefas de Email Específico

No chat do assistente, digite:

```
Extraia as tarefas do meu email mais recente não lido
```

**Resposta esperada:** Lista de action items categorizados por urgência e tipo.

---

#### Teste 2: Verificar Categorização

Digite:

```
Analise o email do cliente e liste todas as ações que preciso tomar
```

**Resposta esperada:** Tarefas organizadas por categoria (tarefa/reunião/follow-up/decisão).

---

#### Teste 3: Verificar Priorização

Digite:

```
Quais são as tarefas urgentes nos meus emails de hoje?
```

**Resposta esperada:** Lista filtrada mostrando apenas itens de alta prioridade.

---

## Exemplos Práticos de Extração de Action Items

### Exemplo 1: Email de Cliente com Múltiplas Solicitações

**Email original:**
```
De: maria.santos@clientexyz.com
Assunto: Projeto Alpha - Próximos Passos

Prezado João,

Obrigada pela apresentação de ontem. A diretoria aprovou o projeto 
e gostaríamos de avançar rapidamente.

Precisamos do seguinte:
1. Contrato revisado até sexta-feira
2. Cronograma detalhado para a próxima semana
3. Uma reunião com a equipe técnica - pode ser quinta às 14h?

Também seria interessante, quando você puder, nos enviar cases 
de projetos similares para compartilhar internamente.

Aguardo seu retorno.

Atenciosamente,
Maria Santos
Gerente de Projetos
Cliente XYZ
```

**Extração do assistente:**

```
📧 **Email Analisado:**
De: Maria Santos <maria.santos@clientexyz.com>
Assunto: Projeto Alpha - Próximos Passos

---

## 📋 Action Items Identificados

### 🔴 Prioridade Alta

- [ ] **📝 Tarefa** Revisar e enviar contrato do Projeto Alpha
  - 📅 Prazo sugerido: Sexta-feira (prazo explícito)
  - 💡 Contexto: Diretoria aprovou, cliente quer avançar rapidamente

- [ ] **📅 Reunião** Confirmar reunião com equipe técnica
  - 📅 Prazo sugerido: Responder hoje (reunião proposta para quinta 14h)
  - 💡 Contexto: Cliente sugeriu quinta às 14h, verificar disponibilidade

### 🟡 Prioridade Média

- [ ] **📝 Tarefa** Elaborar cronograma detalhado do projeto
  - 📅 Prazo sugerido: Próxima semana (prazo implícito)
  - 💡 Contexto: Necessário para planejamento interno do cliente

### 🟢 Prioridade Baixa

- [ ] **📝 Tarefa** Compilar cases de projetos similares
  - 📅 Prazo sugerido: Próximas 2 semanas (sem urgência - "quando puder")
  - 💡 Contexto: Para compartilhamento interno, não bloqueia o projeto

---

📊 **Resumo:** 4 tarefas identificadas (2 alta, 1 média, 1 baixa)

💡 **Recomendação:** Comece confirmando a reunião de quinta (resposta 
   rápida esperada) e depois foque no contrato que tem prazo fixo.
```

---

### Exemplo 2: Email Interno com Decisões Pendentes

**Email original:**
```
De: pedro.lima@empresa.com
Assunto: Definições pendentes - Projeto Beta

João,

Precisamos fechar algumas definições do Projeto Beta:

- Qual fornecedor vamos escolher? A proposta da Empresa A é 15% 
  mais barata, mas a Empresa B tem melhor prazo de entrega.
  
- O orçamento adicional de R$ 50k foi aprovado? Sem isso não 
  conseguimos incluir o módulo de relatórios.

- Sobre a data de lançamento: marketing quer antecipar para 
  março, mas a equipe técnica diz que abril é mais seguro. 
  Qual sua posição?

Ah, e não esqueça de me mandar o relatório de status que o 
diretor pediu - ele quer até amanhã.

Abraço,
Pedro
```

**Extração do assistente:**

```
📧 **Email Analisado:**
De: Pedro Lima <pedro.lima@empresa.com>
Assunto: Definições pendentes - Projeto Beta

---

## 📋 Action Items Identificados

### 🔴 Prioridade Alta

- [ ] **📝 Tarefa** Enviar relatório de status para o diretor
  - 📅 Prazo sugerido: Amanhã (prazo explícito do diretor)
  - 💡 Contexto: Solicitação do diretor, prazo curto

- [ ] **⚖️ Decisão** Definir data de lançamento (março vs abril)
  - 📅 Prazo sugerido: Esta semana (bloqueia planejamento)
  - 💡 Contexto: Marketing quer março, técnico recomenda abril

### 🟡 Prioridade Média

- [ ] **⚖️ Decisão** Escolher fornecedor (Empresa A vs Empresa B)
  - 📅 Prazo sugerido: Esta semana (impacta cronograma)
  - 💡 Contexto: A = 15% mais barato, B = melhor prazo

- [ ] **🔄 Follow-up** Verificar aprovação do orçamento adicional de R$ 50k
  - 📅 Prazo sugerido: Próximos 2 dias (bloqueia módulo de relatórios)
  - 💡 Contexto: Necessário para incluir módulo de relatórios

---

📊 **Resumo:** 4 tarefas identificadas (2 alta, 2 média, 0 baixa)

💡 **Recomendação:** Priorize o relatório de status (prazo do diretor). 
   Para as decisões, considere agendar uma reunião rápida com Pedro 
   para alinhar todas de uma vez.
```

---

### Exemplo 3: Email com Tarefas Implícitas

**Email original:**
```
De: ana.costa@parceiro.com
Assunto: Re: Parceria estratégica

Oi João!

Foi ótimo conversar com você ontem. Fiquei animada com as 
possibilidades de parceria.

Como combinamos, vou preparar uma proposta formal do nosso lado. 
Seria legal se você pudesse compartilhar mais detalhes sobre o 
volume esperado de clientes - isso vai me ajudar a calibrar os 
números.

Meu chefe também ficou interessado e quer conhecer você. Que tal 
um almoço na semana que vem?

Ah, vi que você postou aquele artigo sobre IA no LinkedIn. 
Muito bom! Vou compartilhar com minha equipe.

Abraços,
Ana
```

**Extração do assistente:**

```
📧 **Email Analisado:**
De: Ana Costa <ana.costa@parceiro.com>
Assunto: Re: Parceria estratégica

---

## 📋 Action Items Identificados

### 🟡 Prioridade Média

- [ ] **📝 Tarefa** Enviar detalhes sobre volume esperado de clientes
  - 📅 Prazo sugerido: Próximos 3 dias (Ana precisa para proposta)
  - 💡 Contexto: Informação necessária para Ana calibrar proposta formal

- [ ] **📅 Reunião** Agendar almoço com Ana e chefe dela
  - 📅 Prazo sugerido: Responder em 2 dias (reunião na semana que vem)
  - 💡 Contexto: Chefe de Ana quer conhecer você, oportunidade de networking

### 🟢 Prioridade Baixa

- [ ] **🔄 Follow-up** Acompanhar recebimento da proposta formal de Ana
  - 📅 Prazo sugerido: Próxima semana (aguardar Ana preparar)
  - 💡 Contexto: Ana vai preparar proposta, verificar se recebeu

---

📊 **Resumo:** 3 tarefas identificadas (0 alta, 2 média, 1 baixa)

💡 **Recomendação:** Envie os dados de volume primeiro (desbloqueia 
   a proposta de Ana) e já sugira datas para o almoço na resposta.
```

---

### Exemplo 4: Email Urgente com Problema

**Email original:**
```
De: suporte@sistemacritico.com
Assunto: URGENTE - Sistema fora do ar

João,

O sistema de vendas está fora do ar desde às 14h. Já tentamos 
reiniciar os servidores mas o problema persiste.

Precisamos:
- Acesso às credenciais do banco de dados de produção
- Autorização para acionar o suporte premium (custo adicional)
- Que você avise o time comercial sobre a indisponibilidade

O diretor comercial já está cobrando. Cada hora parada são 
aproximadamente R$ 10k em vendas perdidas.

Aguardo retorno URGENTE.

Carlos
Equipe de Infraestrutura
```

**Extração do assistente:**

```
📧 **Email Analisado:**
De: Carlos <suporte@sistemacritico.com>
Assunto: URGENTE - Sistema fora do ar

---

## 📋 Action Items Identificados

### 🔴 Prioridade Alta

- [ ] **📝 Tarefa** Fornecer credenciais do banco de dados de produção
  - 📅 Prazo sugerido: IMEDIATO (sistema fora do ar)
  - 💡 Contexto: Necessário para diagnóstico, cada hora = R$ 10k perdidos

- [ ] **⚖️ Decisão** Autorizar acionamento do suporte premium
  - 📅 Prazo sugerido: IMEDIATO (custo adicional requer aprovação)
  - 💡 Contexto: Pode acelerar resolução, avaliar custo vs prejuízo

- [ ] **📝 Tarefa** Comunicar time comercial sobre indisponibilidade
  - 📅 Prazo sugerido: IMEDIATO (diretor já cobrando)
  - 💡 Contexto: Evitar que comercial prometa o que não pode entregar

---

📊 **Resumo:** 3 tarefas identificadas (3 alta, 0 média, 0 baixa)

⚠️ **ALERTA:** Todas as tarefas são urgentes e impactam diretamente 
   o faturamento. Recomendo tratar imediatamente.

💡 **Recomendação:** 
   1. Envie as credenciais primeiro (desbloqueia diagnóstico)
   2. Autorize o suporte premium (custo < prejuízo por hora)
   3. Avise o comercial em paralelo
```

---

## Comandos Úteis para Extração de Tarefas

### Comandos Básicos

| Comando | O que faz |
|---------|-----------|
| `"Extraia as tarefas desse email"` | Lista todas as ações identificadas |
| `"Quais são os próximos passos?"` | Mesmo que acima, linguagem alternativa |
| `"O que preciso fazer com base nesse email?"` | Foco em ações do usuário |
| `"Liste os action items"` | Termo técnico para tarefas |

### Comandos com Filtros

| Comando | O que faz |
|---------|-----------|
| `"Mostre apenas as tarefas urgentes"` | Filtra por prioridade alta |
| `"Quais reuniões preciso agendar?"` | Filtra por categoria "reunião" |
| `"Que decisões estão pendentes?"` | Filtra por categoria "decisão" |
| `"O que preciso acompanhar?"` | Filtra por categoria "follow-up" |

### Comandos para Múltiplos Emails

| Comando | O que faz |
|---------|-----------|
| `"Extraia tarefas de todos os emails não lidos"` | Consolida de vários emails |
| `"Quais são minhas tarefas urgentes de hoje?"` | Filtra por data e urgência |
| `"Liste tudo que preciso fazer esta semana"` | Visão semanal consolidada |

---

## Como o Assistente Sugere Prazos

O assistente utiliza análise contextual inteligente para sugerir prazos realistas para cada tarefa identificada. Entenda como funciona esse processo.

### Fatores Analisados para Sugestão de Prazos

O assistente considera múltiplos fatores ao sugerir um prazo:

```
┌─────────────────────────────────────────────────────────────────┐
│           ANÁLISE CONTEXTUAL PARA SUGESTÃO DE PRAZOS            │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │   Email com     │
    │   action item   │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────────────────────────────────┐
    │         FATORES ANALISADOS                   │
    ├─────────────────────────────────────────────┤
    │ 1. Prazos explícitos no texto               │
    │ 2. Palavras de urgência                     │
    │ 3. Importância do remetente                 │
    │ 4. Tipo de ação (tarefa/reunião/decisão)    │
    │ 5. Contexto do relacionamento               │
    │ 6. Padrões de resposta esperados            │
    └────────┬────────────────────────────────────┘
             │
             ▼
    ┌─────────────────┐
    │  Prazo sugerido │
    │   com contexto  │
    └─────────────────┘
```

### 1. Detecção de Prazos Explícitos

O assistente identifica menções diretas de datas e prazos:

| Padrão Detectado | Interpretação | Prazo Sugerido |
|------------------|---------------|----------------|
| "até sexta-feira" | Data específica | Sexta-feira |
| "para amanhã" | Dia seguinte | Amanhã |
| "até dia 15" | Data numérica | Dia 15 do mês |
| "próxima semana" | Período relativo | Segunda-feira próxima |
| "em 3 dias" | Contagem de dias | Data calculada |
| "final do mês" | Período do mês | Último dia útil |

**Exemplo de detecção:**

```
Email: "Preciso do relatório até quinta-feira para a reunião de sexta."

Análise do assistente:
- Prazo explícito detectado: "até quinta-feira"
- Contexto adicional: reunião de sexta (justifica o prazo)
- Prazo sugerido: Quinta-feira (prazo explícito)
```

### 2. Análise de Palavras de Urgência

Palavras-chave indicam o nível de urgência e influenciam o prazo:

| Categoria | Palavras-Chave | Prazo Típico |
|-----------|----------------|--------------|
| **Imediato** | "urgente", "ASAP", "agora", "imediato", "crítico" | Até 4 horas |
| **Muito Urgente** | "hoje", "o mais rápido possível", "prioridade máxima" | Até 24 horas |
| **Urgente** | "amanhã", "logo", "em breve", "assim que puder" | 24-48 horas |
| **Normal** | "esta semana", "nos próximos dias" | 3-5 dias |
| **Baixa** | "quando puder", "sem pressa", "quando tiver tempo" | 1-2 semanas |

**Exemplo de análise:**

```
Email: "João, precisamos URGENTE da aprovação do orçamento."

Análise do assistente:
- Palavra de urgência: "URGENTE" (maiúsculas = ênfase)
- Sem prazo explícito
- Prazo sugerido: Hoje (até 4 horas)
- Justificativa: Palavra de urgência em destaque
```

### 3. Importância do Remetente

O assistente considera quem enviou o email:

| Tipo de Remetente | Ajuste de Prazo | Justificativa |
|-------------------|-----------------|---------------|
| **Diretor/C-Level** | -50% do prazo normal | Alta prioridade organizacional |
| **Cliente externo** | -30% do prazo normal | Impacto em relacionamento comercial |
| **Gestor direto** | -20% do prazo normal | Hierarquia direta |
| **Colega de equipe** | Prazo normal | Prioridade padrão |
| **Fornecedor** | +20% do prazo normal | Menor urgência relativa |
| **Newsletter/Automático** | Sem prazo | Informativo apenas |

**Exemplo de ajuste:**

```
Email de: CEO da empresa
Assunto: "Apresentação para investidores"
Conteúdo: "Precisa revisar os slides esta semana."

Análise do assistente:
- Prazo base: "esta semana" = 5 dias
- Ajuste por remetente (CEO): -50%
- Prazo sugerido: 2-3 dias
- Justificativa: Remetente de alta prioridade
```

### 4. Tipo de Ação e Prazo Padrão

Cada tipo de ação tem um prazo padrão quando não especificado:

| Tipo de Ação | Prazo Padrão | Motivo |
|--------------|--------------|--------|
| **Responder email** | 24-48h | Expectativa de comunicação profissional |
| **Agendar reunião** | 24h | Necessário confirmar disponibilidade |
| **Enviar documento** | 2-3 dias | Tempo para preparação |
| **Tomar decisão** | 3-5 dias | Tempo para análise |
| **Follow-up** | 3-7 dias | Aguardar resposta anterior |
| **Revisar material** | 2-5 dias | Depende da complexidade |

### 5. Contexto do Relacionamento

O assistente aprende padrões de comunicação:

```
Histórico com remetente "Maria Santos":
- Tempo médio de resposta esperado: 24h
- Frequência de emails urgentes: Alta
- Padrão de follow-up: Cobra em 48h se não responder

Ajuste: Priorizar emails de Maria Santos
```

### Configurando Preferências de Prazo

Você pode personalizar como o assistente sugere prazos adicionando instruções ao System Prompt:

```markdown
## Preferências de Prazo

Ao sugerir prazos, considere:
- Meu horário de trabalho: 09:00 às 18:00, segunda a sexta
- Emails de clientes: sempre prioridade alta, prazo máximo 24h
- Emails do diretor João: prioridade máxima, responder no mesmo dia
- Tarefas sem prazo explícito: sugerir 3 dias úteis
- Nunca sugerir prazos em finais de semana
```

### Exemplo Completo de Sugestão de Prazo

**Email recebido:**
```
De: cliente.importante@empresa.com
Assunto: Proposta comercial - Projeto Delta

Olá João,

Gostamos muito da apresentação de ontem. A diretoria quer 
avançar com o projeto e precisa da proposta comercial 
detalhada para análise na reunião de quinta.

Também seria interessante incluir cases de sucesso similares, 
se possível.

Aguardamos ansiosamente!

Ana Paula
Gerente de Compras
```

**Análise do assistente:**

```
📧 **Email Analisado:**
De: Ana Paula <cliente.importante@empresa.com>
Assunto: Proposta comercial - Projeto Delta

---

## 📋 Action Items com Prazos Sugeridos

### 🔴 Prioridade Alta

- [ ] **📝 Tarefa** Elaborar proposta comercial detalhada
  - 📅 Prazo sugerido: **Quarta-feira** (véspera da reunião)
  - 💡 Análise do prazo:
    - Prazo implícito: "reunião de quinta" → entregar antes
    - Remetente: Cliente (prioridade alta)
    - Contexto: Diretoria aguardando → urgência real
    - Recomendação: Entregar quarta para revisão antes da reunião

### 🟡 Prioridade Média

- [ ] **📝 Tarefa** Compilar cases de sucesso similares
  - 📅 Prazo sugerido: **Quarta-feira** (junto com proposta)
  - 💡 Análise do prazo:
    - Indicador: "se possível" → não obrigatório
    - Contexto: Complementa a proposta principal
    - Recomendação: Incluir na mesma entrega se viável

---

📊 **Resumo de Prazos:**
| Tarefa | Prazo | Dias Restantes |
|--------|-------|----------------|
| Proposta comercial | Quarta-feira | 2 dias |
| Cases de sucesso | Quarta-feira | 2 dias |

💡 **Recomendação:** Comece pela proposta comercial (item 
   obrigatório) e adicione os cases se o tempo permitir.
```

---

## Integrando Action Items com Ferramentas de Produtividade

Após extrair as tarefas, você pode integrá-las com suas ferramentas de produtividade favoritas. O assistente gera formatos compatíveis com as principais plataformas.

### Visão Geral das Integrações

```
┌─────────────────────────────────────────────────────────────────┐
│         INTEGRAÇÃO COM FERRAMENTAS DE PRODUTIVIDADE             │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │  Action Items   │
    │   Extraídos     │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────────────────────────────────┐
    │         FORMATOS DE EXPORTAÇÃO               │
    ├─────────────────────────────────────────────┤
    │ • Markdown (Notion, Obsidian)               │
    │ • Checklist (Todoist, Google Tasks)         │
    │ • Kanban (Trello, Asana)                    │
    │ • Calendário (Google Calendar)              │
    │ • CSV (Excel, Sheets)                       │
    └────────┬────────────────────────────────────┘
             │
             ▼
    ┌─────────────────────────────────────────────┐
    │         FERRAMENTAS SUPORTADAS               │
    ├──────────────┬──────────────┬───────────────┤
    │   Todoist    │    Notion    │    Trello     │
    │   Asana      │   Obsidian   │  ClickUp      │
    │ Google Tasks │   Evernote   │   Monday      │
    │ Apple Notes  │   Coda       │   Basecamp    │
    └──────────────┴──────────────┴───────────────┘
```

### Integração com Todoist

O Todoist é uma das ferramentas mais populares para gestão de tarefas. Veja como integrar:

#### Formato de Exportação para Todoist

Peça ao assistente:
```
Formate as tarefas extraídas para o Todoist
```

**Resposta do assistente:**

```
📋 **Tarefas formatadas para Todoist:**

Copie e cole no Todoist (uma tarefa por linha):

Revisar contrato do Projeto Alpha @trabalho #cliente p1 📅 sexta-feira
Confirmar reunião com equipe técnica @trabalho #reunião p1 📅 quinta 14:00
Elaborar cronograma detalhado @trabalho #projeto p2 📅 próxima semana
Compilar cases de projetos similares @trabalho #documentação p3

---
**Legenda:**
- @trabalho = Projeto
- #cliente, #reunião = Labels
- p1, p2, p3 = Prioridade (1=alta, 3=baixa)
- 📅 = Data de vencimento
```

#### Comandos Úteis para Todoist

| Comando | Resultado |
|---------|-----------|
| `"Exporte para Todoist"` | Formato com labels e prioridades |
| `"Crie projeto Todoist"` | Estrutura de projeto completa |
| `"Adicione subtarefas"` | Tarefas com itens aninhados |

### Integração com Notion

O Notion permite criar bases de dados estruturadas para suas tarefas.

#### Formato de Exportação para Notion

Peça ao assistente:
```
Formate as tarefas para uma tabela do Notion
```

**Resposta do assistente:**

```markdown
📋 **Tabela de Tarefas para Notion:**

| Tarefa | Categoria | Prioridade | Prazo | Status | Origem |
|--------|-----------|------------|-------|--------|--------|
| Revisar contrato do Projeto Alpha | 📝 Tarefa | 🔴 Alta | Sexta-feira | ⬜ A fazer | Email Maria Santos |
| Confirmar reunião equipe técnica | 📅 Reunião | 🔴 Alta | Quinta 14h | ⬜ A fazer | Email Maria Santos |
| Elaborar cronograma detalhado | 📝 Tarefa | 🟡 Média | Próxima semana | ⬜ A fazer | Email Maria Santos |
| Compilar cases similares | 📝 Tarefa | 🟢 Baixa | 2 semanas | ⬜ A fazer | Email Maria Santos |

---
**Para importar no Notion:**
1. Copie a tabela acima
2. Cole em uma página do Notion
3. O Notion converterá automaticamente em database
```

#### Template de Database Notion

Peça ao assistente para criar um template completo:

```
Crie um template de database Notion para minhas tarefas de email
```

**Resposta:**

```markdown
## 📧 Inbox Zero - Tarefas de Email

### Propriedades do Database:
- **Tarefa** (Title): Descrição da tarefa
- **Categoria** (Select): Tarefa, Reunião, Follow-up, Decisão
- **Prioridade** (Select): Alta, Média, Baixa
- **Prazo** (Date): Data de vencimento
- **Status** (Status): A fazer, Em progresso, Concluído
- **Origem** (Text): Email de origem
- **Remetente** (Text): Quem enviou
- **Contexto** (Text): Informações adicionais

### Views Sugeridas:
1. **📋 Lista** - Todas as tarefas
2. **📅 Calendário** - Por data de vencimento
3. **🎯 Kanban** - Por status
4. **🔴 Urgentes** - Filtro: Prioridade = Alta
```

### Integração com Trello

O Trello usa o sistema Kanban com cards e listas.

#### Formato de Exportação para Trello

Peça ao assistente:
```
Organize as tarefas em formato Kanban para o Trello
```

**Resposta do assistente:**

```
📋 **Estrutura Kanban para Trello:**

## Board: Inbox Zero - [Data]

### 📥 Lista: A Fazer (To Do)
┌─────────────────────────────────────┐
│ 🔴 Revisar contrato Projeto Alpha   │
│ 📅 Prazo: Sexta-feira               │
│ 🏷️ Labels: Cliente, Urgente         │
│ 📝 Checklist:                       │
│   □ Revisar cláusulas               │
│   □ Validar valores                 │
│   □ Enviar para aprovação           │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ 🔴 Confirmar reunião equipe técnica │
│ 📅 Prazo: Quinta 14h                │
│ 🏷️ Labels: Reunião, Urgente         │
│ 📝 Checklist:                       │
│   □ Verificar disponibilidade       │
│   □ Reservar sala                   │
│   □ Enviar convite                  │
└─────────────────────────────────────┘

### 🔄 Lista: Em Progresso
(vazia - mover cards conforme avança)

### ✅ Lista: Concluído
(vazia - mover cards finalizados)

---
**Para criar no Trello:**
1. Crie um novo board "Inbox Zero"
2. Crie as listas: A Fazer, Em Progresso, Concluído
3. Adicione os cards com as informações acima
```

### Integração com Google Tasks

O Google Tasks é integrado ao Gmail e Calendar, facilitando a gestão.

#### Formato de Exportação para Google Tasks

Peça ao assistente:
```
Formate para Google Tasks
```

**Resposta do assistente:**

```
📋 **Tarefas para Google Tasks:**

📁 Lista: Inbox Zero - [Data]

☐ Revisar contrato do Projeto Alpha
  📅 Sexta-feira
  📝 Diretoria aprovou, cliente quer avançar rapidamente

☐ Confirmar reunião com equipe técnica
  📅 Quinta-feira, 14:00
  📝 Cliente sugeriu quinta às 14h

☐ Elaborar cronograma detalhado
  📅 Próxima segunda-feira
  📝 Necessário para planejamento interno do cliente

☐ Compilar cases de projetos similares
  📅 Em 2 semanas
  📝 Para compartilhamento interno, não urgente

---
**Para adicionar no Google Tasks:**
1. Abra o Gmail ou Google Calendar
2. Clique no ícone de Tasks (barra lateral direita)
3. Crie uma nova lista "Inbox Zero"
4. Adicione cada tarefa com data e descrição
```

### Integração com Asana

O Asana oferece gestão de projetos robusta com múltiplas visualizações.

#### Formato de Exportação para Asana

```
Exporte as tarefas para formato Asana
```

**Resposta do assistente:**

```
📋 **Projeto Asana: Inbox Zero - [Data]**

## Seção: 🔴 Prioridade Alta

### Tarefa: Revisar contrato do Projeto Alpha
- **Responsável:** [Seu nome]
- **Data de entrega:** Sexta-feira
- **Descrição:** Diretoria aprovou o projeto, cliente quer avançar rapidamente
- **Subtarefas:**
  - [ ] Revisar cláusulas contratuais
  - [ ] Validar valores e condições
  - [ ] Obter aprovação interna
  - [ ] Enviar versão final
- **Tags:** Cliente, Contrato, Urgente

### Tarefa: Confirmar reunião com equipe técnica
- **Responsável:** [Seu nome]
- **Data de entrega:** Quinta-feira, 14:00
- **Descrição:** Cliente sugeriu quinta às 14h, verificar disponibilidade da equipe
- **Subtarefas:**
  - [ ] Verificar agenda da equipe
  - [ ] Reservar sala de reunião
  - [ ] Preparar pauta
  - [ ] Enviar convite
- **Tags:** Reunião, Cliente

## Seção: 🟡 Prioridade Média

### Tarefa: Elaborar cronograma detalhado
- **Responsável:** [Seu nome]
- **Data de entrega:** Próxima segunda-feira
- **Descrição:** Necessário para planejamento interno do cliente
- **Tags:** Planejamento, Projeto

## Seção: 🟢 Prioridade Baixa

### Tarefa: Compilar cases de projetos similares
- **Responsável:** [Seu nome]
- **Data de entrega:** Em 2 semanas
- **Descrição:** Para compartilhamento interno, não bloqueia o projeto
- **Tags:** Documentação
```

### Integração com Calendário (Google Calendar)

Para tarefas com prazo específico, crie eventos ou lembretes no calendário.

#### Criando Eventos a partir de Tarefas

Peça ao assistente:
```
Crie eventos no calendário para as tarefas com prazo
```

**Resposta do assistente:**

```
📅 **Eventos sugeridos para Google Calendar:**

### Evento 1: Prazo - Contrato Projeto Alpha
- **Data:** Sexta-feira
- **Horário:** 10:00 - 11:00 (bloco de trabalho)
- **Descrição:** Finalizar e enviar contrato revisado
- **Lembrete:** 1 dia antes, 2 horas antes
- **Cor:** Vermelho (urgente)

### Evento 2: Reunião Equipe Técnica
- **Data:** Quinta-feira
- **Horário:** 14:00 - 15:00
- **Local:** [A definir]
- **Participantes:** Equipe técnica + Cliente
- **Descrição:** Reunião de alinhamento Projeto Alpha
- **Lembrete:** 1 dia antes, 30 minutos antes
- **Cor:** Azul (reunião)

### Evento 3: Prazo - Cronograma
- **Data:** Segunda-feira (próxima semana)
- **Horário:** 09:00 - 10:00 (bloco de trabalho)
- **Descrição:** Finalizar cronograma detalhado do projeto
- **Lembrete:** 1 dia antes
- **Cor:** Amarelo (prazo)

---
**Comando para criar:** 
"Crie esses eventos no meu Google Calendar"
```

### Exportação em CSV para Excel/Sheets

Para análise ou importação em outras ferramentas:

```
Exporte as tarefas em formato CSV
```

**Resposta do assistente:**

```csv
Tarefa,Categoria,Prioridade,Prazo,Status,Remetente,Contexto
"Revisar contrato do Projeto Alpha",Tarefa,Alta,2024-01-19,A fazer,Maria Santos,Diretoria aprovou projeto
"Confirmar reunião equipe técnica",Reunião,Alta,2024-01-18 14:00,A fazer,Maria Santos,Cliente sugeriu quinta 14h
"Elaborar cronograma detalhado",Tarefa,Média,2024-01-22,A fazer,Maria Santos,Planejamento interno
"Compilar cases similares",Tarefa,Baixa,2024-02-02,A fazer,Maria Santos,Compartilhamento interno
```

### Fluxo de Trabalho Recomendado

```
┌─────────────────────────────────────────────────────────────────┐
│         FLUXO DE INTEGRAÇÃO COM PRODUTIVIDADE                   │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │  1. Extrair     │
    │  action items   │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  2. Revisar     │
    │  e ajustar      │
    │  prazos         │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  3. Escolher    │
    │  ferramenta     │
    │  de destino     │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  4. Exportar    │
    │  no formato     │
    │  adequado       │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  5. Importar    │
    │  na ferramenta  │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  6. Executar    │
    │  e acompanhar   │
    └─────────────────┘
```

### Comandos de Integração Rápida

| Comando | Ferramenta | Resultado |
|---------|------------|-----------|
| `"Exporte para Todoist"` | Todoist | Formato com labels e prioridades |
| `"Crie tabela Notion"` | Notion | Tabela markdown para database |
| `"Organize em Kanban"` | Trello | Estrutura de board com cards |
| `"Adicione ao Google Tasks"` | Google Tasks | Lista de tarefas simples |
| `"Crie projeto Asana"` | Asana | Estrutura completa de projeto |
| `"Exporte CSV"` | Excel/Sheets | Planilha para análise |
| `"Crie eventos no calendário"` | Google Calendar | Eventos com lembretes |

### Dicas para Integração Eficiente

#### ✅ Escolha Uma Ferramenta Principal

Não tente usar todas as ferramentas ao mesmo tempo. Escolha uma como sistema principal:

| Perfil | Ferramenta Recomendada | Motivo |
|--------|------------------------|--------|
| Minimalista | Google Tasks | Integrado ao Gmail, simples |
| Visual | Trello | Kanban intuitivo |
| Detalhista | Notion | Customização total |
| Profissional | Asana | Gestão de projetos robusta |
| Rápido | Todoist | Entrada rápida de tarefas |

#### ✅ Mantenha Consistência

```
Boas práticas:
- Use sempre a mesma ferramenta para tarefas de email
- Mantenha nomenclatura consistente (labels, projetos)
- Revise tarefas diariamente no mesmo horário
- Archive tarefas concluídas regularmente
```

#### ✅ Automatize Quando Possível

Peça ao assistente para criar rotinas de exportação:

```
"Toda manhã, extraia tarefas dos emails não lidos e 
formate para o Todoist"
```

---

## Dicas para Melhor Extração

### ✅ Seja Específico na Solicitação

| ❌ Vago | ✅ Específico |
|---------|---------------|
| "O que tem no email?" | "Extraia as tarefas do email do cliente" |
| "Me ajuda aqui" | "Liste os próximos passos que preciso tomar" |

### ✅ Forneça Contexto Adicional

Se o assistente não souber algo importante:

```
"Extraia as tarefas, considerando que o prazo do projeto é dia 30"
"Liste as ações, lembrando que Maria é a decisora final"
```

### ✅ Peça Priorização Personalizada

```
"Extraia as tarefas e priorize as que envolvem clientes"
"Liste os action items, dando prioridade alta para tudo do diretor"
```

### ✅ Combine com Outros Módulos

```
"Extraia as tarefas e sugira respostas para cada uma"
"Liste os próximos passos e crie eventos no calendário para os urgentes"
```

---

## Troubleshooting

### Problema: Assistente não identifica tarefas implícitas

**Sintoma:** Apenas tarefas explícitas são listadas.

**Solução:** Peça análise mais profunda:
```
"Analise o email em detalhes e identifique TODAS as ações, 
incluindo as implícitas e expectativas não verbalizadas"
```

---

### Problema: Categorização incorreta

**Sintoma:** Tarefa classificada como reunião, ou vice-versa.

**Solução:** Corrija e o assistente aprende:
```
"O item 'preparar proposta' é uma tarefa, não uma decisão. 
Recategorize."
```

---

### Problema: Urgência mal atribuída

**Sintoma:** Item urgente marcado como baixa prioridade.

**Solução:** Forneça contexto:
```
"O contrato é urgente porque o cliente viaja sexta. 
Atualize para prioridade alta."
```

---

### Problema: Prazo sugerido inadequado

**Sintoma:** Prazo muito curto ou muito longo.

**Solução:** Ajuste manualmente:
```
"O prazo do relatório deve ser amanhã, não semana que vem. 
O diretor pediu urgência."
```

---

## Checklist de Validação do Módulo

Antes de prosseguir, verifique se você consegue:

- [ ] Solicitar extração de action items de um email
- [ ] Receber lista categorizada por tipo (tarefa/reunião/follow-up/decisão)
- [ ] Ver priorização por urgência (alta/média/baixa)
- [ ] Obter sugestões de prazo para cada item
- [ ] Filtrar tarefas por categoria ou urgência
- [ ] Extrair tarefas de múltiplos emails

---

## Próximo Módulo

No **Módulo 7**, você aprenderá a integrar o Google Calendar ao assistente, permitindo:
- Consultar sua agenda
- Criar eventos automaticamente
- Detectar conflitos de horário
- Transformar action items em compromissos

➡️ [Continuar para Módulo 7: Integração com Google Calendar](modulo-07-calendar-integration.md)

---

## Recursos Adicionais

- [Template de Prompt para Extração de Tarefas](../templates/prompts-tarefas.md)
- [Exemplos de Conversas com o Assistente](../recursos/exemplos-conversas.md)
- [FAQ - Perguntas Frequentes](../faq/faq-geral.md)
