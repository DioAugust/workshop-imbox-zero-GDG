# Prompts para Proposta de Respostas

## Visão Geral

Este documento contém templates de prompts otimizados para gerar propostas de resposta para emails. Os prompts estão estruturados para produzir até 3 opções de resposta com tons diferentes (formal, casual, neutro), adaptadas ao contexto do email original.

**Objetivo:** Fornecer prompts prontos para uso que geram opções de resposta contextualizadas, economizando tempo na redação de emails.

**Quando usar:** Após completar a configuração do Módulo 5 (Proposta de Respostas com IA).

---

## Índice de Prompts

| Categoria | Prompt | Descrição |
|-----------|--------|-----------|
| **Principal** | Geração de 3 Opções | Prompt completo para gerar até 3 respostas com tons diferentes |
| **Tom Específico** | Resposta Formal | Template para resposta em tom profissional |
| **Tom Específico** | Resposta Casual | Template para resposta em tom amigável |
| **Tom Específico** | Resposta Neutra | Template para resposta em tom equilibrado |
| **Refinamento** | Ajuste de Resposta | Prompts para refinar respostas geradas |
| **Especializado** | Resposta a Reclamação | Template para situações delicadas |
| **Especializado** | Resposta a Solicitação | Template para pedidos e demandas |

---

## Prompt Principal: Geração de Até 3 Opções de Resposta

### Prompt Otimizado

Este é o prompt principal para gerar propostas de resposta com variações de tom, conforme especificado nos requisitos do workshop.

```markdown
Analise o seguinte email e gere até 3 opções de resposta com tons diferentes.

### Processo de Análise:

1. **Analise o email original:**
   - Tom do remetente (formal, informal, neutro)
   - Intenção da mensagem (solicitação, informação, pergunta, reclamação)
   - Urgência implícita ou explícita
   - Relacionamento aparente (cliente, colega, superior, desconhecido)

2. **Gere 3 opções de resposta:**
   - 💼 Opção 1: Tom Formal
   - 😊 Opção 2: Tom Casual
   - ⚖️ Opção 3: Tom Neutro

3. **Adapte ao contexto:**
   - Se o email original for muito formal, a opção "casual" deve ser "menos formal" (não informal demais)
   - Se o email original for muito casual, a opção "formal" deve ser "mais profissional" (não rígida demais)
   - Mantenha coerência com o assunto tratado

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Formato de Resposta:

📧 **Email Original:**
De: [remetente]
Assunto: [assunto]

📝 **Contexto Identificado:**
- Tom do remetente: [formal/casual/neutro]
- Tipo de mensagem: [solicitação/informação/pergunta/reclamação/outro]
- Urgência: [alta/média/baixa]
- Relacionamento: [cliente/colega/superior/desconhecido]

---

## 💼 Opção 1: Resposta Formal

[Texto da resposta formal com tratamento respeitoso, linguagem profissional e estrutura completa]

---

## 😊 Opção 2: Resposta Casual

[Texto da resposta casual com saudação amigável, linguagem natural e tom mais pessoal]

---

## ⚖️ Opção 3: Resposta Neutra

[Texto da resposta neutra com saudação simples, linguagem direta e foco na informação principal]

---

💡 **Recomendação:** [Qual opção é mais adequada ao contexto e por quê]
```

### Diretrizes para Cada Tom

O prompt inclui as seguintes diretrizes internas para garantir qualidade:

```markdown
### Diretrizes para Tom Formal (💼):

1. **Saudação:**
   - Use "Prezado(a)", "Caro(a)", "Senhor(a)"
   - Inclua nome completo quando disponível

2. **Corpo:**
   - Linguagem profissional e estruturada
   - Evite contrações e gírias
   - Use voz ativa e frases completas
   - Mantenha parágrafos organizados

3. **Despedida:**
   - Use "Atenciosamente", "Cordialmente", "Respeitosamente"
   - Inclua nome completo e cargo se relevante

### Diretrizes para Tom Casual (😊):

1. **Saudação:**
   - Use "Oi", "Olá", "E aí" (conforme contexto)
   - Pode usar apenas primeiro nome

2. **Corpo:**
   - Linguagem natural e descontraída
   - Pode usar contrações
   - Tom mais pessoal e próximo
   - Frases mais curtas e diretas

3. **Despedida:**
   - Use "Abraços", "Valeu", "Até mais"
   - Apenas primeiro nome

### Diretrizes para Tom Neutro (⚖️):

1. **Saudação:**
   - Use "Olá" ou "Bom dia/tarde"
   - Nome conforme preferência

2. **Corpo:**
   - Linguagem direta e objetiva
   - Equilibrado entre formal e casual
   - Foco na informação principal
   - Sem excessos de formalidade ou informalidade

3. **Despedida:**
   - Use "Abraço", "Obrigado(a)", "Até breve"
   - Nome conforme contexto
```

---

## Exemplos de Propostas de Resposta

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

**Propostas geradas:**

```
📧 **Email Original:**
De: Maria Santos <maria.santos@clientexyz.com>
Assunto: Reunião para Discussão de Proposta

📝 **Contexto Identificado:**
- Tom do remetente: Formal (tratamento "Prezado", assinatura com cargo)
- Tipo de mensagem: Solicitação de agendamento
- Urgência: Média (proposta pendente, data específica sugerida)
- Relacionamento: Cliente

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

**Propostas geradas:**

```
📧 **Email Original:**
De: Pedro Lima <pedro.lima@empresa.com>
Assunto: Ajuda com relatório

📝 **Contexto Identificado:**
- Tom do remetente: Casual (gírias, linguagem coloquial)
- Tipo de mensagem: Pedido de ajuda
- Urgência: Média (prazo implícito: amanhã)
- Relacionamento: Colega próximo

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

**Propostas geradas:**

```
📧 **Email Original:**
De: Roberto Silva <roberto.silva@clienteabc.com>
Assunto: Problema com entrega - URGENTE

📝 **Contexto Identificado:**
- Tom do remetente: Formal/Assertivo (insatisfação clara, cargo alto)
- Tipo de mensagem: Reclamação com cobrança
- Urgência: Alta (palavra "URGENTE", prazo "HOJE")
- Relacionamento: Cliente insatisfeito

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

**Propostas geradas:**

```
📧 **Email Original:**
De: Ana Costa <ana.costa@desconhecido.com>
Assunto: Oportunidade de parceria

📝 **Contexto Identificado:**
- Tom do remetente: Neutro (saudação simples, mensagem direta)
- Tipo de mensagem: Proposta de contato inicial
- Urgência: Baixa (sem prazo definido)
- Relacionamento: Desconhecido (primeiro contato)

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

## Templates para Tom Específico

### Template: Resposta Formal

Use este template quando precisar de uma resposta exclusivamente formal:

```markdown
Gere uma resposta FORMAL para o email abaixo.

### Diretrizes para Resposta Formal:
- Use tratamento respeitoso (Prezado/a, Senhor/a)
- Linguagem profissional e estruturada
- Evite contrações e gírias
- Inclua saudação e despedida completas
- Mantenha tom cortês e respeitoso
- Use parágrafos bem organizados

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Formato de Resposta:

📧 **Para:** [remetente]
📋 **Assunto:** RE: [assunto original]

---

## 💼 Resposta Formal

[Saudação formal]

[Corpo da resposta com linguagem profissional]

[Despedida formal]
[Assinatura completa]

---

💡 **Observação:** [Nota sobre adequação ao contexto]
```

**Exemplo de uso:**
```
Gere uma resposta formal para o email do diretor financeiro 
sobre aprovação de orçamento.
```

---

### Template: Resposta Casual

Use este template quando precisar de uma resposta exclusivamente casual:

```markdown
Gere uma resposta CASUAL para o email abaixo.

### Diretrizes para Resposta Casual:
- Use saudação amigável (Oi, Olá, E aí)
- Linguagem natural e descontraída
- Pode usar contrações
- Tom mais pessoal e próximo
- Frases mais curtas e diretas
- Despedida informal (Abraços, Valeu)

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Formato de Resposta:

📧 **Para:** [remetente]
📋 **Assunto:** RE: [assunto original]

---

## 😊 Resposta Casual

[Saudação amigável]

[Corpo da resposta com linguagem descontraída]

[Despedida informal]
[Primeiro nome]

---

💡 **Observação:** [Nota sobre adequação ao contexto]
```

**Exemplo de uso:**
```
Gere uma resposta casual para o email do Pedro sobre 
o happy hour de sexta.
```

---

### Template: Resposta Neutra

Use este template quando precisar de uma resposta equilibrada:

```markdown
Gere uma resposta NEUTRA para o email abaixo.

### Diretrizes para Resposta Neutra:
- Use saudação simples (Olá, Bom dia/tarde)
- Linguagem direta e objetiva
- Equilibrado entre formal e casual
- Foco na informação principal
- Sem excessos de formalidade ou informalidade
- Despedida simples (Abraço, Obrigado)

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Formato de Resposta:

📧 **Para:** [remetente]
📋 **Assunto:** RE: [assunto original]

---

## ⚖️ Resposta Neutra

[Saudação simples]

[Corpo da resposta direto e objetivo]

[Despedida equilibrada]
[Nome]

---

💡 **Observação:** [Nota sobre adequação ao contexto]
```

**Exemplo de uso:**
```
Gere uma resposta neutra para o email de primeiro contato 
sobre oportunidade de parceria.
```

---

## Templates Especializados

### Template: Resposta a Reclamação

Use este template para situações delicadas que requerem cuidado:

```markdown
Gere uma resposta para o email de RECLAMAÇÃO abaixo.

### Diretrizes para Resposta a Reclamação:
1. **Reconheça o problema** - Não minimize ou ignore
2. **Peça desculpas** - Sinceras e específicas
3. **Assuma responsabilidade** - Evite justificativas excessivas
4. **Apresente solução** - Plano de ação concreto
5. **Defina prazo** - Quando o cliente terá retorno
6. **Mantenha tom profissional** - Mesmo se o cliente for agressivo

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Formato de Resposta:

📧 **Para:** [remetente]
📋 **Assunto:** RE: [assunto original]

📝 **Análise da Reclamação:**
- Problema identificado: [descrição]
- Gravidade: [alta/média/baixa]
- Impacto no cliente: [descrição]

---

## 💼 Resposta Recomendada

[Saudação]

[Reconhecimento do problema e pedido de desculpas]

[Explicação breve (sem justificativas excessivas)]

[Plano de ação com prazos específicos]

[Compromisso de acompanhamento]

[Despedida profissional]
[Assinatura]

---

⚠️ **Pontos de Atenção:**
- [Alertas sobre a situação]
- [Ações de follow-up necessárias]
```

---

### Template: Resposta a Solicitação

Use este template para responder pedidos e demandas:

```markdown
Gere uma resposta para a SOLICITAÇÃO abaixo.

### Diretrizes para Resposta a Solicitação:
1. **Confirme recebimento** - Mostre que entendeu o pedido
2. **Indique viabilidade** - Pode atender? Parcialmente? Não pode?
3. **Defina prazo** - Quando será entregue/respondido
4. **Solicite informações** - Se precisar de mais dados
5. **Ofereça alternativas** - Se não puder atender como solicitado

Email:
---
De: {{from}}
Assunto: {{subject}}
Data: {{date}}

{{body}}
---

### Formato de Resposta:

📧 **Para:** [remetente]
📋 **Assunto:** RE: [assunto original]

📝 **Análise da Solicitação:**
- Pedido: [descrição]
- Prazo solicitado: [data/hora]
- Viabilidade: [sim/parcial/não]

---

## Opções de Resposta:

### ✅ Se PODE atender:
[Resposta confirmando e definindo prazo]

### ⚠️ Se pode atender PARCIALMENTE:
[Resposta explicando limitações e oferecendo alternativa]

### ❌ Se NÃO pode atender:
[Resposta educada explicando motivo e sugerindo alternativa]

---

💡 **Recomendação:** [Qual abordagem usar baseado no contexto]
```

---

## Prompts de Refinamento

Esta seção contém prompts otimizados para refinar respostas iterativamente até a aprovação final. O refinamento iterativo é essencial para chegar à resposta perfeita.

**Validates: Requirements 8.6**

---

### Prompt Base: Refinamento Iterativo

Este é o prompt principal que o assistente usa internamente para processar solicitações de refinamento:

```markdown
Refine a resposta abaixo de acordo com o feedback do usuário.

### Resposta Atual:
---
{{resposta_atual}}
---

### Feedback do Usuário:
{{feedback}}

### Diretrizes de Refinamento:

1. **Preserve a essência:** Mantenha a mensagem principal intacta
2. **Aplique o ajuste solicitado:** Foque no que foi pedido
3. **Mantenha coerência:** O resultado deve fluir naturalmente
4. **Não adicione informações não solicitadas:** Seja fiel ao pedido
5. **Confirme o ajuste:** Indique o que foi alterado

### Formato de Resposta:

✅ **Resposta refinada:**

[Nova versão da resposta com ajustes aplicados]

---

📝 **Ajustes realizados:**
- [Lista dos ajustes aplicados]

💡 **Deseja mais ajustes ou posso criar o rascunho?**
```

---

### Ajustar Tom da Resposta

```markdown
Ajuste o tom da resposta abaixo conforme solicitado.

Resposta original:
---
{{resposta_original}}
---

Ajuste solicitado: {{ajuste}}

### Tipos de Ajuste de Tom:

| Ajuste | Transformação |
|--------|---------------|
| "mais formal" | Tratamento respeitoso, linguagem profissional, estrutura completa |
| "mais casual" | Saudação amigável, linguagem natural, tom descontraído |
| "mais profissional" | Vocabulário corporativo, estrutura clara, sem informalidades |
| "mais amigável" | Tom acolhedor, linguagem próxima, demonstra interesse |
| "mais assertivo" | Direto, firme, sem rodeios, posicionamento claro |
| "mais empático" | Reconhece sentimentos, demonstra compreensão, acolhedor |
| "mais neutro" | Equilibrado, sem extremos, objetivo |
| "mais diplomático" | Cuidadoso, considera sensibilidades, evita conflitos |

### Diretrizes:
- Mantenha o conteúdo informativo intacto
- Ajuste apenas elementos de tom (saudação, despedida, escolha de palavras)
- Preserve a estrutura geral da resposta
- Garanta que o ajuste seja perceptível mas não exagerado

Forneça a resposta ajustada.
```

**Exemplos de uso:**
```
"Deixe a resposta mais formal"
"Torne mais empático - o cliente está frustrado"
"Deixe mais assertivo sobre o prazo"
"Mais diplomático - é uma situação delicada"
```

---

### Ajustar Tamanho da Resposta

```markdown
Ajuste o tamanho da resposta abaixo conforme solicitado.

Resposta original:
---
{{resposta_original}}
---

Ajuste solicitado: {{ajuste}}

### Tipos de Ajuste de Tamanho:

| Ajuste | Transformação |
|--------|---------------|
| "mais curto" | Remove redundâncias, mantém essencial |
| "resuma em X frases" | Condensa para número específico de frases |
| "mais direto" | Elimina rodeios, vai ao ponto |
| "mais detalhado" | Expande explicações, adiciona contexto |
| "expanda" | Desenvolve pontos, adiciona informações |
| "máximo X parágrafos" | Limita a número específico de parágrafos |

### Diretrizes para Redução:
- Priorize informações essenciais
- Mantenha cortesia mínima (saudação e despedida)
- Preserve ações solicitadas ou compromissos
- Elimine repetições e redundâncias

### Diretrizes para Expansão:
- Adicione contexto relevante
- Desenvolva pontos importantes
- Inclua mais detalhes sobre próximos passos
- Mantenha coerência e fluidez

Forneça a resposta ajustada.
```

**Exemplos de uso:**
```
"Deixe mais curto - máximo 3 frases"
"Resuma em um parágrafo"
"Expanda a explicação sobre o prazo"
"Deixe mais direto, sem rodeios"
```

---

### Ajustar Conteúdo da Resposta

```markdown
Modifique o conteúdo da resposta abaixo conforme solicitado.

Resposta original:
---
{{resposta_original}}
---

Modificação solicitada: {{modificacao}}

### Tipos de Modificação de Conteúdo:

| Ação | Descrição | Exemplo |
|------|-----------|---------|
| Adicionar | Incluir nova informação | "Adicione que estarei de férias" |
| Remover | Excluir trecho específico | "Remova a parte sobre o desconto" |
| Substituir | Trocar informação | "Substitua quinta por sexta" |
| Mencionar | Fazer referência | "Mencione a reunião anterior" |
| Incluir alternativa | Oferecer opção | "Inclua opção de videoconferência" |
| Destacar | Enfatizar ponto | "Destaque a urgência do prazo" |

### Diretrizes:
- Integre a modificação de forma natural no texto
- Mantenha o tom e estilo originais
- Posicione a informação no local mais apropriado
- Garanta que a resposta continue coerente após a modificação

Forneça a resposta modificada.
```

**Exemplos de uso:**
```
"Adicione que também tenho disponibilidade na sexta"
"Remova a promessa de desconto - não posso oferecer"
"Substitua 'amanhã' por 'até sexta-feira'"
"Mencione que já conversamos sobre isso por telefone"
"Inclua uma alternativa de parcelamento"
```

---

### Adicionar Informação Contextual

```markdown
Adicione a seguinte informação à resposta, integrando-a naturalmente:

Resposta original:
---
{{resposta_original}}
---

Informação a adicionar: {{informacao}}

### Diretrizes de Integração:

1. **Posicionamento:** Coloque a informação onde faz mais sentido contextualmente
2. **Transição:** Use conectores apropriados para integrar naturalmente
3. **Tom:** Mantenha consistência com o tom da resposta original
4. **Relevância:** Destaque a informação se for importante para a decisão do destinatário

### Posições Comuns:
- **Início:** Para contexto importante que afeta toda a resposta
- **Meio:** Para detalhes que complementam o conteúdo principal
- **Final:** Para informações adicionais ou alternativas

Forneça a resposta atualizada com a informação integrada.
```

**Exemplos de uso:**
```
"Adicione que estarei de férias de 15 a 22 de dezembro"
"Inclua que o prazo pode ser negociado dependendo do escopo"
"Mencione que enviarei o documento em anexo separadamente"
"Adicione que a Maria também participará da reunião"
```

---

### Combinar Opções de Resposta

```markdown
Combine elementos das opções de resposta abaixo conforme solicitado.

### Opção 1 (Formal):
---
{{opcao_1}}
---

### Opção 2 (Casual):
---
{{opcao_2}}
---

### Opção 3 (Neutra):
---
{{opcao_3}}
---

### Combinação Solicitada:
{{combinacao}}

### Tipos de Combinação:

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| Estrutural | Combina partes específicas | "Abertura da 1, corpo da 3, fechamento da 2" |
| Estilística | Combina tom e conteúdo | "Tom da 2 com informações da 1" |
| Seletiva | Escolhe melhores elementos | "O melhor de cada opção" |

### Diretrizes:
- Garanta transições suaves entre elementos combinados
- Mantenha coerência de tom ao longo da resposta
- Preserve a estrutura lógica (saudação → corpo → despedida)
- Elimine redundâncias que possam surgir da combinação

Gere uma nova resposta combinando os elementos especificados.
```

**Exemplos de uso:**
```
"Use a abertura da opção 1 com o fechamento da opção 2"
"Combine o tom da opção 2 com o conteúdo da opção 1"
"Misture a formalidade da opção 1 com a brevidade da opção 3"
"Pegue o melhor de cada: saudação da 1, explicação da 3, despedida da 2"
```

---

### Refinamento com Múltiplos Ajustes

```markdown
Aplique múltiplos ajustes à resposta abaixo:

Resposta original:
---
{{resposta_original}}
---

### Ajustes Solicitados:
{{lista_ajustes}}

### Ordem de Aplicação:
1. Ajustes de conteúdo (adicionar/remover informações)
2. Ajustes de tamanho (expandir/reduzir)
3. Ajustes de tom (formalidade/empatia)
4. Ajustes de estilo (formatação/estrutura)

### Diretrizes:
- Aplique todos os ajustes solicitados
- Se houver conflito entre ajustes, priorize o primeiro mencionado
- Mantenha a resposta coerente após todas as modificações
- Liste os ajustes aplicados na confirmação

Forneça a resposta com todos os ajustes aplicados.
```

**Exemplo de uso:**
```
"Use a opção 1, mas:
- Deixe mais curta (máximo 3 parágrafos)
- Adicione que posso fazer por vídeo
- Remova a parte sobre custos
- Deixe um pouco mais casual"
```

---

### Prompt de Refinamento para Situações Específicas

#### Refinamento para Recusa Diplomática

```markdown
Refine a resposta para recusar de forma diplomática:

Resposta original:
---
{{resposta_original}}
---

### Objetivo:
Recusar o pedido mantendo o relacionamento positivo.

### Elementos a Incluir:
1. Agradecimento pelo contato/pedido
2. Reconhecimento da importância do pedido
3. Recusa clara mas gentil
4. Alternativa ou abertura para futuro (se aplicável)
5. Manutenção de tom positivo

### Diretrizes:
- Evite "não" direto no início
- Use linguagem positiva ("infelizmente" em vez de "não posso")
- Ofereça alternativa quando possível
- Deixe porta aberta para futuras oportunidades

Forneça a resposta refinada para recusa diplomática.
```

#### Refinamento para Resposta a Reclamação

```markdown
Refine a resposta para abordar reclamação de forma empática:

Resposta original:
---
{{resposta_original}}
---

### Objetivo:
Responder à reclamação demonstrando empatia e oferecendo solução.

### Elementos Essenciais:
1. Reconhecimento do problema
2. Pedido de desculpas sincero
3. Validação dos sentimentos do cliente
4. Plano de ação concreto
5. Compromisso de acompanhamento

### Diretrizes:
- Comece reconhecendo o problema, não justificando
- Evite linguagem defensiva
- Seja específico sobre próximos passos
- Inclua prazo para resolução quando possível

Forneça a resposta refinada para situação de reclamação.
```

---

### Tabela de Comandos de Refinamento

| Categoria | Comando | Ação |
|-----------|---------|------|
| **Tom** | "mais formal" | Aumenta formalidade |
| **Tom** | "mais casual" | Reduz formalidade |
| **Tom** | "mais empático" | Adiciona compreensão |
| **Tom** | "mais assertivo" | Tom mais firme |
| **Tom** | "mais diplomático" | Mais cuidadoso |
| **Tamanho** | "mais curto" | Reduz tamanho |
| **Tamanho** | "mais detalhado" | Expande conteúdo |
| **Tamanho** | "mais direto" | Remove rodeios |
| **Conteúdo** | "adicione que..." | Inclui informação |
| **Conteúdo** | "remova a parte..." | Exclui trecho |
| **Conteúdo** | "substitua X por Y" | Troca conteúdo |
| **Combinação** | "combine opção X com Y" | Mescla opções |
| **Combinação** | "abertura da X, corpo da Y" | Mescla partes |

---

## Comandos para Solicitar Respostas

### Tabela de Comandos

| Comando | Ação | Exemplo |
|---------|------|---------|
| Sugerir respostas | Gera até 3 opções | "Sugira respostas para o email do João" |
| Resposta formal | Gera apenas formal | "Gere resposta formal para o cliente" |
| Resposta casual | Gera apenas casual | "Responda de forma casual ao Pedro" |
| Resposta neutra | Gera apenas neutra | "Sugira resposta neutra" |
| Refinar | Ajusta resposta | "Deixe a opção 2 mais curta" |
| Combinar | Mescla opções | "Combine a opção 1 com a 3" |

### Exemplos de Uso em Linguagem Natural

```
"Sugira respostas para meu email mais recente"
"Como devo responder o email do cliente ABC?"
"Gere uma resposta formal para a reclamação"
"Preciso responder esse email de forma casual"
"Analise o tom do email e sugira a melhor resposta"
"Refine a opção 1 para ser mais direta"
"Adicione que posso fazer uma call amanhã"
```

---

## Fluxo de Aprovação e Rascunho

Esta seção documenta o processo completo de aprovação de respostas e criação de rascunhos no Gmail.

### Visão Geral do Fluxo

```
Solicitar Propostas → Selecionar Opção → Refinar (opcional) → Aprovar → Criar Rascunho → Revisar no Gmail → Enviar
```

### Comandos de Seleção

Use estes comandos para selecionar uma das opções apresentadas:

| Comando | Descrição |
|---------|-----------|
| `"Use a opção 1"` | Seleciona a primeira opção (geralmente formal) |
| `"Use a opção 2"` | Seleciona a segunda opção (geralmente casual) |
| `"Use a opção 3"` | Seleciona a terceira opção (geralmente neutra) |
| `"Quero a resposta formal"` | Seleciona pelo tom |
| `"Prefiro a mais curta"` | Seleciona pela característica |

### Comandos de Refinamento

Após selecionar, você pode refinar a resposta:

| Comando | O que faz |
|---------|-----------|
| `"Deixe mais curto"` | Reduz o tamanho da resposta |
| `"Deixe mais formal"` | Aumenta a formalidade |
| `"Deixe mais casual"` | Reduz a formalidade |
| `"Adicione que [informação]"` | Inclui informação específica |
| `"Remova a parte sobre [trecho]"` | Remove trecho específico |
| `"Combine com a opção X"` | Mescla elementos de outra opção |

### Comandos de Aprovação

| Comando | Ação | Resultado |
|---------|------|-----------|
| `"Aprovo essa resposta"` | Confirma escolha | Pergunta se deve criar rascunho |
| `"Está perfeito"` | Confirma escolha | Pergunta se deve criar rascunho |
| `"Pode usar essa"` | Confirma escolha | Pergunta se deve criar rascunho |
| `"Aprovo, crie o rascunho"` | Confirma e cria | Rascunho criado diretamente |

### Comandos para Criar Rascunho

| Comando | Descrição |
|---------|-----------|
| `"Crie o rascunho"` | Cria rascunho no Gmail |
| `"Salve como rascunho"` | Cria rascunho no Gmail |
| `"Sim, crie o rascunho"` | Confirma criação após aprovação |
| `"Prepare o rascunho para envio"` | Cria rascunho no Gmail |

### Exemplo de Fluxo Completo

```
═══════════════════════════════════════════════════════════════
                    FLUXO COMPLETO
═══════════════════════════════════════════════════════════════

📥 ETAPA 1: SOLICITAR
───────────────────────────────────────────────────────────────
Você: Sugira respostas para o email da Maria

Assistente: [Apresenta 3 opções com tons diferentes]

───────────────────────────────────────────────────────────────

🔍 ETAPA 2: SELECIONAR
───────────────────────────────────────────────────────────────
Você: Use a opção 1

Assistente: ✅ Opção 1 selecionada!
            [Mostra a resposta selecionada]
            
            Deseja refinar ou aprovar?

───────────────────────────────────────────────────────────────

✏️ ETAPA 3: REFINAR (OPCIONAL)
───────────────────────────────────────────────────────────────
Você: Adicione que posso fazer por vídeo

Assistente: ✅ Resposta atualizada!
            [Mostra versão refinada]

───────────────────────────────────────────────────────────────

✅ ETAPA 4: APROVAR
───────────────────────────────────────────────────────────────
Você: Perfeito, aprovo

Assistente: ✅ Resposta aprovada!
            Deseja que eu crie o rascunho no Gmail?

───────────────────────────────────────────────────────────────

📝 ETAPA 5: CRIAR RASCUNHO
───────────────────────────────────────────────────────────────
Você: Sim, crie o rascunho

Assistente: ⏳ Criando rascunho no Gmail...

            ✅ Rascunho criado com sucesso!
            
            📧 Para: maria.santos@clientexyz.com
            📋 Assunto: RE: Reunião para Discussão de Proposta
            
            O rascunho está disponível na pasta "Rascunhos" 
            do seu Gmail para revisão final e envio.

───────────────────────────────────────────────────────────────

📤 ETAPA 6: REVISAR E ENVIAR (NO GMAIL)
───────────────────────────────────────────────────────────────
1. Acesse Gmail > Rascunhos
2. Abra o rascunho criado
3. Revise o conteúdo
4. Faça ajustes finais se necessário
5. Clique em "Enviar"

═══════════════════════════════════════════════════════════════
```

### Tratamento de Erros na Criação de Rascunho

#### Erro de Autenticação

```
❌ Não foi possível criar o rascunho.
Erro: Autorização expirada.

Solução: Reconecte sua conta Gmail no OpenClaw.
```

#### Erro de Destinatário

```
❌ Não foi possível criar o rascunho.
Erro: Email do destinatário inválido.

Solução: Forneça o email correto:
"O email correto é nome@dominio.com"
```

#### Erro de Conexão

```
❌ Não foi possível conectar ao Gmail.

Solução: 
1. Verifique sua conexão com a internet
2. Aguarde alguns minutos e tente novamente
```

### Dicas para Revisão de Rascunhos

Antes de enviar o rascunho criado, sempre verifique:

| Item | O que verificar |
|------|-----------------|
| **Destinatário** | Email correto? Precisa de CC/CCO? |
| **Assunto** | Está adequado ao contexto? |
| **Corpo** | Texto correto? Formatação OK? |
| **Anexos** | Precisa adicionar arquivos? |
| **Assinatura** | Sua assinatura foi incluída? |

### Atalho: Aprovação Direta com Rascunho

Para agilizar o processo, você pode aprovar e criar o rascunho em um único comando:

```
Você: Aprovo a opção 1, crie o rascunho

Assistente: ✅ Opção 1 aprovada e rascunho criado!
            📧 Para: destinatario@email.com
            📋 Assunto: RE: [assunto original]
            
            Disponível na pasta Rascunhos do Gmail.
```

---

## Tratamento de Erros

### Email Sem Contexto Suficiente

**Mensagem:**
```
⚠️ O email não fornece contexto suficiente para gerar respostas adequadas.

Informações faltantes:
- [lista de informações necessárias]

Sugestões:
- Forneça mais contexto sobre o relacionamento com o remetente
- Indique o tom desejado para a resposta
- Especifique o objetivo da sua resposta
```

### Tom Inadequado ao Contexto

**Mensagem:**
```
⚠️ O tom solicitado pode não ser adequado ao contexto.

Contexto identificado: [descrição]
Tom solicitado: [tom]

Recomendação: [sugestão de tom mais apropriado]

Deseja prosseguir com o tom solicitado ou usar a recomendação?
```

### Resposta Muito Longa

**Mensagem:**
```
⚠️ A resposta gerada ficou extensa para o contexto.

Tamanho atual: [X] palavras
Tamanho recomendado: [Y] palavras

Opções:
1. Manter resposta completa
2. Gerar versão resumida
3. Dividir em múltiplos emails

Qual opção prefere?
```

---

## Boas Práticas

### Para melhores resultados:

1. **Forneça contexto adicional:** "Sugira respostas para o email da Maria. Contexto: ela é uma cliente importante."

2. **Especifique restrições:** "Sugira respostas, mas não confirme a data ainda."

3. **Indique o resultado desejado:** "Sugira respostas que deixem claro que não podemos atender o prazo."

4. **Peça variações específicas:** "Gere uma versão que combine a abertura da opção 1 com o fechamento da opção 3."

### Limites e considerações:

| Aspecto | Limite | Observação |
|---------|--------|------------|
| Opções por solicitação | 3 | Máximo de 3 tons diferentes |
| Tamanho da resposta | Variável | Adapta-se ao contexto do email |
| Idioma | Português | Respostas sempre em português |
| Personalização | Alta | Adapta-se ao tom do email original |

---

## Próximos Passos

Após dominar os prompts de proposta de resposta:

1. ✅ Pratique gerando respostas para diferentes tipos de emails
2. 📚 Prossiga para o **Módulo 6: Sugestão de Próximos Passos**
3. 🔧 Personalize os templates conforme sua necessidade

---

*Validates: Requirements 8.1, 8.2, 8.4, 8.5*
