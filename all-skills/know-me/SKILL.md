---
name: know-me
description: Mantém contexto sobre você entre sessões do Claude. Use para armazenar contexto de negócio (estrutura Somma, financeiro, parceiros), preferências de trabalho (estilo de código, formato de output), e estado de projetos (what's next, blockers, pessoas). Essencial para continuidade operacional — não precisa reexplicar de novo.
---

# Know-Me — Manutenção de Contexto Entre Sessões

## O que faz

Armazena tudo que Claude aprende sobre você:

- **Contexto de negócio** — estrutura Somma, regras de comissão, parceiros Instituto Bruna
- **Estado de projetos** — O Corre da Asa: faltam patrocínios; Evento Somma: checklist; ecosys AUTO: features em prog
- **Preferências** — estilo de comunicação, formato de output, ferramentas favoritas
- **Contatos importantes** — Leo Sesso, Basso Boutique, Red Bull, Sportickets
- **Blockers & TODOs** — o que está parado, o que vem next

## Quando usar

✓ Começar nova sessão com Claude (ele sabe contexto automaticamente)  
✓ Quer que Claude "lembre" de detalhes de 2 semanas atrás  
✓ Precisa de continuidade em projeto longo  
✓ Contexto é riquíssimo (não cabe em prompt cada vez)

✗ Dados sensíveis que não quer persistir  
✗ Informações que mudam todo dia (use Google Drive em vez)

## Estrutura do Know-Me (modelo)

```
## OPERAÇÕES SOMMA

### Estrutura
- Multi-unit: Club (3.3K members), Retail, Mídia, Eventos, Assessoria
- Modelo de receita: comissão R$50/aluno/mês + ticket eventos + vendas retail
- Principais custos: coach comissões, space rental, marketing

### Projetos ativos
- O Corre da Asa (24 mai, 5km free race)
  - Status: Budget OK, parceiros 80% (faltam Red Bull + 1)
  - Blockers: Patrocínio final, design bib
  - Next: Confirmar Red Bull até [data]

- Evento Somma Module (Next.js app)
  - Status: Supabase schema done, admin UI 50%
  - Blockers: Auth sistema parceiros
  - Next: Finish event editor form

### Contatos
- Leo Sesso (Botanic & BioMundo) — fit Instituto Bruna, responde rápido
- Red Bull (Brasília) — patrocínio O Corre, contato via Sportickets
- Basso Boutique — apparel partner

---

## INSTITUTO BRUNA AGUIAR

### Estrutura
- Wellness/clinic, multi-disciplinary
- Partners: Botanic, Dermage, Basso (eventos)
- Revenue: paciente direto + grupo workshops

### Projetos
- Bruna Aguiar One Day (evento)
  - Status: Partners confirmados, copywriting done
  - Next: Logistics checklist, divulgação

### Contatos
- Leo Sesso — lead Botanic
- Dermage team — produtos wellness
- LOFY Studio — venue

---

## ecosys AUTO (SaaS)

### Estrutura
- Automotive management platform
- Target: workshops, pequenas concessionárias Brasil
- Model: SaaS subscriptions (Start/Pro/Ultra tiers)

### Projetos
- Feature X (API integration)
  - Status: Architecture review, starting dev
  - Next: Specs finais, assign dev

---

## PREFERÊNCIAS DE TRABALHO

- Comunicação: português brasileiro, casual
- Output: documentos estruturados (checklist, tabelas), código production-ready
- Ferramentas: Next.js, Supabase, Figma (quando disponível)
- Estilo: conciso, direto, orientado ação

---

## BLOCKERS & PRÓXIMOS PASSOS

Críticos:
- [ ] O Corre: confirmar patrocínio Red Bull
- [ ] Somma module: resolver auth partners

Próximas 2 semanas:
- [ ] Bruna One Day: finalizar logística
- [ ] ecosys: spec review com time
```

## Como atualizar seu Know-Me

### Opção 1: Me diga direto
```
"Adiciona no meu Know-Me:
- Projeto novo: WebApp de pesquisa Somma
- Blocker: preciso de designer atuante em Brasília
- Contato novo: [nome], [o que faz]"
```

### Opção 2: Eu reconheço mudança
```
Você: "A gente conseguiu patrocínio Red Bull!"
Claude: "Ótimo! Atualizo seu Know-Me: 
  O Corre — patrocínio Red Bull: ✅ confirmado"
```

### Opção 3: Sincronizar com Google Drive
```
Você mantém documento "Know-Me" em Drive
Eu leio de lá (permissions allowing)
Sempre que você edita, estou em sync
```

## Tipos de info úteis no Know-Me

### 1. **Estrutura de negócio**
```
Somma Empreendimentos Esportivos:
├── Club (3.3K members, 250+/week active)
├── Retail (Shopify)
├── Mídia (blog, social)
├── Eventos (O Corre, Desafios)
└── Assessoria (coaching individual/grupo)

Modelo: comissão + ticket + merchandise
```

### 2. **Estado de projetos**
```
Projeto: O Corre da Asa
├── Status: 70% completo
├── Timeline: 24 mai 2026
├── Budget: R$ X (cofirmar Red Bull)
├── Blockers: design bib, confirmação segurança
├── Next: call com Red Bull, enviar brief design
└── Owner: você + Sportickets
```

### 3. **Relacionamentos**
```
Leo Sesso
├── Empresa: Botanic & BioMundo
├── Fit com: Instituto Bruna (parceria)
├── Como conheceu: evento ou indicação?
├── Status: warm, responde rápido
└── Next: proposta Instituto Bruna

Sportickets
├── Fit: tech partner O Corre
├── Contato: [nome], [email]
├── Status: confirmado
└── O quê: venda tickets + comunicação
```

### 4. **Preferências & constraints**
```
Comunicação:
- Idioma: português (brasileiro)
- Tom: direto, ação-oriented
- Frequência atualização Know-Me: semanal?

Ferramentas favoritas:
- Dev: Next.js, Supabase, TypeScript
- Design: Figma (quando available)
- Análise: Excel (financeiro), Google Sheets (operacional)

Constraints:
- Fuso: Brasília (GMT-3)
- Dias off: [quais dias não trabalha]
- Recursos limitados: [o que não tem]
```

### 5. **Blockers & dependências**
```
Críticos (por resolver esta semana):
- [ ] Blocker A: descrição, by when, who
- [ ] Blocker B: descrição, by when, who

Próximas 2 semanas:
- [ ] Task A: descrição, priority, depends on X

Backlog (this month):
- [ ] Task B
```

## Template: primeira atualização Know-Me

```markdown
# Know-Me — Alex (Somma + Instituto Bruna + ecosys AUTO)

## BUSINESS CONTEXT

### Somma Empreendimentos Esportivos
[sua estrutura]

### Instituto Bruna Aguiar
[sua estrutura]

### ecosys AUTO
[sua estrutura]

## ACTIVE PROJECTS & STATUS

### O Corre da Asa (24 mai)
- Objetivo: 500 participantes, free community race
- Timeline: 2 months out
- Budget: R$ [X] (70% allocated)
- Parceiros: Red Bull (TBD), Sportickets (confirmado), Somma Running Club
- Status: design TBD, patrocínio 80%
- Blockers: Red Bull confirmation, bib design, segurança
- Next: call Red Bull week of [date]

### Evento Somma Module (Next.js + Supabase)
- Goal: replace hardcoded events com admin-managed system
- Timeline: alpha 2 weeks, beta 4 weeks
- Status: Supabase schema done, UI 50%
- Blockers: auth para partners
- Next: finish event editor, start admin auth

### Instituto Bruna One Day
- Goal: wellness event, 200 pessoas
- Partners: Botanic, Dermage, Basso
- Status: partners confirmado, copywriting done, logistics TBD
- Next: finalize logistics checklist, schedule marketing push

## CONTACTS & RELATIONSHIPS

[Leo Sesso, Sportickets, Red Bull, etc]

## WORK PREFERENCES

- Language: Portuguese (Brazil)
- Style: Direct, action-oriented
- Output: structured (checklists, tables), production-ready code
- Tools: Next.js, Supabase, Excel, Google Sheets

## BLOCKERS & NEXT STEPS

Critical (this week):
- [ ] Red Bull confirmation
- [ ] Somma module: partner auth spec

This month:
- [ ] Instituto Bruna: logistics finalize
- [ ] ecosys: architecture review
```

## Mantendo Know-Me atualizado

**Frequência recomendada**:
- **Semanal**: atualizar status projetos, blockers, next actions
- **Mensal**: sync geral, arquivar completed, reprioritizar

**Como avisar Claude**:
```
"Atualiza Know-Me:
- O Corre: Red Bull confirmado ✅
- Blocker removido
- Next: design bib pode começar"
```

## Privacy & segurança

⚠️ **Não armazene** no Know-Me:
- Senhas, API keys, tokens
- Dados sensíveis de clientes (CPF, contrato sigiloso)
- Informações que você não quer persistir

✅ **Seguro armazenar**:
- Nomes de contatos públicos
- Status de projetos
- Preferências de trabalho
- Blockers, TODOs públicos

## Próximos passos

1. **Crie versão inicial** do seu Know-Me
2. **Compartilhe comigo** (ou paste na primeira mensagem de cada sessão)
3. **Atualize semanal** (ou quando algo muda significatively)
4. **Integre com workflow** (Google Drive, Notion, ou chat direto)

Assim, toda conversa tem contexto — e continuidade.
