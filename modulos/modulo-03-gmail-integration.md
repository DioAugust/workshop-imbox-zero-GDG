# Módulo 3: Integração com Gmail via Google Cloud Console

## Visão Geral

| Informação | Detalhe |
|------------|---------|
| **Duração estimada** | 45-60 minutos |
| **Objetivo** | Configurar credenciais OAuth no Google Cloud e conectar Gmail ao OpenClaw |
| **Resultado esperado** | Assistente com acesso seguro aos seus emails usando suas próprias credenciais |
| **Pré-requisitos** | Módulos 1 e 2 concluídos, conta Google ativa |

---

## Por que usar o Google Cloud Console?

Neste módulo, vamos configurar a integração com Gmail de forma **profissional**, criando suas próprias credenciais OAuth no Google Cloud Console. Isso oferece várias vantagens:

| Abordagem Simplificada | Abordagem Google Cloud (Este Módulo) |
|------------------------|--------------------------------------|
| Usa credenciais compartilhadas | Você tem suas próprias credenciais |
| Menos controle sobre permissões | Controle total sobre escopos |
| Dependente do provedor | Independente e portável |
| Pode ter limitações de quota | Sua própria quota do Google |

**Analogia:** É como ter a chave do seu próprio apartamento vs. usar uma chave mestra do prédio. Com suas próprias credenciais, você tem controle total.

---

## O que é OAuth?

Antes de conectar seu Gmail, é importante entender como a autorização funciona para garantir a segurança dos seus dados.

### OAuth 2.0: Autorização Segura

**OAuth 2.0** é um protocolo de autorização que permite que aplicativos (como o OpenClaw) acessem seus dados do Google **sem precisar da sua senha**. Pense assim:

| Sem OAuth (Inseguro) ❌ | Com OAuth (Seguro) ✅ |
|-------------------------|----------------------|
| Você daria sua senha do Gmail para o aplicativo | Você autoriza permissões específicas |
| O aplicativo teria acesso total à sua conta | O aplicativo só acessa o que você permitiu |
| Difícil revogar acesso depois | Você pode revogar a qualquer momento |
| Se o aplicativo for comprometido, sua senha vaza | Sua senha nunca é compartilhada |

### Como Funciona na Prática

```
┌─────────────┐     1. Solicita acesso      ┌─────────────┐
│   OpenClaw  │ ──────────────────────────► │   Google    │
└─────────────┘                             └─────────────┘
                                                   │
                                                   │ 2. Mostra tela de
                                                   │    autorização
                                                   ▼
                                            ┌─────────────┐
                                            │    Você     │
                                            │  (Usuário)  │
                                            └─────────────┘
                                                   │
                                                   │ 3. Você autoriza
                                                   │    as permissões
                                                   ▼
┌─────────────┐     4. Recebe token         ┌─────────────┐
│   OpenClaw  │ ◄────────────────────────── │   Google    │
└─────────────┘     (não a senha!)          └─────────────┘
```

**Analogia:** É como dar a chave do seu apartamento para um serviço de limpeza, mas uma chave especial que só abre a porta da sala e da cozinha, não do cofre ou do quarto. E você pode trocar essa chave a qualquer momento.

---

## Escopos de Permissão: O que o Assistente Pode Fazer?

Quando você autoriza o acesso, está concedendo **escopos** específicos. Cada escopo define uma permissão diferente.

### Escopos Necessários para o Workshop

| Escopo | Permissão | Para que serve |
|--------|-----------|----------------|
| `gmail.readonly` | Ler emails | Ver seus emails para gerar resumos |
| `gmail.compose` | Criar rascunhos | Preparar respostas sugeridas |
| `gmail.modify` | Modificar emails | Marcar como lido, arquivar |

### Detalhamento Técnico dos Escopos

```
https://www.googleapis.com/auth/gmail.readonly
https://www.googleapis.com/auth/gmail.compose
https://www.googleapis.com/auth/gmail.modify
```

#### 📖 gmail.readonly (Somente Leitura)

**O que permite:**
- Ver lista de emails na caixa de entrada
- Ler o conteúdo dos emails
- Ver remetentes, assuntos e datas
- Acessar anexos (somente visualização)

**O que NÃO permite:**
- Enviar emails
- Deletar emails
- Modificar emails de qualquer forma

**Por que precisamos:** Para que o assistente possa ler seus emails e gerar resumos inteligentes.

---

#### ✏️ gmail.compose (Composição)

**O que permite:**
- Criar rascunhos de email
- Preparar respostas para revisão

**O que NÃO permite:**
- Enviar emails automaticamente (sem sua confirmação)
- Modificar emails existentes
- Deletar emails

**Por que precisamos:** Para que o assistente possa preparar sugestões de resposta que você revisará antes de enviar.

---

#### 🔧 gmail.modify (Modificação)

**O que permite:**
- Marcar emails como lidos/não lidos
- Adicionar/remover labels (etiquetas)
- Arquivar emails
- Mover emails entre pastas

**O que NÃO permite:**
- Deletar emails permanentemente
- Enviar emails em seu nome

**Por que precisamos:** Para que o assistente possa marcar emails como processados após você revisar os resumos.

---

## Questões de Segurança: Suas Dúvidas Respondidas

### ❓ "É seguro dar essas permissões?"

**Sim, por vários motivos:**

1. **Você controla o acesso:** Pode revogar a qualquer momento
2. **Permissões limitadas:** O assistente não pode deletar emails ou enviar sem sua aprovação
3. **Sem acesso à senha:** Sua senha do Google nunca é compartilhada
4. **Auditoria do Google:** O Google monitora e pode revogar apps maliciosos
5. **Tokens expiram:** O acesso precisa ser renovado periodicamente

---

### ❓ "O OpenClaw pode ler TODOS os meus emails?"

**Tecnicamente sim, mas na prática:**

- O assistente só processa emails quando você solicita
- Você pode configurar filtros para limitar quais emails são acessados
- Os emails não são armazenados permanentemente pelo OpenClaw
- Você pode ver exatamente quais emails foram acessados nos logs

---

### ❓ "E se eu quiser remover o acesso depois?"

**Muito fácil! Você pode revogar a qualquer momento:**

1. Acesse: https://myaccount.google.com/permissions
2. Encontre "OpenClaw" na lista
3. Clique em "Remover acesso"
4. Pronto! O acesso é revogado imediatamente

---

### ❓ "Meus emails ficam armazenados no OpenClaw?"

**Não permanentemente:**

- Emails são processados em tempo real
- Apenas metadados temporários são mantidos para funcionamento
- Você pode solicitar exclusão de dados a qualquer momento
- O OpenClaw segue práticas de privacidade padrão da indústria

---

### ❓ "E se minha conta do OpenClaw for hackeada?"

**Camadas de proteção:**

1. O invasor não teria sua senha do Google
2. Você seria notificado de atividade suspeita
3. Pode revogar acesso imediatamente pelo Google
4. Tokens têm validade limitada

**Recomendação:** Ative a verificação em duas etapas na sua conta Google para proteção adicional.

---

## Passo a Passo: Configurando o Google Cloud Console

Antes de conectar o Gmail ao OpenClaw, precisamos criar um projeto no Google Cloud e configurar as credenciais OAuth.

### Parte 1: Criar Projeto no Google Cloud

#### Passo 1: Acessar o Google Cloud Console

1. Abra seu navegador
2. Acesse: **https://console.cloud.google.com**
3. Faça login com sua conta Google (a mesma que usará para emails)

> 💡 **Dica:** Se for sua primeira vez no Google Cloud, você verá uma tela de boas-vindas. Aceite os termos de serviço.

---

#### Passo 2: Criar um Novo Projeto

1. No topo da página, clique no **seletor de projetos** (pode mostrar "Selecionar projeto" ou o nome de um projeto existente)
2. Na janela que abrir, clique em **"Novo Projeto"**
3. Preencha os campos:

| Campo | Valor Sugerido |
|-------|----------------|
| **Nome do projeto** | `inbox-zero-workshop` |
| **Local** | Deixe como "Sem organização" (para contas pessoais) |

4. Clique em **"Criar"**
5. Aguarde alguns segundos até o projeto ser criado
6. Certifique-se de que o projeto está selecionado no seletor de projetos

---

### Parte 2: Habilitar a Gmail API

#### Passo 3: Acessar a Biblioteca de APIs

1. No menu lateral esquerdo, clique em **"APIs e serviços"**
2. Clique em **"Biblioteca"**

> 💡 **Dica:** Se não encontrar o menu, clique no ícone de hambúrguer (☰) no canto superior esquerdo.

---

#### Passo 4: Buscar e Habilitar a Gmail API

1. Na barra de pesquisa, digite: **Gmail API**
2. Clique no resultado **"Gmail API"** (ícone do Gmail)
3. Na página da API, clique no botão **"Ativar"** ou **"Enable"**
4. Aguarde a ativação (alguns segundos)

**Confirmação:** Você verá a página de gerenciamento da Gmail API, indicando que está ativa.

---

### Parte 3: Configurar a Tela de Consentimento OAuth

Antes de criar as credenciais, precisamos configurar a tela que os usuários verão ao autorizar o acesso.

#### Passo 5: Acessar Configuração OAuth

1. No menu lateral, clique em **"APIs e serviços"**
2. Clique em **"Tela de permissão OAuth"** (ou "OAuth consent screen")

---

#### Passo 6: Selecionar Tipo de Usuário

Você verá duas opções:

| Tipo | Descrição | Quando usar |
|------|-----------|-------------|
| **Interno** | Apenas usuários da sua organização | Contas Google Workspace |
| **Externo** | Qualquer usuário com conta Google | Contas pessoais ✅ |

1. Selecione **"Externo"** (para contas pessoais)
2. Clique em **"Criar"**

> 📝 **Nota:** Se você tem conta Google Workspace (empresa), pode escolher "Interno".

---

#### Passo 7: Preencher Informações do App

Preencha os campos obrigatórios:

| Campo | Valor |
|-------|-------|
| **Nome do app** | `Assistente Inbox Zero` |
| **Email de suporte ao usuário** | Seu email |
| **Logo do app** | (Opcional) Pode pular |

Role até o final e preencha:

| Campo | Valor |
|-------|-------|
| **Domínios autorizados** | (Deixe vazio por enquanto) |
| **Informações de contato do desenvolvedor** | Seu email |

Clique em **"Salvar e continuar"**

---

#### Passo 8: Configurar Escopos (Permissões)

1. Clique em **"Adicionar ou remover escopos"**
2. Na lista que aparecer, procure e marque os seguintes escopos:

| Escopo | Descrição |
|--------|-----------|
| `https://www.googleapis.com/auth/gmail.readonly` | Ver emails |
| `https://www.googleapis.com/auth/gmail.compose` | Criar rascunhos |
| `https://www.googleapis.com/auth/gmail.modify` | Modificar emails |

> 💡 **Dica:** Use a barra de pesquisa para encontrar "gmail" mais facilmente.

3. Clique em **"Atualizar"**
4. Clique em **"Salvar e continuar"**

---

#### Passo 9: Adicionar Usuários de Teste

Como o app está em modo de teste, precisamos adicionar usuários autorizados:

1. Clique em **"+ Add users"** ou **"+ Adicionar usuários"**
2. Digite seu email (o mesmo da conta Google)
3. Clique em **"Adicionar"**
4. Clique em **"Salvar e continuar"**

> ⚠️ **Importante:** Enquanto o app estiver em modo de teste, apenas os usuários adicionados aqui poderão usar a integração.

---

#### Passo 10: Revisar e Finalizar

1. Revise as informações na tela de resumo
2. Clique em **"Voltar ao painel"** ou **"Back to Dashboard"**

---

### Parte 4: Criar Credenciais OAuth

Agora vamos criar o Client ID e Client Secret que serão usados no OpenClaw.

#### Passo 11: Acessar Credenciais

1. No menu lateral, clique em **"APIs e serviços"**
2. Clique em **"Credenciais"**

---

#### Passo 12: Criar Credenciais OAuth

1. Clique em **"+ Criar credenciais"** no topo da página
2. Selecione **"ID do cliente OAuth"**

---

#### Passo 13: Configurar o Cliente OAuth

1. Em **"Tipo de aplicativo"**, selecione **"Aplicativo da Web"**
2. Em **"Nome"**, digite: `OpenClaw Integration`

3. Em **"URIs de redirecionamento autorizados"**, clique em **"+ Adicionar URI"**
4. Adicione a URL de callback do OpenClaw:

```
https://openclaw.io/oauth/callback
```

> 📝 **Nota:** Verifique a URL exata na documentação do OpenClaw. Pode variar dependendo da configuração.

5. Clique em **"Criar"**

---

#### Passo 14: Copiar as Credenciais

Após criar, uma janela mostrará suas credenciais:

```
Seu ID de cliente: 123456789-abcdefg.apps.googleusercontent.com
Sua chave secreta do cliente: GOCSPX-xxxxxxxxxxxxx
```

> ⚠️ **MUITO IMPORTANTE:**
> - Copie e guarde AMBOS os valores em local seguro
> - O **Client Secret** só é mostrado uma vez
> - Trate essas credenciais como senhas

**Recomendação:** Cole em um documento de texto temporário ou gerenciador de senhas.

---

### Parte 5: Configurar no OpenClaw

Agora vamos usar as credenciais criadas para conectar o Gmail ao OpenClaw.

#### Passo 15: Acessar Integrações no OpenClaw

1. Faça login no OpenClaw: https://openclaw.io
2. No menu lateral, clique em **"Integrations"** ou **"Integrações"**
3. Procure por **"Gmail"** na lista

---

#### Passo 16: Configurar Credenciais Personalizadas

1. Clique no card do **Gmail**
2. Procure a opção **"Usar credenciais próprias"** ou **"Custom OAuth"**
3. Preencha os campos:

| Campo | Valor |
|-------|-------|
| **Client ID** | Cole o ID do cliente que você copiou |
| **Client Secret** | Cole a chave secreta que você copiou |

4. Clique em **"Salvar"** ou **"Save"**

---

#### Passo 17: Autorizar o Acesso

1. Clique em **"Conectar"** ou **"Connect"**
2. Uma janela do Google abrirá
3. Selecione sua conta Google
4. Você verá a tela de consentimento que configuramos (com o nome "Assistente Inbox Zero")
5. Revise as permissões e clique em **"Permitir"**

> 📝 **Nota:** Como o app está em modo de teste, você verá um aviso "Este app não foi verificado". Clique em "Avançado" e depois em "Ir para Assistente Inbox Zero (não seguro)" para continuar.

---

#### Passo 18: Confirmar Conexão

1. Após autorizar, você será redirecionado ao OpenClaw
2. Verifique se o status mostra **"Connected"** ou **"Conectado"**
3. Vincule a integração ao seu agente "Assistente Inbox Zero"

---

## Resumo das Credenciais Criadas

| Credencial | Onde Encontrar | Para que Serve |
|------------|----------------|----------------|
| **Client ID** | Google Cloud Console > Credenciais | Identifica seu app |
| **Client Secret** | Google Cloud Console > Credenciais | Autentica seu app |
| **Access Token** | Gerado automaticamente após autorização | Acessa a API |
| **Refresh Token** | Gerado automaticamente | Renova o acesso |

---

## Passo a Passo: Autorizando o Acesso ao Gmail

Agora que você entende como funciona a segurança, vamos conectar seu Gmail ao OpenClaw.

### Passo 1: Acessar Integrações no OpenClaw

1. Faça login no OpenClaw: https://openclaw.io
2. No menu lateral, clique em **"Integrations"** ou **"Integrações"**
3. Procure por **"Gmail"** na lista de integrações disponíveis

---

### Passo 2: Iniciar Conexão com Gmail

1. Clique no card do **Gmail**
2. Clique no botão **"Connect"** ou **"Conectar"**

> 💡 **Dica:** Certifique-se de estar logado no navegador com a conta Google que deseja conectar.

---

### Passo 3: Selecionar sua Conta Google

Uma nova janela (popup) será aberta pelo Google:

1. Você verá a lista de contas Google logadas no navegador
2. **Selecione a conta** que contém os emails que deseja automatizar
3. Se a conta não aparecer, clique em **"Usar outra conta"**

> ⚠️ **Importante:** Escolha a conta correta! Esta será a conta cujos emails o assistente poderá acessar.

---

### Passo 4: Revisar as Permissões Solicitadas

O Google mostrará uma tela detalhando as permissões que o OpenClaw está solicitando:

**Você verá algo como:**

```
OpenClaw quer acessar sua Conta do Google

Isso permitirá que OpenClaw:

✓ Ver e modificar, mas não excluir, seus emails
✓ Gerenciar rascunhos e enviar emails
✓ Ver suas configurações e rótulos de email
```

**Revise cada permissão:**

| Permissão Exibida | Escopo Técnico | Necessário? |
|-------------------|----------------|-------------|
| Ver seus emails | gmail.readonly | ✅ Sim |
| Gerenciar rascunhos | gmail.compose | ✅ Sim |
| Modificar emails | gmail.modify | ✅ Sim |

---

### Passo 5: Autorizar o Acesso

1. Após revisar as permissões, clique em **"Permitir"** ou **"Allow"**
2. Aguarde o redirecionamento de volta ao OpenClaw

> 📝 **Nota:** Se você clicar em "Cancelar", a integração não será configurada e você precisará começar novamente.

---

### Passo 6: Confirmar Conexão no OpenClaw

Após a autorização, você será redirecionado de volta ao OpenClaw:

1. Verifique se aparece uma mensagem de **sucesso**
2. O status do Gmail deve mudar para **"Connected"** ou **"Conectado"**
3. Você pode ver um ícone verde indicando conexão ativa

---

### Passo 7: Vincular ao seu Agente

Agora precisamos habilitar o Gmail no seu assistente:

1. No menu lateral, clique em **"Agents"**
2. Clique no seu agente **"Assistente Inbox Zero"**
3. Procure a seção **"Integrations"** ou **"Integrações"**
4. Marque a opção **"Gmail"** como ativa
5. Clique em **"Save"** ou **"Salvar"**

---

## Testando a Integração

Vamos verificar se o Gmail está funcionando corretamente com seu assistente.

### Teste 1: Verificar Acesso Básico

1. Acesse a área de chat do seu agente
2. Digite:

```
Você consegue acessar meu Gmail?
```

**Resposta esperada:** O assistente deve confirmar que tem acesso ao Gmail.

---

### Teste 2: Listar Emails Não Lidos

Digite:

```
Quantos emails não lidos eu tenho?
```

**Resposta esperada:** O assistente deve informar a quantidade de emails não lidos na sua caixa de entrada.

---

### Teste 3: Ver Resumo de Emails Recentes

Digite:

```
Mostre um resumo dos meus 3 emails mais recentes
```

**Resposta esperada:** O assistente deve listar os 3 emails mais recentes com remetente, assunto e um breve resumo.

---

## Verificação: Gmail Está Integrado?

Use este checklist para confirmar que tudo está funcionando:

### ✅ Checklist de Validação

**Google Cloud Console:**
- [ ] Criei projeto no Google Cloud Console
- [ ] Habilitei a Gmail API
- [ ] Configurei a tela de consentimento OAuth
- [ ] Adicionei os escopos necessários (readonly, compose, modify)
- [ ] Adicionei meu email como usuário de teste
- [ ] Criei credenciais OAuth (Client ID e Client Secret)
- [ ] Guardei as credenciais em local seguro

**OpenClaw:**
- [ ] Configurei as credenciais personalizadas no OpenClaw
- [ ] Autorizei o acesso via tela de consentimento
- [ ] Confirmei que o status está "Conectado"
- [ ] Habilitei Gmail no meu agente

**Testes:**
- [ ] Testei acesso básico ao Gmail
- [ ] Testei listagem de emails não lidos
- [ ] Testei resumo de emails recentes

---

## Fluxo Visual da Autorização OAuth

Para referência, aqui está o fluxo completo que você acabou de realizar:

```
┌──────────────────────────────────────────────────────────────────┐
│                    FLUXO DE AUTORIZAÇÃO OAUTH                     │
└──────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │  OpenClaw   │
    │ (Seu Agent) │
    └──────┬──────┘
           │
           │ 1. Você clica em "Conectar Gmail"
           ▼
    ┌─────────────┐
    │   Google    │
    │   OAuth     │
    └──────┬──────┘
           │
           │ 2. Google mostra tela de login/seleção de conta
           ▼
    ┌─────────────┐
    │    Você     │
    │  seleciona  │
    │   a conta   │
    └──────┬──────┘
           │
           │ 3. Google mostra permissões solicitadas
           ▼
    ┌─────────────┐
    │    Você     │
    │  autoriza   │
    │ permissões  │
    └──────┬──────┘
           │
           │ 4. Google gera token de acesso
           ▼
    ┌─────────────┐
    │   Google    │
    │   envia     │
    │   token     │
    └──────┬──────┘
           │
           │ 5. OpenClaw recebe e armazena token
           ▼
    ┌─────────────┐
    │  OpenClaw   │
    │   agora     │
    │  pode usar  │
    │  Gmail API  │
    └─────────────┘
```

---

## Boas Práticas de Segurança

### 🔒 Recomendações para Manter sua Conta Segura

1. **Ative a verificação em duas etapas no Google**
   - Acesse: https://myaccount.google.com/security
   - Ative "Verificação em duas etapas"

2. **Revise periodicamente os apps conectados**
   - Acesse: https://myaccount.google.com/permissions
   - Remova apps que você não usa mais

3. **Monitore atividades suspeitas**
   - O Google envia alertas de atividades incomuns
   - Preste atenção a esses emails

4. **Use senha forte e única**
   - Sua senha do Google deve ser única
   - Considere usar um gerenciador de senhas

5. **Mantenha seu navegador atualizado**
   - Atualizações incluem correções de segurança
   - Use sempre a versão mais recente

---

## Troubleshooting: Problemas Comuns

### 🔐 Problemas de Autorização

#### "Popup de autorização não abre"

**Sintomas:**
- Clica em "Conectar" mas nada acontece
- Popup é bloqueado pelo navegador

**Soluções:**

1. **Permitir popups para o site:**
   - Procure o ícone de popup bloqueado na barra de endereço
   - Clique e selecione "Sempre permitir popups de openclaw.io"

2. **Desativar bloqueador de anúncios temporariamente:**
   - Extensões como uBlock ou AdBlock podem interferir
   - Desative para openclaw.io ou teste em janela anônima

3. **Tentar em outro navegador:**
   - Se usa Chrome, teste no Firefox ou Edge
   - Alguns navegadores têm configurações mais restritivas

---

#### "Erro: Este app não foi verificado"

**Sintomas:**
- Mensagem de aviso do Google sobre app não verificado
- Tela com "Avançado" para continuar

**Soluções:**

1. **Continuar mesmo assim (se confiar no OpenClaw):**
   - Clique em "Avançado"
   - Clique em "Ir para OpenClaw (não seguro)"
   - Isso é comum para apps em desenvolvimento

2. **Verificar se está no site correto:**
   - Confirme que a URL é realmente openclaw.io
   - Não prossiga se tiver dúvidas sobre a autenticidade

> 📝 **Nota:** Essa mensagem aparece porque o OpenClaw pode estar em processo de verificação pelo Google. É seguro continuar se você confia na plataforma.

---

#### "Erro: Acesso negado" ou "Access Denied"

**Sintomas:**
- Autorização falha após clicar em "Permitir"
- Mensagem de acesso negado

**Soluções:**

1. **Verificar se a conta tem restrições:**
   - Contas de trabalho/escola podem bloquear apps externos
   - Tente com uma conta Google pessoal

2. **Verificar configurações de segurança da conta:**
   - Acesse: https://myaccount.google.com/security
   - Verifique se "Apps menos seguros" está configurado

3. **Limpar cache e cookies:**
   - Limpe dados do navegador
   - Tente o processo novamente

---

#### "Erro: Token expirado" ou "Token expired"

**Sintomas:**
- Integração funcionava mas parou
- Mensagem sobre token expirado

**Soluções:**

1. **Reconectar a integração:**
   - Vá em Integrações no OpenClaw
   - Desconecte o Gmail
   - Conecte novamente seguindo os passos

2. **Verificar se o acesso foi revogado:**
   - Acesse: https://myaccount.google.com/permissions
   - Verifique se OpenClaw ainda está na lista
   - Se não estiver, reconecte

---

### 📧 Problemas de Acesso aos Emails

#### "Assistente não consegue ver meus emails"

**Sintomas:**
- Integração mostra "Conectado"
- Mas assistente diz que não tem acesso

**Soluções:**

1. **Verificar se Gmail está habilitado no agente:**
   - Vá nas configurações do agente
   - Confirme que Gmail está marcado como ativo

2. **Testar a conexão:**
   - Vá em Integrações
   - Procure opção "Test" ou "Testar conexão"

3. **Reconectar a integração:**
   - Desconecte e conecte novamente
   - Às vezes o token precisa ser renovado

---

#### "Só vejo alguns emails, não todos"

**Sintomas:**
- Assistente mostra menos emails do que esperado
- Alguns emails não aparecem

**Explicação:**
- Por padrão, o assistente pode mostrar apenas emails não lidos
- Ou pode haver um limite de quantidade

**Soluções:**

1. **Especificar o que deseja ver:**
   - "Mostre todos os emails de hoje" (não só não lidos)
   - "Mostre os últimos 10 emails"

2. **Verificar filtros configurados:**
   - Alguns assistentes filtram spam automaticamente
   - Verifique configurações do agente

---

### 🔧 Problemas Gerais

#### "Integração conecta mas desconecta sozinha"

**Sintomas:**
- Status muda de "Conectado" para "Desconectado"
- Precisa reconectar frequentemente

**Soluções:**

1. **Verificar estabilidade da conexão:**
   - Problemas de internet podem causar desconexões
   - Teste sua conexão

2. **Verificar se há conflito com outras integrações:**
   - Muitos apps conectados podem causar problemas
   - Revise apps em https://myaccount.google.com/permissions

3. **Contatar suporte:**
   - Se persistir, pode ser um bug
   - Documente o problema e contate support@openclaw.io

---

### 📞 Ainda com Problemas?

Se nenhuma das soluções acima resolveu seu problema:

1. **Documente o erro:**
   - Tire screenshot da mensagem de erro
   - Anote qual passo estava executando
   - Identifique qual conta Google está usando

2. **Recursos de ajuda:**
   - Documentação OpenClaw: https://docs.openclaw.io
   - Suporte Google: https://support.google.com/accounts
   - Email: support@openclaw.io

3. **Durante o workshop:**
   - Levante a mão para o instrutor
   - Use o chat de suporte da sessão

---

## Próximos Passos

Agora que seu Gmail está conectado ao assistente, no **Módulo 4** vamos:

1. Criar prompts otimizados para resumo de emails
2. Configurar o formato de apresentação dos resumos
3. Processar seus primeiros emails com IA

---

## Resumo do Módulo

| Item | Status |
|------|--------|
| Conceito de OAuth 2.0 compreendido | ✅ |
| Projeto criado no Google Cloud Console | ✅ |
| Gmail API habilitada | ✅ |
| Tela de consentimento OAuth configurada | ✅ |
| Credenciais OAuth criadas (Client ID + Secret) | ✅ |
| Credenciais configuradas no OpenClaw | ✅ |
| Autorização OAuth realizada | ✅ |
| Gmail conectado ao OpenClaw | ✅ |
| Gmail habilitado no agente | ✅ |
| Testes de integração realizados | ✅ |

**Parabéns!** Você completou o Módulo 3 e seu assistente agora pode acessar seus emails usando suas próprias credenciais do Google Cloud!

---

## Referências Rápidas

- **Gerenciar permissões Google:** https://myaccount.google.com/permissions
- **Segurança da conta Google:** https://myaccount.google.com/security
- **Documentação Gmail API:** https://developers.google.com/gmail/api
- **OpenClaw:** https://openclaw.io

---

## Glossário Técnico

| Termo | Definição |
|-------|-----------|
| **OAuth 2.0** | Protocolo de autorização que permite acesso seguro sem compartilhar senha |
| **Escopo** | Permissão específica que define o que um app pode fazer |
| **Token** | Credencial temporária que substitui a senha para acesso |
| **API** | Interface que permite comunicação entre sistemas |
| **Revogar** | Cancelar/remover uma permissão concedida anteriormente |

---

*Validates: Requirements 6.1, 6.2, 6.5, 6.6*
