# Módulo 7: Integração com Google Calendar via Google Cloud Console

## Visão Geral

| Informação | Detalhe |
|------------|---------|
| **Duração estimada** | 30-45 minutos |
| **Objetivo** | Habilitar Calendar API e conectar ao OpenClaw usando o projeto existente |
| **Resultado esperado** | Assistente com acesso seguro à sua agenda |
| **Pré-requisitos** | Módulos 1 a 6 concluídos, projeto Google Cloud já criado (Módulo 3) |

---

## Reaproveitando o Projeto do Google Cloud

No **Módulo 3**, você já criou um projeto no Google Cloud Console e configurou credenciais OAuth para o Gmail. Agora vamos **adicionar a Calendar API ao mesmo projeto**, o que simplifica a gestão e permite usar as mesmas credenciais.

### Vantagens de Usar o Mesmo Projeto

| Aspecto | Projetos Separados | Mesmo Projeto ✅ |
|---------|-------------------|------------------|
| Credenciais | Múltiplos Client IDs | Um único Client ID |
| Gestão | Mais complexa | Simplificada |
| Tela de consentimento | Configurar novamente | Já configurada |
| Usuários de teste | Adicionar novamente | Já adicionados |

---

## Por que Integrar o Google Calendar?

Após dominar a gestão de emails nos módulos anteriores, é hora de expandir as capacidades do seu assistente para gerenciar sua agenda. A integração com o Google Calendar permite que o assistente:

- ✅ **Consultar sua agenda** e informar compromissos do dia
- ✅ **Criar novos eventos** mediante seu comando
- ✅ **Verificar disponibilidade** para sugerir horários de reunião
- ✅ **Detectar conflitos** e alertar sobre sobreposições
- ✅ **Atualizar eventos** existentes quando necessário

**Analogia:** É como ter um secretário executivo que conhece toda sua agenda e pode consultá-la ou modificá-la a qualquer momento, sempre com sua autorização.

---

## OAuth para Google Calendar: Relembrando o Conceito

Assim como fizemos com o Gmail no Módulo 3, a integração com o Calendar também usa **OAuth 2.0** para garantir segurança.

### Comparação: Gmail vs Calendar OAuth

| Aspecto | Gmail (Módulo 3) | Calendar (Módulo 7) |
|---------|------------------|---------------------|
| Protocolo | OAuth 2.0 | OAuth 2.0 |
| Sua senha é compartilhada? | ❌ Não | ❌ Não |
| Você controla o acesso? | ✅ Sim | ✅ Sim |
| Pode revogar a qualquer momento? | ✅ Sim | ✅ Sim |
| Permissões são específicas? | ✅ Sim | ✅ Sim |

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

O processo é idêntico ao que você já fez com o Gmail. A diferença está nos **escopos de permissão** específicos para o Calendar.

---

## Escopos de Permissão: O que o Assistente Pode Fazer?

Os escopos OAuth definem exatamente quais operações o assistente pode realizar na sua agenda.

### Escopos Necessários para o Workshop

| Escopo | Permissão | Para que serve |
|--------|-----------|----------------|
| `calendar.readonly` | Ler eventos | Ver sua agenda e compromissos |
| `calendar.events` | Gerenciar eventos | Criar, atualizar e verificar disponibilidade |

### Detalhamento Técnico dos Escopos

```
https://www.googleapis.com/auth/calendar.readonly
https://www.googleapis.com/auth/calendar.events
```

---

#### 📖 calendar.readonly (Somente Leitura)

**O que permite:**
- Ver lista de calendários da conta
- Ler eventos existentes (título, data, hora, local)
- Ver participantes de reuniões
- Acessar descrições de eventos
- Consultar eventos recorrentes

**O que NÃO permite:**
- Criar novos eventos
- Modificar eventos existentes
- Deletar eventos
- Alterar configurações do calendário

**Por que precisamos:** Para que o assistente possa consultar sua agenda, informar seus compromissos do dia e verificar sua disponibilidade.

**Operações suportadas com este escopo:**

| Operação | Método | Descrição |
|----------|--------|-----------|
| Listar eventos | `calendar.list(date)` | Retorna eventos de uma data específica |
| Verificar disponibilidade | `calendar.freebusy(start, end)` | Consulta horários livres/ocupados |

---

#### 📅 calendar.events (Gerenciamento de Eventos)

**O que permite:**
- Criar novos eventos no calendário
- Atualizar eventos existentes (título, horário, descrição)
- Adicionar ou remover participantes
- Definir lembretes e notificações
- Configurar eventos recorrentes

**O que NÃO permite:**
- Deletar calendários inteiros
- Acessar calendários de outras pessoas sem permissão
- Modificar configurações gerais da conta

**Por que precisamos:** Para que o assistente possa criar reuniões, atualizar compromissos e ajudar você a organizar sua agenda de forma proativa.

**Operações suportadas com este escopo:**

| Operação | Método | Descrição |
|----------|--------|-----------|
| Criar evento | `calendar.create(event)` | Cria um novo evento |
| Atualizar evento | `calendar.update(id, event)` | Modifica evento existente |

---

### Comparação: Escopos Gmail vs Calendar

| Funcionalidade | Gmail | Calendar |
|----------------|-------|----------|
| Leitura | `gmail.readonly` | `calendar.readonly` |
| Criação | `gmail.compose` | `calendar.events` |
| Modificação | `gmail.modify` | `calendar.events` |
| Exclusão permanente | ❌ Não permitido | ❌ Não permitido |

> 💡 **Nota:** Assim como no Gmail, o assistente **não pode deletar** eventos permanentemente. Isso é uma proteção de segurança.

---

## Questões de Segurança: Suas Dúvidas Respondidas

### ❓ "É seguro dar acesso à minha agenda?"

**Sim, pelos mesmos motivos do Gmail:**

1. **Você controla o acesso:** Pode revogar a qualquer momento
2. **Permissões limitadas:** O assistente não pode deletar sua agenda
3. **Sem acesso à senha:** Sua senha do Google nunca é compartilhada
4. **Auditoria do Google:** O Google monitora e pode revogar apps maliciosos
5. **Tokens expiram:** O acesso precisa ser renovado periodicamente

---

### ❓ "O assistente pode ver TODOS os meus eventos?"

**Tecnicamente sim, mas na prática:**

- O assistente só consulta eventos quando você solicita
- Você pode ter múltiplos calendários e escolher quais compartilhar
- Os eventos não são armazenados permanentemente pelo OpenClaw
- Você pode ver exatamente quais consultas foram feitas nos logs

---

### ❓ "O assistente pode criar eventos sem minha permissão?"

**Não automaticamente:**

- O assistente sempre solicita confirmação antes de criar eventos
- Você revisa os detalhes (título, data, hora, participantes) antes de confirmar
- Nenhum evento é criado sem sua aprovação explícita

---

### ❓ "E se eu quiser remover o acesso depois?"

**Muito fácil! O processo é o mesmo do Gmail:**

1. Acesse: https://myaccount.google.com/permissions
2. Encontre "OpenClaw" na lista
3. Clique em "Remover acesso"
4. Pronto! O acesso ao Calendar é revogado imediatamente

> 📝 **Nota:** Remover o acesso ao OpenClaw revoga tanto Gmail quanto Calendar de uma vez, pois são permissões do mesmo app.

---

### ❓ "Eventos criados pelo assistente aparecem como criados por mim?"

**Sim:**

- Eventos criados via assistente aparecem como se você tivesse criado
- Participantes recebem convites normalmente
- Não há indicação de que foi criado via automação

---

## Passo a Passo: Configurando a Calendar API no Google Cloud

Como você já tem um projeto configurado do Módulo 3, agora só precisamos habilitar a Calendar API e adicionar os escopos necessários.

### Parte 1: Habilitar a Google Calendar API

#### Passo 1: Acessar o Google Cloud Console

1. Abra seu navegador
2. Acesse: **https://console.cloud.google.com**
3. Faça login com a mesma conta Google usada no Módulo 3
4. Certifique-se de que o projeto **"inbox-zero-workshop"** está selecionado no topo

> 💡 **Dica:** Se não estiver selecionado, clique no seletor de projetos e escolha "inbox-zero-workshop".

---

#### Passo 2: Acessar a Biblioteca de APIs

1. No menu lateral esquerdo, clique em **"APIs e serviços"**
2. Clique em **"Biblioteca"**

---

#### Passo 3: Buscar e Habilitar a Google Calendar API

1. Na barra de pesquisa, digite: **Google Calendar API**
2. Clique no resultado **"Google Calendar API"** (ícone do Calendar)
3. Na página da API, clique no botão **"Ativar"** ou **"Enable"**
4. Aguarde a ativação (alguns segundos)

**Confirmação:** Você verá a página de gerenciamento da Calendar API, indicando que está ativa.

---

### Parte 2: Adicionar Escopos do Calendar à Tela de Consentimento

#### Passo 4: Acessar Configuração OAuth

1. No menu lateral, clique em **"APIs e serviços"**
2. Clique em **"Tela de permissão OAuth"**
3. Clique em **"Editar app"**

---

#### Passo 5: Adicionar Escopos do Calendar

1. Avance até a seção **"Escopos"**
2. Clique em **"Adicionar ou remover escopos"**
3. Procure e marque os seguintes escopos:

| Escopo | Descrição |
|--------|-----------|
| `https://www.googleapis.com/auth/calendar.readonly` | Ver eventos |
| `https://www.googleapis.com/auth/calendar.events` | Gerenciar eventos |

4. Clique em **"Atualizar"**
5. Clique em **"Salvar e continuar"** até finalizar

---

### Parte 3: Verificar Credenciais Existentes

As credenciais OAuth que você criou no Módulo 3 já funcionam para o Calendar! Não é necessário criar novas credenciais.

#### Passo 6: Confirmar Credenciais

1. No menu lateral, clique em **"APIs e serviços"**
2. Clique em **"Credenciais"**
3. Verifique que a credencial **"OpenClaw Integration"** ainda existe
4. Se precisar ver o Client ID novamente, clique no nome da credencial

> 📝 **Nota:** O Client Secret só é mostrado uma vez. Se você perdeu, pode criar um novo clicando em "Adicionar chave secreta".

---

### Parte 4: Configurar no OpenClaw

#### Passo 7: Acessar Integrações no OpenClaw

1. Faça login no OpenClaw: https://openclaw.io
2. No menu lateral, clique em **"Integrations"**
3. Procure por **"Google Calendar"**

---

#### Passo 8: Configurar Credenciais (Se Necessário)

Se você já configurou as credenciais para o Gmail com a opção "Custom OAuth", o Calendar pode usar as mesmas credenciais automaticamente.

**Se precisar configurar manualmente:**

1. Clique no card do **Google Calendar**
2. Procure a opção **"Usar credenciais próprias"** ou **"Custom OAuth"**
3. Use as mesmas credenciais do Gmail:

| Campo | Valor |
|-------|-------|
| **Client ID** | O mesmo Client ID usado no Gmail |
| **Client Secret** | O mesmo Client Secret usado no Gmail |

4. Clique em **"Salvar"**

---

## Passo a Passo: Autorizando o Acesso ao Google Calendar

Agora vamos conectar seu Google Calendar ao OpenClaw. O processo é muito similar ao que você fez com o Gmail.

### Passo 1: Acessar Integrações no OpenClaw

1. Faça login no OpenClaw: https://openclaw.io
2. No menu lateral, clique em **"Integrations"** ou **"Integrações"**
3. Procure por **"Google Calendar"** na lista de integrações disponíveis

> 💡 **Dica:** Se você já conectou o Gmail, o Google Calendar pode aparecer próximo na lista.

---

### Passo 2: Iniciar Conexão com Google Calendar

1. Clique no card do **Google Calendar**
2. Clique no botão **"Connect"** ou **"Conectar"**

> 💡 **Dica:** Use a mesma conta Google que você conectou para o Gmail. Isso mantém suas integrações consistentes.

---

### Passo 3: Selecionar sua Conta Google

Uma nova janela (popup) será aberta pelo Google:

1. Você verá a lista de contas Google logadas no navegador
2. **Selecione a mesma conta** que você usou para o Gmail
3. Se a conta não aparecer, clique em **"Usar outra conta"**

> ⚠️ **Importante:** Para melhor experiência, use a mesma conta do Gmail. Assim o assistente pode correlacionar emails com eventos da agenda.

---

### Passo 4: Revisar as Permissões Solicitadas

O Google mostrará uma tela detalhando as permissões que o OpenClaw está solicitando:

**Você verá algo como:**

```
OpenClaw quer acessar sua Conta do Google

Isso permitirá que OpenClaw:

✓ Ver e baixar todos os calendários que você pode acessar usando o Google Agenda
✓ Ver, editar, compartilhar e excluir permanentemente todos os calendários que você pode acessar usando o Google Agenda
```

**Revise cada permissão:**

| Permissão Exibida | Escopo Técnico | Necessário? |
|-------------------|----------------|-------------|
| Ver calendários | calendar.readonly | ✅ Sim |
| Editar eventos | calendar.events | ✅ Sim |

> 📝 **Nota:** A mensagem do Google pode parecer ampla ("excluir permanentemente"), mas o OpenClaw não implementa essa funcionalidade. O assistente apenas lê e cria/atualiza eventos.

---

### Passo 5: Autorizar o Acesso

1. Após revisar as permissões, clique em **"Permitir"** ou **"Allow"**
2. Aguarde o redirecionamento de volta ao OpenClaw

> 📝 **Nota:** Se você clicar em "Cancelar", a integração não será configurada e você precisará começar novamente.

---

### Passo 6: Confirmar Conexão no OpenClaw

Após a autorização, você será redirecionado de volta ao OpenClaw:

1. Verifique se aparece uma mensagem de **sucesso**
2. O status do Google Calendar deve mudar para **"Connected"** ou **"Conectado"**
3. Você pode ver um ícone verde indicando conexão ativa

---

### Passo 7: Vincular ao seu Agente

Agora precisamos habilitar o Google Calendar no seu assistente:

1. No menu lateral, clique em **"Agents"**
2. Clique no seu agente **"Assistente Inbox Zero"**
3. Procure a seção **"Integrations"** ou **"Integrações"**
4. Marque a opção **"Google Calendar"** como ativa
5. Clique em **"Save"** ou **"Salvar"**

---

## Testando a Integração

Vamos verificar se o Google Calendar está funcionando corretamente com seu assistente.

### Teste 1: Verificar Acesso Básico

1. Acesse a área de chat do seu agente
2. Digite:

```
Você consegue acessar meu Google Calendar?
```

**Resposta esperada:** O assistente deve confirmar que tem acesso ao seu calendário.

---

### Teste 2: Consultar Agenda de Hoje

Digite:

```
Quais são meus compromissos de hoje?
```

**Resposta esperada:** O assistente deve listar os eventos do dia atual, ou informar que não há eventos agendados.

---

### Teste 3: Verificar Disponibilidade

Digite:

```
Estou livre amanhã às 14h?
```

**Resposta esperada:** O assistente deve verificar sua agenda e informar se o horário está livre ou ocupado.

---

### Teste 4: Consultar Evento Específico

Se você tem eventos agendados, digite:

```
Me conte mais sobre minha próxima reunião
```

**Resposta esperada:** O assistente deve mostrar detalhes do próximo evento (título, horário, participantes, local).

---

## Verificação: Google Calendar Está Integrado?

Use este checklist para confirmar que tudo está funcionando:

### ✅ Checklist de Validação

**Google Cloud Console:**
- [ ] Acessei o projeto "inbox-zero-workshop" existente
- [ ] Habilitei a Google Calendar API
- [ ] Adicionei os escopos do Calendar à tela de consentimento
- [ ] Confirmei que as credenciais OAuth existentes funcionam

**OpenClaw:**
- [ ] Configurei a integração Google Calendar (usando mesmas credenciais do Gmail)
- [ ] Autorizei o acesso via tela de consentimento
- [ ] Confirmei que o status está "Conectado"
- [ ] Habilitei Google Calendar no meu agente

**Testes:**
- [ ] Testei acesso básico ao Calendar
- [ ] Testei consulta de agenda de hoje
- [ ] Testei verificação de disponibilidade

---

## Fluxo Visual da Autorização OAuth para Calendar

Para referência, aqui está o fluxo completo:

```
┌──────────────────────────────────────────────────────────────────┐
│              FLUXO DE AUTORIZAÇÃO OAUTH - CALENDAR               │
└──────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │  OpenClaw   │
    │ (Seu Agent) │
    └──────┬──────┘
           │
           │ 1. Você clica em "Conectar Google Calendar"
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
           │    (calendar.readonly + calendar.events)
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
    │ Calendar API│
    └─────────────┘
```

---

## Operações Disponíveis com a Integração

Após conectar o Google Calendar, seu assistente pode realizar as seguintes operações:

### Operações de Leitura (calendar.readonly)

| Operação | Comando de Exemplo | Descrição |
|----------|-------------------|-----------|
| Listar eventos do dia | "Qual minha agenda de hoje?" | Retorna todos os eventos do dia |
| Listar eventos de uma data | "O que tenho na sexta-feira?" | Eventos de data específica |
| Verificar disponibilidade | "Estou livre às 15h?" | Consulta horários livres |
| Detalhes de evento | "Detalhes da reunião das 10h" | Informações completas do evento |

### Operações de Escrita (calendar.events)

| Operação | Comando de Exemplo | Descrição |
|----------|-------------------|-----------|
| Criar evento | "Agende reunião com João amanhã às 14h" | Cria novo evento |
| Atualizar evento | "Mude a reunião das 14h para 15h" | Modifica evento existente |
| Adicionar participante | "Adicione Maria na reunião de amanhã" | Inclui participante |

> ⚠️ **Lembre-se:** O assistente sempre pedirá confirmação antes de criar ou modificar eventos.

---

## Criando Eventos via Comando

Uma das funcionalidades mais poderosas da integração com o Google Calendar é a capacidade de criar novos eventos diretamente através de comandos de texto ou voz. Você não precisa abrir o calendário manualmente — basta pedir ao assistente!

### Como Funciona a Criação de Eventos

O assistente interpreta seu comando em linguagem natural, extrai as informações relevantes (data, hora, título, participantes) e prepara o evento para criação.

```
┌─────────────────────────────────────────────────────────────────┐
│              FLUXO DE CRIAÇÃO DE EVENTO                         │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │    Você     │
    │  (Comando)  │
    └──────┬──────┘
           │
           │ 1. "Agende reunião com Maria amanhã às 14h"
           ▼
    ┌─────────────┐
    │ Assistente  │
    │  (Gemini)   │
    └──────┬──────┘
           │
           │ 2. Extrai: participante=Maria, data=amanhã, hora=14:00
           ▼
    ┌─────────────┐
    │  Verifica   │
    │Disponibilid.│
    └──────┬──────┘
           │
           │ 3. Consulta calendar.freebusy(14:00-15:00)
           ▼
    ┌─────────────┐
    │  Solicita   │
    │ Confirmação │
    └──────┬──────┘
           │
           │ 4. "Criar reunião com Maria amanhã 14h-15h?"
           ▼
    ┌─────────────┐
    │    Você     │
    │  Confirma   │
    └──────┬──────┘
           │
           │ 5. "Sim, pode criar"
           ▼
    ┌─────────────┐
    │   Evento    │
    │   Criado!   │
    └─────────────┘
```

### Exemplos de Comandos para Criar Eventos

O assistente entende diversos formatos de comando. Aqui estão exemplos práticos:

#### Comandos Básicos

| Comando | Resultado |
|---------|-----------|
| "Agende reunião amanhã às 10h" | Evento de 1h amanhã às 10:00 |
| "Crie um evento para sexta às 15h" | Evento de 1h na sexta às 15:00 |
| "Marque uma call para segunda às 9h" | Evento de 1h na segunda às 09:00 |

#### Comandos com Participantes

| Comando | Resultado |
|---------|-----------|
| "Agende reunião com João amanhã às 14h" | Evento com João como participante |
| "Marque call com Maria e Carlos na quinta às 11h" | Evento com 2 participantes |
| "Crie reunião de equipe para sexta às 16h" | Evento com título "Reunião de Equipe" |

#### Comandos com Duração Específica

| Comando | Resultado |
|---------|-----------|
| "Agende reunião de 30 minutos amanhã às 10h" | Evento de 10:00-10:30 |
| "Crie evento de 2 horas na quarta às 14h" | Evento de 14:00-16:00 |
| "Marque almoço de 1h30 para sexta ao meio-dia" | Evento de 12:00-13:30 |

#### Comandos com Local

| Comando | Resultado |
|---------|-----------|
| "Agende reunião na Sala 3 amanhã às 10h" | Evento com local "Sala 3" |
| "Crie call no Google Meet para quinta às 15h" | Evento com link do Meet |
| "Marque café no Starbucks Centro para sexta às 9h" | Evento com local específico |

### Formato de Resposta do Assistente

Quando você solicita a criação de um evento, o assistente responde com os detalhes para confirmação:

```
📅 **Criar novo evento?**

---

**📌 Título:** Reunião com Maria
**📅 Data:** Terça-feira, 21/01/2024
**🕐 Horário:** 14:00 - 15:00 (1 hora)
**👥 Participantes:** Maria Santos
**📍 Local:** Google Meet (link será gerado)

---

✅ Horário está **disponível** na sua agenda.

---

**Confirma a criação deste evento?**

[✅ Sim, criar] [✏️ Modificar] [❌ Cancelar]
```

### Fluxo de Confirmação

O assistente **sempre** solicita sua confirmação antes de criar qualquer evento. Isso garante que:

1. ✅ Você revise os detalhes antes da criação
2. ✅ Erros de interpretação sejam corrigidos
3. ✅ Nenhum evento seja criado acidentalmente
4. ✅ Você mantenha controle total da sua agenda

#### Opções de Resposta

| Resposta | Ação |
|----------|------|
| "Sim" / "Confirma" / "Pode criar" | Evento é criado |
| "Não" / "Cancela" | Criação é cancelada |
| "Mude para 15h" / "Adicione João" | Assistente ajusta e pede nova confirmação |

### Exemplo Completo de Interação

```
👤 Você: Agende uma reunião de alinhamento com a equipe de produto 
         para quinta-feira às 10h, duração de 1 hora

🤖 Assistente: 
📅 **Criar novo evento?**

**📌 Título:** Reunião de Alinhamento
**📅 Data:** Quinta-feira, 23/01/2024
**🕐 Horário:** 10:00 - 11:00 (1 hora)
**👥 Participantes:** Equipe de Produto
**📍 Local:** A definir

✅ Horário está **disponível** na sua agenda.

**Confirma a criação deste evento?**

---

👤 Você: Sim, mas adicione que será no Google Meet

🤖 Assistente:
✅ **Evento criado com sucesso!**

📅 Reunião de Alinhamento
🗓️ Quinta-feira, 23/01/2024 às 10:00
⏱️ Duração: 1 hora
📍 Google Meet: https://meet.google.com/xxx-yyyy-zzz

Os participantes receberão o convite por email.
```

---

## Detecção de Conflitos e Alertas

Uma funcionalidade essencial do assistente é a **detecção automática de conflitos de horário**. Antes de criar qualquer evento, o sistema verifica sua agenda e alerta sobre possíveis sobreposições.

### Como Funciona a Detecção de Conflitos

```
┌─────────────────────────────────────────────────────────────────┐
│              FLUXO DE DETECÇÃO DE CONFLITOS                     │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │  Comando de │
    │   Criação   │
    └──────┬──────┘
           │
           │ "Agende reunião amanhã às 14h"
           ▼
    ┌─────────────┐
    │  Consulta   │
    │  Freebusy   │
    └──────┬──────┘
           │
           ├──────────────────────────────────┐
           │                                  │
           ▼                                  ▼
    ┌─────────────┐                    ┌─────────────┐
    │  Horário    │                    │  Horário    │
    │   LIVRE     │                    │  OCUPADO    │
    └──────┬──────┘                    └──────┬──────┘
           │                                  │
           │                                  │
           ▼                                  ▼
    ┌─────────────┐                    ┌─────────────┐
    │  Solicita   │                    │   ALERTA    │
    │ Confirmação │                    │ de Conflito │
    └─────────────┘                    └──────┬──────┘
                                              │
                                              ▼
                                       ┌─────────────┐
                                       │  Sugere     │
                                       │Alternativas │
                                       └─────────────┘
```

### Tipos de Conflitos Detectados

O assistente identifica diferentes tipos de conflitos:

| Tipo de Conflito | Descrição | Severidade |
|------------------|-----------|------------|
| **Sobreposição Total** | Evento no mesmo horário exato | 🔴 Alta |
| **Sobreposição Parcial** | Eventos que se cruzam parcialmente | 🟠 Média |
| **Eventos Consecutivos** | Sem intervalo entre reuniões | 🟡 Baixa |
| **Dia Sobrecarregado** | Muitas reuniões no mesmo dia | 🟡 Baixa |

### Exemplo de Alerta de Conflito

Quando você tenta criar um evento em horário ocupado:

```
👤 Você: Agende reunião com fornecedor amanhã às 14h

🤖 Assistente:
⚠️ **Conflito de horário detectado!**

---

O horário solicitado **não está disponível**:

**📅 Evento existente:**
- **Título:** 1:1 com Gestor
- **Horário:** 14:00 - 15:00
- **Participante:** João Silva

**📅 Evento solicitado:**
- **Título:** Reunião com Fornecedor
- **Horário:** 14:00 - 15:00

**Sobreposição:** 1 hora (conflito total)

---

### 🔄 Horários alternativos disponíveis:

| Opção | Horário | Status |
|-------|---------|--------|
| 1 | 11:00 - 12:00 | ✅ Livre |
| 2 | 15:00 - 16:00 | ✅ Livre |
| 3 | 16:00 - 17:00 | ✅ Livre |

---

**O que você prefere?**
- Escolher um horário alternativo
- Criar mesmo assim (eventos sobrepostos)
- Cancelar a criação
```

### Opções ao Detectar Conflito

Quando um conflito é detectado, você tem as seguintes opções:

| Opção | Descrição | Quando usar |
|-------|-----------|-------------|
| **Escolher alternativa** | Aceitar um dos horários sugeridos | Quando a flexibilidade é possível |
| **Criar mesmo assim** | Criar evento sobreposto | Quando precisa estar em dois lugares (raro) |
| **Cancelar** | Não criar o evento | Quando precisa repensar a agenda |
| **Reagendar existente** | Mover o evento conflitante | Quando o novo evento tem prioridade |

### Exemplo de Resolução de Conflito

```
👤 Você: Use o horário das 15h

🤖 Assistente:
📅 **Criar novo evento?**

**📌 Título:** Reunião com Fornecedor
**📅 Data:** Terça-feira, 21/01/2024
**🕐 Horário:** 15:00 - 16:00 (1 hora)

✅ Horário está **disponível** na sua agenda.

**Confirma a criação deste evento?**

---

👤 Você: Sim

🤖 Assistente:
✅ **Evento criado com sucesso!**

📅 Reunião com Fornecedor
🗓️ Terça-feira, 21/01/2024 às 15:00
⏱️ Duração: 1 hora

💡 Você tem o 1:1 com Gestor logo antes (14:00-15:00).
   Considere um intervalo de 5-10 minutos entre as reuniões.
```

### Verificação Proativa de Conflitos

Você também pode pedir ao assistente para verificar conflitos existentes na sua agenda:

**Comandos para verificar conflitos:**

| Comando | Ação |
|---------|------|
| "Tenho conflitos na minha agenda?" | Analisa toda a semana |
| "Verificar sobreposições de hoje" | Analisa apenas hoje |
| "Há eventos conflitantes amanhã?" | Analisa dia específico |
| "/conflitos" | Comando rápido para análise |

**Exemplo de resposta:**

```
🤖 Assistente:
🔍 **Análise de conflitos - Esta semana**

---

### ⚠️ 1 conflito encontrado:

**Quarta-feira, 22/01:**

| Evento 1 | Evento 2 | Sobreposição |
|----------|----------|--------------|
| Planning (11:00-12:00) | Call Fornecedor (11:00-11:30) | 30 min |

**💡 Sugestão:** Reagendar a call para 10:00 ou 14:00

---

### ✅ Demais dias sem conflitos

📊 **Resumo:**
- Dias analisados: 5
- Conflitos críticos: 1
- Alertas: 0

Quer que eu ajude a resolver o conflito de quarta-feira?
```

### Alertas Inteligentes

O assistente também fornece alertas preventivos:

| Situação | Alerta |
|----------|--------|
| Reuniões consecutivas | "⚠️ Você tem 3 reuniões seguidas sem intervalo" |
| Dia muito cheio | "⚠️ Você já tem 6 horas de reuniões amanhã" |
| Horário fora do expediente | "⚠️ Este horário é fora do seu expediente habitual" |
| Conflito com bloqueio | "⚠️ Este horário está marcado como 'Foco' na sua agenda" |

---

## Boas Práticas para Criação de Eventos

### ✅ Recomendações

1. **Seja específico com datas e horários:**
   - ✅ "Amanhã às 14h" 
   - ❌ "Em breve" ou "quando der"

2. **Inclua duração quando diferente de 1 hora:**
   - ✅ "Reunião de 30 minutos"
   - ❌ Assumir que o assistente sabe a duração

3. **Mencione participantes importantes:**
   - ✅ "Reunião com Maria e João"
   - ❌ "Reunião com a galera"

4. **Especifique o local quando relevante:**
   - ✅ "No Google Meet" ou "Na Sala 3"
   - ❌ Deixar sem local para reuniões presenciais

5. **Revise sempre antes de confirmar:**
   - ✅ Ler os detalhes apresentados
   - ❌ Confirmar automaticamente sem verificar

### ⚠️ Limitações

| Limitação | Descrição |
|-----------|-----------|
| Eventos recorrentes | Criação de séries requer configuração manual |
| Múltiplos calendários | Eventos são criados no calendário principal |
| Convites externos | Participantes precisam ter email válido |
| Anexos | Não é possível adicionar anexos via comando |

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

---

#### "Erro: Acesso negado" ou "Access Denied"

**Sintomas:**
- Autorização falha após clicar em "Permitir"
- Mensagem de acesso negado

**Soluções:**

1. **Verificar se a conta tem restrições:**
   - Contas de trabalho/escola podem bloquear apps externos
   - Tente com uma conta Google pessoal

2. **Verificar se o Calendar está ativo:**
   - Acesse: https://calendar.google.com
   - Confirme que o calendário está funcionando

3. **Limpar cache e cookies:**
   - Limpe dados do navegador
   - Tente o processo novamente

---

### 📅 Problemas de Acesso à Agenda

#### "Assistente não consegue ver meus eventos"

**Sintomas:**
- Integração mostra "Conectado"
- Mas assistente diz que não tem acesso ou não encontra eventos

**Soluções:**

1. **Verificar se Google Calendar está habilitado no agente:**
   - Vá nas configurações do agente
   - Confirme que Google Calendar está marcado como ativo

2. **Verificar se há eventos no calendário principal:**
   - O assistente acessa o calendário principal por padrão
   - Eventos em calendários secundários podem não aparecer

3. **Reconectar a integração:**
   - Desconecte e conecte novamente
   - Às vezes o token precisa ser renovado

---

#### "Só vejo alguns eventos, não todos"

**Sintomas:**
- Assistente mostra menos eventos do que esperado
- Eventos de calendários secundários não aparecem

**Explicação:**
- Por padrão, o assistente pode acessar apenas o calendário principal
- Calendários compartilhados ou secundários podem ter acesso limitado

**Soluções:**

1. **Especificar o calendário:**
   - "Mostre eventos do meu calendário de trabalho"

2. **Verificar configurações de compartilhamento:**
   - Alguns calendários podem ter restrições de visibilidade

---

#### "Erro ao criar evento"

**Sintomas:**
- Assistente confirma criação mas evento não aparece
- Mensagem de erro ao tentar criar

**Soluções:**

1. **Verificar se o escopo calendar.events está autorizado:**
   - Reconecte a integração se necessário
   - Confirme que autorizou todas as permissões

2. **Verificar formato da data/hora:**
   - Use formatos claros: "amanhã às 14h", "sexta-feira às 10:00"
   - Evite ambiguidades

3. **Verificar conflitos:**
   - O assistente pode alertar sobre conflitos
   - Confirme se deseja criar mesmo assim

---

### 📞 Ainda com Problemas?

Se nenhuma das soluções acima resolveu seu problema:

1. **Documente o erro:**
   - Tire screenshot da mensagem de erro
   - Anote qual passo estava executando
   - Identifique qual conta Google está usando

2. **Recursos de ajuda:**
   - Documentação OpenClaw: https://docs.openclaw.io
   - Suporte Google Calendar: https://support.google.com/calendar
   - Email: support@openclaw.io

3. **Durante o workshop:**
   - Levante a mão para o instrutor
   - Use o chat de suporte da sessão

---

## Próximos Passos

Agora que seu Google Calendar está conectado ao assistente, no **Módulo 8** vamos:

1. Criar prompts otimizados para análise de agenda
2. Configurar sugestões inteligentes de horários
3. Integrar detecção de reuniões mencionadas em emails

---

## Resumo do Módulo

| Item | Status |
|------|--------|
| Escopos OAuth do Calendar compreendidos | ✅ |
| Diferença entre readonly e events entendida | ✅ |
| Questões de segurança esclarecidas | ✅ |
| Autorização OAuth realizada | ✅ |
| Google Calendar conectado ao OpenClaw | ✅ |
| Google Calendar habilitado no agente | ✅ |
| Testes de integração realizados | ✅ |
| Criação de eventos via comando aprendida | ✅ |
| Detecção de conflitos compreendida | ✅ |
| Fluxo de confirmação entendido | ✅ |

**Parabéns!** Você completou o Módulo 7 e seu assistente agora pode acessar e gerenciar sua agenda de forma segura!

---

## Referências Rápidas

- **Gerenciar permissões Google:** https://myaccount.google.com/permissions
- **Segurança da conta Google:** https://myaccount.google.com/security
- **Google Calendar:** https://calendar.google.com
- **Documentação Calendar API:** https://developers.google.com/calendar/api
- **OpenClaw:** https://openclaw.io

---

## Glossário Técnico

| Termo | Definição |
|-------|-----------|
| **OAuth 2.0** | Protocolo de autorização que permite acesso seguro sem compartilhar senha |
| **Escopo** | Permissão específica que define o que um app pode fazer |
| **calendar.readonly** | Escopo que permite apenas leitura de eventos |
| **calendar.events** | Escopo que permite criar e modificar eventos |
| **Token** | Credencial temporária que substitui a senha para acesso |
| **Freebusy** | Consulta de disponibilidade (horários livres/ocupados) |

---

*Validates: Requirements 10.1, 10.3, 10.5, 10.6*
