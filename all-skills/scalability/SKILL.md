---
name: scalability
description: Design e implementa sistemas que crescem sem reescrever. Use para arquitetura de ecosys AUTO (SaaS para 1000s de workshops), escalabilidade Somma (eventos de 5K+ participantes), ou próximas features que precisam suportar 10-100x crescimento. Covers database design, caching, async jobs, CDN, load balancing — tudo sem refactor radical.
---

# Scalability — Sistemas que Crescem sem Reescrever

## O que faz

Designs sistemas prontos para crescimento:

- **Database architecture** — sharding, replication, indexing
- **Caching** — Redis, memcached para resposta rápida
- **Async jobs** — Bull, Celery para processamento pesado fora da request
- **CDN & static hosting** — imagens, JS/CSS distribuído globalmente
- **Load balancing** — múltiplos servidores, failover
- **Monitoring** — saber quando tá ficando lento ANTES de quebrar

## Crescimento típico (e problemas)

```
1K users → localhost + SQLite ✅
10K users → servidor + PostgreSQL ✅ (precisa índice)
100K users → replicação DB, cache, async ⚠️
1M+ users → sharding, CDN, message queue 🚨
```

## Arquitetura típica (produção escalável)

```
[Users]
  ↓ (request)
[CloudFlare/CDN] — cache estática, DDoS protection
  ↓
[Load Balancer] — distribui entre 2-4 servidores
  ├─ [App 1] — Node.js/Python
  ├─ [App 2] 
  └─ [App 3]
  ↓
[Redis] — cache, sessions, queues
  ↓
[PostgreSQL] — primary (writes)
  ├─ [Replica 1] — read-only (queries)
  └─ [Replica 2]
  ↓
[S3/Cloud Storage] — imagens, uploads
  ↓
[Message Queue] — async jobs (Bull, Kafka)
  ├─ [Worker 1]
  └─ [Worker 2]
```

## Escalabilidade por camada

### 1. **Database (bottleneck mais comum)**

**Problema**: Quereis lentos quando volume cresce
```sql
-- ❌ Slow (sem índice)
SELECT * FROM users WHERE email = 'test@example.com'

-- ✅ Fast (com índice)
CREATE INDEX idx_users_email ON users(email);
SELECT * FROM users WHERE email = 'test@example.com'
```

**Soluções**:
- **Índices** — criticos para queries frequentes
- **Partitioning** — dividir tabela grande (por date, region)
- **Replication** — read replicas para queries pesadas
- **Sharding** — dividir dados entre múltiplas DBs (complexo)
- **Archive** — movdar dados antigos pra cold storage

**Para você**:
```
ecosys AUTO: Quando tiver 100K+ oficinas
  → Índices em (city, status, lastSync)
  → Read replicas pra analytics
  
Somma: Quando roster crescer muito
  → Índices em (status, cohort, coach)
  → Archive alunos inativos (> 6 meses)
```

### 2. **Cache (próximo gargalo)**

**Problema**: Quereis redundantes matam DB
```javascript
// ❌ Sem cache (hits DB toda request)
app.get('/events', async (req, res) => {
  const events = await db.query('SELECT * FROM events');
  res.json(events);
});

// ✅ Com Redis cache
app.get('/events', async (req, res) => {
  const cached = await redis.get('events:list');
  if (cached) return res.json(JSON.parse(cached));
  
  const events = await db.query('SELECT * FROM events');
  await redis.setex('events:list', 300, JSON.stringify(events));
  res.json(events);
});
```

**Estratégia**:
```
Cache invalidação (hard!):
  - Dados que mudam pouco → cache 1 hora
  - Dados críticos → cache 5-10 min
  - Data-heavy → cache 24h + manual invalidate
```

### 3. **Async jobs (processos pesados)**

**Problema**: Operação lenta bloqueia resposta
```javascript
// ❌ Síncrono (usuário espera)
app.post('/analyze-event', async (req, res) => {
  const analysis = await heavyAnalysis(req.body); // 30 segundos!
  res.json({ status: 'done', analysis });
});

// ✅ Assíncrono (retorna imediato)
app.post('/analyze-event', async (req, res) => {
  const jobId = await queue.add('analyze', req.body);
  res.json({ status: 'queued', jobId });
  // worker processa em background
});

// Worker
queue.process('analyze', async (job) => {
  const analysis = await heavyAnalysis(job.data);
  // salva resultado, notifica usuário via email/webhook
});
```

**Use para**:
- Geração de relatórios
- Processamento de vídeo/imagem
- Sync com sistemas externos
- Backups, exports
- Email/SMS em volume

### 4. **CDN (distribuir conteúdo)**

**Problema**: Imagens, JS/CSS carregam lentamente
```
Sem CDN:
  Brasília → São Paulo (300km) → 100ms latência

Com CloudFlare/Bunny CDN:
  Brasília → cached localmente → 10ms latência
```

**Setup**:
```
1. Imagens → S3 + CloudFront
2. JS/CSS → vercel/netlify (automático CDN)
3. API → CloudFlare workers (caching smart)
```

## Design pattern por caso de uso

### Somma: Escalando para 10K+ alunos + eventos grandes

```
Problema: Evento "O Corre" com 5K participantes
  → Lista de inscritos lenta
  → Validação de presença cai
  
Solução:
  1. Índices: evento_id + status
  2. Cache: lista inscritos (refresh a cada 30s)
  3. Async: processa presença em background
  4. Sharding: por evento (dados crescem linear, não exponencial)
  
Estimativa: aguenta 100K+ participantes/ano facilmente
```

### Instituto Bruna: Escalando schedules + pacientes

```
Problema: Centenas de pacientes, múltiplos profissionais
  → Agendamento fica lento
  → Sincronização Google Calendar falha
  
Solução:
  1. Índices: profissional_id + data + status
  2. Cache: próximos 30 dias de schedules (mudança rara)
  3. Async: sync com calendários (não bloqueia)
  4. Replication: read replica pra analytics
  
Estimativa: aguenta 5K+ pacientes ativos facilmente
```

### ecosys AUTO: Escalando para 1000s de oficinas

```
Problema: 1000 oficinas gerando dados, querando reports
  → API fica lenta quando muitos acessam ao mesmo tempo
  → Reports pesados matam banco de dados
  
Solução:
  1. Partitioning: dados por region (BR-SP, BR-MG, etc)
  2. Read replicas: reports rodam em replica
  3. Async: gera reports em background (agendado)
  4. CDN: imagens de carros, marca, etc
  5. Cache: catálogo de veículos (muda raro)
  
Estimativa: aguenta 10K+ oficinas + 100K+ transações/dia
```

## Checklist de escalabilidade

- [ ] Database:
  - [ ] Índices em colunas frequentes (where, join, group by)
  - [ ] Query plan analisado (EXPLAIN no PostgreSQL)
  - [ ] Replicação ativada (read replicas)
  - [ ] Backup automático + testado

- [ ] Cache:
  - [ ] Redis/memcached pra queries frequentes
  - [ ] Estratégia de invalidação definida
  - [ ] TTL apropriado (não muito curto, não muito longo)

- [ ] Async:
  - [ ] Bull/Celery/SQS pra operações > 1 segundo
  - [ ] Dead letter queue (reprocessar se falhar)
  - [ ] Monitoring (worker health)

- [ ] Frontend:
  - [ ] Imagens otimizadas + CDN
  - [ ] JS/CSS minificado + code splitting
  - [ ] Lazy load (imagens, componentes)

- [ ] Monitoring:
  - [ ] Métricas: latência, throughput, errors
  - [ ] Alertas: se latência > X ms
  - [ ] Dashboards: health do sistema

## Ferramentas recomendadas

**Database**:
- PostgreSQL (open-source, escalável)
- MongoDB (se schema flexível)
- Cockroach (distributed SQL, se muito grande)

**Cache**:
- Redis (em-memory, rápido, flexible)
- Memcached (mais simples)

**Async jobs**:
- Bull (Node.js + Redis)
- Celery (Python)
- Sidekiq (Ruby)

**CDN**:
- CloudFlare (+ caro, mais features)
- Bunny (+ barato, rápido)
- AWS CloudFront (integrado se usar AWS)

**Monitoring**:
- Prometheus + Grafana (open source)
- DataDog (managed, caro)
- New Relic (gerenciado)

## Implementação gradual

**Semana 1**: Índices, primeiras queries lentas resolvidas
**Semana 2**: Cache Redis, dados quentes
**Semana 3**: Async jobs pra operações pesadas
**Semana 4**: CDN pra assets, monitoring
**Semana 5+**: Sharding/replication conforme crescer

## Custo de escalabilidade

```
Startup (1K users):
  - DB: R$ 50/mês (PostgreSQL básico)
  - Cache: R$ 0 (Redis self-hosted em mesmo servidor)
  - Total: R$ 50/mês

Growth (100K users):
  - DB: R$ 500/mês (managed, com replicas)
  - Cache: R$ 100/mês (Redis cloud)
  - CDN: R$ 50/mês
  - Monitoring: R$ 200/mês
  - Total: ~R$ 850/mês

Scale (1M users):
  - Múltiplos servers, sharding, etc
  - R$ 2K-5K/mês (dependendo arquitetura)
```

## Próximos passos

1. **Identifique gargalo atual** (database, cache, ou outro?)
2. **Meça baseline** (latência, throughput, CPU)
3. **Implemente solução** (índices → cache → async)
4. **Remmeça impacto** (% melhora)
5. **Monitore** (alertas se pior)

Pro ecosys AUTO / Somma: tô disponível pra design architecture completa!
