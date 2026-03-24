---
name: composio
description: Integra agentes Claude com aplicações externas (Slack, Asana, Notion, Salesforce, HubSpot, Zapier, Make). Use quando o usuário quer conectar automações a ferramentas reais de negócio, criar workflows que sincronizam dados entre sistemas, ou construir agentes que tomam ações em plataformas terceiras. Ideal para automação de operações em Brasília — sincronizar eventos Somma com Slack, criar tasks no Asana desde o Claude, integrar registros do Instituto Bruna com sistemas de parceiros.
---

# Composio — Integração de Agentes com Apps Externos

## O que faz

Composio conecta agentes Claude diretamente com APIs de aplicações populares. Em vez de o agente apenas gerar texto, ele pode:

- **Ler e escrever** em Slack, email, calendários
- **Gerenciar projetos** — criar/atualizar tasks em Asana, Monday, Notion
- **Sincronizar CRM** — leads em Salesforce, HubSpot
- **Automação multi-step** — gatilhos em uma app disparam ações em outra

## Quando usar

✓ Automações de negócio (sync eventos Somma → Slack notificações)  
✓ Workflows que precisam de ação em apps reais  
✓ Conexão de dados entre sistemas isolados  
✓ Agentes que consultam/modificam registros externos

✗ Análise pura de dados (sem ação externa)  
✗ Geração de conteúdo isolado

## Como configurar

### 1. Autenticação
```
Você precisa:
- API key da Composio (https://composio.dev)
- Credenciais OAuth das apps (Slack, Asana, etc)
```

### 2. Exemplo: Slack + Somma Eventos
```javascript
// Quando um novo evento Somma é criado:
// 1. Agente lê dados do evento
// 2. Composio envia mensagem no Slack #eventos
// 3. Agente aguarda feedback dos members
// 4. Atualiza status no Airtable
```

### 3. Fluxo típico para seu contexto
```
Trigger: novo participante em "O Corre da Asa"
  ↓
Claude lê dados (nome, email, categoria)
  ↓
Composio escreve no Google Sheets (Somma Roster)
  ↓
Composio envia email via integração
  ↓
Armazena confirmação no Supabase
```

## Apps suportadas (principais)
- **Communication**: Slack, Discord, Gmail, Outlook
- **Productivity**: Asana, Monday, Notion, Trello, Jira
- **CRM**: Salesforce, HubSpot, Pipedrive
- **Data**: Google Sheets, Airtable, Zapier
- **E-commerce**: Shopify (já integrado com Somma!)

## Dicas para Somma / Instituto Bruna

1. **Eventos automáticos**: Novo evento no Airtable → post automático Slack + email
2. **Gestão de partners**: Contatos do Instituto Bruna sincronizados em CRM
3. **Registros de treino**: Assessoria alimenta Google Sheets → Composio valida + arquivo
4. **Notificações de venda**: Novo pedido Shopify → notifica time Somma Retail

## Recursos
- Docs: https://composio.dev/docs
- Supported apps: https://composio.dev/tools
