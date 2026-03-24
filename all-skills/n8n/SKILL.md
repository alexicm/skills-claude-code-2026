---
name: n8n
description: Cria workflows e automações prontos para produção em N8N. Use para conectar apps sem código (Slack, Google Sheets, Airtable, Shopify, Asaas), automações repetitivas (sync dados, notificações, backups), ou escalar operações Somma/Instituto/ecosys sem dev manual. N8N = Zapier profissional, open-source, self-hosted.
---

# N8N — Workflows & Automações Prontos para Produção

## O que faz

N8N conecta apps e automata processos:

- **Workflow visual** — drag-drop, sem código, fácil manutenção
- **+400 integrações** — Slack, Google Sheets, Airtable, Shopify, Asaas, Stripe, Notion, etc
- **Variáveis & condicional** — lógica complexa sem escrever JS
- **Self-hosted ou cloud** — controle total ou managed
- **Escalável** — processa 1000s de eventos/dia

## Quando usar

✓ Automação repetitiva: novo participante → email + sheet  
✓ Sync entre sistemas: Shopify → Google Sheets → Asaas factura  
✓ Notificações: evento atualizado → Slack + email  
✓ Backup: dados críticos → Google Drive daily  
✓ Escalas sem dev: operações rodando 24/7

✗ Lógica muito complexa (use custom node com Node.js)  
✗ Real-time processing de GB/min (use Kafka)

## Arquitetura N8N

```
Trigger (o que dispara)
  ↓
Nodes (processamento)
  ├── Conditions (if/then)
  ├── Transforms (manipular data)
  ├── Calls (API, database)
  └── Actions (update systems)
  ↓
Output (resultado)
```

## Workflows úteis para você

### 1. **Novo aluno Somma → Email + Spreadsheet**

Trigger: Webhook (Shopify comprou "Plano Somma")
```
1. [Trigger] Shopify order completo
2. [Get] Google Sheets — verificar se já está
3. [Condition] Se novo aluno:
    a. [Add] Google Sheets com dados
    b. [Send] Email welcome
    c. [Create] Asaas invoice (comissão coach)
4. [Log] Airtable (auditoria)
```

### 2. **Evento Somma → notificação time**

Trigger: Novo evento criado em Airtable
```
1. [Airtable] evento criado
2. [Slack] post em #eventos com detalhes
3. [Google Calendar] adiciona para team
4. [Email] send brief para staff Somma
5. [Notion] update roadmap de eventos
```

### 3. **Backup diário — dados críticos → Google Drive**

Trigger: Agendado (daily, 02:00)
```
1. [Schedule] 02:00 todo dia
2. [Database] query Supabase (último backup)
3. [Export] CSV com dados
4. [Google Drive] upload com date stamp
5. [Email] notifica se falhou
6. [Cleanup] deleta backups > 30 dias
```

### 4. **Asaas Fatura → Slack notification**

Trigger: Webhook Asaas (fatura vencida)
```
1. [Asaas webhook] fatura vencida
2. [Parse] extrai cliente, valor, data
3. [Slack] mensagem em #financeiro com alerta
4. [Google Sheets] log para controle
5. [Airtable] marca como "sem pagar" no roster cliente
```

### 5. **Lead magnet → CRM + email sequence**

Trigger: Form submit (Somma landing page)
```
1. [Form] novo lead inscreve
2. [HubSpot] cria contact com dados
3. [Gmail] send email 1 (welcome)
4. [Schedule] 2 dias → email 2 (oferta)
5. [Condition] se clicou no link:
    → [Salesforce] move to "qualified"
    → [Slack] notifica sales
6. [Analytics] log em Google Sheets
```

## Stack recomendado

### Self-hosted (controle total)
```bash
# Docker compose
docker-compose up n8n

# Acessa em localhost:5678
# Integra com seu Postgres, Redis
# Deploy: seu server, GitHub Actions CI/CD
```

### Cloud (Managed)
```
https://app.n8n.cloud/

Advantage: setup rápido, sem manutenção
Disadvantage: cost ($25-100/month), menos customização
```

## Integrações mais úteis para você

**Communication**:
- Slack (notificações, threads)
- Gmail (send/read emails)
- Discord (notificações)

**Data**:
- Google Sheets (sync easy)
- Airtable (structured data)
- Notion (docs + databases)
- Supabase (PostgreSQL via HTTP)

**Commerce**:
- Shopify (orders, products)
- Asaas (invoices, pagamentos)
- Stripe (payments)

**Project Management**:
- Monday.com (tasks, timeline)
- Asana (tasks, projects)
- Notion (docs, roadmap)

**Analytics**:
- Google Analytics (events, goals)
- Mixpanel (custom events)
- Amplitude (user journeys)

## Exemplo completo: Novo evento → notificação ecosys

```
WORKFLOW: "Evento Somma → Notifica Time + Sincroniza"

[Trigger] Webhook da API ecosys (POST /events)

[1. Parse request]
  Input: { name, date, locations, maxParticipants }
  
[2. Google Sheets - Check]
  Query: SELECT * FROM eventos WHERE name = input.name
  IF encontrado → STOP (já existe)
  ELSE → continua

[3. Slack notification]
  Channel: #eventos
  Message: 📅 Novo evento: [name] em [date]
  Button: "Ver detalhes", "Registrar time"

[4. Google Sheets - Add row]
  Columns: name, date, locations, maxParticipants, createdAt, status=NEW

[5. Airtable - Create]
  Table: Eventos
  Fields: tudo acima + link do Google Sheets

[6. Email - Send]
  To: team@somma.com
  Subject: Novo evento: [name]
  Body: template com detalhes

[7. Google Calendar - Add]
  Calendar: Somma Team
  Event: [name], [date], with description

[Output] 
  Success: Slack reaction ✅
  If error: Slack alert em #alertas
```

## Deployment checklist

- [ ] Workflow testado com dados reais
- [ ] Error handling (missing fields, API down, etc)
- [ ] Logging (cada passo tem comment)
- [ ] Secrets (API keys em env, not hardcoded)
- [ ] Notifications (Slack/email se falha)
- [ ] Monitoring (alertas de execução lenta)
- [ ] Documentation (o que faz, quem manutem)

## Dicas de performance

⚠️ **Evite loops grandes** (processar 10K items? use webhook batch)  
⚠️ **API rate limits** — espionagem do rate limit da API  
⚠️ **Conditional delays** — não overload sistemas downstream  
⚠️ **Testing** — rode com dados fake antes de production

## Próximos passos

1. **Escolha 1 workflow** (comece simples, tipo novo aluno → email)
2. **Setup N8N** (cloud rápido, self-hosted se quer controle)
3. **Conecte integrações** (authorize Slack, Google Sheets, etc)
4. **Crie workflow** (drag-drop visual)
5. **Test com dados fake**
6. **Deploy** (ativa trigger de verdade)
7. **Monitor** (logs, alertas, performance)

## Recursos

- N8N docs: https://docs.n8n.io/
- Workflow templates: https://n8n.io/workflows/
- Community: https://community.n8n.io/
- Self-host: https://docs.n8n.io/hosting/

Dúvida? Message, construímos junto!
