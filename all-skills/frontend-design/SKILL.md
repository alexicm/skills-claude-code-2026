---
name: frontend-design
description: Cria interfaces com qualidade de produção (React, HTML, Vue). Use para designs de dashboards Somma, landing pages de eventos, portais de parceiros Instituto Bruna, ou UI de ecosys AUTO. Componentes reutilizáveis, acessibilidade, performance, pronto para produção. Evita UI genérica — cada design é customizado ao contexto de Brasília/brand.
---

# Frontend-Design — Interfaces com Qualidade de Produção

## O que faz

Produz componentes e páginas web prontas para usar:

- **React components** — dashboard, card, form, table (reutilizável)
- **HTML/CSS** — landing pages, microsites, emails
- **Design consistency** — cores, tipografia, spacing (alinhado ao brand)
- **Acessibilidade** — WCAG AA, keyboard navigation, screen reader ready
- **Performance** — lazy load, otimização de imagens, bundle size

## Quando usar

✓ Criar dashboard Somma (dados de eventos, alunos, financeiro)  
✓ Landing page evento "O Corre da Asa"  
✓ Portal de parceiro Instituto Bruna  
✓ UI admin para ecosys AUTO  
✓ Email template para eventos  
✓ Página de inscrição, checkout, confirmação

✗ Design estratégico/branding (use designer profissional)  
✗ Implementação backend (use fullstack framework)

## Componentes típicos

### Dashboard (Somma)
```
Layout:
  ├── Sidebar (nav + user)
  ├── Header (search, notifs)
  └── Main
      ├── KPI cards (alunos ativos, receita, evento próximo)
      ├── Charts (presença ao longo do tempo)
      ├── Event list (próximos eventos)
      └── Alerts (ações pendentes)

Cores: Somma brand (identifique cor primária)
Dados: Mock ou integrado com Supabase
Responsivo: mobile, tablet, desktop
```

### Landing Page Evento (O Corre da Asa)
```
Hero section: evento, data, call-to-action
Features: por que participar, categorias, histórico
Sponsors: logos Red Bull, Sportickets, etc
FAQ: dúvidas comuns
Footer: contato, redes sociais, legal

Design: local, Brasília vibes, energético
CTA: "Inscreva-se" (Shopify/Eventbrite integration)
```

### Portal de Parceiro (Instituto Bruna)
```
Login: autenticação simples
Dashboard: agendamentos, faturamento, contatos
Editável: perfil, horários, serviços
Reports: performance, feedback de pacientes
Exportável: relatórios para auditoria

Design: profissional, simples, confiável
```

### UI Admin (ecosys AUTO)
```
Sidebar: navegação por módulo
Main: tabela/formulário/charts
Filtros: data, categoria, status
Ações em bulk: select, delete, export
Notificações: real-time updates

Design: denso, funcional, sem froufrou
```

## Design System (seu brand)

### Paleta Somma (exemplo)
```css
--primary: #FF6B35      /* laranja/energético */
--secondary: #004E89    /* azul Brasília */
--success: #06A77D      /* verde running */
--warning: #F77F00     /* amarelo alerta */
--neutral: #E8E8E8     /* cinza */
--dark: #1A1A1A        /* texto */
```

### Tipografia
```css
--font-heading: 'Inter Bold', sans-serif    /* 32, 24, 18 */
--font-body: 'Inter Regular', sans-serif    /* 16, 14, 12 */
--font-mono: 'IBM Plex Mono', monospace     /* data, valores */
```

### Espaçamento
```css
--spacing-xs: 4px
--spacing-sm: 8px
--spacing-md: 16px
--spacing-lg: 24px
--spacing-xl: 32px
--spacing-2xl: 48px
```

## Stack recomendado

### React + Tailwind (mais rápido)
```
npx create-react-app somma-dashboard
npm install tailwindcss recharts

Componentes reutilizáveis em /components
Estado com useState/useReducer ou Context
Integração: fetch() ou SWR/React Query
```

### Next.js (se precisa fullstack)
```
npx create-next-app@latest somma-portal
npm install supabase @supabase/supabase-js

Rotas: /app (server), /api (backend)
Componentes: /components
Estilos: Tailwind ou CSS modules
```

### HTML puro (email, landing estática)
```
Estrutura semântica (header, main, footer)
CSS Grid ou Flexbox para layout
Responsive meta tags
No frameworks (mais leve)
```

## Acessibilidade checklist

- [ ] Contraste: texto >= 4.5:1 ratio
- [ ] Keyboard: Tab navegável, focus visível
- [ ] ARIA: labels em forms, alt em imagens
- [ ] Cores não são só info (use ícones/texto também)
- [ ] Testado com screen reader (NVDA, JAWS)
- [ ] Tipografia: min 14px, line-height >= 1.5

## Performance checklist

- [ ] Bundle size < 100KB (gzip)
- [ ] Lighthouse score >= 80
- [ ] First Contentful Paint < 2s
- [ ] Lazy load images (use `<Image>` em Next.js)
- [ ] Code splitting (rota-wise)
- [ ] CSS minificado, JS minificado

## Exemplo: Dashboard Somma (estrutura)

```jsx
// components/Dashboard.jsx
import KPICard from './KPICard'
import EventList from './EventList'
import AttendanceChart from './AttendanceChart'

export default function Dashboard() {
  const [data, setData] = useState(null)
  
  useEffect(() => {
    // Fetch de Supabase
    fetchDashboard()
  }, [])
  
  return (
    <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
      <KPICard title="Alunos Ativos" value={342} trend="+12%" />
      <KPICard title="Receita/Mês" value="R$ 42.5K" trend="+8%" />
      <KPICard title="Próx. Evento" value="O Corre - 24 mai" />
      
      <div className="col-span-full">
        <AttendanceChart data={data.attendance} />
      </div>
      
      <div className="col-span-full">
        <EventList events={data.events} />
      </div>
    </div>
  )
}
```

## Dicas por contexto

### Somma (Running Club)
- Energético mas clean (não gamer/cartoon)
- Comunidade importa → social elements (leaderboard, achievements)
- Dados de treino visual (mapas, tempos, progressos)

### Instituto Bruna (Wellness/Clinic)
- Confiança e privacidade (design minimalista)
- Sem elementos "Medical" genéricos (use brand próprio)
- Agendamento integrado, histórico paciente discreto

### ecosys AUTO (SaaS)
- Funcional primeiro, belo depois
- Dados > forma (tabelas densas OK)
- Performance crítica (usuarios com conexão fraca)

## Próximos passos

1. **Defina design system** (cores, tipografia, spacing)
2. **Escolha stack** (React vs Next.js vs HTML puro)
3. **Crie componentes** (button, card, form, table)
4. **Faça 1-2 páginas** (dashboard ou landing)
5. **Teste acessibilidade** (keyboard, contrast, screen reader)
6. **Otimize performance** (bundle, images, rendering)
7. **Deploy** (Vercel, Netlify, seu server)

## Recursos

- Design systems: https://www.designsystems.com/
- Tailwind docs: https://tailwindcss.com/docs
- React best practices: https://react.dev/
- Acessibilidade: https://www.a11y-101.com/
- Performance: https://web.dev/performance/
