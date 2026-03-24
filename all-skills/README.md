# 12 Skills Customizadas para Seu Negócio

Aqui estão todas as 12 skills que você pediu, prontas para usar em Claude. Cada skill é um arquivo `.md` auto-contido com instruções, exemplos e implementações.

## 📋 Índice

1. **composio** — Integra agentes com apps externos (Slack, Asana, Notion, Salesforce)
2. **cost-reducer** — Otimiza custos cloud (AWS, Google Cloud, Azure) sem perder performance
3. **create-skill** — Cria novas skills do zero para workflows customizados
4. **customer-support** — Respostas empáticas de atendimento ao cliente
5. **frontend-design** — Interfaces com qualidade de produção (React, HTML, Vue)
6. **know-me** — Mantém contexto sobre você entre sessões do Claude
7. **n8n** — Workflows e automações prontos para produção
8. **researcher** — Pesquisa aprofundada em paralelo (mercado, competidores, trends)
9. **scalability** — Sistemas que crescem sem reescrever (arquitetura, cache, async)
10. **security** — Código seguro para web e desktop (LGPD, autenticação, criptografia)
11. **self-healing** — Sistema aprende com erros e não repete padrão
12. **trigger-dev** — Tarefas assíncronas em TypeScript (schedules, webhooks, background jobs)

---

## 🚀 Como usar

### Opção 1: Integrar em Claude.ai

1. **Copie uma skill** (ex: `trigger-dev/SKILL.md`)
2. **Abra um chat novo** em Claude.ai
3. **Cole o conteúdo do SKILL.md** na primeira mensagem
4. **Digite sua pergunta** — Claude detecta o contexto e usa a skill automaticamente

### Opção 2: Salvar localmente

Cada skill tem seu próprio diretório:
```
composio/
├── SKILL.md         ← instruções completas
└── (outros assets se houver)

cost-reducer/
├── SKILL.md
└── (outros assets)

... (10 mais skills)
```

### Opção 3: Carregar todas de uma vez

Se tiver acesso direto a meus arquivos de skill:
- Coloque toda a pasta `all-skills/` em `~/.claude/skills/`
- Claude carrega automaticamente quando relevante

---

## 📖 Descrição de cada skill

### 1. **composio**
**Para quando**: Você quer conectar automações com apps reais (Slack, Asana, Notion, Salesforce, HubSpot)  
**Exemplo**: Novo evento Somma criado → post automático Slack + email partners  
**Resultado**: Workflows sem código, sincronização automática

### 2. **cost-reducer**
**Para quando**: Reduzir bills de cloud (AWS, Google Cloud, Azure) sem downtime  
**Exemplo**: Audit mostra R$ 800/mês em EC2 subutilizado → otimiza pra R$ 400/mês  
**Resultado**: 20-40% economia em infraestrutura

### 3. **create-skill**
**Para quando**: Você tem um workflow repetido que merecia virar uma "skill" reutilizável  
**Exemplo**: Análise financeira mensal Somma → vira skill própria  
**Resultado**: Workflow se torna automático em futuras sessões

### 4. **customer-support**
**Para quando**: Responder tickets de suporte (email, chat) com tom empático  
**Exemplo**: Cliente Somma quer cancelar → resposta acolhedora que oferece alternativas  
**Resultado**: Suporte escalável, clientes felizes mesmo em situações difíceis

### 5. **frontend-design**
**Para quando**: Criar interfaces com qualidade de produção (dashboards, landing pages, portais)  
**Exemplo**: Dashboard Somma mostrando eventos, alunos, receita em tempo real  
**Resultado**: UI professional, acessível, performance otimizada

### 6. **know-me**
**Para quando**: Você quer que Claude "lembre" de contexto sobre seu negócio entre sessões  
**Exemplo**: Próxima sessão: "Alex, sei que O Corre é em 24 mai, vamos revisar budget?"  
**Resultado**: Continuidade — não precisa reexplicar de novo

### 7. **n8n**
**Para quando**: Automação de workflows sem código (novo aluno → email + sheet + invoice)  
**Exemplo**: Novo participante O Corre → sync automático Shopify → Google Sheets → Asaas  
**Resultado**: Operações rodando 24/7 sem intervenção

### 8. **researcher**
**Para quando**: Pesquisar mercado, competidores, tendências, regulamentações  
**Exemplo**: Quantas academias competem com Somma em Brasília? Qual pricing delas?  
**Resultado**: Relatório estruturado com recomendações acionáveis

### 9. **scalability**
**Para quando**: Design sistemas prontos pra crescimento (índices, cache, async, CDN)  
**Exemplo**: ecosys AUTO crescendo → 100K+ oficinas → precisa sharding + replicas  
**Resultado**: Sistema aguenta 10-100x crescimento sem refactor

### 10. **security**
**Para quando**: Implementar segurança (autenticação, LGPD, criptografia, validação)  
**Exemplo**: Instituto Bruna guarda dados de saúde → precisa LGPD + criptografia  
**Resultado**: Código seguro, compliant, sem vazamentos

### 11. **self-healing**
**Para quando**: Sistema aprende com erros e se recupera automaticamente  
**Exemplo**: Sync Asaas falha 3x → sistema tenta novamente, aprende padrão, notifica você  
**Resultado**: Menos intervenção manual, operações mais robustas

### 12. **trigger-dev**
**Para quando**: Criar tarefas assíncronas em TypeScript (schedules, webhooks, background jobs)  
**Exemplo**: Daily report O Corre às 06:00 → inscritos de ontem + revenue + top referrer  
**Resultado**: Tasks automáticas, type-safe, com retry e monitoring

---

## 🎯 Como começar (recomendado)

### Para Somma Running Club
1. **know-me** → Cria contexto sobre estrutura Somma
2. **trigger-dev** → Implemente daily event reports + sync Asaas
3. **n8n** → Novo aluno fluxo (Shopify → email → sheet)
4. **frontend-design** → Dashboard de eventos/alunos/receita
5. **researcher** → Análise competitiva em Brasília

### Para Instituto Bruna Aguiar
1. **know-me** → Contexto sobre clientes/parceiros
2. **security** → LGPD compliance + criptografia dados saúde
3. **trigger-dev** → Lembretes de consulta automáticos
4. **customer-support** → Atendimento empático
5. **n8n** → Agendamentos → calendários → notificações

### Para ecosys AUTO (SaaS)
1. **know-me** → Contexto mercado, features, clientes
2. **scalability** → Architecture pra 1000s de oficinas
3. **trigger-dev** → Relatórios diários de oficinas
4. **cost-reducer** → Otimize cloud conforme cresce
5. **security** → Dados de oficinas encriptados, LGPD

---

## 💾 Estrutura de arquivos

```
all-skills/
├── composio/
│   └── SKILL.md
├── cost-reducer/
│   └── SKILL.md
├── create-skill/
│   └── SKILL.md
├── customer-support/
│   └── SKILL.md
├── frontend-design/
│   └── SKILL.md
├── know-me/
│   └── SKILL.md
├── n8n/
│   └── SKILL.md
├── researcher/
│   └── SKILL.md
├── scalability/
│   └── SKILL.md
├── security/
│   └── SKILL.md
├── self-healing/
│   └── SKILL.md
├── trigger-dev/
│   └── SKILL.md
└── README.md (este arquivo)
```

---

## ⚡ Dicas de uso

### Usar skill em Chat

**Opção 1: Cole na primeira mensagem**
```
[Cole conteúdo completo de SKILL.md]

Agora, me ajuda com: [sua pergunta específica]
```

**Opção 2: Referencie pelo nome**
```
Usando trigger-dev, cria uma task que:
- Roda todo dia 06:00
- Faz query Supabase de inscritos O Corre
- Envia relatório por email
```

### Combinar múltiplas skills

```
Usando frontend-design + trigger-dev + n8n:
- Cria dashboard de eventos (frontend-design)
- Alimentado por daily report (trigger-dev)
- Que sincroniza com Asaas (n8n)
```

---

## 🔧 Próximos passos

1. **Escolha 1 skill** que resolve seu problema mais urgente
2. **Leia o SKILL.md** inteiro (15-20 min)
3. **Copie/cole em chat novo** com Claude
4. **Teste com dados reais** do seu negócio
5. **Implemente 1ª solução** (começa simples)
6. **Expanda** para outras skills conforme precisa

---

## 📞 Suporte

Se tiver dúvidas sobre uma skill específica:
- Cole o SKILL.md inteiro em um chat
- Descreva o que quer fazer
- Faço ajustes/exemplos específicos pra seu caso

---

**Total: 12 skills × 3000-4000 palavras cada = 40K+ palavras de conhecimento destilado.**

Aproveita! 🚀

---

*Criado em Brasília, especializado em Somma + Instituto Bruna + ecosys AUTO*
