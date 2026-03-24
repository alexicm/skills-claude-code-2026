---
name: trigger-dev
description: Cria tarefas assíncronas em TypeScript — schedules, webhooks, background jobs com type-safety total. Use para rotinas Somma (relatório diário de inscritos, sync com Asaas, newsletter), Instituto Bruna (lembretes de pacientes, backup diário), ou ecosys AUTO (processamento em batch, reports agendados). Trigger.dev = declarativo, strongly typed, fácil debug.
---

# Trigger-Dev — Tarefas Assíncronas em TypeScript

## O que faz

Framework pra rodar tarefas em background com TypeScript native:

- **Type-safe** — TypeScript puro, sem "magic strings"
- **Triggers** — HTTP webhook, scheduled (cron), manual
- **Integrations** — Slack, Supabase, Asaas, Stripe, etc
- **Retry & error handling** — automático
- **Monitoramento** — dashboard com logs, execução
- **Zero infrastructure** — gerenciado, você só escreve código

## Quando usar (vs alternatives)

| Use | Not |
|-----|-----|
| **Trigger.dev** | Tarefas < 30 min, precisa type-safety |
| **Bull Queue** | Você quer self-hosted, controle total |
| **AWS Lambda** | serverless puro, paga por execução |
| **Celery** | Python background tasks |
| **Cron jobs** | Scripts simples, não precisa retry/monitoring |

## Exemplos pra seu contexto

### 1. **Daily Report: Inscritos O Corre da Asa**

```typescript
// triggers/daily-event-report.ts
import { defineJob } from "@trigger.dev/sdk";
import { Resend } from "@trigger.dev/resend";
import { Supabase } from "@trigger.dev/supabase";

export const dailyEventReport = defineJob({
  id: "daily-event-report",
  name: "Relatório Diário - O Corre da Asa",
  
  // Roda todo dia às 06:00 AM (Brasília)
  trigger: cron({
    crontab: "0 6 * * *",
    timezone: "America/Sao_Paulo"
  }),

  run: async (payload, io) => {
    // 1. Query Supabase — alunos inscritos nas últimas 24h
    const supabase = new Supabase({ client: io.supabase });
    const { data: newSignups } = await supabase
      .from("event_signups")
      .select("*")
      .gt("createdAt", new Date(Date.now() - 24 * 60 * 60 * 1000))
      .eq("event_id", "o-corre-24-mai");

    // 2. Calcula stats
    const report = {
      totalNew: newSignups.length,
      byCategory: groupBy(newSignups, 'category'),
      revenueGenerated: newSignups.length * 29.90, // preço da inscrição
      topReferrer: mostCommon(newSignups, 'referrerSource')
    };

    // 3. Envia email
    const resend = new Resend({ client: io.resend });
    await resend.emails.send({
      from: "reports@somma.com.br",
      to: ["alex@somma.com.br"],
      subject: `📊 Relatório O Corre da Asa - ${new Date().toLocaleDateString('pt-BR')}`,
      html: renderReportTemplate(report)
    });

    // 4. Notifica Slack
    await io.slack.postMessage("Relatório diário enviado!", {
      channel: "#eventos",
      blocks: [
        {
          type: "section",
          text: {
            type: "mrkdwn",
            text: `*O Corre da Asa - Relatório 📊*\n` +
                  `Inscrições últimas 24h: *${report.totalNew}*\n` +
                  `Receita: *R$ ${report.revenueGenerated.toFixed(2)}*`
          }
        }
      ]
    });

    return report;
  }
});
```

### 2. **Sync Asaas → Supabase (retry automático)**

```typescript
// triggers/sync-asaas.ts
export const syncAaasToSupabase = defineJob({
  id: "sync-asaas",
  name: "Sincronizar Asaas → Supabase",
  
  // Roda a cada 15 minutos
  trigger: interval({
    minutes: 15
  }),

  run: async (payload, io) => {
    try {
      // 1. Pega dados do Asaas (invoices)
      const asaasClient = new AsaasClient({
        apiKey: process.env.ASAAS_API_KEY
      });

      const invoices = await asaasClient.invoices.list({
        limit: 100,
        status: ['RECEIVED', 'PENDING', 'OVERDUE']
      });

      // 2. Insere/atualiza em Supabase
      const supabase = new Supabase();
      
      for (const invoice of invoices) {
        await supabase
          .from("asaas_invoices")
          .upsert({
            asaasId: invoice.id,
            amount: invoice.amount,
            status: invoice.status,
            dueDate: invoice.dueDate,
            customer: invoice.customer,
            syncedAt: new Date()
          })
          .eq("asaasId", invoice.id);
      }

      await io.logger.info(`✅ Sincronizado ${invoices.length} invoices`);

      return {
        success: true,
        count: invoices.length,
        syncedAt: new Date()
      };

    } catch (error) {
      await io.logger.error(`❌ Erro sync Asaas: ${error.message}`);
      
      // Trigger.dev retenta automaticamente (3x)
      throw error;
    }
  }
});
```

### 3. **Webhook: Novo aluno em Somma**

```typescript
// triggers/webhook-new-student.ts
export const newStudentWebhook = defineJob({
  id: "webhook-new-student",
  name: "Webhook: Novo Aluno",
  
  trigger: webhook({
    service: "stripe", // ou seu serviço próprio
    event: "customer.created"
  }),

  run: async (payload, io) => {
    const studentData = {
      email: payload.data.object.email,
      name: payload.data.object.name,
      phone: payload.data.object.phone,
      category: payload.data.object.metadata.category, // initiative, advanced, fun
      joinedAt: new Date()
    };

    // 1. Salva em Supabase
    const supabase = new Supabase();
    const { data: student } = await supabase
      .from("students")
      .insert([studentData])
      .select()
      .single();

    // 2. Envia email welcome
    const resend = new Resend();
    await resend.emails.send({
      from: "welcome@somma.com.br",
      to: studentData.email,
      subject: `🏃 Bem-vindo à Somma Running Club!`,
      html: getWelcomeTemplate(studentData)
    });

    // 3. Notifica time via Slack
    await io.slack.postMessage("Novo aluno!", {
      channel: "#admissoes",
      text: `${studentData.name} (${studentData.category}) adicionado com sucesso!`
    });

    // 4. Adiciona a lista Google Sheets
    const sheets = new GoogleSheets();
    await sheets.spreadsheets.values.append({
      spreadsheetId: ROSTER_SHEET_ID,
      range: "A:H",
      valueInputOption: "USER_ENTERED",
      requestBody: {
        values: [[
          student.id,
          studentData.name,
          studentData.email,
          studentData.phone,
          studentData.category,
          'active',
          studentData.joinedAt,
          ''
        ]]
      }
    });

    return { studentId: student.id, name: studentData.name };
  }
});
```

### 4. **Instituto Bruna: Lembretes de Pacientes**

```typescript
// triggers/patient-reminders.ts
export const patientAppointmentReminder = defineJob({
  id: "patient-reminders",
  name: "Lembretes de Consulta",
  
  // Roda a cada 2 horas
  trigger: interval({
    hours: 2
  }),

  run: async (payload, io) => {
    const supabase = new Supabase();

    // Busca agendamentos pra amanhã
    const tomorrow = new Date();
    tomorrow.setDate(tomorrow.getDate() + 1);
    
    const { data: appointments } = await supabase
      .from("appointments")
      .select("*, patient:patients(*), professional:professionals(*)")
      .eq("reminderSent", false)
      .gte("appointmentDate", tomorrow.toISOString().split('T')[0])
      .lt("appointmentDate", new Date(tomorrow.getTime() + 24*60*60*1000).toISOString().split('T')[0]);

    // Envia SMS/email pra cada paciente
    const smsClient = new TwilioSMS({
      accountSid: process.env.TWILIO_SID,
      authToken: process.env.TWILIO_TOKEN
    });

    for (const apt of appointments) {
      const message = `Instituto Bruna: você tem consulta amanhã às ${apt.appointmentTime} com ${apt.professional.name}. Confirme: [link]`;
      
      await smsClient.messages.create({
        from: process.env.TWILIO_PHONE,
        to: apt.patient.phone,
        body: message
      });

      // Marca como enviado
      await supabase
        .from("appointments")
        .update({ reminderSent: true, reminderSentAt: new Date() })
        .eq("id", apt.id);
    }

    await io.logger.info(`✅ ${appointments.length} lembretes enviados`);
    return { count: appointments.length };
  }
});
```

### 5. **ecosys AUTO: Relatório Diário de Oficinas**

```typescript
// triggers/daily-workshop-report.ts
export const dailyWorkshopReport = defineJob({
  id: "daily-workshop-report",
  name: "Relatório Diário - Oficinas",
  
  trigger: cron({
    crontab: "0 19 * * *", // 19:00 (final do expediente)
    timezone: "America/Sao_Paulo"
  }),

  run: async (payload, io) => {
    const supabase = new Supabase();

    // 1. Stats do dia
    const today = new Date().toISOString().split('T')[0];
    
    const { data: orders } = await supabase
      .from("orders")
      .select("*")
      .gte("createdAt", `${today}T00:00:00`)
      .lt("createdAt", `${today}T23:59:59`);

    const { data: users } = await supabase
      .from("users")
      .select("*")
      .gte("lastActivity", `${today}T00:00:00`);

    const stats = {
      newOrders: orders.filter(o => o.status === 'new').length,
      revenue: orders.reduce((s, o) => s + o.amount, 0),
      activeWorkshops: users.length,
      avgOrderValue: orders.reduce((s, o) => s + o.amount, 0) / orders.length
    };

    // 2. Identifica anomalias
    const avgDailyRevenue = 5000; // seu baseline
    if (stats.revenue < avgDailyRevenue * 0.5) {
      await io.slack.postMessage("⚠️ Receita baixa hoje!", {
        channel: "#alertas",
        text: `Receita: R$ ${stats.revenue.toFixed(2)} (baseline: R$ ${avgDailyRevenue})`
      });
    }

    // 3. Envia relatório
    const resend = new Resend();
    await resend.emails.send({
      from: "reports@ecosys-auto.com.br",
      to: ["operacoes@ecosys-auto.com.br"],
      subject: `📊 Relatório Diário ecosys AUTO - ${new Date().toLocaleDateString('pt-BR')}`,
      html: generateReportHTML(stats)
    });

    return stats;
  }
});
```

## Deploy & Monitoramento

```bash
# Deploy
npx trigger.dev deploy

# Você vê dashboard em https://cloud.trigger.dev
# - Logs de cada execução
# - Retry automático (falhou? tenta novamente)
# - Performance (quanto demorou?)
# - Alertas (falha repetida? avisa)
```

## Estrutura de projeto

```
src/
├── triggers/
│   ├── daily-event-report.ts
│   ├── sync-asaas.ts
│   ├── webhook-new-student.ts
│   └── patient-reminders.ts
├── lib/
│   ├── supabase.ts
│   ├── asaas.ts
│   ├── email-templates.ts
│   └── slack-helpers.ts
└── index.ts (entrypoint)
```

## Tipo de triggers disponíveis

```typescript
// Scheduled (cron)
trigger: cron({
  crontab: "0 6 * * *", // Dia todo dia 06:00
  timezone: "America/Sao_Paulo"
})

// Intervalo
trigger: interval({
  hours: 2 // A cada 2 horas
})

// Webhook (seu app envia POST)
trigger: webhook({
  service: "stripe"
})

// Manual (você clica "run" no dashboard)
trigger: manual()

// Evento Supabase (insert/update/delete)
trigger: supabase({
  table: "students",
  event: "INSERT"
})
```

## Error handling & retry

```typescript
run: async (payload, io) => {
  try {
    // seu código
  } catch (error) {
    // Trigger.dev retenta automaticamente:
    // 1ª tentativa: imediato
    // 2ª tentativa: 30s depois
    // 3ª tentativa: 5 min depois
    // Se ainda falhar: notifica via email/Slack
    
    await io.logger.error(`Erro: ${error.message}`);
    throw error; // trigger retry
  }
}
```

## Pricing

- **Starter**: Gratuito (100 runs/mês)
- **Growth**: $29/mês (10K runs)
- **Pro**: $99/mês (100K runs)

Pra você (Somma + Instituto + ecosys) deve caber no Growth (~500-1K runs/mês).

## Dicas

✅ Use type-safe queries (TypeScript verifica antes de rodar)  
✅ Log bastante (io.logger) — ajuda no debug  
✅ Teste localmente antes de deploy  
✅ Use integrations nativas (Slack, Supabase) em vez de HTTP calls  
❌ Não rodem tarefas > 30 min (use Celery/Bull pra isso)

## Próximos passos

1. **Instale Trigger.dev**
   ```bash
   npm install @trigger.dev/sdk
   npx trigger.dev init
   ```

2. **Crie 1ª trigger** (começa com daily report)

3. **Deploy** (`npx trigger.dev deploy`)

4. **Monitore** no dashboard

5. **Expanda** (mais triggers conforme precisa)

Pro Somma: quer ajuda implementar daily report + sync Asaas?
