---
name: cost-reducer
description: Otimiza gastos de cloud (AWS, Google Cloud, Azure) sem perder performance. Use quando o usuário quer reduzir bills de infraestrutura, auditar recursos não utilizados, reservar instâncias inteligentemente, ou otimizar bancos de dados. Essencial para SaaS em crescimento como ecosys AUTO e gestao-somma rodando em produção. Busca reduzir 20-40% de custos sem downtime.
---

# Cost-Reducer — Otimização de Custos Cloud

## O que faz

Identifica desperdícios em infraestrutura cloud e propõe otimizações com impacto imediato:

- **Audit automático** — escaneia recursos não utilizados, subutilizados
- **Recomendações ativas** — reserved instances, spot instances, auto-scaling
- **Simulação de economia** — mostra economia antes de aplicar
- **Monitoramento contínuo** — alertas quando desperdício sobe

## Otimizações típicas (por vendor)

### AWS
- **EC2**: Downsize underutilized instances → ~30% economia
- **RDS**: Multi-AZ desnecessário? Mude para single AZ
- **Storage**: S3 → Glacier para backups antigos
- **Reserved Instances**: Compromisso 1-3 anos vs on-demand
- **Spot instances**: Jobs não-críticos rodam 70% mais barato

### Google Cloud / Azure
- Similarmente: committed-use discounts, rightsizing, storage tiers

## Estratégia para ecosys AUTO / gestao-somma

### Fase 1: Audit (semana 1)
```
Executar cost analyzer →
  Exportar relatório atual
  Identificar top 3 gastos
  Quantificar waste
```

### Fase 2: Quick Wins (semana 2)
```
- Database: remover backups redundantes (-15%)
- Storage: arquivar logs velhos (-20%)
- Networking: consolidar data transfer (-10%)
```

### Fase 3: Structural (semana 3+)
```
- Auto-scaling: desligar ambientes ociosos à noite
- Reserved instances: comprometimento 1-ano para bases estáveis
- Migrate: workloads para plataforms serverless (Lambda, Cloud Functions)
```

## Estimativa de economia

**Startup típico (like ecosys AUTO)**:
- **Antes**: $800-1200/mês em AWS
- **Depois**: $400-600/mês (50% cut)
- **Tempo de implementação**: 2-3 semanas
- **ROI**: Imediato

## Como começar

### 1. Exportar dados de custo
```bash
# AWS
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity DAILY \
  --metrics "UnblendedCost" \
  > cost-report.json

# Google Cloud
gcloud billing accounts describe BILLING_ACCOUNT_ID \
  --format=json
```

### 2. Analisar padrão
```
Identifique:
- Serviço com maior custo
- Custo por hora (identifica 24/7 desnecessário)
- Tendência (crescendo?)
```

### 3. Propor top 3 changes
```
Change 1: [maior impacto]
Change 2: [médio impacto, fácil implementação]
Change 3: [structural, implementar depois]
```

## Checklist de otimizações

- [ ] Audit de recursos: rodando em máquinas superdimensionadas?
- [ ] Storage: dados antigos ainda em tier premium?
- [ ] Networking: data transfer entre regiões?
- [ ] Databases: backups redundantes, replicação desnecessária?
- [ ] Logging: logs verbosos guardados forever?
- [ ] Snapshots: imagens de VM antigos não deletadas?
- [ ] Reserved Instances: aplicável?
- [ ] Spot Instances: workloads que toleram interruption?
- [ ] Scheduler: desligar dev/staging fora de horário?

## Ferramentas úteis

- **AWS**: Cost Explorer, Trusted Advisor, CloudHealth
- **GCP**: Cost Management, Recommender
- **Azure**: Cost Management + Billing
- **Multi-cloud**: CloudZero, Kubecost (se usar Kubernetes)

## Dicas críticas

⚠️ **Sempre simule antes de fazer downsize** — teste em staging  
⚠️ **Reserved instances**: compromisso 1-3 anos — só se uso é estável  
⚠️ **Spot instances**: só para jobs tolerantes a interruption (batch, CI/CD)  
⚠️ **Auto-scaling**: pode gerar picos surpresa se configurado errado

## Próximos passos

Para ecosys AUTO / gestao-somma:
1. Exportar bills do cloud provider
2. Rodar análise de custo
3. Listar top 5 desperdícios
4. Implementar 2-3 quick wins
5. Monitorar economia/mês
