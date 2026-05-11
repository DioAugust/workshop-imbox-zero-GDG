# Módulo 1: Configuração Inicial do OpenClaw + Telegram Bot

## Visão Geral

| Informação | Detalhe |
|------------|---------|
| **Duração estimada** | 40-50 minutos |
| **Objetivo** | Criar conta no OpenClaw, configurar Telegram Bot e entender a plataforma |
| **Resultado esperado** | Conta ativa com Bot do Telegram funcionando |
| **Pré-requisitos** | Navegador web atualizado, email válido, Telegram instalado |

---

## O que é o OpenClaw?

O **OpenClaw** é uma plataforma de automação que permite criar assistentes de IA sem necessidade de programação. Pense nele como um "hub central" que conecta diferentes serviços (Gmail, Calendar, Telegram) e usa inteligência artificial para automatizar tarefas.

### Conceitos Fundamentais

Antes de começar, vamos entender três conceitos essenciais:

#### 🤖 Agentes

Um **agente** é seu assistente virtual personalizado. Ele:
- Recebe comandos e perguntas suas
- Processa informações usando IA (no nosso caso, o Gemini)
- Executa ações nos serviços conectados
- Responde de forma inteligente

**Analogia:** Pense no agente como um assistente pessoal que você treina para fazer tarefas específicas.

#### 🔗 Integrações

**Integrações** são conexões entre o OpenClaw e outros serviços. No nosso workshop, vamos configurar:
- **Gmail** - para ler e responder emails
- **Google Calendar** - para gerenciar sua agenda
- **Telegram** - para conversar com seu assistente

**Analogia:** Integrações são como "pontes" que permitem seu assistente acessar diferentes ferramentas.

#### ⚡ Automações (Triggers)

**Automações** são ações que acontecem automaticamente baseadas em gatilhos:
- Horário específico (ex: todo dia às 8h)
- Evento (ex: quando chega um email)
- Comando manual (ex: quando você pede)

**Analogia:** Automações são como "receitas" - se acontecer X, faça Y.

---

## Passo a Passo: Criando sua Conta

### Passo 1: Acessar o OpenClaw

1. Abra seu navegador (Chrome, Firefox, Edge ou Safari)
2. Acesse: **https://openclaw.io**

> 💡 **Dica:** Use o mesmo navegador onde você já está logado na sua conta Google. Isso facilitará as integrações futuras.

---

### Passo 2: Iniciar o Cadastro

1. Clique no botão **"Começar Grátis"** ou **"Sign Up"**
2. Você verá as opções de cadastro

**Opções disponíveis:**
- ✅ **Cadastro com Google** (Recomendado) - mais rápido e seguro
- ✅ Cadastro com email e senha
- ✅ Cadastro com GitHub (para desenvolvedores)

---

### Passo 3: Cadastro com Google (Recomendado)

1. Clique em **"Continuar com Google"**
2. Selecione sua conta Google (a mesma do Gmail que você quer automatizar)
3. Revise as permissões solicitadas
4. Clique em **"Permitir"**

> ⚠️ **Importante:** Use a conta Google que contém os emails e calendário que você deseja automatizar.

---

### Passo 4: Completar o Perfil

Após o login, você será direcionado para completar seu perfil:

1. **Nome de exibição:** Como você quer ser chamado
2. **Uso pretendido:** Selecione "Produtividade Pessoal" ou "Automação de Email"
3. Clique em **"Continuar"**

---

### Passo 5: Conhecer o Dashboard

Parabéns! Você está no **Dashboard** do OpenClaw. Vamos conhecer as áreas principais:

| Área | Nome | Função |
|------|------|--------|
| 1 | **Menu Lateral** | Navegação entre seções |
| 2 | **Agentes** | Lista de assistentes criados |
| 3 | **Integrações** | Serviços conectados |
| 4 | **Automações** | Rotinas configuradas |
| 5 | **Configurações** | Preferências da conta |

---

## Navegando na Interface

### Menu Principal

**Seções do menu:**

- 🏠 **Home/Dashboard** - Visão geral da sua conta
- 🤖 **Agents** - Criar e gerenciar assistentes
- 🔗 **Integrations** - Conectar serviços externos
- ⚡ **Automations** - Configurar rotinas automáticas
- 📊 **Logs** - Histórico de execuções
- ⚙️ **Settings** - Configurações da conta

---

### Área de Agentes

Nesta área você pode:
- Ver todos os seus assistentes
- Criar novos agentes
- Editar configurações existentes
- Testar conversas com seus agentes

---

### Área de Integrações

Aqui você encontra:
- Lista de serviços disponíveis para conexão
- Status das integrações ativas (conectado/desconectado)
- Botões para adicionar novas integrações

---

## Criando seu Primeiro Agente

Vamos criar o agente que será seu assistente de Inbox Zero:

### Passo 1: Acessar Criação de Agente

1. No menu lateral, clique em **"Agents"**
2. Clique no botão **"+ Novo Agente"** ou **"Create Agent"**

---

### Passo 2: Configurar Informações Básicas

Preencha os campos:

| Campo | Valor Sugerido |
|-------|----------------|
| **Nome** | Assistente Inbox Zero |
| **Descrição** | Assistente pessoal para gestão de emails e agenda |

---

### Passo 3: Selecionar Modelo de IA

1. Na seção **"Model"**, selecione **"Gemini"**
2. Por enquanto, deixe as configurações padrão

> 📝 **Nota:** Vamos configurar a API key do Gemini no próximo módulo.

---

### Passo 4: Salvar o Agente

1. Revise as informações
2. Clique em **"Criar"** ou **"Save"**

---

## Configurando o Telegram Bot

O Telegram será sua interface principal para conversar com o assistente. Vamos configurá-lo agora como parte do quickstart do OpenClaw.

### Por que configurar o Telegram agora?

- 📱 É a interface que você usará para interagir com seu assistente
- ⚡ Faz parte do fluxo de configuração inicial do OpenClaw
- ✅ Permite testar as integrações conforme avançamos nos módulos

---

### Passo 1: Criar o Bot no Telegram via BotFather

1. **Abra o Telegram** (app ou web: https://web.telegram.org)
2. Na barra de busca, digite: **@BotFather**
3. Selecione o resultado com ícone verificado (✓)
4. Clique em **"Iniciar"** ou **"Start"**

> ⚠️ **CUIDADO:** Certifique-se de que é o BotFather oficial (com verificação azul)

---

### Passo 2: Criar Novo Bot

1. Digite o comando: `/newbot`
2. O BotFather perguntará o **nome do bot**
   - Responda: `Assistente Inbox Zero`
3. O BotFather pedirá um **username único** (deve terminar com 'bot')
   - Responda: `seu_inbox_zero_bot` (substitua 'seu' por algo único, ex: `joao_inbox_zero_bot`)

---

### Passo 3: Obter e Guardar o Token

Após criar o bot, o BotFather enviará uma mensagem com o token:

```
Done! Congratulations on your new bot.
Use this token to access the HTTP API:
123456789:ABCdefGHIjklMNOpqrsTUVwxyz
```

> ⚠️ **MUITO IMPORTANTE:**
> - Copie o token COMPLETO (números + letras após os dois pontos)
> - Guarde em local seguro (gerenciador de senhas ou documento privado)
> - **NUNCA compartilhe este token** - ele dá acesso total ao seu bot

---

### Passo 4: Configurar Comandos no BotFather

Para que os comandos apareçam no menu do Telegram:

1. No chat com BotFather, digite: `/setcommands`
2. Selecione seu bot
3. Cole a lista de comandos:

```
start - Iniciar interação com o assistente
emails - Listar emails não lidos
resumo - Resumo do dia (emails + agenda)
agenda - Ver agenda de hoje
ajuda - Lista de comandos disponíveis
```

---

### Passo 5: Conectar o Telegram ao OpenClaw

1. **Volte ao OpenClaw** (https://openclaw.io)
2. No menu lateral, clique em **"Integrations"**
3. Procure por **"Telegram"** na lista
4. Clique em **"Connect"** ou **"Conectar"**

---

### Passo 6: Inserir o Token do Bot

1. No campo **"Bot Token"**, cole o token que você copiou do BotFather
2. Verifique se não há espaços extras
3. Clique em **"Validate"** para testar a conexão

```
Campo: Bot Token
Valor: 123456789:ABCdefGHIjklMNOpqrsTUVwxyz (seu token)
```

---

### Passo 7: Configurar o Webhook

O OpenClaw gerará automaticamente a URL do webhook:

```
https://openclaw.io/webhook/telegram/abc123xyz
```

1. Verifique se o status mostra **"Connected"** ou **"Conectado"**
2. Clique em **"Save"** para finalizar

---

### Passo 8: Vincular ao seu Agente

1. Na configuração do Telegram, selecione o agente **"Assistente Inbox Zero"**
2. Clique em **"Save"**

---

### Passo 9: Testar a Conexão

1. No Telegram, busque pelo username do seu bot (ex: `@seu_inbox_zero_bot`)
2. Clique em **"Iniciar"** ou **"Start"**
3. Digite: `/start`

**Resposta esperada:** Uma mensagem de boas-vindas do assistente.

> 📝 **Nota:** Se o assistente não responder ainda, não se preocupe! Vamos configurar o Gemini no próximo módulo para que ele possa processar e responder mensagens.

---

## Verificação: Sua Conta Está Pronta?

Use este checklist para confirmar que tudo está funcionando:

### ✅ Checklist de Validação

- [ ] Consegui acessar o OpenClaw sem erros
- [ ] Minha conta foi criada com sucesso
- [ ] Consigo ver o Dashboard principal
- [ ] Consigo navegar pelo menu lateral
- [ ] Criei meu primeiro agente "Assistente Inbox Zero"
- [ ] O agente aparece na lista de agentes
- [ ] Criei o bot no Telegram via BotFather
- [ ] Guardei o token do bot em local seguro
- [ ] Conectei o Telegram ao OpenClaw
- [ ] O status do Telegram mostra "Connected"
- [ ] Vinculei o Telegram ao meu agente

---

## Tempo de Configuração

| Etapa | Tempo Estimado |
|-------|----------------|
| Criar conta OpenClaw | 2 minutos |
| Completar perfil | 1 minuto |
| Explorar interface | 5 minutos |
| Criar primeiro agente | 2 minutos |
| Criar bot no Telegram | 5 minutos |
| Conectar Telegram ao OpenClaw | 5 minutos |
| **Total** | **~20 minutos** |

> ✨ **Meta:** Conta ativa com Telegram configurado em até 20 minutos

---

## Troubleshooting: Problemas Comuns

Se você encontrou alguma dificuldade durante a configuração, consulte as soluções abaixo.

### 🔐 Problemas de Criação de Conta

#### "Não consigo criar conta com Google"

**Sintomas:**
- Botão "Continuar com Google" não responde
- Erro "Popup bloqueado" aparece
- Tela fica em branco após clicar

**Soluções:**

1. **Permitir popups para o site:**
   - Chrome: Clique no ícone de popup bloqueado na barra de endereço → "Sempre permitir popups de openclaw.io"
   - Firefox: Clique em "Opções" quando o aviso aparecer → "Permitir popups para este site"
   - Safari: Preferências → Sites → Janelas Pop-up → Permitir para openclaw.io

2. **Desativar extensões temporariamente:**
   - Extensões de bloqueio de anúncios podem interferir
   - Teste em uma janela anônima/privada (Ctrl+Shift+N no Chrome)

3. **Verificar se já existe conta:**
   - Tente fazer login em vez de criar nova conta
   - Use "Esqueci minha senha" se necessário

---

#### "Erro ao criar conta com email"

**Sintomas:**
- Mensagem "Email já cadastrado"
- Erro "Email inválido"
- Formulário não envia

**Soluções:**

1. **Email já cadastrado:**
   - Use a opção "Entrar" em vez de "Cadastrar"
   - Tente recuperar senha se não lembrar

2. **Email inválido:**
   - Verifique se não há espaços antes ou depois do email
   - Confirme que o formato está correto (exemplo@dominio.com)
   - Evite caracteres especiais incomuns no email

3. **Formulário não envia:**
   - Verifique se todos os campos obrigatórios estão preenchidos
   - A senha geralmente precisa ter no mínimo 8 caracteres
   - Tente usar uma senha mais forte (letras, números, símbolos)

---

#### "Conta criada mas não consigo acessar"

**Sintomas:**
- Login não funciona após criar conta
- Mensagem "Credenciais inválidas"

**Soluções:**

1. Verifique se está usando o mesmo método de cadastro (Google vs. email)
2. Se cadastrou com Google, use sempre "Entrar com Google"
3. Limpe o cache do navegador e tente novamente

---

### 📧 Problemas de Verificação de Email

#### "Não recebi o email de verificação"

**Sintomas:**
- Email de confirmação não chegou
- Já se passaram mais de 10 minutos

**Soluções:**

1. **Verificar pasta de spam/lixo eletrônico:**
   - Procure por emails de "openclaw" ou "noreply"
   - Marque como "Não é spam" se encontrar

2. **Verificar aba Promoções/Atualizações (Gmail):**
   - O email pode estar em abas secundárias
   - Arraste para "Principal" para futuros emails

3. **Reenviar email de verificação:**
   - Na tela de login, procure opção "Reenviar email"
   - Aguarde 2-3 minutos entre tentativas

4. **Verificar email digitado:**
   - Confirme que não há erros de digitação
   - Cuidado com domínios similares (.com vs .com.br)

---

#### "Link de verificação expirado"

**Sintomas:**
- Mensagem "Link expirado" ou "Token inválido"
- Link não funciona ao clicar

**Soluções:**

1. **Solicitar novo link:**
   - Volte à página de login
   - Clique em "Reenviar email de verificação"
   - Use o novo link imediatamente

2. **Verificar se o link está completo:**
   - Alguns clientes de email quebram links longos
   - Copie o link completo e cole no navegador

3. **Limpar cache antes de clicar:**
   - Ctrl+Shift+Delete → Limpar dados de navegação
   - Tente o link novamente

---

#### "Erro ao verificar email"

**Sintomas:**
- Página de erro ao clicar no link
- Mensagem "Erro de verificação"

**Soluções:**

1. Tente abrir o link em outro navegador
2. Copie e cole o link manualmente (não clique)
3. Se persistir, entre em contato com suporte: support@openclaw.io

---

### 🌐 Problemas de Navegador e Cookies

#### "Página não carrega corretamente"

**Sintomas:**
- Layout quebrado ou incompleto
- Botões não funcionam
- Tela em branco

**Soluções:**

1. **Atualizar o navegador:**
   - Chrome: Menu (⋮) → Ajuda → Sobre o Google Chrome
   - Firefox: Menu (☰) → Ajuda → Sobre o Firefox
   - Edge: Menu (⋯) → Ajuda e feedback → Sobre o Microsoft Edge

2. **Limpar cache e cookies:**
   - Chrome: Ctrl+Shift+Delete → Selecione "Cookies" e "Cache" → Limpar dados
   - Firefox: Ctrl+Shift+Delete → Selecione período e itens → Limpar agora
   - Safari: Preferências → Privacidade → Gerenciar Dados de Sites → Remover Tudo

3. **Testar em navegador diferente:**
   - Se usa Chrome, teste no Firefox ou Edge
   - Isso ajuda a identificar se o problema é específico do navegador

---

#### "Cookies bloqueados" ou "Sessão expira rapidamente"

**Sintomas:**
- Mensagem sobre cookies desabilitados
- Precisa fazer login repetidamente
- Configurações não são salvas

**Soluções:**

1. **Habilitar cookies para o site:**
   
   **Chrome:**
   - Configurações → Privacidade e segurança → Cookies
   - Adicione openclaw.io em "Sites que sempre podem usar cookies"
   
   **Firefox:**
   - Configurações → Privacidade e Segurança
   - Em "Cookies e dados de sites", clique em "Gerenciar exceções"
   - Adicione openclaw.io como "Permitir"
   
   **Safari:**
   - Preferências → Privacidade
   - Desmarque "Bloquear todos os cookies" ou adicione exceção

2. **Desativar modo de navegação restrita:**
   - Alguns navegadores têm proteção extra que bloqueia cookies
   - Verifique se há ícone de escudo na barra de endereço

3. **Verificar extensões de privacidade:**
   - Extensões como Privacy Badger, uBlock podem bloquear cookies
   - Adicione openclaw.io à lista de exceções

---

#### "Erro de conexão" ou "Não foi possível conectar"

**Sintomas:**
- Mensagem de erro de rede
- Timeout ao carregar páginas
- Conexão recusada

**Soluções:**

1. **Verificar conexão com internet:**
   - Teste acessando outros sites (google.com)
   - Reinicie o roteador se necessário

2. **Verificar firewall/antivírus:**
   - Alguns programas bloqueiam conexões
   - Adicione openclaw.io como site confiável

3. **Tentar mais tarde:**
   - O serviço pode estar em manutenção
   - Verifique status em: https://status.openclaw.io (se disponível)

4. **Usar VPN (se aplicável):**
   - Se estiver em rede corporativa, pode haver bloqueios
   - Teste com VPN ou em outra rede

---

### 🔧 Problemas Gerais

#### "Interface em idioma errado"

**Solução:**
- Procure configurações de idioma no menu de perfil/configurações
- Geralmente há um ícone de globo ou bandeira

---

#### "Não encontro a opção mencionada no guia"

**Possíveis causas:**
- Interface pode ter sido atualizada
- Você pode estar em uma seção diferente

**Soluções:**
1. Use a busca interna da plataforma (se disponível)
2. Navegue pelo menu lateral explorando cada seção
3. Consulte a documentação oficial: https://docs.openclaw.io

---

### 📞 Ainda com Problemas?

Se nenhuma das soluções acima resolveu seu problema:

1. **Documente o erro:**
   - Tire screenshot da mensagem de erro
   - Anote o navegador e versão que está usando
   - Descreva os passos que levaram ao erro

2. **Entre em contato com suporte:**
   - Email: support@openclaw.io
   - Inclua as informações documentadas

3. **Durante o workshop:**
   - Levante a mão para o instrutor
   - Use o chat de suporte da sessão

> 💡 **Dica:** A maioria dos problemas é resolvida limpando cache/cookies ou testando em navegador diferente.

---

### 📱 Problemas com Telegram Bot

#### "Bot não responde às mensagens"

**Sintomas:**
- Você envia mensagem mas não recebe resposta
- Comando /start não funciona

**Soluções:**

1. **Verificar se o token está correto:**
   - No OpenClaw, vá em Integrations → Telegram
   - Verifique se o token foi colado corretamente (sem espaços)
   - Se necessário, copie novamente do BotFather

2. **Verificar status da conexão:**
   - O status deve mostrar "Connected"
   - Se mostrar "Disconnected", clique em "Reconnect"

3. **Verificar se o agente está vinculado:**
   - Na configuração do Telegram, confirme que o agente "Assistente Inbox Zero" está selecionado

4. **Aguardar configuração do Gemini:**
   - O bot só responderá de forma inteligente após configurar o Gemini (Módulo 2)
   - Por enquanto, pode mostrar apenas mensagens básicas

---

#### "Erro: Token inválido" ou "401 Unauthorized"

**Sintomas:**
- Mensagem de erro ao salvar configuração
- Token não é aceito

**Soluções:**

1. **Copiar token novamente:**
   - Vá ao chat com @BotFather
   - Digite `/mybots`
   - Selecione seu bot
   - Clique em "API Token"
   - Copie o token completo

2. **Verificar formato do token:**
   - Deve ter formato: `números:letras`
   - Exemplo: `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`
   - Não deve ter espaços antes ou depois

3. **Gerar novo token (se necessário):**
   - No BotFather, vá em `/mybots` → seu bot → "Revoke current token"
   - Um novo token será gerado
   - Use o novo token no OpenClaw

---

#### "Webhook não configurado" ou "Webhook error"

**Sintomas:**
- Erro relacionado a webhook
- Bot criado mas não conecta

**Soluções:**

1. **Reconectar a integração:**
   - No OpenClaw, desconecte o Telegram
   - Aguarde 10 segundos
   - Conecte novamente

2. **Verificar se o bot não está em uso:**
   - Um bot só pode ter um webhook ativo
   - Se você usou o mesmo bot em outro serviço, desconecte lá primeiro

3. **Criar novo bot:**
   - Se o problema persistir, crie um novo bot no BotFather
   - Use o novo token no OpenClaw

---

#### "Comandos não aparecem no menu do Telegram"

**Sintomas:**
- Ao digitar "/" não aparecem os comandos
- Menu de comandos vazio

**Soluções:**

1. **Configurar comandos no BotFather:**
   - Vá ao chat com @BotFather
   - Digite `/setcommands`
   - Selecione seu bot
   - Cole a lista de comandos

2. **Reiniciar o app do Telegram:**
   - Feche completamente o Telegram
   - Abra novamente
   - Os comandos devem aparecer

3. **Limpar cache do Telegram:**
   - Configurações → Dados e Armazenamento → Uso de Armazenamento
   - Limpe o cache

---

## Próximos Passos

Agora que você tem sua conta OpenClaw configurada e seu primeiro agente criado, no **Módulo 2** vamos:

1. Obter uma API key do Google AI Studio
2. Conectar o modelo Gemini ao seu agente
3. Fazer seu assistente responder às primeiras mensagens

---

## Resumo do Módulo

| Item | Status |
|------|--------|
| Conta OpenClaw criada | ✅ |
| Conceitos de agentes entendidos | ✅ |
| Conceitos de integrações entendidos | ✅ |
| Navegação na interface dominada | ✅ |
| Primeiro agente criado | ✅ |
| Bot do Telegram criado | ✅ |
| Telegram conectado ao OpenClaw | ✅ |

**Parabéns!** Você completou o Módulo 1 e tem sua infraestrutura básica pronta. Agora vamos dar inteligência ao seu assistente!

---

## Referências Rápidas

- **OpenClaw:** https://openclaw.io
- **Documentação OpenClaw:** https://docs.openclaw.io
- **Suporte:** support@openclaw.io

---

*Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 13.1, 13.2*
