# Módulo 4: Resumo Inteligente de Emails

## Visão Geral

| Informação | Detalhe |
|------------|---------|
| **Duração estimada** | 30-45 minutos |
| **Objetivo** | Configurar o assistente para gerar resumos inteligentes de emails |
| **Resultado esperado** | Emails processados com resumo estruturado (remetente, assunto, ação) |
| **Pré-requisitos** | Módulos 1, 2 e 3 concluídos, Gmail integrado |

---

## Por que Resumir Emails com IA?

Profissionais que recebem dezenas ou centenas de emails por dia enfrentam um desafio comum: **não há tempo para ler tudo com atenção**. O resultado? Emails importantes passam despercebidos, prazos são perdidos e a caixa de entrada vira fonte de estresse.

### O Problema

| Situação | Impacto |
|----------|---------|
| 50+ emails por dia | Horas gastas apenas lendo |
| Emails longos e detalhados | Informação importante enterrada no texto |
| Múltiplos assuntos misturados | Difícil priorizar o que é urgente |
| Ações implícitas no texto | Tarefas esquecidas ou atrasadas |

### A Solução: Resumo Inteligente

Com o assistente de IA configurado, você pode:

- ✅ **Processar emails em segundos** em vez de minutos
- ✅ **Identificar rapidamente** quem enviou e sobre o que é
- ✅ **Descobrir ações necessárias** sem ler o email inteiro
- ✅ **Priorizar** o que realmente precisa de atenção

**Analogia:** É como ter um assistente pessoal que lê todos os seus emails e te entrega um briefing executivo de cada um.

---

## Estrutura do Resumo Inteligente

O assistente vai gerar resumos seguindo uma estrutura padronizada que facilita a leitura rápida e a tomada de decisão.

### Formato Padrão de Resumo

```
📧 **De:** [remetente]
📋 **Assunto:** [assunto]
📝 **Resumo:** [resumo em até 3 frases]
⚡ **Ação:** [ação requerida, se houver]
```

### Explicação de Cada Campo

| Campo | Ícone | O que contém | Por que é importante |
|-------|-------|--------------|---------------------|
| **De** | 📧 | Nome e email do remetente | Saber quem enviou ajuda a priorizar |
| **Assunto** | 📋 | Linha de assunto original | Contexto rápido do tema |
| **Resumo** | 📝 | Essência do email em até 3 frases | O conteúdo principal sem "enrolação" |
| **Ação** | ⚡ | O que você precisa fazer (se algo) | Identifica tarefas imediatamente |

### Exemplo Real de Resumo

**Email original (150 palavras):**
```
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

**Resumo gerado pelo assistente:**
```
📧 **De:** Maria Santos <maria@empresaabc.com>
📋 **Assunto:** RE: Projeto de Expansão - Próximos Passos
📝 **Resumo:** A equipe aprovou a proposta com ajuste no cronograma: 
   fase 2 adiada em 2 semanas para alinhar com ciclo orçamentário. 
   Maria solicita reunião quinta-feira às 14h para discutir detalhes.
⚡ **Ação:** Confirmar disponibilidade para call quinta 14h até amanhã
```

**Resultado:** De 150 palavras para ~50 palavras, mantendo toda informação essencial.

---

## Fluxo de Processamento de Emails

Entenda como o assistente processa seus emails para gerar resumos inteligentes.

### Diagrama do Fluxo

```
┌─────────────────────────────────────────────────────────────────┐
│                 FLUXO DE RESUMO DE EMAILS                        │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │    Você     │
    │  solicita   │
    │   resumo    │
    └──────┬──────┘
           │
           │ 1. "Resuma meus emails não lidos"
           ▼
    ┌─────────────┐
    │  OpenClaw   │
    │   recebe    │
    │   comando   │
    └──────┬──────┘
           │
           │ 2. Busca emails via Gmail API
           ▼
    ┌─────────────┐
    │   Gmail     │
    │  retorna    │
    │   emails    │
    └──────┬──────┘
           │
           │ 3. Envia conteúdo para processamento
           ▼
    ┌─────────────┐
    │   Gemini    │
    │   analisa   │
    │  e resume   │
    └──────┬──────┘
           │
           │ 4. Gera resumo estruturado
           ▼
    ┌─────────────┐
    │  OpenClaw   │
    │  formata    │
    │  resposta   │
    └──────┬──────┘
           │
           │ 5. Apresenta resumo formatado
           ▼
    ┌─────────────┐
    │    Você     │
    │  recebe o   │
    │   resumo    │
    └─────────────┘
```

### Etapas Detalhadas

#### Etapa 1: Solicitação
Você envia um comando ao assistente pedindo para resumir emails. Pode ser:
- "Resuma meus emails não lidos"
- "Faça um resumo dos emails de hoje"
- "Processe meus últimos 5 emails"

#### Etapa 2: Busca de Emails
O OpenClaw usa a integração Gmail (configurada no Módulo 3) para buscar os emails solicitados. A busca respeita os filtros que você especificou.

#### Etapa 3: Processamento com IA
O conteúdo dos emails é enviado ao Gemini (configurado no Módulo 2) junto com instruções específicas sobre como gerar o resumo.

#### Etapa 4: Geração do Resumo
O Gemini analisa cada email e extrai:
- Informações do remetente
- Tema principal
- Pontos-chave do conteúdo
- Ações necessárias (se houver)

#### Etapa 5: Apresentação
O resumo formatado é apresentado a você de forma clara e organizada.

---

## Passo a Passo: Configurando o Resumo de Emails

Vamos configurar seu assistente para gerar resumos inteligentes.

### Passo 1: Acessar Configurações do Agente

1. Faça login no OpenClaw: https://openclaw.io
2. No menu lateral, clique em **"Agents"**
3. Selecione seu agente **"Assistente Inbox Zero"**
4. Procure a seção **"System Prompt"** ou **"Instruções do Sistema"**

---

### Passo 2: Adicionar Instruções de Resumo

No System Prompt do seu agente, adicione as seguintes instruções:

```markdown
## Instruções para Resumo de Emails

Quando solicitado a resumir emails, siga este formato:

📧 **De:** [nome do remetente] <[email]>
📋 **Assunto:** [assunto original do email]
📝 **Resumo:** [resumo em até 3 frases curtas]
⚡ **Ação:** [ação requerida, ou "Nenhuma ação necessária"]

### Diretrizes para o Resumo:
1. O resumo deve ter NO MÁXIMO 3 frases
2. Capture a essência principal da mensagem
3. Identifique qualquer solicitação ou pedido feito
4. Mencione prazos se houver
5. Seja objetivo e direto

### Diretrizes para Identificar Ações:
1. Procure por verbos de solicitação: "preciso", "poderia", "favor", "urgente"
2. Identifique prazos mencionados
3. Note pedidos de confirmação ou resposta
4. Se não houver ação clara, indique "Nenhuma ação necessária"
```

---

### Passo 3: Salvar Configurações

1. Revise as instruções adicionadas
2. Clique em **"Save"** ou **"Salvar"**
3. Aguarde a confirmação de sucesso

---

### Passo 4: Testar o Resumo

Vamos testar se o assistente está gerando resumos corretamente.

#### Teste 1: Resumo de Email Único

No chat do assistente, digite:

```
Resuma meu email mais recente não lido
```

**Resposta esperada:** Um resumo no formato estruturado com os 4 campos (De, Assunto, Resumo, Ação).

---

#### Teste 2: Resumo de Múltiplos Emails

Digite:

```
Resuma meus 3 emails não lidos mais recentes
```

**Resposta esperada:** Uma lista com 3 resumos, cada um seguindo o formato padrão.

---

#### Teste 3: Verificar Identificação de Ações

Digite:

```
Quais dos meus emails não lidos precisam de resposta?
```

**Resposta esperada:** Lista de emails que contêm solicitações ou pedidos de ação.

---

## Entendendo os Componentes do Resumo

### 📧 Identificação do Remetente

O assistente identifica:

| Informação | Exemplo | Utilidade |
|------------|---------|-----------|
| **Nome** | Maria Santos | Reconhecimento rápido |
| **Email** | maria@empresa.com | Verificação de autenticidade |
| **Contexto** | Diretora de Operações | Ajuda a priorizar (quando disponível) |

**Por que é importante:** Saber quem enviou ajuda você a decidir a prioridade. Um email do seu chefe provavelmente é mais urgente que uma newsletter.

---

### 📋 Assunto Principal

O assistente mantém o assunto original, mas pode:

- Remover prefixos repetitivos (RE: RE: RE:)
- Destacar palavras-chave importantes
- Indicar se é parte de uma thread

**Exemplo de limpeza:**
- Original: "RE: RE: FW: RE: Reunião de alinhamento"
- Apresentado: "Reunião de alinhamento (thread)"

---

### 📝 Resumo em até 3 Frases

Esta é a parte mais valiosa do processamento. O Gemini analisa o email completo e extrai:

#### O que é incluído:
- ✅ Informação principal/propósito do email
- ✅ Decisões ou conclusões mencionadas
- ✅ Dados importantes (datas, valores, nomes)
- ✅ Contexto necessário para entender

#### O que é excluído:
- ❌ Saudações e despedidas
- ❌ Assinaturas e disclaimers
- ❌ Informações redundantes
- ❌ "Enrolação" e texto de preenchimento

**Exemplo de extração:**

| Email Original | Resumo Gerado |
|----------------|---------------|
| "Olá! Tudo bem? Espero que sim! Então, sobre aquele assunto que conversamos..." | [Removido - saudação] |
| "...decidimos aprovar o orçamento de R$ 50.000 para o projeto..." | "Orçamento de R$ 50.000 aprovado para o projeto." |
| "...mas precisamos da sua assinatura no contrato até sexta..." | "Assinatura do contrato necessária até sexta-feira." |
| "Abraços, João. PS: Parabéns pelo aniversário!" | [Removido - despedida e PS não relacionado] |

---

### ⚡ Ação Requerida

O assistente identifica automaticamente se você precisa fazer algo. Tipos de ações detectadas:

| Tipo de Ação | Palavras-chave | Exemplo |
|--------------|----------------|---------|
| **Resposta** | "responda", "confirme", "me avise" | "Confirmar presença na reunião" |
| **Aprovação** | "aprove", "autorize", "valide" | "Aprovar orçamento anexo" |
| **Envio** | "envie", "encaminhe", "compartilhe" | "Enviar relatório até sexta" |
| **Reunião** | "agende", "marque", "call" | "Agendar call para quinta 14h" |
| **Revisão** | "revise", "analise", "verifique" | "Revisar proposta comercial" |
| **Decisão** | "decida", "escolha", "defina" | "Decidir entre opção A ou B" |

**Quando não há ação:**
```
⚡ **Ação:** Nenhuma ação necessária (email informativo)
```

---

## Exemplos Práticos de Resumos

### Exemplo 1: Email de Solicitação de Reunião

**Email original:**
```
Assunto: Alinhamento Q2 - Disponibilidade

Oi Pedro,

Precisamos fazer um alinhamento sobre as metas do Q2. Vi que você 
tem agenda apertada essa semana, mas seria importante conversarmos 
antes da apresentação para a diretoria na próxima segunda.

Você teria disponibilidade quinta ou sexta, preferencialmente pela 
manhã? A reunião deve durar cerca de 1 hora.

Por favor, me confirme até amanhã para eu reservar a sala.

Obrigada,
Carla
```

**Resumo gerado:**
```
📧 **De:** Carla Mendes <carla@empresa.com>
📋 **Assunto:** Alinhamento Q2 - Disponibilidade
📝 **Resumo:** Carla solicita reunião de alinhamento sobre metas do Q2 
   antes da apresentação à diretoria na segunda. Preferência por 
   quinta ou sexta pela manhã, duração de 1 hora.
⚡ **Ação:** Confirmar disponibilidade até amanhã
```

---

### Exemplo 2: Email Informativo (Sem Ação)

**Email original:**
```
Assunto: Atualização do Sistema - Concluída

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
```

---

### Exemplo 3: Email Urgente com Prazo

**Email original:**
```
Assunto: URGENTE - Assinatura de Contrato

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
```

**Resumo gerado:**
```
📧 **De:** Ricardo Lima <ricardo@empresa.com>
📋 **Assunto:** URGENTE - Assinatura de Contrato
📝 **Resumo:** Cliente ABC precisa do contrato assinado hoje até 17h 
   para fechar acordo no trimestre. Documento já validado pelo 
   jurídico. Cláusula 5 foi ajustada conforme solicitado.
⚡ **Ação:** URGENTE - Revisar cláusula 5, assinar digitalmente e 
   devolver por email até 17h de hoje
```

---

### Exemplo 4: Thread de Email (Múltiplas Respostas)

**Email original (última mensagem da thread):**
```
Assunto: RE: RE: Proposta Comercial - Cliente XYZ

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
📧 **De:** Fernanda Costa <fernanda@empresa.com>
📋 **Assunto:** Proposta Comercial - Cliente XYZ (thread)
📝 **Resumo:** Proposta finalizada: R$ 75.000, prazo de 60 dias, 
   pagamento 50% entrada e 50% na entrega. Fernanda enviará 
   versão final amanhã para revisão antes do envio ao cliente.
⚡ **Ação:** Aguardar versão final amanhã para revisão
```

---

## Verificação: Resumo de Emails Configurado?

Use este checklist para confirmar que tudo está funcionando:

### ✅ Checklist de Validação

- [ ] Entendi a estrutura do resumo (De, Assunto, Resumo, Ação)
- [ ] Compreendi o fluxo de processamento de emails
- [ ] Adicionei as instruções de resumo no System Prompt
- [ ] Salvei as configurações do agente
- [ ] Testei resumo de email único
- [ ] Testei resumo de múltiplos emails
- [ ] Verifiquei que ações são identificadas corretamente
- [ ] Resumos estão com no máximo 3 frases
- [ ] Formato está consistente (emojis e campos)

---

## Comandos Úteis para Resumo

### Tabela de Comandos

| Comando | O que faz | Exemplo |
|---------|-----------|---------|
| Resumir email específico | Resume um email por posição | "Resuma o email mais recente" |
| Resumir múltiplos | Resume vários emails | "Resuma meus 5 emails não lidos" |
| Resumir por remetente | Resume emails de alguém | "Resuma os emails da Maria" |
| Resumir por período | Resume emails de um período | "Resuma os emails de hoje" |
| Resumir urgentes | Resume apenas urgentes | "Resuma os emails urgentes" |
| Resumir com ação | Mostra apenas com ação | "Quais emails precisam de resposta?" |

### Exemplos de Uso

```
"Resuma meus emails não lidos"
"Faça um resumo dos emails de hoje"
"Resuma os últimos 3 emails do João"
"Quais emails de hoje precisam de ação?"
"Resuma os emails marcados como importantes"
```

---

## Dicas para Melhores Resumos

### 1. Seja Específico no Pedido

| ❌ Vago | ✅ Específico |
|---------|---------------|
| "Resuma emails" | "Resuma meus 5 emails não lidos mais recentes" |
| "O que tenho?" | "Quais emails de hoje precisam de resposta?" |
| "Mostre resumos" | "Resuma os emails do cliente ABC desta semana" |

### 2. Use Filtros Combinados

Combine critérios para resultados mais relevantes:
- "Resuma emails não lidos de clientes"
- "Resuma emails urgentes de hoje"
- "Resuma emails sobre o projeto X que precisam de ação"

### 3. Itere se Necessário

Se o resumo não capturou algo importante:
- "Pode detalhar mais o email do Ricardo?"
- "O que exatamente ele pediu no email 2?"
- "Qual é o prazo mencionado no email da Carla?"

### 4. Peça Priorização

Deixe o assistente ajudar a priorizar:
- "Qual desses emails é mais urgente?"
- "Por qual email devo começar?"
- "Organize os resumos por prioridade"

---

## Troubleshooting: Problemas Comuns

### 📝 Problemas com Resumos

#### "Resumos muito longos"

**Sintomas:**
- Resumos com mais de 3 frases
- Informação desnecessária incluída

**Soluções:**

1. **Reforçar instrução no System Prompt:**
   ```
   IMPORTANTE: O resumo deve ter NO MÁXIMO 3 frases curtas. 
   Seja extremamente conciso.
   ```

2. **Pedir resumo mais curto:**
   - "Resuma em uma frase"
   - "Dê apenas o ponto principal"

---

#### "Resumos muito curtos ou genéricos"

**Sintomas:**
- Resumos que não capturam a essência
- Informações importantes omitidas

**Soluções:**

1. **Ajustar temperatura do Gemini:**
   - Aumente para 0.8 se estiver muito baixa
   - Isso permite respostas mais elaboradas

2. **Pedir mais detalhes:**
   - "Resuma com mais detalhes"
   - "Inclua os pontos principais"

---

#### "Ações não identificadas corretamente"

**Sintomas:**
- Emails com pedidos marcados como "sem ação"
- Ações genéricas demais

**Soluções:**

1. **Melhorar instruções de identificação de ação:**
   ```
   Ao identificar ações, procure por:
   - Perguntas diretas que esperam resposta
   - Verbos no imperativo (faça, envie, confirme)
   - Menções a prazos ou datas
   - Palavras como "preciso", "urgente", "favor"
   ```

2. **Perguntar especificamente:**
   - "Esse email pede alguma ação minha?"
   - "O que o remetente espera que eu faça?"

---

### 🔧 Problemas Técnicos

#### "Erro ao processar email"

**Sintomas:**
- Mensagem de erro ao solicitar resumo
- Processamento não completa

**Soluções:**

1. **Verificar integração Gmail:**
   - Confirme que Gmail está conectado
   - Reconecte se necessário

2. **Verificar integração Gemini:**
   - Confirme que API key está válida
   - Verifique se não excedeu quota

3. **Tentar com menos emails:**
   - "Resuma apenas o email mais recente"
   - Emails muito longos podem causar timeout

---

#### "Formato inconsistente"

**Sintomas:**
- Às vezes usa emojis, às vezes não
- Campos em ordem diferente

**Soluções:**

1. **Reforçar formato no System Prompt:**
   ```
   SEMPRE use exatamente este formato, sem variações:
   📧 **De:** [remetente]
   📋 **Assunto:** [assunto]
   📝 **Resumo:** [resumo]
   ⚡ **Ação:** [ação]
   ```

2. **Usar temperatura mais baixa:**
   - Reduza para 0.5 para respostas mais consistentes

---

### 📞 Ainda com Problemas?

Se nenhuma das soluções acima resolveu seu problema:

1. **Documente o erro:**
   - Copie o email original (sem dados sensíveis)
   - Copie o resumo gerado
   - Descreva o que esperava

2. **Durante o workshop:**
   - Levante a mão para o instrutor
   - Use o chat de suporte da sessão

---

## Próximos Passos

Agora que seu assistente gera resumos inteligentes, no **Módulo 5** vamos:

1. Configurar geração de propostas de resposta
2. Criar templates para diferentes tipos de resposta
3. Implementar fluxo de aprovação antes do envio

---

## Resumo do Módulo

| Item | Status |
|------|--------|
| Estrutura do resumo compreendida | ✅ |
| Fluxo de processamento entendido | ✅ |
| Instruções de resumo configuradas | ✅ |
| Identificação de remetente funcionando | ✅ |
| Resumo em até 3 frases | ✅ |
| Identificação de ações funcionando | ✅ |
| Testes realizados com sucesso | ✅ |

**Parabéns!** Você completou o Módulo 4 e seu assistente agora pode resumir emails de forma inteligente!

---

## Referências Rápidas

- **OpenClaw:** https://openclaw.io
- **Documentação Gemini:** https://ai.google.dev/docs
- **Gmail API:** https://developers.google.com/gmail/api

---

## Glossário do Módulo

| Termo | Definição |
|-------|-----------|
| **Resumo estruturado** | Resumo que segue formato padronizado com campos definidos |
| **Ação requerida** | Tarefa ou resposta que o email solicita do destinatário |
| **System Prompt** | Instruções base que definem o comportamento do assistente |
| **Thread** | Sequência de emails relacionados (respostas e encaminhamentos) |
| **Extração** | Processo de identificar e isolar informações relevantes |

---

*Validates: Requirements 7.1, 7.3*
