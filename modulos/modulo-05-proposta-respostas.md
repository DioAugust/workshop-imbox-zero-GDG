# Módulo 5: Proposta de Respostas com IA

## Visão Geral

| Informação | Detalhe |
|------------|---------|
| **Duração estimada** | 30-45 minutos |
| **Objetivo** | Configurar o assistente para gerar propostas de resposta para emails |
| **Resultado esperado** | Até 3 opções de resposta com tons diferentes (formal, casual, neutro) |
| **Pré-requisitos** | Módulos 1, 2, 3 e 4 concluídos, Gmail integrado |

---

## Por que Gerar Propostas de Resposta com IA?

Responder emails consome uma quantidade significativa de tempo no dia a dia profissional. Muitas vezes, sabemos **o que** queremos dizer, mas gastamos minutos preciosos pensando em **como** dizer. O assistente de IA resolve esse problema gerando propostas de resposta que você pode usar, adaptar ou refinar.

### O Problema

| Situação | Impacto |
|----------|---------|
| Pensar na melhor forma de responder | 5-10 minutos por email complexo |
| Adequar o tom ao contexto | Risco de parecer muito formal ou informal |
| Responder emails em outro idioma | Tempo extra para tradução e revisão |
| Múltiplos emails aguardando resposta | Acúmulo e procrastinação |

### A Solução: Propostas de Resposta Inteligentes

Com o assistente configurado, você pode:

- ✅ **Receber até 3 opções de resposta** para cada email
- ✅ **Escolher o tom adequado** (formal, casual ou neutro)
- ✅ **Economizar tempo** na redação de respostas
- ✅ **Manter consistência** no estilo de comunicação
- ✅ **Refinar iterativamente** até a resposta ideal

**Analogia:** É como ter um redator pessoal que prepara rascunhos para você revisar e aprovar.

---

## Estrutura das Propostas de Resposta

O assistente gera propostas seguindo uma estrutura que facilita a escolha e personalização.

### Formato Padrão de Propostas

```
📧 **Email Original:**
De: [remetente]
Assunto: [assunto]

📝 **Contexto Identificado:**
[Breve análise do tom e intenção do email original]

---

## 💼 Opção 1: Resposta Formal
[Resposta em tom profissional e formal]

---

## 😊 Opção 2: Resposta Casual
[Resposta em tom amigável e descontraído]

---

## ⚖️ Opção 3: Resposta Neutra
[Resposta em tom equilibrado e direto]

---

💡 **Recomendação:** [Qual opção é mais adequada ao contexto]
```

### Explicação de Cada Tom

| Tom | Ícone | Características | Quando Usar |
|-----|-------|-----------------|-------------|
| **Formal** | 💼 | Linguagem profissional, tratamento respeitoso, estrutura completa | Clientes, superiores, comunicações oficiais |
| **Casual** | 😊 | Linguagem amigável, tom descontraído, mais pessoal | Colegas próximos, equipe, comunicações internas |
| **Neutro** | ⚖️ | Linguagem direta, tom equilibrado, objetivo | Situações ambíguas, primeiro contato, dúvidas |

---

## Fluxo de Geração de Respostas

Entenda como o assistente processa o email e gera as propostas de resposta.

### Diagrama do Fluxo

```
┌─────────────────────────────────────────────────────────────────┐
│              FLUXO DE GERAÇÃO DE RESPOSTAS                       │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │    Você     │
    │  solicita   │
    │  resposta   │
    └──────┬──────┘
           │
           │ 1. "Sugira respostas para o email do João"
           ▼
    ┌─────────────┐
    │  OpenClaw   │
    │   recebe    │
    │   comando   │
    └──────┬──────┘
           │
           │ 2. Busca email via Gmail API
           ▼
    ┌─────────────┐
    │   Gmail     │
    │  retorna    │
    │   email     │
    └──────┬──────┘
           │
           │ 3. Analisa contexto e tom
           ▼
    ┌─────────────┐
    │   Gemini    │
    │  identifica │
    │  contexto   │
    └──────┬──────┘
           │
           │ 4. Gera até 3 opções de resposta
           ▼
    ┌─────────────┐
    │   Gemini    │
    │   adapta    │
    │    tons     │
    └──────┬──────┘
           │
           │ 5. Apresenta opções formatadas
           ▼
    ┌─────────────┐
    │    Você     │
    │  escolhe    │
    │   opção     │
    └──────┬──────┘
           │
           │ 6. Refina ou aprova
           ▼
    ┌─────────────┐
    │  OpenClaw   │
    │   cria      │
    │  rascunho   │
    └─────────────┘
```

### Etapas Detalhadas

#### Etapa 1: Solicitação
Você pede ao assistente para sugerir respostas. Pode ser:
- "Sugira respostas para o email do João"
- "Como posso responder esse email?"
- "Gere opções de resposta para o último email"

#### Etapa 2: Busca do Email
O OpenClaw usa a integração Gmail para buscar o email especificado.

#### Etapa 3: Análise de Contexto
O Gemini analisa o email original para identificar:
- Tom do remetente (formal, informal, urgente)
- Intenção da mensagem (solicitação, informação, pergunta)
- Relacionamento implícito (cliente, colega, superior)
- Urgência e expectativas

#### Etapa 4: Geração de Respostas
Com base na análise, o Gemini gera até 3 opções de resposta, cada uma com um tom diferente, adaptadas ao contexto identificado.

#### Etapa 5: Apresentação
As opções são apresentadas de forma clara para você escolher.

#### Etapa 6: Refinamento e Aprovação
Você pode escolher uma opção, pedir ajustes ou combinar elementos de diferentes opções.

---

## Adaptação de Tom ao Contexto

O assistente adapta automaticamente o tom das respostas com base em sinais do email original. Esta é uma das funcionalidades mais importantes para garantir comunicação adequada.

### Como o Assistente Identifica o Tom

| Sinal no Email Original | Interpretação | Tom Recomendado |
|-------------------------|---------------|-----------------|
| "Prezado(a)", "Senhor(a)" | Comunicação formal | 💼 Formal |
| "Oi", "E aí", "Fala" | Comunicação informal | 😊 Casual |
| Assinatura com cargo/empresa | Contexto profissional | 💼 Formal ou ⚖️ Neutro |
| Emojis, linguagem coloquial | Relacionamento próximo | 😊 Casual |
| Primeira comunicação | Contexto desconhecido | ⚖️ Neutro |
| Palavras "urgente", "ASAP" | Alta prioridade | 💼 Formal e direto |

### Exemplos de Adaptação de Tom

#### Cenário 1: Email Formal de Cliente

**Email recebido:**
```
Prezado João,

Gostaria de solicitar uma reunião para discutirmos os termos 
do contrato de prestação de serviços.

Atenciosamente,
Dr. Roberto Silva
Diretor Jurídico
Empresa ABC
```

**Análise do assistente:**
- Tom identificado: **Formal** (tratamento "Prezado", assinatura com título)
- Contexto: **Profissional/Jurídico** (cargo de Diretor Jurídico)
- Recomendação: **Resposta formal** é mais adequada

---

#### Cenário 2: Email Casual de Colega

**Email recebido:**
```
E aí João!

Viu o jogo ontem? Sensacional! 

Ah, sobre aquele relatório - consegue me mandar até sexta?

Valeu!
Pedro
```

**Análise do assistente:**
- Tom identificado: **Casual** (saudação informal, assunto pessoal misturado)
- Contexto: **Colega próximo** (linguagem descontraída)
- Recomendação: **Resposta casual** mantém o relacionamento

---

#### Cenário 3: Primeiro Contato

**Email recebido:**
```
Olá,

Vi seu perfil no LinkedIn e gostaria de conversar sobre 
uma possível parceria.

Podemos agendar uma call?

Maria Santos
```

**Análise do assistente:**
- Tom identificado: **Neutro** (saudação simples, sem formalidade excessiva)
- Contexto: **Primeiro contato** (não há histórico)
- Recomendação: **Resposta neutra** é mais segura

---

## Passo a Passo: Configurando Propostas de Resposta

Vamos configurar seu assistente para gerar propostas de resposta inteligentes.

### Passo 1: Acessar Configurações do Agente

1. Faça login no OpenClaw: https://openclaw.io
2. No menu lateral, clique em **"Agents"**
3. Selecione seu agente **"Assistente Inbox Zero"**
4. Procure a seção **"System Prompt"** ou **"Instruções do Sistema"**

---

### Passo 2: Adicionar Instruções de Geração de Respostas

No System Prompt do seu agente, adicione as seguintes instruções:

```markdown
## Instruções para Geração de Propostas de Resposta

Quando solicitado a sugerir respostas para um email, siga este processo:

### 1. Análise do Email Original
Antes de gerar respostas, analise:
- Tom do remetente (formal, informal, neutro)
- Intenção da mensagem (solicitação, informação, pergunta, reclamação)
- Urgência implícita ou explícita
- Relacionamento aparente (cliente, colega, superior, desconhecido)

### 2. Geração de Até 3 Opções
Gere NO MÁXIMO 3 opções de resposta com tons diferentes:

💼 **Opção 1 - Formal:**
- Use tratamento respeitoso (Prezado/a, Senhor/a)
- Linguagem profissional e estruturada
- Evite contrações e gírias
- Inclua saudação e despedida completas

😊 **Opção 2 - Casual:**
- Use saudação amigável (Oi, Olá)
- Linguagem natural e descontraída
- Pode usar contrações
- Tom mais pessoal e próximo

⚖️ **Opção 3 - Neutro:**
- Saudação simples (Olá)
- Linguagem direta e objetiva
- Equilibrado entre formal e casual
- Foco na informação principal

### 3. Adaptação ao Contexto
IMPORTANTE: Adapte o tom de TODAS as opções ao contexto do email original:
- Se o email original for muito formal, a opção "casual" deve ser "menos formal" (não informal demais)
- Se o email original for muito casual, a opção "formal" deve ser "mais profissional" (não rígida demais)
- Mantenha coerência com o assunto tratado

### 4. Formato de Apresentação
Use EXATAMENTE este formato:

📧 **Email Original:**
De: [remetente]
Assunto: [assunto]

📝 **Contexto Identificado:**
- Tom do remetente: [formal/casual/neutro]
- Tipo de mensagem: [solicitação/informação/pergunta/outro]
- Urgência: [alta/média/baixa]

---

## 💼 Opção 1: Resposta Formal

[Texto da resposta formal]

---

## 😊 Opção 2: Resposta Casual

[Texto da resposta casual]

---

## ⚖️ Opção 3: Resposta Neutra

[Texto da resposta neutra]

---

💡 **Recomendação:** [Qual opção é mais adequada e por quê]
```

---

### Passo 3: Salvar Configurações

1. Revise as instruções adicionadas
2. Clique em **"Save"** ou **"Salvar"**
3. Aguarde a confirmação de sucesso

---

### Passo 4: Testar a Geração de Respostas

Vamos testar se o assistente está gerando propostas corretamente.

#### Teste 1: Solicitar Respostas para Email Específico

No chat do assistente, digite:

```
Sugira respostas para meu email mais recente não lido
```

**Resposta esperada:** Até 3 opções de resposta com tons diferentes (formal, casual, neutro).

---

#### Teste 2: Verificar Adaptação de Tom

Digite:

```
Analise o tom do email e sugira a melhor forma de responder
```

**Resposta esperada:** Análise do contexto seguida de opções adaptadas.

---

#### Teste 3: Solicitar Tom Específico

Digite:

```
Sugira uma resposta formal para o email do cliente
```

**Resposta esperada:** Uma resposta no tom solicitado, adequada ao contexto.

---

## Exemplos Práticos de Propostas de Resposta

### Exemplo 1: Email de Solicitação de Reunião (Cliente)

**Email original:**
```
De: maria.santos@clientexyz.com
Assunto: Reunião para Discussão de Proposta

Prezado João,

Gostaria de agendar uma reunião para discutirmos os detalhes 
da proposta comercial enviada na semana passada.

Teria disponibilidade na próxima quinta-feira, às 14h?

Atenciosamente,
Maria Santos
Gerente de Compras
Cliente XYZ
```

**Propostas geradas pelo assistente:**

```
📧 **Email Original:**
De: Maria Santos <maria.santos@clientexyz.com>
Assunto: Reunião para Discussão de Proposta

📝 **Contexto Identificado:**
- Tom do remetente: Formal (tratamento "Prezado", assinatura com cargo)
- Tipo de mensagem: Solicitação de agendamento
- Urgência: Média (proposta pendente, data específica sugerida)

---

## 💼 Opção 1: Resposta Formal

Prezada Maria,

Agradeço o contato e o interesse em discutir a proposta comercial.

Confirmo minha disponibilidade para quinta-feira, dia [data], às 14h. 
Podemos realizar a reunião presencialmente em seu escritório ou, 
se preferir, por videoconferência.

Por favor, me informe sua preferência e enviarei o convite 
com os detalhes.

Fico à disposição para quaisquer esclarecimentos.

Atenciosamente,
João Silva

---

## 😊 Opção 2: Resposta Casual

Olá Maria!

Obrigado pelo contato. Quinta às 14h funciona perfeitamente para mim.

Prefere que seja presencial ou por vídeo? Me avisa que já mando 
o convite.

Abraços,
João

---

## ⚖️ Opção 3: Resposta Neutra

Olá Maria,

Obrigado pelo contato. Confirmo disponibilidade para quinta-feira 
às 14h.

Por favor, me informe se prefere reunião presencial ou por 
videoconferência para que eu envie o convite apropriado.

Aguardo seu retorno.

João Silva

---

💡 **Recomendação:** Opção 1 (Formal) é mais adequada, pois Maria 
   utilizou tom formal e representa um cliente. Manter o mesmo 
   nível de formalidade demonstra profissionalismo.
```

---

### Exemplo 2: Email de Colega Pedindo Ajuda

**Email original:**
```
De: pedro.lima@empresa.com
Assunto: Ajuda com relatório

E aí João!

Cara, tô enrolado aqui com o relatório trimestral. Você que 
manja dessas planilhas, consegue dar uma olhada amanhã?

Valeu demais!
Pedro
```

**Propostas geradas pelo assistente:**

```
📧 **Email Original:**
De: Pedro Lima <pedro.lima@empresa.com>
Assunto: Ajuda com relatório

📝 **Contexto Identificado:**
- Tom do remetente: Casual (gírias, linguagem coloquial)
- Tipo de mensagem: Pedido de ajuda
- Urgência: Média (prazo implícito: amanhã)

---

## 💼 Opção 1: Resposta Formal

Olá Pedro,

Recebi sua mensagem sobre o relatório trimestral.

Posso verificar amanhã pela manhã. Por favor, me envie o arquivo 
e indique os pontos específicos onde precisa de auxílio.

Atenciosamente,
João

---

## 😊 Opção 2: Resposta Casual

Fala Pedro!

Tranquilo, posso dar uma olhada sim. Me manda o arquivo que 
amanhã de manhã eu vejo.

Qual parte tá te dando mais trabalho?

Valeu!
João

---

## ⚖️ Opção 3: Resposta Neutra

Oi Pedro,

Posso ajudar com o relatório amanhã. Me envia o arquivo e 
me conta qual parte está com dificuldade.

Abraço,
João

---

💡 **Recomendação:** Opção 2 (Casual) é mais adequada, pois Pedro 
   é colega e usou tom informal. Responder no mesmo tom mantém 
   o relacionamento e a comunicação fluida.
```

---

### Exemplo 3: Email de Reclamação de Cliente

**Email original:**
```
De: roberto.silva@clienteabc.com
Assunto: Problema com entrega - URGENTE

João,

Estou muito insatisfeito com o atraso na entrega do projeto. 
Já se passaram 5 dias do prazo acordado e ainda não recebi 
nenhuma atualização.

Preciso de uma posição HOJE.

Roberto Silva
Diretor de Operações
```

**Propostas geradas pelo assistente:**

```
📧 **Email Original:**
De: Roberto Silva <roberto.silva@clienteabc.com>
Assunto: Problema com entrega - URGENTE

📝 **Contexto Identificado:**
- Tom do remetente: Formal/Assertivo (insatisfação clara, cargo alto)
- Tipo de mensagem: Reclamação com cobrança
- Urgência: Alta (palavra "URGENTE", prazo "HOJE")

---

## 💼 Opção 1: Resposta Formal

Prezado Roberto,

Peço sinceras desculpas pelo atraso na entrega e pela falta 
de comunicação sobre o status do projeto.

Compreendo sua insatisfação e assumo total responsabilidade 
pela situação. Estou priorizando este assunto e enviarei uma 
atualização completa até às [horário] de hoje, incluindo:
- Status atual do projeto
- Motivo do atraso
- Nova previsão de entrega
- Ações corretivas implementadas

Mais uma vez, peço desculpas pelo transtorno causado.

Atenciosamente,
João Silva

---

## 😊 Opção 2: Resposta Casual

Oi Roberto,

Desculpa pelo atraso e pela falta de retorno - não foi legal 
da minha parte.

Vou te mandar uma atualização completa ainda hoje com tudo 
que está acontecendo e quando conseguimos entregar.

Abraço,
João

---

## ⚖️ Opção 3: Resposta Neutra

Olá Roberto,

Peço desculpas pelo atraso na entrega e pela ausência de 
comunicação.

Enviarei uma atualização detalhada até o final do dia de hoje, 
com o status atual e a nova previsão de conclusão.

Agradeço sua paciência.

João Silva

---

💡 **Recomendação:** Opção 1 (Formal) é essencial neste caso. 
   O cliente está insatisfeito e ocupa cargo de direção. Uma 
   resposta formal, com reconhecimento do problema e plano de 
   ação claro, é fundamental para recuperar a confiança.
```

---

### Exemplo 4: Email Ambíguo (Primeiro Contato)

**Email original:**
```
De: ana.costa@desconhecido.com
Assunto: Oportunidade de parceria

Olá,

Vi seu trabalho e achei interessante. Gostaria de conversar 
sobre uma possível colaboração.

Podemos marcar uma call?

Ana
```

**Propostas geradas pelo assistente:**

```
📧 **Email Original:**
De: Ana Costa <ana.costa@desconhecido.com>
Assunto: Oportunidade de parceria

📝 **Contexto Identificado:**
- Tom do remetente: Neutro (saudação simples, mensagem direta)
- Tipo de mensagem: Proposta de contato inicial
- Urgência: Baixa (sem prazo definido)

---

## 💼 Opção 1: Resposta Formal

Prezada Ana,

Agradeço o contato e o interesse em uma possível colaboração.

Ficarei feliz em conversar sobre a oportunidade. Poderia me 
enviar mais detalhes sobre o tipo de parceria que tem em mente? 
Isso me ajudará a preparar melhor nossa conversa.

Tenho disponibilidade na próxima semana. Por favor, me informe 
seus horários preferenciais.

Atenciosamente,
João Silva

---

## 😊 Opção 2: Resposta Casual

Oi Ana!

Obrigado pelo contato! Fiquei curioso sobre a parceria.

Pode me contar um pouco mais sobre o que você tem em mente? 
Assim consigo me preparar melhor pra nossa conversa.

Semana que vem funciona pra você?

Abraços,
João

---

## ⚖️ Opção 3: Resposta Neutra

Olá Ana,

Obrigado pelo contato. Tenho interesse em saber mais sobre 
a oportunidade de colaboração.

Poderia compartilhar mais detalhes sobre o que tem em mente? 
Estou disponível para uma call na próxima semana.

Aguardo seu retorno.

João Silva

---

💡 **Recomendação:** Opção 3 (Neutra) é mais segura para primeiro 
   contato com pessoa desconhecida. Mantém profissionalismo sem 
   ser excessivamente formal, e solicita mais informações antes 
   de comprometer tempo.
```

---

## Refinando Respostas

Após receber as propostas, você pode refinar a resposta escolhida através de **feedback iterativo**. Este é um dos recursos mais poderosos do assistente: a capacidade de ajustar a resposta até que ela fique exatamente como você deseja.

O refinamento iterativo permite que você:
- ✅ Ajuste o tom sem reescrever do zero
- ✅ Adicione informações específicas que só você conhece
- ✅ Combine elementos de diferentes opções
- ✅ Chegue à resposta perfeita em poucos passos

---

### Comandos Completos de Refinamento

#### Ajustes de Tom

| Comando | O que faz | Quando usar |
|---------|-----------|-------------|
| `"Deixe mais formal"` | Aumenta formalidade | Quando a resposta está casual demais para o contexto |
| `"Deixe mais casual"` | Reduz formalidade | Quando a resposta está rígida demais |
| `"Deixe mais profissional"` | Tom corporativo | Para comunicações com clientes ou superiores |
| `"Deixe mais amigável"` | Tom acolhedor | Para colegas ou relacionamentos próximos |
| `"Deixe mais assertivo"` | Tom firme | Quando precisa ser direto sobre prazos ou limites |
| `"Deixe mais empático"` | Tom compreensivo | Para situações delicadas ou reclamações |
| `"Deixe mais neutro"` | Tom equilibrado | Quando não quer parecer nem formal nem casual |

#### Ajustes de Tamanho

| Comando | O que faz | Quando usar |
|---------|-----------|-------------|
| `"Deixe mais curto"` | Reduz tamanho | Quando a resposta está longa demais |
| `"Resuma em 2 frases"` | Versão ultra-concisa | Para respostas rápidas |
| `"Deixe mais detalhado"` | Expande conteúdo | Quando precisa de mais contexto |
| `"Expanda a explicação"` | Adiciona detalhes | Para esclarecer pontos específicos |
| `"Deixe mais direto"` | Remove rodeios | Quando quer ir direto ao ponto |
| `"Remova partes desnecessárias"` | Elimina excesso | Para limpar a resposta |

#### Ajustes de Conteúdo

| Comando | O que faz | Exemplo |
|---------|-----------|---------|
| `"Adicione que..."` | Inclui informação | "Adicione que estarei de férias na próxima semana" |
| `"Mencione que..."` | Inclui referência | "Mencione que já conversamos sobre isso" |
| `"Remova a parte sobre..."` | Exclui trecho | "Remova a parte sobre o prazo" |
| `"Substitua X por Y"` | Troca conteúdo | "Substitua 'quinta' por 'sexta'" |
| `"Inclua uma alternativa"` | Adiciona opção | "Inclua uma alternativa de horário" |
| `"Adicione agradecimento"` | Inclui cortesia | Para tornar mais educado |

#### Ajustes de Estilo

| Comando | O que faz | Quando usar |
|---------|-----------|-------------|
| `"Use bullet points"` | Formata em lista | Para múltiplos itens |
| `"Numere os pontos"` | Lista numerada | Para sequência de ações |
| `"Destaque o prazo"` | Enfatiza informação | Para chamar atenção |
| `"Organize em parágrafos"` | Estrutura melhor | Para respostas longas |
| `"Simplifique a linguagem"` | Vocabulário simples | Para clareza |

#### Combinações de Opções

| Comando | O que faz | Exemplo |
|---------|-----------|---------|
| `"Combine opção 1 com 2"` | Mescla duas opções | Pega elementos de ambas |
| `"Use abertura da 1 e fechamento da 3"` | Mescla partes específicas | Combina início e fim |
| `"Tom da 2 com conteúdo da 1"` | Mescla estilo e conteúdo | Mantém informação, muda tom |
| `"Misture a formalidade da 1 com a brevidade da 3"` | Combina características | Formal mas curto |

---

### Exemplos Detalhados de Refinamento Iterativo

#### Exemplo 1: Refinamento em 3 Rodadas (Ajuste de Tom)

**Contexto:** Email de cliente pedindo reunião. Você quer uma resposta profissional mas não muito rígida.

**Rodada 1 - Solicitação inicial:**
```
Você: Sugira respostas para o email da Maria sobre a reunião

Assistente: [Apresenta 3 opções]

💼 Opção 1 (Formal):
Prezada Maria,
Agradeço o contato e confirmo minha disponibilidade para 
quinta-feira às 14h...

😊 Opção 2 (Casual):
Oi Maria!
Quinta às 14h tá ótimo pra mim! Me avisa se prefere 
presencial ou vídeo...

⚖️ Opção 3 (Neutra):
Olá Maria,
Confirmo disponibilidade para quinta às 14h...
```

**Rodada 2 - Primeiro refinamento:**
```
Você: Gostei da opção 1, mas está muito formal. Deixe um pouco mais leve.

Assistente: ✅ Resposta refinada:

Olá Maria,

Obrigado pelo contato. Confirmo disponibilidade para quinta-feira 
às 14h para discutirmos a proposta.

Prefere reunião presencial ou por videoconferência? Me avise 
que envio o convite.

Abraço,
João Silva
```

**Rodada 3 - Segundo refinamento:**
```
Você: Bom! Agora adicione que também tenho horário na sexta de manhã, 
caso quinta não funcione.

Assistente: ✅ Resposta atualizada:

Olá Maria,

Obrigado pelo contato. Confirmo disponibilidade para quinta-feira 
às 14h para discutirmos a proposta.

Caso quinta não funcione para você, também tenho horário livre 
na sexta pela manhã.

Prefere reunião presencial ou por videoconferência? Me avise 
que envio o convite.

Abraço,
João Silva

💡 Deseja mais ajustes ou posso criar o rascunho?
```

**Rodada 4 - Aprovação:**
```
Você: Perfeito! Crie o rascunho.

Assistente: ✅ Rascunho criado com sucesso!
```

---

#### Exemplo 2: Refinamento com Múltiplos Ajustes Simultâneos

**Contexto:** Resposta a reclamação de cliente. Precisa ser empática, profissional e incluir plano de ação.

**Solicitação inicial:**
```
Você: Sugira respostas para a reclamação do Roberto sobre o atraso

Assistente: [Apresenta opções]
```

**Refinamento com múltiplos ajustes:**
```
Você: Use a opção 1, mas:
- Deixe mais empático no início
- Adicione que vou ligar para ele às 15h
- Remova a parte sobre "motivos do atraso"
- Mantenha curto, máximo 4 parágrafos

Assistente: ✅ Resposta refinada com todos os ajustes:

Prezado Roberto,

Entendo completamente sua frustração com o atraso e peço sinceras 
desculpas pelo transtorno causado. Você tem toda razão em cobrar 
uma posição.

Estou priorizando seu caso pessoalmente. Vou ligar para você hoje 
às 15h para discutirmos a situação e apresentar uma solução.

Agradeço sua paciência e compreensão.

Atenciosamente,
João Silva
```

---

#### Exemplo 3: Combinando Elementos de Diferentes Opções

**Contexto:** Nenhuma opção está perfeita, mas cada uma tem algo bom.

**Análise das opções:**
```
Você: Gostei da abertura da opção 1 (profissional), 
do conteúdo da opção 3 (direto ao ponto), 
e do fechamento da opção 2 (amigável).
Combine esses elementos.

Assistente: ✅ Resposta combinada:

Prezado Carlos,                          ← Abertura da opção 1

Confirmo recebimento da proposta e retorno com minha análise 
até sexta-feira. Os pontos principais que avaliarei são:
- Escopo do projeto
- Cronograma proposto
- Condições comerciais                   ← Conteúdo da opção 3

Qualquer dúvida, é só me chamar!

Abraço,                                  ← Fechamento da opção 2
João
```

---

#### Exemplo 4: Refinamento para Situação Delicada

**Contexto:** Precisa recusar um pedido sem prejudicar o relacionamento.

**Rodada 1:**
```
Você: Sugira respostas para recusar o pedido de desconto do cliente

Assistente: [Apresenta opções]
```

**Rodada 2:**
```
Você: A opção 1 está muito seca. Preciso recusar mas manter 
a porta aberta para negócios futuros.

Assistente: ✅ Versão mais diplomática:

Prezado Marcos,

Agradeço muito a confiança em nosso trabalho e entendo 
perfeitamente a necessidade de otimizar custos.

Infelizmente, não conseguimos aplicar desconto adicional 
neste projeto específico, pois já estamos operando com 
margem reduzida para atender seu prazo.

No entanto, para projetos futuros de maior volume, 
certamente conseguiremos condições mais flexíveis. 
Que tal conversarmos sobre isso?

Fico à disposição.

Atenciosamente,
João Silva
```

**Rodada 3:**
```
Você: Bom! Mas adicione uma alternativa - ofereça parcelamento 
em vez de desconto.

Assistente: ✅ Resposta atualizada:

Prezado Marcos,

Agradeço muito a confiança em nosso trabalho e entendo 
perfeitamente a necessidade de otimizar custos.

Infelizmente, não conseguimos aplicar desconto adicional 
neste projeto específico. No entanto, posso oferecer uma 
alternativa: parcelamento em até 3x sem juros. Isso pode 
ajudar no fluxo de caixa sem comprometer a qualidade 
da entrega.

Para projetos futuros de maior volume, certamente 
conseguiremos condições ainda mais flexíveis.

O que acha? Fico à disposição para conversarmos.

Atenciosamente,
João Silva
```

---

### Dicas para Feedback Efetivo

Para obter melhores resultados no refinamento, siga estas práticas:

#### ✅ Seja Específico

| ❌ Vago | ✅ Específico |
|---------|---------------|
| "Melhore a resposta" | "Deixe o primeiro parágrafo mais empático" |
| "Está ruim" | "O tom está muito casual para um cliente" |
| "Mude o final" | "Substitua 'Abraços' por 'Atenciosamente'" |

#### ✅ Dê Contexto

O assistente não conhece detalhes que só você sabe. Forneça contexto:

```
"Adicione que já conversamos sobre isso na reunião de segunda"
"Mencione que o prazo original era 15 dias, não 10"
"Inclua que a Maria é a decisora final, não o João"
```

#### ✅ Use Referências Claras

Quando combinar opções, seja claro sobre o que quer de cada uma:

```
✅ "Use a saudação da opção 1 e o corpo da opção 3"
✅ "Mantenha o tom da opção 2, mas com o conteúdo da opção 1"
❌ "Misture as opções" (muito vago)
```

#### ✅ Faça Ajustes Incrementais

Para respostas complexas, refine em etapas:

```
Rodada 1: Ajuste o tom
Rodada 2: Adicione informações
Rodada 3: Ajuste o tamanho
Rodada 4: Revisão final
```

#### ✅ Indique Prioridades

Se tiver múltiplos ajustes, indique o mais importante:

```
"Principalmente, preciso que fique mais curto. 
Se possível, também deixe mais formal."
```

---

### Cenários Comuns de Refinamento

#### Cenário 1: Resposta Muito Formal para Colega

**Problema:** Opção formal demais para comunicação interna.

**Solução:**
```
"Deixe mais casual - é um colega do meu time"
```

ou

```
"Remova 'Prezado' e 'Atenciosamente', use 'Oi' e 'Abraço'"
```

---

#### Cenário 2: Resposta Muito Curta para Cliente Importante

**Problema:** Resposta direta demais, pode parecer descaso.

**Solução:**
```
"Expanda a resposta - é um cliente VIP. 
Adicione agradecimento e mostre disponibilidade."
```

---

#### Cenário 3: Falta Informação Específica

**Problema:** Assistente não sabe de detalhes do contexto.

**Solução:**
```
"Adicione que o projeto já está 80% concluído"
"Mencione que a reunião anterior foi cancelada por mim"
"Inclua que o prazo foi acordado em contrato"
```

---

#### Cenário 4: Tom Inadequado para Reclamação

**Problema:** Resposta não demonstra empatia suficiente.

**Solução:**
```
"Deixe mais empático no início - o cliente está frustrado.
Reconheça o problema antes de apresentar soluções."
```

---

#### Cenário 5: Resposta com Compromisso que Não Posso Assumir

**Problema:** Assistente prometeu algo que você não pode entregar.

**Solução:**
```
"Remova a promessa de entrega até sexta - 
preciso verificar com a equipe primeiro.
Diga que retorno com prazo confirmado em 24h."
```

---

#### Cenário 6: Precisa Recusar sem Fechar Portas

**Problema:** Precisa dizer "não" de forma diplomática.

**Solução:**
```
"Preciso recusar, mas de forma que mantenha 
o relacionamento. Ofereça uma alternativa 
ou deixe a porta aberta para o futuro."
```

---

### Atalhos de Refinamento

Para agilizar o processo, você pode combinar seleção e refinamento:

```
"Use a opção 1, mas mais curta"
"Opção 2, adicionando que posso fazer por vídeo"
"Opção 3 com tom mais formal"
```

Ou aprovar e criar rascunho em um comando:

```
"Aprovo a opção 1 refinada, crie o rascunho"
```

---

### Limites do Refinamento

| Aspecto | Limite | Observação |
|---------|--------|------------|
| Rodadas de refinamento | Ilimitado | Refine quantas vezes precisar |
| Tamanho da resposta | Flexível | Pode pedir mais curto ou mais longo |
| Combinações | Até 3 opções | Pode combinar elementos de todas |
| Informações adicionais | Ilimitado | Adicione quantos detalhes precisar |

**Dica:** Se após 3-4 rodadas a resposta ainda não estiver boa, considere fornecer mais contexto sobre o que você realmente precisa comunicar.

---

## Fluxo de Aprovação e Envio

Após escolher e refinar a resposta, você pode criar um rascunho para revisão final antes do envio.

### Processo de Aprovação

```
┌─────────────────────────────────────────────────────────────────┐
│                 FLUXO DE APROVAÇÃO                               │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │  Escolher   │
    │   opção     │
    └──────┬──────┘
           │
           │ "Use a opção 1"
           ▼
    ┌─────────────┐
    │  Refinar    │
    │ (opcional)  │
    └──────┬──────┘
           │
           │ "Deixe mais curto"
           ▼
    ┌─────────────┐
    │  Aprovar    │
    │  resposta   │
    └──────┬──────┘
           │
           │ "Aprovo, crie o rascunho"
           ▼
    ┌─────────────┐
    │   Criar     │
    │  rascunho   │
    └──────┬──────┘
           │
           │ Rascunho criado no Gmail
           ▼
    ┌─────────────┐
    │  Revisar    │
    │  no Gmail   │
    └──────┬──────┘
           │
           │ Revisão final
           ▼
    ┌─────────────┐
    │   Enviar    │
    │  (manual)   │
    └─────────────┘
```

---

## Guia Detalhado: Aprovação e Criação de Rascunho

Esta seção detalha o processo completo de aprovação de uma resposta sugerida e criação de rascunho no Gmail para revisão final.

### Passo a Passo: Selecionando uma Resposta

#### Etapa 1: Solicitar Propostas de Resposta

Primeiro, peça ao assistente para gerar propostas de resposta para um email específico.

**Comandos para solicitar propostas:**

```
"Sugira respostas para o email do João"
"Gere opções de resposta para o último email não lido"
"Como posso responder o email sobre a reunião?"
"Proponha respostas para o email com assunto 'Proposta Comercial'"
```

O assistente apresentará até 3 opções com tons diferentes (formal, casual, neutro).

---

#### Etapa 2: Analisar as Opções Apresentadas

Após receber as propostas, analise cada opção considerando:

| Critério | Perguntas a Fazer |
|----------|-------------------|
| **Tom** | O tom está adequado ao relacionamento com o remetente? |
| **Conteúdo** | A resposta aborda todos os pontos do email original? |
| **Tamanho** | O tamanho está apropriado para o contexto? |
| **Clareza** | A mensagem é clara e sem ambiguidades? |

---

#### Etapa 3: Selecionar a Opção Desejada

Use um dos comandos abaixo para selecionar a opção que mais se aproxima do que você deseja:

**Comandos de seleção:**

| Comando | Descrição |
|---------|-----------|
| `"Use a opção 1"` | Seleciona a resposta formal |
| `"Use a opção 2"` | Seleciona a resposta casual |
| `"Use a opção 3"` | Seleciona a resposta neutra |
| `"Quero a resposta formal"` | Seleciona pelo tom |
| `"Prefiro a versão mais curta"` | Seleciona pela característica |

**Exemplo de seleção:**

```
Você: Use a opção 1

Assistente: ✅ Opção 1 (Formal) selecionada!

📝 **Resposta selecionada:**

Prezada Maria,

Agradeço o contato e o interesse em discutir a proposta comercial.

Confirmo minha disponibilidade para quinta-feira, dia 15, às 14h. 
Podemos realizar a reunião presencialmente em seu escritório ou, 
se preferir, por videoconferência.

Por favor, me informe sua preferência e enviarei o convite 
com os detalhes.

Fico à disposição para quaisquer esclarecimentos.

Atenciosamente,
João Silva

---

💡 **Próximos passos:**
- Deseja refinar esta resposta? (ex: "deixe mais curto", "adicione X")
- Deseja aprovar e criar rascunho? (ex: "aprovo, crie o rascunho")
```

---

### Passo a Passo: Refinando a Resposta (Opcional)

Se a opção selecionada precisar de ajustes, você pode refinar antes de aprovar.

#### Comandos de Refinamento

| Tipo de Ajuste | Comando | Exemplo |
|----------------|---------|---------|
| **Tamanho** | "Deixe mais curto" | Remove partes desnecessárias |
| **Tamanho** | "Expanda a resposta" | Adiciona mais detalhes |
| **Tom** | "Deixe mais formal" | Aumenta formalidade |
| **Tom** | "Deixe mais casual" | Reduz formalidade |
| **Conteúdo** | "Adicione que..." | Inclui informação específica |
| **Conteúdo** | "Remova a parte sobre..." | Exclui trecho específico |
| **Combinação** | "Combine com a opção X" | Mescla elementos de opções |

**Exemplo de refinamento:**

```
Você: Deixe mais curto e adicione que também tenho disponibilidade na sexta

Assistente: ✅ Resposta refinada:

📝 **Nova versão:**

Prezada Maria,

Confirmo disponibilidade para quinta-feira às 14h. 
Caso prefira, também tenho horário livre na sexta pela manhã.

Me informe sua preferência de formato (presencial ou vídeo) 
e envio o convite.

Atenciosamente,
João Silva

---

💡 Deseja mais ajustes ou posso criar o rascunho?
```

---

### Passo a Passo: Aprovando a Resposta

Quando estiver satisfeito com a resposta, aprove-a para prosseguir com a criação do rascunho.

#### Comandos de Aprovação

| Comando | O que acontece |
|---------|----------------|
| `"Aprovo essa resposta"` | Confirma a escolha e pergunta sobre rascunho |
| `"Está perfeito"` | Confirma a escolha |
| `"Pode usar essa"` | Confirma a escolha |
| `"Aprovo, crie o rascunho"` | Confirma e já solicita criação do rascunho |
| `"Aprovado, salve como rascunho"` | Confirma e já solicita criação do rascunho |

**Exemplo de aprovação:**

```
Você: Aprovo essa resposta

Assistente: ✅ Resposta aprovada!

📧 **Detalhes do email:**
- Para: maria.santos@clientexyz.com
- Assunto: RE: Reunião para Discussão de Proposta

Deseja que eu crie um rascunho no Gmail para revisão final?
```

---

### Passo a Passo: Criando o Rascunho no Gmail

A criação do rascunho salva a resposta aprovada diretamente na pasta de rascunhos do seu Gmail, permitindo revisão final antes do envio.

#### Comandos para Criar Rascunho

| Comando | Descrição |
|---------|-----------|
| `"Crie o rascunho"` | Cria rascunho no Gmail |
| `"Salve como rascunho"` | Cria rascunho no Gmail |
| `"Sim, crie o rascunho"` | Confirma criação após aprovação |
| `"Prepare o rascunho para envio"` | Cria rascunho no Gmail |

**Exemplo de criação de rascunho:**

```
Você: Crie o rascunho

Assistente: ⏳ Criando rascunho no Gmail...

✅ **Rascunho criado com sucesso!**

📧 **Detalhes:**
- Para: maria.santos@clientexyz.com
- Assunto: RE: Reunião para Discussão de Proposta
- Status: Salvo na pasta Rascunhos

📍 **Onde encontrar:**
O rascunho está disponível na pasta "Rascunhos" do seu Gmail.
Acesse para revisar e enviar quando estiver pronto.

💡 **Dica:** Revise o rascunho no Gmail antes de enviar para 
garantir que formatação e anexos estão corretos.
```

#### O que o Assistente Faz ao Criar o Rascunho

Quando você solicita a criação do rascunho, o assistente:

1. **Prepara o email** com destinatário, assunto (com "RE:" se for resposta) e corpo
2. **Usa a API do Gmail** para criar o rascunho via `gmail.draft()`
3. **Vincula à thread original** (se for resposta a um email existente)
4. **Confirma a criação** com os detalhes do rascunho

---

### Passo a Passo: Revisando e Enviando o Rascunho

Após a criação do rascunho, você deve acessar o Gmail para revisão final e envio.

#### Etapa 1: Acessar o Gmail

1. Abra o Gmail em seu navegador ou aplicativo
2. No menu lateral, clique em **"Rascunhos"**
3. Localize o rascunho criado pelo assistente

#### Etapa 2: Revisar o Rascunho

Antes de enviar, verifique:

| Item | O que verificar |
|------|-----------------|
| **Destinatário** | Email correto? Precisa adicionar CC/CCO? |
| **Assunto** | Está adequado? Precisa ajustar? |
| **Corpo** | Texto está correto? Formatação OK? |
| **Anexos** | Precisa adicionar algum arquivo? |
| **Assinatura** | Sua assinatura padrão foi incluída? |

#### Etapa 3: Fazer Ajustes Finais (se necessário)

No Gmail, você pode:
- Editar qualquer parte do texto
- Adicionar ou remover destinatários
- Incluir anexos
- Ajustar formatação

#### Etapa 4: Enviar o Email

Quando estiver satisfeito:
1. Clique no botão **"Enviar"**
2. O email será enviado e movido para "Enviados"

---

### Tratamento de Erros na Criação de Rascunho

Podem ocorrer erros durante a criação do rascunho. Veja como identificar e resolver:

#### Erro: Falha na Autenticação

**Sintoma:**
```
❌ Não foi possível criar o rascunho.
Erro: Autorização expirada ou inválida.
```

**Solução:**
1. Reconecte sua conta Gmail no OpenClaw
2. Verifique se as permissões de escrita estão habilitadas
3. Tente novamente após reconectar

**Comando para verificar conexão:**
```
"Verifique minha conexão com o Gmail"
```

---

#### Erro: Destinatário Inválido

**Sintoma:**
```
❌ Não foi possível criar o rascunho.
Erro: Endereço de email do destinatário inválido.
```

**Solução:**
1. Verifique se o email do destinatário está correto
2. Forneça o email correto ao assistente:
   ```
   "O email correto é maria.santos@clientexyz.com"
   ```
3. Solicite nova criação do rascunho

---

#### Erro: Limite de API Excedido

**Sintoma:**
```
⏳ Muitas requisições. Aguarde alguns segundos...
```

**Solução:**
1. Aguarde 30-60 segundos
2. Tente novamente
3. Se persistir, aguarde alguns minutos

---

#### Erro: Conexão Indisponível

**Sintoma:**
```
❌ Não foi possível conectar ao Gmail.
Erro: Serviço temporariamente indisponível.
```

**Solução:**
1. Verifique sua conexão com a internet
2. Verifique se o Gmail está funcionando (acesse gmail.com)
3. Tente novamente em alguns minutos

---

### Dicas para Revisão de Rascunhos

#### Antes de Enviar, Sempre Verifique:

1. **Leia em voz alta:** Ajuda a identificar frases estranhas ou erros
2. **Verifique nomes:** Certifique-se de que o nome do destinatário está correto
3. **Confira datas e horários:** Se mencionou datas, confirme que estão certas
4. **Revise o tom:** O tom está adequado ao relacionamento?
5. **Adicione contexto pessoal:** O assistente não conhece detalhes que só você sabe

#### Personalizações Comuns no Rascunho

| Situação | O que adicionar |
|----------|-----------------|
| Reunião | Link da videoconferência, sala física |
| Proposta | Anexo com documento |
| Follow-up | Referência a conversas anteriores |
| Agradecimento | Detalhes específicos do que está agradecendo |

---

### Exemplo Completo: Do Email à Resposta Enviada

Veja um fluxo completo desde a solicitação até o envio:

```
═══════════════════════════════════════════════════════════════
                    FLUXO COMPLETO DE EXEMPLO
═══════════════════════════════════════════════════════════════

📥 ETAPA 1: SOLICITAR PROPOSTAS
───────────────────────────────────────────────────────────────
Você: Sugira respostas para o email da Maria sobre a reunião

Assistente: [Apresenta 3 opções de resposta]

───────────────────────────────────────────────────────────────

🔍 ETAPA 2: SELECIONAR OPÇÃO
───────────────────────────────────────────────────────────────
Você: Use a opção 1

Assistente: ✅ Opção 1 selecionada! [Mostra a resposta]

───────────────────────────────────────────────────────────────

✏️ ETAPA 3: REFINAR (OPCIONAL)
───────────────────────────────────────────────────────────────
Você: Adicione que prefiro videoconferência

Assistente: ✅ Resposta atualizada! [Mostra versão refinada]

───────────────────────────────────────────────────────────────

✅ ETAPA 4: APROVAR
───────────────────────────────────────────────────────────────
Você: Perfeito, aprovo essa resposta

Assistente: ✅ Resposta aprovada! Deseja criar o rascunho?

───────────────────────────────────────────────────────────────

📝 ETAPA 5: CRIAR RASCUNHO
───────────────────────────────────────────────────────────────
Você: Sim, crie o rascunho

Assistente: ✅ Rascunho criado com sucesso!
            📧 Para: maria.santos@clientexyz.com
            📋 Assunto: RE: Reunião para Discussão de Proposta
            
            Disponível na pasta Rascunhos do Gmail.

───────────────────────────────────────────────────────────────

📤 ETAPA 6: REVISAR E ENVIAR (NO GMAIL)
───────────────────────────────────────────────────────────────
1. Acesse Gmail > Rascunhos
2. Abra o rascunho criado
3. Revise o conteúdo
4. Adicione link do Google Meet (se necessário)
5. Clique em "Enviar"

✅ Email enviado com sucesso!
═══════════════════════════════════════════════════════════════
```

---

### Comandos de Aprovação

| Comando | Ação | Resultado |
|---------|------|-----------|
| "Use a opção X" | Seleciona opção | Prepara para refinamento ou aprovação |
| "Aprovo essa resposta" | Confirma escolha | Pergunta se deve criar rascunho |
| "Crie o rascunho" | Cria no Gmail | Rascunho disponível para envio |
| "Envie a resposta" | Solicita envio | Pede confirmação antes de enviar |

### Exemplo de Fluxo Completo

```
Você: Sugira respostas para o email da Maria

Assistente: [Apresenta 3 opções]

Você: Use a opção 1, mas adicione que posso fazer por vídeo

Assistente: [Apresenta versão refinada]

Você: Perfeito, crie o rascunho

Assistente: ✅ Rascunho criado com sucesso!
            📧 Para: maria.santos@clientexyz.com
            📋 Assunto: RE: Reunião para Discussão de Proposta
            
            O rascunho está disponível na sua pasta de rascunhos 
            do Gmail para revisão final e envio.

Você: [Acessa Gmail, revisa e envia]
```

---

## Verificação: Propostas de Resposta Configuradas?

Use este checklist para confirmar que tudo está funcionando:

### ✅ Checklist de Validação

- [ ] Entendi a estrutura das propostas (3 opções com tons diferentes)
- [ ] Compreendi como o assistente adapta o tom ao contexto
- [ ] Adicionei as instruções de geração de respostas no System Prompt
- [ ] Salvei as configurações do agente
- [ ] Testei geração de propostas para email específico
- [ ] Verifiquei que os 3 tons são gerados (formal, casual, neutro)
- [ ] Testei refinamento de resposta
- [ ] Testei criação de rascunho
- [ ] Entendi o fluxo de aprovação antes do envio

---

## Comandos Úteis para Propostas de Resposta

### Tabela de Comandos

| Comando | O que faz | Exemplo |
|---------|-----------|---------|
| Sugerir respostas | Gera até 3 opções | "Sugira respostas para o email do João" |
| Tom específico | Gera em tom definido | "Sugira resposta formal para o cliente" |
| Analisar contexto | Analisa antes de sugerir | "Analise o tom e sugira como responder" |
| Refinar | Ajusta resposta | "Deixe a opção 2 mais curta" |
| Aprovar | Confirma escolha | "Aprovo a opção 1" |
| Criar rascunho | Salva no Gmail | "Crie o rascunho dessa resposta" |

### Exemplos de Uso em Linguagem Natural

```
"Sugira respostas para meu email mais recente"
"Como devo responder o email do cliente ABC?"
"Gere uma resposta formal para a reclamação"
"Preciso responder esse email de forma casual"
"Analise o tom do email e sugira a melhor resposta"
"Refine a opção 1 para ser mais direta"
"Aprovo essa resposta, crie o rascunho"
```

---

## Dicas para Melhores Propostas

### 1. Forneça Contexto Adicional

Se você tem informações que o assistente não pode ver no email:

```
"Sugira respostas para o email da Maria. 
Contexto: ela é uma cliente importante e estamos 
negociando renovação de contrato."
```

### 2. Especifique Restrições

Se há algo que você não pode ou não quer dizer:

```
"Sugira respostas, mas não confirme a data ainda - 
preciso verificar minha agenda primeiro."
```

### 3. Indique o Resultado Desejado

Se você sabe o que quer alcançar:

```
"Sugira respostas que deixem claro que não podemos 
atender o prazo, mas ofereçam alternativa."
```

### 4. Peça Variações Específicas

Se nenhuma opção atende completamente:

```
"Gere uma versão que combine a abertura da opção 1 
com o fechamento da opção 3."
```

---

## Troubleshooting: Problemas Comuns

### 📝 Problemas com Propostas

#### "Respostas não adaptam ao tom do email original"

**Sintomas:**
- Resposta formal para email casual
- Resposta casual para email formal

**Soluções:**

1. **Reforçar instrução de análise de contexto:**
   ```
   IMPORTANTE: Antes de gerar respostas, SEMPRE analise o tom 
   do email original e adapte TODAS as opções ao contexto.
   ```

2. **Fornecer contexto manualmente:**
   - "O email é de um colega próximo, sugira respostas mais informais"
   - "É um cliente formal, mantenha tom profissional"

---

#### "Apenas 1 ou 2 opções geradas"

**Sintomas:**
- Menos de 3 opções apresentadas
- Opções muito similares entre si

**Soluções:**

1. **Reforçar instrução de quantidade:**
   ```
   SEMPRE gere EXATAMENTE 3 opções de resposta com tons 
   CLARAMENTE diferentes: formal, casual e neutro.
   ```

2. **Solicitar explicitamente:**
   - "Gere as 3 opções de resposta conforme configurado"

---

#### "Respostas muito longas ou muito curtas"

**Sintomas:**
- Respostas com parágrafos demais
- Respostas que não respondem completamente

**Soluções:**

1. **Especificar tamanho desejado:**
   - "Sugira respostas curtas e diretas"
   - "Sugira respostas mais elaboradas"

2. **Ajustar temperatura do Gemini:**
   - Temperatura mais baixa (0.5): respostas mais concisas
   - Temperatura mais alta (0.8): respostas mais elaboradas

---

### 🔧 Problemas Técnicos

#### "Erro ao criar rascunho"

**Sintomas:**
- Mensagem de erro ao tentar criar rascunho
- Rascunho não aparece no Gmail

**Soluções:**

1. **Verificar permissões do Gmail:**
   - Confirme que a integração tem permissão de escrita
   - Reconecte o Gmail se necessário

2. **Verificar formato do email:**
   - Confirme que há destinatário válido
   - Verifique se o assunto está preenchido

---

#### "Assistente não encontra o email mencionado"

**Sintomas:**
- "Não encontrei email do João"
- Email errado selecionado

**Soluções:**

1. **Ser mais específico:**
   - "O email com assunto 'Reunião de alinhamento'"
   - "O email recebido hoje às 14h"

2. **Usar identificadores:**
   - "O terceiro email não lido"
   - "O email mais recente da Maria"

---

### 📞 Ainda com Problemas?

Se nenhuma das soluções acima resolveu seu problema:

1. **Documente o erro:**
   - Copie o email original (sem dados sensíveis)
   - Copie as propostas geradas
   - Descreva o que esperava

2. **Durante o workshop:**
   - Levante a mão para o instrutor
   - Use o chat de suporte da sessão

---

## Próximos Passos

Agora que seu assistente gera propostas de resposta inteligentes, no **Módulo 6** vamos:

1. Configurar extração automática de tarefas dos emails
2. Categorizar ações por urgência e tipo
3. Integrar sugestões de próximos passos

---

## Resumo do Módulo

| Item | Status |
|------|--------|
| Estrutura das propostas compreendida | ✅ |
| Adaptação de tom ao contexto entendida | ✅ |
| Instruções de geração configuradas | ✅ |
| Geração de até 3 opções funcionando | ✅ |
| Tons diferentes (formal/casual/neutro) | ✅ |
| Refinamento de respostas funcionando | ✅ |
| Fluxo de aprovação entendido | ✅ |
| Criação de rascunho funcionando | ✅ |

**Parabéns!** Você completou o Módulo 5 e seu assistente agora pode sugerir respostas inteligentes para seus emails!

---

## Referências Rápidas

- **OpenClaw:** https://openclaw.io
- **Documentação Gemini:** https://ai.google.dev/docs
- **Gmail API:** https://developers.google.com/gmail/api

---

## Glossário do Módulo

| Termo | Definição |
|-------|-----------|
| **Proposta de resposta** | Sugestão de texto para responder um email |
| **Tom formal** | Linguagem profissional com tratamento respeitoso |
| **Tom casual** | Linguagem amigável e descontraída |
| **Tom neutro** | Linguagem equilibrada e direta |
| **Adaptação de tom** | Ajuste automático do estilo ao contexto do email |
| **Refinamento** | Processo de ajustar a resposta através de feedback |
| **Rascunho** | Email preparado mas não enviado, salvo no Gmail |

---

*Validates: Requirements 8.1, 8.3, 8.5*
