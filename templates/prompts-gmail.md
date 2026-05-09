# Prompts para Integração com Gmail

## Visão Geral

Este documento contém templates de prompts para interagir com o Gmail através do assistente de IA. Os prompts estão organizados por funcionalidade e incluem o formato esperado de resposta para cada operação.

**Objetivo:** Fornecer prompts prontos para uso que permitem listar, filtrar e processar emails de forma eficiente.

**Quando usar:** Após completar a configuração do Módulo 3 (Integração com Gmail).

---

## Índice de Prompts

| Categoria | Prompt | Descrição |
|-----------|--------|-----------|
| **Listagem** | Listar emails não lidos | Exibe emails não lidos da caixa de entrada |
| **Listagem** | Listar emails recentes | Exibe os emails mais recentes (últimas 24h) |
| **Filtro** | Emails de remetente específico | Filtra emails por remetente |
| **Filtro** | Emails por assunto | Busca emails por palavras no assunto |
| **Contagem** | Contar emails não lidos | Retorna quantidade de emails não lidos |
| **Priorização** | Emails urgentes | Identifica emails que requerem ação imediata |

---

## Prompts de Listagem

### Prompt 1: Listar Emails Não Lidos

**Comando para o assistente:**
```
Liste meus emails não lidos
```

**Variações aceitas:**
- "Mostre meus emails não lidos"
- "Quais emails eu não li ainda?"
- "Tenho emails novos?"
- "/emails"

**Prompt interno do sistema:**
```markdown
Busque os emails não lidos na caixa de entrada do usuário e apresente uma lista resumida.

Para cada email, forneça:
1. Remetente (nome e email)
2. Assunto
3. Data/hora de recebimento
4. Prévia do conteúdo (primeiras 50 palavras)

Ordene por data, do mais recente para o mais antigo.
Limite a 10 emails por consulta.
Se houver mais de 10 emails não lidos, informe o total.
```

**Formato esperado de resposta:**

```
📬 Você tem X emails não lidos:

1️⃣ **De:** Maria Santos <maria@empresa.com>
   **Assunto:** Reunião de alinhamento
   **Recebido:** Hoje, 14:30
   **Prévia:** "Olá, gostaria de agendar uma reunião para..."

2️⃣ **De:** João Pereira <joao@cliente.com>
   **Assunto:** RE: Proposta comercial
   **Recebido:** Hoje, 11:15
   **Prévia:** "Obrigado pelo envio. Analisei a proposta e..."

3️⃣ **De:** Newsletter Tech <news@tech.com>
   **Assunto:** As 10 tendências de IA para 2024
   **Recebido:** Ontem, 18:00
   **Prévia:** "Confira as principais tendências que vão..."

[Mostrando 3 de 15 emails não lidos]
Digite "ver mais" para continuar a lista.
```

**Campos da resposta:**

| Campo | Descrição | Obrigatório |
|-------|-----------|-------------|
| Contador | Número total de emails não lidos | ✅ |
| Remetente | Nome e email do remetente | ✅ |
| Assunto | Linha de assunto do email | ✅ |
| Data/Hora | Quando o email foi recebido | ✅ |
| Prévia | Primeiras palavras do corpo | ✅ |
| Paginação | Indicador de mais emails | Se aplicável |

---

### Prompt 2: Listar Emails Recentes

**Comando para o assistente:**
```
Mostre meus emails das últimas 24 horas
```

**Variações aceitas:**
- "Emails de hoje"
- "O que recebi hoje?"
- "Emails recentes"
- "Mostre os últimos emails"

**Prompt interno do sistema:**
```markdown
Busque todos os emails recebidos nas últimas 24 horas, independente do status de leitura.

Para cada email, forneça:
1. Remetente (nome e email)
2. Assunto
3. Data/hora de recebimento
4. Status (lido/não lido)
5. Prévia do conteúdo

Ordene por data, do mais recente para o mais antigo.
Limite a 15 emails por consulta.
```

**Formato esperado de resposta:**

```
📧 Emails das últimas 24 horas (X emails):

1️⃣ 🔵 **De:** Carlos Lima <carlos@parceiro.com>
   **Assunto:** Confirmação de pagamento
   **Recebido:** Há 30 minutos
   **Status:** Não lido

2️⃣ ⚪ **De:** Ana Costa <ana@equipe.com>
   **Assunto:** Relatório semanal
   **Recebido:** Há 2 horas
   **Status:** Lido

3️⃣ 🔵 **De:** Suporte Sistema <suporte@sistema.com>
   **Assunto:** Sua solicitação #12345
   **Recebido:** Há 5 horas
   **Status:** Não lido

Legenda: 🔵 Não lido | ⚪ Lido
```

---

## Prompts de Filtro

### Prompt 3: Emails de Remetente Específico

**Comando para o assistente:**
```
Mostre emails de [nome ou email do remetente]
```

**Exemplos:**
- "Mostre emails de maria@empresa.com"
- "Emails do João"
- "O que a Ana me enviou?"
- "Mensagens do cliente ABC"

**Prompt interno do sistema:**
```markdown
Busque emails do remetente especificado pelo usuário.

Critérios de busca:
- Correspondência exata de email, OU
- Correspondência parcial no nome do remetente

Para cada email encontrado, forneça:
1. Assunto
2. Data de recebimento
3. Status (lido/não lido)
4. Prévia do conteúdo

Ordene por data, do mais recente para o mais antigo.
Limite a 10 emails.
Se não encontrar resultados, sugira verificar a ortografia.
```

**Formato esperado de resposta:**

```
📨 Emails de Maria Santos (maria@empresa.com):

Encontrados: 5 emails

1️⃣ **Assunto:** Reunião de alinhamento
   **Data:** Hoje, 14:30 | 🔵 Não lido

2️⃣ **Assunto:** RE: Proposta revisada
   **Data:** Ontem, 16:45 | ⚪ Lido

3️⃣ **Assunto:** Documentos para assinatura
   **Data:** 15/01/2024 | ⚪ Lido

4️⃣ **Assunto:** Bem-vindo à equipe!
   **Data:** 10/01/2024 | ⚪ Lido

5️⃣ **Assunto:** Onboarding - Próximos passos
   **Data:** 08/01/2024 | ⚪ Lido

Para ver detalhes de um email, digite o número correspondente.
```

**Resposta quando não encontra resultados:**

```
🔍 Nenhum email encontrado de "joao silva"

Sugestões:
- Verifique a ortografia do nome
- Tente buscar pelo endereço de email completo
- Use parte do nome (ex: "joao" ou "silva")
```

---

### Prompt 4: Emails por Assunto

**Comando para o assistente:**
```
Busque emails sobre [tema ou palavras-chave]
```

**Exemplos:**
- "Busque emails sobre proposta"
- "Emails com 'reunião' no assunto"
- "Procure emails sobre o projeto Alpha"
- "Mensagens sobre orçamento"

**Prompt interno do sistema:**
```markdown
Busque emails que contenham as palavras-chave especificadas no assunto ou corpo.

Critérios de busca:
- Correspondência no assunto (prioridade alta)
- Correspondência no corpo do email (prioridade média)

Para cada email encontrado, forneça:
1. Remetente
2. Assunto (destacando a palavra-chave)
3. Data de recebimento
4. Trecho relevante onde a palavra aparece

Ordene por relevância e data.
Limite a 10 resultados.
```

**Formato esperado de resposta:**

```
🔎 Resultados para "proposta" (8 emails encontrados):

1️⃣ **De:** Cliente ABC
   **Assunto:** RE: **Proposta** comercial 2024
   **Data:** Hoje, 10:30
   **Trecho:** "...analisei a **proposta** e gostaria de discutir..."

2️⃣ **De:** Equipe Vendas
   **Assunto:** Nova **proposta** aprovada
   **Data:** Ontem, 15:00
   **Trecho:** "A **proposta** #456 foi aprovada pelo cliente..."

3️⃣ **De:** Diretor Comercial
   **Assunto:** Revisão de **propostas** Q1
   **Data:** 12/01/2024
   **Trecho:** "Precisamos revisar todas as **propostas** pendentes..."

[Mostrando 3 de 8 resultados]
```

---

## Prompts de Contagem

### Prompt 5: Contar Emails Não Lidos

**Comando para o assistente:**
```
Quantos emails não lidos eu tenho?
```

**Variações aceitas:**
- "Quantos emails novos?"
- "Total de emails não lidos"
- "Tenho muitos emails para ler?"

**Prompt interno do sistema:**
```markdown
Conte o número total de emails não lidos na caixa de entrada.

Forneça:
1. Total de emails não lidos
2. Distribuição por categoria (se disponível)
3. Comparação com média (se histórico disponível)
4. Sugestão de ação baseada na quantidade
```

**Formato esperado de resposta:**

```
📊 Status da sua caixa de entrada:

📬 **Total não lidos:** 23 emails

📁 **Por categoria:**
- Primário: 12 emails
- Social: 5 emails
- Promoções: 4 emails
- Atualizações: 2 emails

💡 **Sugestão:** Você tem alguns emails acumulados. 
Quer que eu faça um resumo dos mais importantes?
```

**Resposta para caixa vazia:**

```
✨ **Inbox Zero alcançado!**

Você não tem emails não lidos. Parabéns pela organização!

Próximas ações sugeridas:
- Revisar emails arquivados
- Verificar pasta de spam
- Configurar filtros automáticos
```

---

## Prompts de Priorização

### Prompt 6: Identificar Emails Urgentes

**Comando para o assistente:**
```
Quais emails são urgentes?
```

**Variações aceitas:**
- "Emails importantes"
- "O que preciso responder primeiro?"
- "Emails prioritários"
- "Tem algo urgente?"

**Prompt interno do sistema:**
```markdown
Analise os emails não lidos e identifique os que requerem ação imediata.

Critérios de urgência:
1. Palavras-chave: "urgente", "ASAP", "prazo", "deadline", "hoje", "amanhã"
2. Remetentes VIP (gestores, clientes importantes)
3. Emails com solicitação explícita de resposta
4. Emails antigos não respondidos (> 48h)

Para cada email urgente, forneça:
1. Remetente
2. Assunto
3. Motivo da urgência
4. Ação sugerida
5. Prazo (se identificável)

Ordene por nível de urgência (crítico > alto > médio).
```

**Formato esperado de resposta:**

```
🚨 **Emails que requerem atenção imediata:**

🔴 **CRÍTICO** (1 email)

1️⃣ **De:** Diretor Financeiro
   **Assunto:** URGENTE - Aprovação de orçamento
   **Motivo:** Palavra "URGENTE" + remetente VIP
   **Ação:** Revisar e aprovar orçamento anexo
   **Prazo:** Hoje até 17h

🟠 **ALTO** (2 emails)

2️⃣ **De:** Cliente Premium
   **Assunto:** RE: Problema no sistema
   **Motivo:** Cliente importante aguardando resposta
   **Ação:** Responder com status da solução
   **Prazo:** Hoje

3️⃣ **De:** Equipe de Projeto
   **Assunto:** Deadline amanhã - Revisão necessária
   **Motivo:** Prazo próximo mencionado
   **Ação:** Revisar documento e aprovar
   **Prazo:** Amanhã, 10h

🟡 **MÉDIO** (3 emails)

4️⃣ **De:** RH
   **Assunto:** Pendência de documentos
   **Motivo:** Solicitação de ação pendente há 3 dias
   **Ação:** Enviar documentos solicitados

---

💡 **Recomendação:** Comece pelo email do Diretor Financeiro.
Quer que eu prepare uma resposta para algum deles?
```

---

## Comandos Rápidos

### Tabela de Comandos

| Comando | Ação | Exemplo |
|---------|------|---------|
| `/emails` | Lista emails não lidos | `/emails` |
| `/emails hoje` | Emails das últimas 24h | `/emails hoje` |
| `/emails de [nome]` | Filtra por remetente | `/emails de maria` |
| `/emails sobre [tema]` | Busca por assunto | `/emails sobre reunião` |
| `/emails urgentes` | Mostra prioritários | `/emails urgentes` |
| `/emails contar` | Conta não lidos | `/emails contar` |

---

## Tratamento de Erros

### Erro de Conexão com Gmail

**Mensagem de erro:**
```
⚠️ Não foi possível acessar seus emails.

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
🔐 Permissão negada para acessar emails.

O assistente não tem autorização para ler seus emails.

Para resolver:
1. Acesse as configurações do OpenClaw
2. Reconecte sua conta Gmail
3. Certifique-se de aprovar o escopo "gmail.readonly"

Precisa de ajuda? Consulte o guia de troubleshooting do Módulo 3.
```

### Nenhum Email Encontrado

**Mensagem:**
```
📭 Nenhum email encontrado com os critérios especificados.

Sugestões:
- Verifique a ortografia dos termos de busca
- Tente termos mais genéricos
- Amplie o período de busca
```

---

## Boas Práticas

### Para melhores resultados:

1. **Seja específico:** "Emails do João sobre o projeto Alpha" é melhor que "emails do João"

2. **Use filtros combinados:** "Emails não lidos de clientes" combina status e categoria

3. **Aproveite os comandos rápidos:** `/emails urgentes` é mais rápido que digitar a frase completa

4. **Itere nas buscas:** Se não encontrar, refine os termos de busca

### Limites e considerações:

| Aspecto | Limite | Observação |
|---------|--------|------------|
| Emails por consulta | 10-15 | Use paginação para ver mais |
| Período de busca | 30 dias | Emails mais antigos podem não aparecer |
| Tamanho de prévia | 50 palavras | Corpo completo disponível ao selecionar |
| Anexos | Não listados | Menciona se há anexos, mas não lista |

---

## Próximos Passos

Após dominar os prompts de listagem:

1. ✅ Pratique cada tipo de consulta com seus emails reais
2. 📚 Prossiga para o **Módulo 4: Resumo Inteligente de Emails**
3. 🔧 Personalize os comandos conforme sua necessidade

---

*Validates: Requirements 6.3, 6.4*
