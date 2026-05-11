# FAQ - Perguntas Frequentes

Este documento reúne as perguntas mais comuns sobre o Assistente Inbox Zero, organizadas por categoria.

---

## Índice

1. [Configuração Inicial](#configuração-inicial)
2. [Integrações](#integrações)
3. [Funcionalidades de Email](#funcionalidades-de-email)
4. [Funcionalidades de Agenda](#funcionalidades-de-agenda)
5. [Rotinas Automatizadas](#rotinas-automatizadas)
6. [Interface de Chat](#interface-de-chat)
7. [Segurança e Privacidade](#segurança-e-privacidade)
8. [Problemas Técnicos](#problemas-técnicos)

---

## Configuração Inicial

### ❓ Preciso saber programar para usar o assistente?

**Não.** O workshop foi projetado para pessoas sem conhecimento de programação. Todas as configurações são feitas através de interfaces visuais e arquivos de configuração simples (YAML).

---

### ❓ Quanto custa usar o OpenClaw?

O OpenClaw oferece um plano gratuito que é suficiente para uso pessoal. Planos pagos oferecem mais recursos e maior volume de processamento. Consulte https://openclaw.io/pricing para detalhes atualizados.

---

### ❓ Quanto custa usar o Gemini?

O Google oferece uma quota gratuita generosa para a API do Gemini. Para uso pessoal típico (algumas centenas de requisições por dia), o plano gratuito é suficiente. Consulte https://ai.google.dev/pricing para limites atuais.

---

### ❓ Posso usar com conta Google Workspace (corporativa)?

**Sim**, mas pode haver restrições dependendo das políticas da sua organização. Verifique com seu administrador de TI se:
- APIs externas são permitidas
- OAuth para aplicativos de terceiros está habilitado
- Não há bloqueios de firewall

---

### ❓ Funciona com outros provedores de email além do Gmail?

Atualmente, o workshop foca na integração com Gmail. Outros provedores (Outlook, Yahoo) podem ser suportados pelo OpenClaw, mas não são cobertos neste material.

---

### ❓ Quanto tempo leva para configurar tudo?

O workshop completo leva de 3 a 4 horas. Se você seguir os passos sem interrupções, pode ter o sistema básico funcionando em cerca de 2 horas.

---

## Integrações

### ❓ Por que preciso autorizar acesso ao meu Gmail?

O assistente precisa de permissão para:
- **Ler emails:** Para gerar resumos e extrair tarefas
- **Criar rascunhos:** Para preparar respostas sugeridas
- **Modificar labels:** Para organizar emails processados

Você pode revogar o acesso a qualquer momento nas configurações da sua conta Google.

---

### ❓ O assistente pode enviar emails sem minha permissão?

**Não.** O assistente sempre solicita confirmação antes de:
- Enviar emails
- Criar eventos no calendário
- Executar qualquer ação que modifique dados

---

### ❓ Como sei se minhas integrações estão funcionando?

No OpenClaw, acesse **Integrations** e verifique o status de cada integração:
- 🟢 **Connected:** Funcionando normalmente
- 🟡 **Warning:** Pode haver problemas
- 🔴 **Disconnected:** Precisa reconectar

---

### ❓ Minhas credenciais expiraram. O que fazer?

1. Acesse OpenClaw → Integrations
2. Clique na integração afetada
3. Clique em "Reconnect" ou "Reconectar"
4. Autorize novamente com sua conta Google

---

### ❓ Posso usar múltiplas contas de email?

Depende do plano do OpenClaw. No plano gratuito, geralmente é possível conectar uma conta. Planos pagos podem permitir múltiplas contas.

---

## Funcionalidades de Email

### ❓ O assistente lê todos os meus emails?

O assistente só acessa emails quando você solicita ou quando uma rotina automatizada é executada. Ele não monitora sua caixa de entrada continuamente.

---

### ❓ Por que o resumo às vezes não é preciso?

O Gemini faz o melhor esforço para resumir, mas pode:
- Perder nuances em emails muito longos
- Interpretar incorretamente contexto específico
- Não entender jargões ou abreviações

**Dica:** Sempre revise resumos de emails importantes antes de tomar decisões.

---

### ❓ Posso personalizar o formato do resumo?

**Sim.** Você pode modificar o prompt de resumo no OpenClaw para:
- Mudar o número de frases
- Adicionar ou remover campos
- Ajustar o nível de detalhe

---

### ❓ O assistente pode responder emails automaticamente?

**Não por padrão.** O assistente sempre pede confirmação antes de enviar. Isso é intencional para evitar envios acidentais.

---

### ❓ Como faço para o assistente ignorar certos emails?

Você pode:
1. Criar filtros no Gmail para categorizar emails
2. Ajustar o prompt para ignorar certas categorias
3. Usar labels para marcar emails a serem ignorados

---

### ❓ O assistente pode deletar emails?

O assistente pode mover emails para a lixeira, mas sempre pedirá confirmação. Emails na lixeira ficam por 30 dias antes de serem excluídos permanentemente.

---

## Funcionalidades de Agenda

### ❓ O assistente pode ver agendas compartilhadas?

Depende das permissões. Se você tem acesso a uma agenda compartilhada no Google Calendar, o assistente também terá acesso após a autorização OAuth.

---

### ❓ Como o assistente detecta conflitos de horário?

O assistente consulta sua agenda antes de criar eventos. Se detectar sobreposição de horários, ele:
1. Alerta sobre o conflito
2. Sugere horários alternativos
3. Pede confirmação antes de prosseguir

---

### ❓ Posso criar eventos em calendários específicos?

**Sim.** Na configuração da integração, você pode selecionar qual calendário usar como padrão. Também pode especificar o calendário ao criar eventos.

---

### ❓ O assistente envia convites para participantes?

**Sim**, se você adicionar participantes ao evento. O Google Calendar enviará automaticamente os convites por email.

---

### ❓ Como cancelo um evento criado pelo assistente?

Você pode:
1. Pedir ao assistente: "Cancele a reunião com Maria"
2. Cancelar diretamente no Google Calendar
3. Usar o comando: "Delete o evento de amanhã às 14h"

---

## Rotinas Automatizadas

### ❓ As rotinas funcionam nos fins de semana?

Por padrão, as rotinas estão configuradas para dias úteis (segunda a sexta). Você pode modificar o cron expression para incluir fins de semana:
- `0 8 * * 1-5` → Segunda a sexta
- `0 8 * * *` → Todos os dias
- `0 8 * * 1-6` → Segunda a sábado

---

### ❓ O que acontece se eu estiver offline quando a rotina executar?

A rotina executa normalmente no servidor do OpenClaw. Quando você ficar online, receberá as mensagens no Telegram.

---

### ❓ Posso pausar as rotinas temporariamente?

**Sim.** No OpenClaw, acesse Automations e desabilite a rotina desejada. Você pode reabilitar quando quiser.

---

### ❓ Por que minha rotina não executou?

Verifique:
1. Se a rotina está habilitada (Enabled)
2. Se o timezone está correto
3. Se os dias da semana estão configurados
4. Se há erros nos logs

---

### ❓ Posso executar uma rotina manualmente?

**Sim.** Use os comandos:
- `/briefing` - Executa rotina matinal
- `/followup` - Executa rotina de follow-up

---

### ❓ Quantas rotinas posso criar?

Depende do plano do OpenClaw. O plano gratuito geralmente permite algumas rotinas. Planos pagos oferecem mais.

---

## Interface de Chat

### ❓ Por que o bot não responde no Telegram?

Verifique:
1. Se o bot está ativo (teste com /start)
2. Se o webhook está configurado no OpenClaw
3. Se o token do bot é válido
4. Se há erros nos logs do OpenClaw

---

### ❓ Posso usar o assistente em grupos do Telegram?

Tecnicamente sim, mas não é recomendado. O assistente foi projetado para uso individual e pode expor informações pessoais em grupos.

---

### ❓ O assistente entende outros idiomas?

O Gemini suporta múltiplos idiomas, mas os prompts deste workshop estão em português. Você pode adaptar os prompts para outros idiomas se necessário.

---

### ❓ Posso usar WhatsApp em vez do Telegram?

O OpenClaw pode suportar WhatsApp Business API, mas a configuração é mais complexa e pode ter custos. O Telegram é gratuito e mais fácil de configurar.

---

### ❓ Como faço para o assistente "esquecer" uma conversa?

O assistente não mantém histórico de longo prazo por padrão. Cada interação é processada independentemente. Se quiser limpar o contexto, envie `/start`.

---

### ❓ Posso criar atalhos de teclado para comandos?

No Telegram, você pode usar o menu de comandos (botão "/" no teclado) para acessar comandos rapidamente. Também pode fixar a conversa com o bot para acesso rápido.

---

## Segurança e Privacidade

### ❓ Meus emails são armazenados pelo OpenClaw?

O OpenClaw processa emails em tempo real e não armazena o conteúdo permanentemente. Consulte a política de privacidade do OpenClaw para detalhes.

---

### ❓ O Gemini aprende com meus emails?

Por padrão, o Google não usa dados da API do Gemini para treinar modelos. Consulte os termos de serviço do Google AI para informações atualizadas.

---

### ❓ Como revogo o acesso do assistente aos meus dados?

1. **Gmail/Calendar:** Acesse https://myaccount.google.com/permissions e remova o acesso do OpenClaw
2. **Telegram:** Bloqueie o bot ou delete a conversa
3. **OpenClaw:** Delete sua conta ou desconecte as integrações

---

### ❓ O que acontece se alguém descobrir meu token do Telegram?

Se seu token for comprometido:
1. Acesse @BotFather no Telegram
2. Envie `/mybots` e selecione seu bot
3. Clique em "Revoke current token"
4. Atualize o novo token no OpenClaw

---

### ❓ Posso usar o assistente para dados sensíveis (saúde, finanças)?

Use com cautela. Embora as integrações sejam seguras, considere:
- Não processar dados altamente confidenciais
- Revisar políticas de privacidade de todos os serviços
- Consultar políticas da sua organização

---

### ❓ O assistente pode acessar anexos de email?

Depende da configuração. Por padrão, o assistente processa apenas o texto dos emails. Anexos podem ser acessados com configurações adicionais.

---

## Problemas Técnicos

### ❓ "Erro 401 Unauthorized" - O que significa?

Suas credenciais expiraram ou são inválidas. Reconecte a integração afetada no OpenClaw.

---

### ❓ "Erro 429 Too Many Requests" - O que fazer?

Você excedeu a quota de requisições. Aguarde alguns minutos e tente novamente. Se persistir, verifique seus limites no Google AI Studio.

---

### ❓ "Webhook timeout" - Como resolver?

Pode ser um problema temporário de rede. Tente:
1. Aguardar alguns minutos
2. Verificar status do OpenClaw
3. Reconectar a integração do Telegram

---

### ❓ O assistente está muito lento. O que fazer?

Possíveis causas e soluções:
1. **Quota do Gemini:** Verifique se não excedeu limites
2. **Muitos emails:** Limite a quantidade processada por vez
3. **Prompts longos:** Simplifique os prompts
4. **Rede lenta:** Verifique sua conexão

---

### ❓ Como reporto um bug?

1. Documente o problema (screenshots, logs)
2. Verifique se não é um problema conhecido
3. Contate o suporte do OpenClaw: support@openclaw.io
4. Para problemas do Gemini: https://ai.google.dev/support

---

### ❓ Onde encontro os logs de erro?

- **OpenClaw:** Menu lateral → Logs
- **Telegram:** BotFather → /mybots → Bot Settings
- **Google:** Google Cloud Console (se aplicável)

---

### ❓ O assistente parou de funcionar de repente. O que verificar?

Checklist de diagnóstico:
1. [ ] Integrações estão conectadas?
2. [ ] Token do Telegram é válido?
3. [ ] API Key do Gemini está ativa?
4. [ ] Há erros nos logs?
5. [ ] Quota não foi excedida?
6. [ ] Serviços externos estão online?

---

## Ainda tem dúvidas?

Se sua pergunta não foi respondida aqui:

1. **Consulte a documentação:** Cada módulo tem seção de troubleshooting
2. **Verifique os logs:** Muitos problemas são identificáveis nos logs
3. **Suporte OpenClaw:** Contate support@openclaw.io

---

*Validates: Requirements 15.1*
