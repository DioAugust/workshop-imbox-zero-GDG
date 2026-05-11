# Links e Documentação Oficial

Este documento reúne todos os links para documentação oficial das tecnologias utilizadas no workshop "Inbox Zero com IA".

---

## Índice

1. [OpenClaw](#openclaw)
2. [Google Gemini](#google-gemini)
3. [Gmail API](#gmail-api)
4. [Google Calendar API](#google-calendar-api)
5. [Telegram Bot API](#telegram-bot-api)
6. [OAuth 2.0 e Autenticação](#oauth-20-e-autenticação)
7. [Recursos Adicionais](#recursos-adicionais)

---

## OpenClaw

A plataforma OpenClaw é o coração do nosso assistente, orquestrando todas as integrações e automações.

### Documentação Principal

| Recurso | Link | Descrição |
|---------|------|-----------|
| **Documentação Oficial** | https://docs.openclaw.io | Guia completo da plataforma |
| **Guia de Início Rápido** | https://docs.openclaw.io/quickstart | Primeiros passos com OpenClaw |
| **Referência da API** | https://docs.openclaw.io/api | Documentação técnica da API |
| **Exemplos e Templates** | https://docs.openclaw.io/examples | Configurações de exemplo |

### Tópicos Específicos

| Tópico | Link | Quando Usar |
|--------|------|-------------|
| Configuração de Agentes | https://docs.openclaw.io/agents | Criar e configurar agentes de IA |
| Integrações | https://docs.openclaw.io/integrations | Conectar serviços externos |
| Triggers e Automações | https://docs.openclaw.io/triggers | Configurar rotinas automatizadas |
| Webhooks | https://docs.openclaw.io/webhooks | Receber eventos externos |
| Variáveis de Ambiente | https://docs.openclaw.io/environment | Gerenciar credenciais com segurança |

### Recursos de Suporte

| Recurso | Link | Descrição |
|---------|------|-----------|
| Changelog | https://docs.openclaw.io/changelog | Novidades e atualizações |
| Status da Plataforma | https://status.openclaw.io | Verificar disponibilidade |
| Suporte | https://support.openclaw.io | Central de ajuda |

---

## Google Gemini

O Gemini é o modelo de linguagem que dá inteligência ao nosso assistente.

### Documentação Principal

| Recurso | Link | Descrição |
|---------|------|-----------|
| **Google AI Studio** | https://aistudio.google.com | Interface para testar e criar prompts |
| **Documentação Gemini API** | https://ai.google.dev/docs | Guia completo da API |
| **Referência da API** | https://ai.google.dev/api | Especificação técnica |
| **Modelos Disponíveis** | https://ai.google.dev/models | Lista de modelos Gemini |

### Guias de Desenvolvimento

| Tópico | Link | Quando Usar |
|--------|------|-------------|
| Início Rápido | https://ai.google.dev/tutorials/quickstart | Primeiros passos com Gemini |
| Boas Práticas de Prompts | https://ai.google.dev/docs/prompt_best_practices | Criar prompts efetivos |
| Cookbook | https://ai.google.dev/gemini-api/cookbook | Receitas e exemplos práticos |
| Segurança e Filtros | https://ai.google.dev/docs/safety_setting_gemini | Configurar filtros de conteúdo |

### Recursos Técnicos

| Recurso | Link | Descrição |
|---------|------|-----------|
| Limites e Quotas | https://ai.google.dev/pricing | Informações de uso e limites |
| SDKs e Bibliotecas | https://ai.google.dev/tutorials | SDKs para diferentes linguagens |
| Exemplos de Código | https://github.com/google-gemini | Repositório oficial no GitHub |
| Playground | https://aistudio.google.com/app/prompts | Testar prompts interativamente |

### Modelos Recomendados para o Workshop

| Modelo | Uso Recomendado | Características |
|--------|-----------------|-----------------|
| `gemini-1.5-flash` | Uso geral, respostas rápidas | Rápido, econômico |
| `gemini-1.5-pro` | Tarefas complexas | Mais capacidade, maior custo |
| `gemini-1.0-pro` | Compatibilidade | Modelo estável |

---

## Gmail API

A Gmail API permite que o assistente leia e gerencie seus emails.

### Documentação Principal

| Recurso | Link | Descrição |
|---------|------|-----------|
| **Documentação Oficial** | https://developers.google.com/gmail/api | Guia completo da API |
| **Referência da API** | https://developers.google.com/gmail/api/reference/rest | Especificação REST |
| **Guias de Início** | https://developers.google.com/gmail/api/guides | Tutoriais passo a passo |
| **Console de APIs** | https://console.cloud.google.com/apis | Gerenciar credenciais |

### Operações Principais

| Operação | Link | Descrição |
|----------|------|-----------|
| Listar Mensagens | https://developers.google.com/gmail/api/reference/rest/v1/users.messages/list | Buscar emails |
| Ler Mensagem | https://developers.google.com/gmail/api/reference/rest/v1/users.messages/get | Obter conteúdo do email |
| Criar Rascunho | https://developers.google.com/gmail/api/reference/rest/v1/users.drafts/create | Criar rascunho de resposta |
| Modificar Labels | https://developers.google.com/gmail/api/reference/rest/v1/users.messages/modify | Organizar emails |
| Enviar Email | https://developers.google.com/gmail/api/reference/rest/v1/users.messages/send | Enviar mensagens |

### Escopos OAuth Necessários

| Escopo | Permissão | Quando Usar |
|--------|-----------|-------------|
| `gmail.readonly` | Leitura de emails | Resumos e listagem |
| `gmail.compose` | Criar rascunhos | Sugestões de resposta |
| `gmail.modify` | Modificar emails | Marcar como lido, labels |
| `gmail.send` | Enviar emails | Envio automático (avançado) |

### Recursos Adicionais

| Recurso | Link | Descrição |
|---------|------|-----------|
| Exemplos de Código | https://developers.google.com/gmail/api/quickstart | Quickstarts em várias linguagens |
| Filtros de Busca | https://developers.google.com/gmail/api/guides/filtering | Sintaxe de busca avançada |
| Batch Requests | https://developers.google.com/gmail/api/guides/batch | Otimizar múltiplas requisições |
| Push Notifications | https://developers.google.com/gmail/api/guides/push | Notificações em tempo real |

---

## Google Calendar API

A Calendar API permite gerenciar sua agenda através do assistente.

### Documentação Principal

| Recurso | Link | Descrição |
|---------|------|-----------|
| **Documentação Oficial** | https://developers.google.com/calendar/api | Guia completo da API |
| **Referência da API** | https://developers.google.com/calendar/api/v3/reference | Especificação REST |
| **Guias de Início** | https://developers.google.com/calendar/api/guides/overview | Tutoriais passo a passo |
| **Console de APIs** | https://console.cloud.google.com/apis | Gerenciar credenciais |

### Operações Principais

| Operação | Link | Descrição |
|----------|------|-----------|
| Listar Eventos | https://developers.google.com/calendar/api/v3/reference/events/list | Buscar eventos |
| Criar Evento | https://developers.google.com/calendar/api/v3/reference/events/insert | Agendar reuniões |
| Atualizar Evento | https://developers.google.com/calendar/api/v3/reference/events/update | Modificar eventos |
| Verificar Disponibilidade | https://developers.google.com/calendar/api/v3/reference/freebusy/query | Horários livres |
| Deletar Evento | https://developers.google.com/calendar/api/v3/reference/events/delete | Cancelar eventos |

### Escopos OAuth Necessários

| Escopo | Permissão | Quando Usar |
|--------|-----------|-------------|
| `calendar.readonly` | Leitura de eventos | Consultar agenda |
| `calendar.events` | Gerenciar eventos | Criar/editar eventos |
| `calendar` | Acesso completo | Todas as operações |

### Recursos Adicionais

| Recurso | Link | Descrição |
|---------|------|-----------|
| Exemplos de Código | https://developers.google.com/calendar/api/quickstart | Quickstarts em várias linguagens |
| Eventos Recorrentes | https://developers.google.com/calendar/api/concepts/events-calendars | Configurar repetições |
| Fusos Horários | https://developers.google.com/calendar/api/concepts/events-calendars#time_zones | Gerenciar timezones |
| Notificações | https://developers.google.com/calendar/api/guides/push | Push notifications |

---

## Telegram Bot API

A Telegram Bot API é a interface de chat do nosso assistente.

### Documentação Principal

| Recurso | Link | Descrição |
|---------|------|-----------|
| **Documentação Oficial** | https://core.telegram.org/bots | Guia completo de bots |
| **Referência da API** | https://core.telegram.org/bots/api | Especificação da API |
| **BotFather** | https://t.me/botfather | Criar e gerenciar bots |
| **Exemplos** | https://core.telegram.org/bots/samples | Código de exemplo |

### Recursos Essenciais

| Tópico | Link | Descrição |
|--------|------|-----------|
| Criar Bot | https://core.telegram.org/bots#how-do-i-create-a-bot | Passo a passo |
| Webhooks | https://core.telegram.org/bots/webhooks | Configurar webhooks |
| Comandos | https://core.telegram.org/bots/features#commands | Definir comandos |
| Inline Keyboards | https://core.telegram.org/bots/features#inline-keyboards | Botões interativos |

### Métodos Principais

| Método | Link | Uso |
|--------|------|-----|
| sendMessage | https://core.telegram.org/bots/api#sendmessage | Enviar mensagens |
| getUpdates | https://core.telegram.org/bots/api#getupdates | Receber mensagens |
| setWebhook | https://core.telegram.org/bots/api#setwebhook | Configurar webhook |
| getMe | https://core.telegram.org/bots/api#getme | Informações do bot |

---

## OAuth 2.0 e Autenticação

Documentação sobre autenticação segura com serviços Google.

### Documentação Principal

| Recurso | Link | Descrição |
|---------|------|-----------|
| **Visão Geral OAuth 2.0** | https://developers.google.com/identity/protocols/oauth2 | Conceitos fundamentais |
| **OAuth para Apps Web** | https://developers.google.com/identity/protocols/oauth2/web-server | Fluxo de autorização |
| **Escopos Disponíveis** | https://developers.google.com/identity/protocols/oauth2/scopes | Lista de permissões |
| **Console de Credenciais** | https://console.cloud.google.com/apis/credentials | Gerenciar credenciais |

### Guias de Implementação

| Tópico | Link | Quando Usar |
|--------|------|-------------|
| Criar Credenciais | https://developers.google.com/workspace/guides/create-credentials | Configurar OAuth |
| Verificação de App | https://support.google.com/cloud/answer/9110914 | Publicar aplicação |
| Refresh Tokens | https://developers.google.com/identity/protocols/oauth2/web-server#offline | Manter acesso |
| Revogar Acesso | https://developers.google.com/identity/protocols/oauth2/web-server#tokenrevoke | Desconectar |

---

## Recursos Adicionais

### Ferramentas de Desenvolvimento

| Ferramenta | Link | Uso |
|------------|------|-----|
| Google Cloud Console | https://console.cloud.google.com | Gerenciar projetos e APIs |
| API Explorer | https://developers.google.com/apis-explorer | Testar APIs interativamente |
| OAuth Playground | https://developers.google.com/oauthplayground | Testar fluxos OAuth |
| Postman | https://www.postman.com | Testar requisições HTTP |

### Status e Monitoramento

| Serviço | Link | Descrição |
|---------|------|-----------|
| Google Cloud Status | https://status.cloud.google.com | Status dos serviços Google |
| Google Workspace Status | https://www.google.com/appsstatus | Status do Gmail/Calendar |
| Telegram Status | https://downdetector.com/status/telegram | Status do Telegram |

---

## Dicas de Uso da Documentação

### Para Iniciantes

1. **Comece pelos Quickstarts:** Cada API tem um guia de início rápido
2. **Use o API Explorer:** Teste chamadas sem escrever código
3. **Consulte os Exemplos:** Código pronto para adaptar

### Para Usuários Intermediários

1. **Leia os Guias Conceituais:** Entenda a arquitetura
2. **Explore os Cookbooks:** Receitas para casos comuns

### Para Usuários Avançados

1. **Consulte a Referência da API:** Detalhes técnicos completos
2. **Acompanhe o Changelog:** Novidades e breaking changes

---

## Checklist de Bookmarks Essenciais

Salve estes links para acesso rápido:

- [ ] https://docs.openclaw.io - Documentação OpenClaw
- [ ] https://aistudio.google.com - Google AI Studio (Gemini)
- [ ] https://console.cloud.google.com - Google Cloud Console
- [ ] https://developers.google.com/gmail/api - Gmail API
- [ ] https://developers.google.com/calendar/api - Calendar API
- [ ] https://core.telegram.org/bots/api - Telegram Bot API
- [ ] https://t.me/botfather - BotFather (criar bots)

---

*Validates: Requirements 15.4, 15.5*
