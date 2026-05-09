# Módulo 2: Integração com Gemini

## Visão Geral

| Informação | Detalhe |
|------------|---------|
| **Duração estimada** | 30-45 minutos |
| **Objetivo** | Conectar o modelo Gemini ao seu assistente OpenClaw |
| **Resultado esperado** | Assistente respondendo a mensagens de teste |
| **Pré-requisitos** | Módulo 1 concluído, conta Google ativa |

---

## O que é o Gemini?

O **Gemini** é o modelo de inteligência artificial do Google, capaz de entender e gerar texto de forma natural. Ele será o "cérebro" do seu assistente, permitindo que ele:

- Entenda suas perguntas e comandos em linguagem natural
- Resuma emails de forma inteligente
- Sugira respostas contextualizadas
- Extraia tarefas e ações de mensagens

### Por que o Gemini?

| Característica | Benefício |
|----------------|-----------|
| **Gratuito para começar** | Plano gratuito generoso para uso pessoal |
| **Rápido** | Respostas em segundos |
| **Multilíngue** | Entende e responde em português |
| **Integrado ao Google** | Funciona bem com Gmail e Calendar |

---

## Passo a Passo: Obtendo sua API Key

### O que é uma API Key?

Uma **API Key** é como uma "senha especial" que permite que o OpenClaw se comunique com o Gemini. Ela:

- Identifica você como usuário autorizado
- Controla o uso e limites da sua conta
- É pessoal e intransferível

> ⚠️ **Importante:** Nunca compartilhe sua API Key com outras pessoas. Trate-a como uma senha.

---

### Passo 1: Acessar o Google AI Studio

1. Abra seu navegador
2. Acesse: **https://aistudio.google.com**

> 💡 **Dica:** Use o mesmo navegador onde você está logado na sua conta Google.

---

### Passo 2: Fazer Login com sua Conta Google

1. Se não estiver logado, clique em **"Sign in"**
2. Selecione a mesma conta Google usada no OpenClaw
3. Aceite os termos de uso (se solicitado)

> 📝 **Nota:** Usar a mesma conta Google em todos os serviços facilita a gestão e evita confusões.

---

### Passo 3: Acessar a Seção de API Keys

1. No menu lateral esquerdo, procure por **"Get API key"** ou **"API Keys"**
2. Clique nessa opção

**Caminho alternativo:**
- Clique no ícone de engrenagem (⚙️) → **"API Keys"**

---

### Passo 4: Criar uma Nova API Key

1. Clique no botão **"Create API key"** ou **"Criar chave de API"**
2. Você verá duas opções:
   - **Create API key in new project** (Criar em novo projeto) - Recomendado
   - **Create API key in existing project** (Usar projeto existente)

3. Selecione **"Create API key in new project"**
4. Aguarde alguns segundos enquanto a chave é gerada

---

### Passo 5: Copiar sua API Key

1. Sua API Key será exibida na tela
2. Clique no botão **"Copy"** (📋) para copiar

**Formato da API Key:**
```
AIzaSy...........................
```

> ⚠️ **MUITO IMPORTANTE:** 
> - Copie e guarde sua API Key em local seguro AGORA
> - Você pode não conseguir visualizá-la novamente
> - Sugestão: Cole em um documento de texto temporário ou gerenciador de senhas

---

### Passo 6: Verificar a API Key Criada

1. Sua nova API Key aparecerá na lista
2. Verifique se o status está como **"Active"** (Ativa)

| Campo | O que verificar |
|-------|-----------------|
| **Name** | Nome do projeto (pode renomear) |
| **Status** | Deve estar "Active" |
| **Created** | Data de criação |

---

## Configurando o Gemini no OpenClaw

Agora que você tem sua API Key, vamos conectá-la ao seu assistente no OpenClaw.

### Passo 1: Acessar o OpenClaw

1. Abra uma nova aba no navegador
2. Acesse: **https://openclaw.io**
3. Faça login na sua conta

---

### Passo 2: Acessar Configurações de Integrações

1. No menu lateral, clique em **"Integrations"** ou **"Integrações"**
2. Procure por **"Gemini"** ou **"Google AI"** na lista

---

### Passo 3: Adicionar a Integração Gemini

1. Clique no card do **Gemini**
2. Clique em **"Connect"** ou **"Conectar"**

---

### Passo 4: Inserir sua API Key

1. No campo **"API Key"**, cole a chave que você copiou
2. Verifique se não há espaços extras antes ou depois

```
Campo: API Key
Valor: AIzaSy........................... (sua chave)
```

> 💡 **Dica:** Use Ctrl+V (Windows) ou Cmd+V (Mac) para colar.

---

### Passo 5: Configurações Recomendadas

Configure os parâmetros do modelo conforme as recomendações abaixo:

#### Configuração Básica

| Parâmetro | Valor Recomendado | Explicação |
|-----------|-------------------|------------|
| **Model** | `gemini-1.5-flash` | Modelo rápido e eficiente |
| **Temperature** | `0.7` | Equilíbrio entre criatividade e precisão |
| **Max Tokens** | `2048` | Limite de tamanho das respostas |

#### Entendendo os Parâmetros

**Model (Modelo):**
- `gemini-1.5-flash` - Rápido, ideal para tarefas do dia a dia ✅ Recomendado
- `gemini-1.5-pro` - Mais poderoso, para tarefas complexas
- `gemini-1.0-pro` - Versão anterior, ainda funcional

**Temperature (Temperatura):**
- `0.0` - Respostas muito previsíveis e repetitivas
- `0.7` - Equilíbrio ideal ✅ Recomendado
- `1.0` - Respostas mais criativas e variadas

**Max Tokens:**
- Define o tamanho máximo das respostas
- `2048` é suficiente para a maioria dos casos ✅ Recomendado
- Aumente se precisar de respostas mais longas

---

### Passo 6: Configurações de Segurança (Opcional)

O Gemini possui filtros de segurança para evitar conteúdo inadequado. As configurações padrão são adequadas para uso profissional:

| Filtro | Configuração Recomendada |
|--------|--------------------------|
| **Harassment** | BLOCK_MEDIUM_AND_ABOVE |
| **Hate Speech** | BLOCK_MEDIUM_AND_ABOVE |

> 📝 **Nota:** Mantenha as configurações padrão a menos que tenha necessidade específica de alterá-las.

---

### Passo 7: Salvar a Configuração

1. Revise todos os campos preenchidos
2. Clique em **"Save"** ou **"Salvar"**
3. Aguarde a confirmação de sucesso

---

### Passo 8: Vincular ao seu Agente

Agora precisamos conectar o Gemini ao agente que criamos no Módulo 1:

1. No menu lateral, clique em **"Agents"**
2. Clique no seu agente **"Assistente Inbox Zero"**
3. Na seção **"Model"** ou **"Modelo"**, selecione **"Gemini"**
4. Verifique se as configurações estão corretas
5. Clique em **"Save"** ou **"Salvar"**

---

## Testando a Conexão

Vamos verificar se tudo está funcionando corretamente.

### Teste 1: Mensagem Simples

1. Acesse seu agente no OpenClaw
2. Procure a área de **"Chat"** ou **"Test"**
3. Digite a seguinte mensagem:

```
Olá! Você está funcionando?
```

4. Pressione Enter ou clique em Enviar

**Resposta esperada:** O assistente deve responder de forma amigável, confirmando que está operacional.

---

### Teste 2: Verificar Capacidade de Resumo

Digite a seguinte mensagem:

```
Resuma em uma frase: O workshop de Inbox Zero ensina profissionais a automatizar a gestão de emails usando inteligência artificial, permitindo processar a caixa de entrada de forma mais eficiente e produtiva.
```

**Resposta esperada:** Um resumo conciso do texto fornecido.

---

### Teste 3: Verificar Compreensão de Contexto

Digite:

```
Se eu receber um email pedindo uma reunião para amanhã às 14h, o que você sugere que eu faça?
```

**Resposta esperada:** Sugestões práticas como verificar agenda, confirmar disponibilidade, etc.

---

## Verificação: Gemini Está Configurado?

Use este checklist para confirmar que tudo está funcionando:

### ✅ Checklist de Validação

- [ ] Criei minha API Key no Google AI Studio
- [ ] Guardei a API Key em local seguro
- [ ] Adicionei a integração Gemini no OpenClaw
- [ ] Configurei o modelo como `gemini-1.5-flash`
- [ ] Configurei temperature como `0.7`
- [ ] Configurei max_tokens como `2048`
- [ ] Vinculei o Gemini ao meu agente
- [ ] Testei com mensagem simples e recebi resposta
- [ ] Testei capacidade de resumo
- [ ] Testei compreensão de contexto

---

## Configuração YAML Completa (Referência)

Para referência, aqui está a configuração completa em formato YAML:

```yaml
gemini:
  api_key: "${GOOGLE_AI_API_KEY}"
  model: "gemini-1.5-flash"
  temperature: 0.7
  max_tokens: 2048
  safety_settings:
    harassment: BLOCK_MEDIUM_AND_ABOVE
    hate_speech: BLOCK_MEDIUM_AND_ABOVE
```

> 📝 **Nota:** O OpenClaw pode usar interface gráfica em vez de YAML. Esta configuração é apenas para referência técnica.

---

## Troubleshooting: Problemas Comuns

### 🔑 Problemas com API Key

#### "API Key inválida" ou "Invalid API Key"

**Sintomas:**
- Mensagem de erro ao salvar configuração
- Assistente não responde
- Erro de autenticação

**Soluções:**

1. **Verificar se a chave foi copiada corretamente:**
   - Volte ao Google AI Studio
   - Copie a chave novamente
   - Certifique-se de copiar a chave COMPLETA
   - Não deve haver espaços antes ou depois

2. **Verificar se a chave está ativa:**
   - No Google AI Studio, vá em "API Keys"
   - Confirme que o status é "Active"
   - Se estiver "Disabled", crie uma nova chave

3. **Criar nova API Key:**
   - Se a chave não funcionar, crie uma nova
   - Delete a chave antiga para evitar confusão

---

#### "Quota exceeded" ou "Limite excedido"

**Sintomas:**
- Assistente para de responder
- Mensagem sobre limite de uso
- Erro 429 (Too Many Requests)

**Soluções:**

1. **Verificar uso no Google AI Studio:**
   - Acesse: https://aistudio.google.com
   - Vá em "Usage" ou "Uso"
   - Verifique quantas requisições foram feitas

2. **Aguardar reset do limite:**
   - O plano gratuito tem limite diário
   - Geralmente reseta à meia-noite (horário do Pacífico)
   - Aguarde algumas horas e tente novamente

3. **Considerar upgrade (se necessário):**
   - Para uso intensivo, considere plano pago
   - Acesse: https://ai.google.dev/pricing

---

#### "API Key não aparece para copiar"

**Sintomas:**
- Chave foi criada mas não consegue visualizar
- Botão de copiar não funciona

**Soluções:**

1. **Criar nova chave:**
   - Por segurança, chaves só são exibidas uma vez
   - Crie uma nova chave e copie imediatamente

2. **Verificar permissões do navegador:**
   - Alguns navegadores bloqueiam a área de transferência
   - Tente selecionar manualmente e copiar (Ctrl+C)

---

### 🔧 Problemas de Configuração

#### "Modelo não disponível"

**Sintomas:**
- Gemini não aparece na lista de modelos
- Erro ao selecionar modelo

**Soluções:**

1. **Verificar se a integração foi salva:**
   - Volte em "Integrations"
   - Confirme que Gemini está conectado (status verde)

2. **Atualizar a página:**
   - Pressione F5 ou Ctrl+R
   - Tente selecionar o modelo novamente

3. **Reconectar a integração:**
   - Desconecte o Gemini
   - Conecte novamente com a API Key

---

#### "Assistente não responde"

**Sintomas:**
- Mensagem enviada mas sem resposta
- Carregamento infinito
- Timeout

**Soluções:**

1. **Verificar conexão com internet:**
   - Teste acessando outros sites
   - Reinicie o roteador se necessário

2. **Verificar configuração do agente:**
   - Confirme que o modelo Gemini está selecionado
   - Verifique se as configurações foram salvas

3. **Testar a API Key diretamente:**
   - No Google AI Studio, use o "Prompt Gallery"
   - Se funcionar lá, o problema é na configuração do OpenClaw

4. **Verificar logs de erro:**
   - No OpenClaw, acesse "Logs"
   - Procure por mensagens de erro recentes

---

#### "Respostas muito curtas ou incompletas"

**Sintomas:**
- Assistente responde com poucas palavras
- Respostas cortadas no meio

**Soluções:**

1. **Aumentar max_tokens:**
   - Vá nas configurações do Gemini
   - Aumente para `4096` ou mais

2. **Verificar o prompt:**
   - Perguntas muito vagas geram respostas curtas
   - Seja mais específico nas solicitações

---

#### "Respostas muito genéricas ou repetitivas"

**Sintomas:**
- Assistente dá sempre a mesma resposta
- Respostas parecem "robóticas"

**Soluções:**

1. **Ajustar temperature:**
   - Aumente para `0.8` ou `0.9`
   - Isso torna as respostas mais variadas

2. **Melhorar o contexto:**
   - Forneça mais informações nas perguntas
   - Use exemplos do que você espera

---

### 🌐 Problemas de Autenticação

#### "Erro de autenticação com Google"

**Sintomas:**
- Não consegue acessar Google AI Studio
- Erro ao fazer login

**Soluções:**

1. **Verificar conta Google:**
   - Confirme que está usando a conta correta
   - Tente fazer logout e login novamente

2. **Limpar cookies do Google:**
   - Acesse: chrome://settings/cookies (no Chrome)
   - Procure por "google" e remova os cookies
   - Faça login novamente

3. **Verificar se a conta tem restrições:**
   - Contas de trabalho/escola podem ter limitações
   - Tente com uma conta Google pessoal

---

### 📞 Ainda com Problemas?

Se nenhuma das soluções acima resolveu seu problema:

1. **Documente o erro:**
   - Tire screenshot da mensagem de erro
   - Anote qual passo estava executando
   - Copie qualquer código de erro exibido

2. **Recursos de ajuda:**
   - Documentação Gemini: https://ai.google.dev/docs
   - Documentação OpenClaw: https://docs.openclaw.io
   - Fórum da comunidade Google AI: https://discuss.ai.google.dev

3. **Durante o workshop:**
   - Levante a mão para o instrutor
   - Use o chat de suporte da sessão

---

## Próximos Passos

Agora que seu assistente tem o "cérebro" do Gemini funcionando, no **Módulo 3** vamos:

1. Conectar seu Gmail ao OpenClaw
2. Autorizar acesso seguro via OAuth
3. Fazer seu assistente ler seus emails pela primeira vez

---

## Resumo do Módulo

| Item | Status |
|------|--------|
| API Key do Gemini obtida | ✅ |
| Integração configurada no OpenClaw | ✅ |
| Modelo gemini-1.5-flash selecionado | ✅ |
| Parâmetros otimizados (temperature, max_tokens) | ✅ |
| Testes de conexão realizados | ✅ |
| Assistente respondendo mensagens | ✅ |

**Parabéns!** Você completou o Módulo 2 e seu assistente agora tem inteligência artificial!

---

## Referências Rápidas

- **Google AI Studio:** https://aistudio.google.com
- **Documentação Gemini:** https://ai.google.dev/docs
- **Preços Gemini:** https://ai.google.dev/pricing
- **OpenClaw:** https://openclaw.io

---

*Validates: Requirements 5.1, 5.2, 5.5, 5.6*
