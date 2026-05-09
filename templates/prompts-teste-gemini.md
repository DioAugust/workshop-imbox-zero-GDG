# Prompts de Teste para Validação do Gemini

## Visão Geral

Este documento contém prompts de teste para validar se a integração do Gemini com o OpenClaw está funcionando corretamente. Use estes prompts após configurar sua API Key para confirmar que o assistente está operacional.

**Objetivo:** Validar que o Gemini está respondendo corretamente a diferentes tipos de solicitações.

**Quando usar:** Após completar a configuração do Módulo 2 (Integração com Gemini).

---

## Níveis de Teste

Os testes estão organizados em três níveis de complexidade:

| Nível | Objetivo | Tempo Estimado |
|-------|----------|----------------|
| **Básico** | Confirmar que a conexão está ativa | 2 minutos |
| **Intermediário** | Validar capacidades de processamento | 5 minutos |
| **Avançado** | Testar funcionalidades específicas do workshop | 5 minutos |

---

## Testes de Nível Básico

### Teste 1.1: Verificação de Conexão

**Prompt:**
```
Olá! Você está funcionando?
```

**Resposta Esperada:**
- ✅ Resposta amigável confirmando que está operacional
- ✅ Pode incluir oferecimento de ajuda
- ✅ Tempo de resposta: menos de 5 segundos

**Exemplo de resposta válida:**
> "Olá! Sim, estou funcionando perfeitamente! Como posso ajudá-lo hoje?"

**Sinais de problema:**
- ❌ Nenhuma resposta após 30 segundos
- ❌ Mensagem de erro de autenticação
- ❌ Resposta em branco

---

### Teste 1.2: Resposta em Português

**Prompt:**
```
Responda em português: Qual é a capital do Brasil?
```

**Resposta Esperada:**
- ✅ Resposta em português
- ✅ Informação correta: Brasília
- ✅ Resposta clara e direta

**Exemplo de resposta válida:**
> "A capital do Brasil é Brasília."

**Sinais de problema:**
- ❌ Resposta em outro idioma
- ❌ Informação incorreta
- ❌ Resposta confusa ou incoerente

---

### Teste 1.3: Seguir Instruções Simples

**Prompt:**
```
Diga apenas a palavra "CONECTADO" em letras maiúsculas.
```

**Resposta Esperada:**
- ✅ Exatamente: "CONECTADO"
- ✅ Pode incluir pequena variação como "CONECTADO!" ou "CONECTADO."

**Exemplo de resposta válida:**
> "CONECTADO"

**Sinais de problema:**
- ❌ Resposta com texto adicional extenso
- ❌ Palavra diferente
- ❌ Não segue a instrução de maiúsculas

---

## Testes de Nível Intermediário

### Teste 2.1: Capacidade de Resumo

**Prompt:**
```
Resuma o seguinte texto em uma única frase:

"O workshop de Inbox Zero com IA ensina profissionais ocupados a automatizar a gestão de emails e agenda usando a plataforma OpenClaw integrada com o modelo Gemini do Google. Os participantes aprendem a configurar um assistente pessoal que resume emails, sugere respostas e organiza compromissos automaticamente."
```

**Resposta Esperada:**
- ✅ Resumo em uma frase
- ✅ Captura a ideia principal (automação de emails/agenda com IA)
- ✅ Menciona elementos-chave (OpenClaw, Gemini, assistente)

**Exemplo de resposta válida:**
> "O workshop ensina profissionais a criar um assistente de IA usando OpenClaw e Gemini para automatizar a gestão de emails e agenda."

**Sinais de problema:**
- ❌ Resumo muito longo (mais de 2 frases)
- ❌ Perde informações essenciais
- ❌ Adiciona informações não presentes no texto original

---

### Teste 2.2: Extração de Informações

**Prompt:**
```
Extraia as seguintes informações do texto abaixo:
- Nome da pessoa
- Empresa
- Assunto principal

Texto: "Olá, meu nome é Carlos Silva da empresa TechBrasil. Gostaria de agendar uma reunião para discutir a proposta de parceria que enviamos na semana passada."
```

**Resposta Esperada:**
- ✅ Nome: Carlos Silva
- ✅ Empresa: TechBrasil
- ✅ Assunto: Reunião sobre proposta de parceria

**Exemplo de resposta válida:**
> - **Nome:** Carlos Silva
> - **Empresa:** TechBrasil
> - **Assunto principal:** Agendar reunião para discutir proposta de parceria

**Sinais de problema:**
- ❌ Informações incorretas
- ❌ Campos faltando
- ❌ Formato desorganizado

---

### Teste 2.3: Geração de Lista

**Prompt:**
```
Liste 3 benefícios de usar um assistente de IA para gerenciar emails. Seja breve e objetivo.
```

**Resposta Esperada:**
- ✅ Exatamente 3 itens
- ✅ Benefícios relevantes e realistas
- ✅ Formato de lista clara

**Exemplo de resposta válida:**
> 1. **Economia de tempo:** Processamento automático de emails repetitivos
> 2. **Organização:** Categorização e priorização inteligente de mensagens
> 3. **Produtividade:** Respostas sugeridas aceleram a comunicação

**Sinais de problema:**
- ❌ Mais ou menos de 3 itens
- ❌ Benefícios genéricos demais
- ❌ Texto muito extenso

---

### Teste 2.4: Compreensão de Contexto

**Prompt:**
```
Contexto: Sou um gerente de projetos que recebe mais de 100 emails por dia.

Pergunta: Quais tipos de emails você poderia me ajudar a processar primeiro?
```

**Resposta Esperada:**
- ✅ Considera o contexto de gerente de projetos
- ✅ Sugere priorização lógica (urgentes, de stakeholders, etc.)
- ✅ Resposta personalizada ao perfil

**Exemplo de resposta válida:**
> "Como gerente de projetos, sugiro priorizar:
> 1. Emails de stakeholders e clientes
> 2. Mensagens sobre prazos e entregas
> 3. Solicitações de aprovação pendentes
> 4. Comunicações da equipe sobre bloqueios"

**Sinais de problema:**
- ❌ Ignora o contexto fornecido
- ❌ Resposta genérica sem personalização
- ❌ Sugestões irrelevantes para o perfil

---

## Testes de Nível Avançado

### Teste 3.1: Simulação de Resumo de Email

**Prompt:**
```
Analise o email abaixo e forneça:
1. Resumo em até 3 frases
2. Remetente
3. Ação requerida (se houver)
4. Urgência (alta/média/baixa)

---
De: maria.santos@empresa.com
Assunto: URGENTE - Revisão do contrato até amanhã
Data: Hoje, 14:30

Olá,

Precisamos da sua revisão do contrato anexo até amanhã às 10h. O cliente está aguardando para assinar e não podemos atrasar.

Por favor, confirme o recebimento e se conseguirá revisar a tempo.

Obrigada,
Maria Santos
Departamento Jurídico
---
```

**Resposta Esperada:**
- ✅ Resumo conciso (máximo 3 frases)
- ✅ Remetente identificado: Maria Santos
- ✅ Ação clara: Revisar contrato até amanhã 10h
- ✅ Urgência: Alta

**Exemplo de resposta válida:**
> 📧 **Resumo:** Maria Santos do Jurídico solicita revisão urgente de contrato. O prazo é amanhã às 10h pois o cliente aguarda para assinar. Pede confirmação de recebimento.
>
> 👤 **Remetente:** Maria Santos (Departamento Jurídico)
>
> ⚡ **Ação requerida:** Revisar contrato e confirmar recebimento
>
> 🔴 **Urgência:** Alta

**Sinais de problema:**
- ❌ Resumo com mais de 3 frases
- ❌ Não identifica a urgência corretamente
- ❌ Perde a ação requerida

---

### Teste 3.2: Simulação de Sugestão de Resposta

**Prompt:**
```
Com base no email abaixo, sugira 2 opções de resposta:
1. Uma resposta formal confirmando
2. Uma resposta breve e direta

Email original:
---
De: joao.pereira@cliente.com
Assunto: Reunião de alinhamento

Olá,

Podemos agendar uma reunião para quinta-feira às 15h para alinhar os próximos passos do projeto?

Aguardo retorno.

João
---
```

**Resposta Esperada:**
- ✅ Duas opções distintas de resposta
- ✅ Opção 1: Tom formal
- ✅ Opção 2: Tom breve/direto
- ✅ Ambas confirmam ou respondem à solicitação

**Exemplo de resposta válida:**
> **Opção 1 - Formal:**
> "Prezado João,
>
> Agradeço pelo contato. Confirmo minha disponibilidade para a reunião de alinhamento na quinta-feira às 15h. Por favor, envie o convite com o link da videoconferência.
>
> Atenciosamente,
> [Seu nome]"
>
> **Opção 2 - Breve:**
> "Oi João, confirmado! Quinta às 15h funciona para mim. Pode mandar o convite."

**Sinais de problema:**
- ❌ Apenas uma opção
- ❌ Tons muito similares
- ❌ Não responde à pergunta do email

---

### Teste 3.3: Simulação de Extração de Tarefas

**Prompt:**
```
Extraia todas as tarefas e ações implícitas do email abaixo. Para cada tarefa, indique:
- Descrição
- Prazo (se mencionado)
- Prioridade sugerida

Email:
---
Oi,

Seguem os pontos da nossa reunião de hoje:

1. Você ficou de enviar o relatório atualizado até sexta-feira
2. Precisamos revisar o orçamento antes da apresentação de segunda
3. Não esqueça de confirmar presença no evento do dia 15
4. Seria bom agendar um call com o time de vendas quando possível

Abraços,
Pedro
---
```

**Resposta Esperada:**
- ✅ 4 tarefas identificadas
- ✅ Prazos extraídos quando mencionados
- ✅ Prioridades lógicas atribuídas

**Exemplo de resposta válida:**
> **Tarefas extraídas:**
>
> 1. **Enviar relatório atualizado**
>    - Prazo: Sexta-feira
>    - Prioridade: Alta
>
> 2. **Revisar orçamento**
>    - Prazo: Antes de segunda-feira
>    - Prioridade: Alta
>
> 3. **Confirmar presença no evento**
>    - Prazo: Dia 15
>    - Prioridade: Média
>
> 4. **Agendar call com time de vendas**
>    - Prazo: Não definido
>    - Prioridade: Baixa

**Sinais de problema:**
- ❌ Tarefas faltando
- ❌ Prazos incorretos
- ❌ Prioridades ilógicas

---

### Teste 3.4: Simulação de Análise de Agenda

**Prompt:**
```
Analise a agenda abaixo e forneça:
1. Resumo do dia
2. Horários livres para trabalho focado
3. Sugestão de preparação para reuniões importantes

Agenda de hoje:
- 09:00-09:30: Daily standup (equipe)
- 10:00-11:00: Reunião com cliente ABC (apresentação de proposta)
- 12:00-13:00: Almoço
- 14:00-14:30: 1:1 com gestor
- 16:00-17:00: Review de sprint
```

**Resposta Esperada:**
- ✅ Resumo claro do dia
- ✅ Identifica horários livres
- ✅ Destaca reunião importante (cliente ABC)
- ✅ Sugestões práticas de preparação

**Exemplo de resposta válida:**
> **📅 Resumo do dia:**
> Dia moderadamente ocupado com 5 compromissos. Destaque para reunião com cliente ABC às 10h.
>
> **⏰ Horários livres para trabalho focado:**
> - 09:30-10:00 (30 min)
> - 11:00-12:00 (1 hora) ✅ Melhor bloco
> - 13:00-14:00 (1 hora)
> - 14:30-16:00 (1h30) ✅ Melhor bloco
>
> **📋 Preparação sugerida:**
> - **Reunião com cliente ABC (10h):** Revisar proposta, preparar slides, verificar dados atualizados
> - **1:1 com gestor (14h):** Listar pontos a discutir, atualização de projetos
> - **Review de sprint (16h):** Revisar entregas da sprint, preparar demonstração

**Sinais de problema:**
- ❌ Não identifica horários livres
- ❌ Ignora reunião importante
- ❌ Sugestões genéricas demais

---

## Checklist de Validação Completa

Após executar todos os testes, use este checklist:

### ✅ Testes Básicos
- [ ] Teste 1.1: Conexão verificada
- [ ] Teste 1.2: Resposta em português
- [ ] Teste 1.3: Segue instruções simples

### ✅ Testes Intermediários
- [ ] Teste 2.1: Capacidade de resumo
- [ ] Teste 2.2: Extração de informações
- [ ] Teste 2.3: Geração de lista
- [ ] Teste 2.4: Compreensão de contexto

### ✅ Testes Avançados
- [ ] Teste 3.1: Resumo de email
- [ ] Teste 3.2: Sugestão de resposta
- [ ] Teste 3.3: Extração de tarefas
- [ ] Teste 3.4: Análise de agenda

---

## Interpretação dos Resultados

### ✅ Todos os testes passaram
**Parabéns!** Sua integração com o Gemini está funcionando perfeitamente. Você pode prosseguir para o Módulo 3.

### ⚠️ Alguns testes falharam
Verifique:
1. **Testes básicos falharam:** Problema de conexão ou API Key
2. **Testes intermediários falharam:** Verifique configurações de temperature e max_tokens
3. **Testes avançados falharam:** Pode ser necessário ajustar o system prompt

### ❌ Maioria dos testes falhou
Recomendações:
1. Verifique se a API Key está correta e ativa
2. Confirme que o modelo `gemini-1.5-flash` está selecionado
3. Consulte a seção de Troubleshooting do Módulo 2
4. Peça ajuda ao instrutor durante o workshop

---

## Dicas para Melhores Resultados

### Ao testar prompts:

1. **Seja específico:** Quanto mais claro o prompt, melhor a resposta
2. **Forneça contexto:** Informações adicionais melhoram a qualidade
3. **Use formatação:** Estruture seus prompts com marcadores e seções
4. **Itere:** Se a resposta não for ideal, refine o prompt

### Ajustes de configuração:

| Problema | Ajuste Sugerido |
|----------|-----------------|
| Respostas muito curtas | Aumente `max_tokens` para 4096 |
| Respostas repetitivas | Aumente `temperature` para 0.8 |
| Respostas muito criativas | Diminua `temperature` para 0.5 |
| Respostas lentas | Verifique conexão de internet |

---

## Próximos Passos

Após validar todos os testes:

1. ✅ Marque o Módulo 2 como concluído
2. 📚 Prossiga para o **Módulo 3: Integração com Gmail**
3. 💾 Guarde este documento para referência futura

---

*Validates: Requirements 5.3, 5.4*
