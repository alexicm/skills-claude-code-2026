---
name: create-skill
description: Cria novas skills do zero para capturar workflows customizados. Use quando você tem um padrão repetido que merecia seu próprio "skill" (tipo: workflow recorrente de eventos Somma, template de proposta para parceiros Instituto Bruna, ou rotina de análise financeira). Ideal para operações em Brasília onde processos são muito específicos. Cada skill vira uma ferramenta reutilizável entre sessões.
---

# Create-Skill — Criar Skills Customizadas do Zero

## O que faz

Captura workflows complexos em "skills" reusáveis. Uma skill é um modular de conhecimento que Claude carrega quando relevante.

**Exemplo**:
- Você roda processo complexo de análise de eventos Somma
- Você diz: "vira uma skill"
- Próxima vez: Claude detecta "fale sobre evento" → carrega skill automaticamente
- Workflow roda de novo, mas mais rápido e consistente

## Quando criar uma skill

✓ **Operações recorrentes**: análise financeira mensal Somma, brief de evento Somma, modelo de proposta Instituto Bruna  
✓ **Workflows multi-step**: rotina de onboarding parceiro, setup de campanha de marketing  
✓ **Conhecimento muito específico**: regras de negócio Somma (comissões, categorias de alunos, políticas de cancelamento)  
✓ **Padrões de output**: template de relatório, formato de documento

✗ Tarefas one-off  
✗ Análise trivial

## Tipos de skills úteis para você

### 1. **Skill de Operação**: Evento Somma
```
Triggers: "organize o evento", "preciso de checklist evento"
Faz: gera briefing completo de evento (budget, timeline, checklist)
Output: documento pronto para executar
```

### 2. **Skill de Análise**: Financial Model Somma
```
Triggers: "analisa estrutura de custos", "quanto ganha por aluno"
Faz: modela receita/custo por unidade de negócio Somma
Output: Excel com projeções, recomendações
```

### 3. **Skill de Proposta**: Partner Pitch
```
Triggers: "prepara proposta para parceiro", "pitch do Instituto Bruna"
Faz: gera deck + proposta escrita customizada
Output: PPTX + documento estratégico
```

### 4. **Skill de Data**: Roster de Alunos
```
Triggers: "qual o status dos alunos", "analisa cohort de treino"
Faz: limpa, estrutura, analisa dados de alunos
Output: dashboard + insights
```

## Como criar (fluxo)

### Passo 1: Definir intent
```
O que essa skill faz?
Quando Claude deveria usá-la?
Que input recebe, que output produz?
```

### Passo 2: Estruturar conhecimento
```
Quais são as "regras de negócio"?
Que passos sempre rodam?
Onde pode errar?
```

### Passo 3: Escrever SKILL.md
```
Arquivo markdown com:
- Nome + descrição (triggers)
- Workflow passo-a-passo
- Checklist, templates, exemplos
- Integrações (Google Sheets, Supabase, etc)
```

### Passo 4: Testar
```
Simular com dados reais
Ajustar instruções conforme necessário
```

### Passo 5: Deploy
```
Skill vira arquivo .skill
Você carrega em Claude next time
Automático: Claude a usa quando relevante
```

## Estrutura de arquivo

```
minha-skill/
├── SKILL.md                      # Instruções principais
├── scripts/
│   ├── generate-report.py        # Código reutilizável
│   └── validate-data.js          # Validações
├── references/
│   ├── somma-rules.md            # Regras de negócio
│   └── partner-checklist.md      # Templates
└── assets/
    ├── template-proposta.pptx
    └── logo-instituto-bruna.png
```

## Exemplo real: Skill "Evento Somma"

### SKILL.md
```markdown
---
name: evento-somma
description: Organiza eventos Somma do zero. Use quando 
  precisar de checklist completo, budget, timeline, 
  comunicação com parceiros ou análise pós-evento.
---

# Evento Somma — Planejamento & Execução

## Que informações você tem?
- Nome do evento?
- Data prevista?
- Público esperado?
- Parceiros confirmados?
- Budget?

## Workflow

### Fase 1: Briefing (1-2 semanas antes)
1. Definir objetivos (participantes, retenção, brand)
2. Alocar budget
3. Identificar parceiros
4. Setup de comunicação (Slack thread, Asaas invoices)

### Fase 2: Execução (1 semana antes)
1. Confirmar supply (bib, timing, segurança)
2. Comunicar participantes
3. Setup logistics
4. Treinar staff Somma

### Fase 3: Pós-evento (1-2 dias depois)
1. Coletar feedback
2. Rodar análise de ROI
3. Documentar learnings
4. Invoice partners

...
```

## Exemplo: Skill "Análise Financeira Instituto Bruna"

**Input**: 
- Histórico de parceiros (vendas, comissões)
- Custos operacionais (staff, eventos)
- Projeções (mês, trimestre, ano)

**Output**:
- Gráfico: receita vs custo
- Recomendação: investir em qual parceria?
- Projeção: breakeven em X meses?

## Ferramentas que sua skill pode usar

- **Google Sheets**: ler/escrever dados estruturados
- **Supabase**: queries diretas a banco
- **Asaas**: verificar faturas, invoices
- **Airtable**: ler projetos, status
- **Notion**: documentar learnings

## Checklist: Sua skill está pronta?

- [ ] Nome claro e descritivo
- [ ] Descrição tem triggers explícitos
- [ ] Workflow é passo-a-passo (não ambíguo)
- [ ] Exemplos reais inclusos
- [ ] Templates attachados (se aplicável)
- [ ] Testado com dados reais
- [ ] Documentado (regras de negócio claras)

## Próximos passos

1. **Identifique 3 workflows** que você roda todo mês
2. **Escolha um** para transformar em skill (comece simples)
3. **Documente** as regras de negócio
4. **Crie o arquivo SKILL.md**
5. **Teste** com caso real
6. **Deploy** e monitore uso

## Recursos

- Skill Creator docs: /mnt/skills/examples/skill-creator/SKILL.md
- Exemplos de skills: /mnt/skills/public/ (docx, pptx, xlsx, etc)
