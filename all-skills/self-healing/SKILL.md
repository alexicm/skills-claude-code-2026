---
name: self-healing
description: Sistema aprende com erros e não repete padrão. Use pra bugs recorrentes (tipo: mesmo erro em sincronização Somma acontece X vezes), padrões de falha que você quer prevenir, ou operações que precisam auto-recovery. Implementa retry logic, circuit breakers, anomaly detection — sistema se recupera sem humano.
---

# Self-Healing — Sistema Aprende com Erros e Não Repete

## O que faz

Sistemas que se recuperam automaticamente e aprendem:

- **Retry logic** — tenta novamente com backoff (não fica martelando)
- **Circuit breaker** — desativa recurso falho, tenta depois
- **Anomaly detection** — detecta padrão anormal antes de quebrar
- **Error tracking** — log, agrupa erros similares, sugere fix
- **Auto-recovery** — reinicia service, limpa cache, etc
- **Learning** — histórico de erro → evita pattern

## Problema: Erros recorrentes

```
Cenário 1: Sync Asaas → Supabase falha aleatoriamente
  → Toda vez, você rodava sync de novo
  → Sem retry automático

Cenário 2: API parceiro (Red Bull) cai às 14h todo dia
  → Requests morrem, alunos sem notificação
  → Sem detecção que cai regularmente

Cenário 3: Novo aluno em Somma gera email, ás vezes não envia
  → Algumas matrículas sem confirmação
  → Sem logging de por que falhou

Solução: Self-healing system → tenta sozinho, aprende,
avisa você só se bem sério.
```

## Estratégias de self-healing

### 1. **Retry com Exponential Backoff**

**Problema**: Request falha 1x, morre pra sempre
```javascript
// ❌ Sem retry (falha = falha)
async function syncAaas() {
  const response = await fetch('https://api.asaas.com/...');
  return response.json();
}

// ✅ Com retry (tenta 3x, com delay crescente)
async function syncAaasWithRetry(maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch('https://api.asaas.com/...');
      return response.json();
    } catch (error) {
      if (attempt === maxRetries) throw error;
      
      // Exponential backoff: 1s, 2s, 4s
      const delayMs = Math.pow(2, attempt - 1) * 1000;
      console.log(`Retry ${attempt}/${maxRetries} em ${delayMs}ms...`);
      await new Promise(resolve => setTimeout(resolve, delayMs));
    }
  }
}
```

**Quando usar**: API calls que às vezes falham por timeout temporário.

### 2. **Circuit Breaker**

**Problema**: API está down, você fica martelando por 10 minutos
```javascript
// ❌ Sem circuit breaker (fica tentando forever)
// 14:00 API cai → 14:00-14:10 você manda 600 requests = spam

// ✅ Com circuit breaker (desativa, tenta depois)
class CircuitBreaker {
  constructor(fn, { threshold = 5, timeout = 60000 } = {}) {
    this.fn = fn;
    this.failureCount = 0;
    this.threshold = threshold;
    this.timeout = timeout;
    this.state = 'CLOSED'; // CLOSED = ok, OPEN = falhou, HALF_OPEN = testando
  }

  async call(...args) {
    if (this.state === 'OPEN') {
      if (Date.now() - this.lastFailureTime > this.timeout) {
        console.log('Circuit: tentando novamente...');
        this.state = 'HALF_OPEN';
      } else {
        throw new Error('Circuit OPEN (API está down, tenta em 1min)');
      }
    }

    try {
      const result = await this.fn(...args);
      this.failureCount = 0;
      this.state = 'CLOSED';
      return result;
    } catch (error) {
      this.failureCount++;
      this.lastFailureTime = Date.now();
      
      if (this.failureCount >= this.threshold) {
        this.state = 'OPEN';
        console.error(`Circuit OPEN após ${this.failureCount} falhas`);
      }
      throw error;
    }
  }
}

// Uso
const redBullAPI = new CircuitBreaker(() => fetch('https://redbull-api.com/...'));

// 14:00 cai → Circuit abre → requests retornam erro rápido
// 14:01 circuit tenta novamente
// 14:02 API volta → circuit fecha, tudo normaliza
```

### 3. **Error Tracking & Learning**

**Problema**: Mesmo erro acontece 10x, você só vê na 11ª vez
```javascript
// Sistema de logging inteligente
class ErrorTracker {
  constructor() {
    this.errors = {}; // agrupa por tipo
  }

  track(error, context) {
    const key = error.message + '::' + context.operation;
    
    if (!this.errors[key]) {
      this.errors[key] = { count: 0, timestamps: [], lastSeen: null };
    }
    
    this.errors[key].count++;
    this.errors[key].timestamps.push(Date.now());
    this.errors[key].lastSeen = new Date();
    
    // Se mesmo erro 3x em 5min = anomalia
    const lastFive = this.errors[key].timestamps.slice(-3);
    if (lastFive.length >= 3) {
      const timeDiff = lastFive[lastFive.length - 1] - lastFive[0];
      if (timeDiff < 5 * 60 * 1000) { // 5 minutos
        this.alertCritical(key);
      }
    }
  }

  alertCritical(errorKey) {
    console.error(`🚨 CRÍTICO: ${errorKey} aconteceu 3x em 5min`);
    // Notifica Slack, para processamento, etc
  }

  getFrequentErrors() {
    return Object.entries(this.errors)
      .sort((a, b) => b[1].count - a[1].count)
      .slice(0, 10);
  }
}

// Uso
const tracker = new ErrorTracker();

try {
  await syncAaas();
} catch (error) {
  tracker.track(error, { operation: 'sync-asaas' });
}

// Relatório: top 10 erros
setInterval(() => {
  const frequentErrors = tracker.getFrequentErrors();
  console.log('Top erros:', frequentErrors);
  // Pode mandar pra Slack, salvar em DB, etc
}, 1 * 60 * 60 * 1000); // 1x por hora
```

### 4. **Anomaly Detection**

**Problema**: API fica 10% mais lenta, ninguém percebe até cair
```javascript
// Monitora padrão normal vs anomalia
class AnomalyDetector {
  constructor() {
    this.metrics = [];
    this.baseline = null;
  }

  recordMetric(value, label) {
    this.metrics.push({ value, label, timestamp: Date.now() });
  }

  calculateBaseline() {
    // Usa últimas 100 observações pra média
    const recent = this.metrics.slice(-100);
    const avg = recent.reduce((s, m) => s + m.value, 0) / recent.length;
    const stdDev = Math.sqrt(
      recent.reduce((s, m) => s + Math.pow(m.value - avg, 2), 0) / recent.length
    );
    return { avg, stdDev };
  }

  detectAnomaly(value) {
    const baseline = this.calculateBaseline();
    const zScore = (value - baseline.avg) / baseline.stdDev;
    
    // > 3 desvios padrão = anomalia (99.7% confiança)
    if (Math.abs(zScore) > 3) {
      console.warn(`Anomalia detectada: valor ${value} vs baseline ${baseline.avg}`);
      return true;
    }
    return false;
  }
}

// Uso: latência API
const latencyDetector = new AnomalyDetector();

app.get('/api/events', async (req, res) => {
  const start = Date.now();
  const result = await getEvents();
  const latency = Date.now() - start;
  
  latencyDetector.recordMetric(latency, 'events-api');
  
  if (latencyDetector.detectAnomaly(latency)) {
    // API está anormalmente lenta
    // Log, alerta, pode até fallback pra cache
  }
  
  res.json(result);
});
```

### 5. **Auto-Recovery**

**Problema**: Worker proc_sync morreu, ninguém sabe
```javascript
// Health check + auto-restart
class HealthMonitor {
  constructor(workers) {
    this.workers = workers;
  }

  startMonitoring() {
    setInterval(() => {
      for (const worker of this.workers) {
        if (!worker.isHealthy()) {
          console.error(`❌ Worker ${worker.name} morreu, reiniciando...`);
          worker.restart();
          
          // Notifica
          notifySlack(`Worker ${worker.name} foi reiniciado`);
        }
      }
    }, 30 * 1000); // Check a cada 30s
  }
}

// Uso
const monitor = new HealthMonitor([
  new Worker('sync-asaas'),
  new Worker('send-emails'),
  new Worker('backup-db')
]);

monitor.startMonitoring();
```

## Implementação por problema

### Problema 1: Sincronização Somma → Supabase falha

```javascript
// Workflow com self-healing
async function syncSommaToSupabase() {
  const breaker = new CircuitBreaker(async () => {
    return await supabase.from('somma_data').insert(data);
  });

  for (let attempt = 1; attempt <= 3; attempt++) {
    try {
      const result = await breaker.call();
      console.log('✅ Sync bem-sucedido');
      return result;
    } catch (error) {
      tracker.track(error, { operation: 'sync-somma' });
      
      if (attempt < 3) {
        const delay = Math.pow(2, attempt) * 1000;
        console.log(`Tentativa ${attempt} falhou, aguardando ${delay}ms...`);
        await sleep(delay);
      }
    }
  }
  
  // Se tudo falhou, queue pra retry depois
  await queue.add('sync-somma-retry', data, { delay: 5 * 60 * 1000 }); // 5min
}
```

### Problema 2: Email não envia ao novo aluno

```javascript
// Queue com retry automático
const queue = new Queue('send-emails');

queue.process(async (job) => {
  try {
    await sendEmail(job.data.email, job.data.template);
  } catch (error) {
    tracker.track(error, { operation: 'send-email', to: job.data.email });
    
    // Bull queue retenta automaticamente (3x por padrão)
    throw error; // Job vai retry
  }
});

// Se falhar 3x, vai pra "failed" queue
queue.on('failed', async (job, error) => {
  console.error(`Email pra ${job.data.email} falhou permanentemente`);
  notifySlack(`Email failure: ${job.data.email} - ${error.message}`);
  
  // Pode gravar em DB pra verificação manual depois
  await db.saveFailedEmail({ email: job.data.email, reason: error.message });
});
```

## Dashboard de Health Check

```javascript
// Endpoint pra monitorar saúde geral
app.get('/health', async (req, res) => {
  const health = {
    status: 'healthy',
    timestamp: new Date(),
    services: {
      database: await checkDatabase(),
      asaas: await checkAsaas(),
      email: await checkEmailService(),
      supabase: await checkSupabase()
    },
    errors: tracker.getFrequentErrors(),
    uptime: process.uptime()
  };

  if (Object.values(health.services).some(s => s.status === 'down')) {
    health.status = 'degraded';
  }

  res.json(health);
});

// Alerta no Slack a cada 1h com status
setInterval(async () => {
  const health = await fetch('http://localhost/health').then(r => r.json());
  notifySlack(`Health check: ${health.status}\n${JSON.stringify(health)}`);
}, 1 * 60 * 60 * 1000);
```

## Checklist de Self-Healing

- [ ] **Retry**: APIs externas têm retry com backoff
- [ ] **Circuit Breaker**: Serviços falhos não são martelados
- [ ] **Error Tracking**: Erros são logados, agrupados, analisados
- [ ] **Anomaly Detection**: Padrões anormais são detectados
- [ ] **Auto-Recovery**: Serviços caídos são reiniciados
- [ ] **Health Checks**: Sistema verifica saúde regularmente
- [ ] **Alertas**: Problemas críticos notificam time (Slack, email)

## Ferramentas

**Node.js**:
- Bull (job queue com retry)
- Opossum (circuit breaker)
- Sentry (error tracking)
- Prometheus (metrics, anomaly detection)

**Python**:
- Celery (job queue)
- PyBreaker (circuit breaker)
- Prometheus-client (metrics)

**Infrastructure**:
- Kubernetes (auto-restart pods)
- Supervisor (processo monitoring)
- Datadog (anomaly detection)

## Próximos passos

1. **Identifique erros recorrentes** — que já aconteceu 5x?
2. **Implemente retry** — adicione exponential backoff
3. **Circuit breaker** — pra APIs externas
4. **Error tracking** — log centralizado
5. **Monitor & alertas** — Slack notifications

Pro Somma: posso ajudar implementar self-healing pra sync + email!
