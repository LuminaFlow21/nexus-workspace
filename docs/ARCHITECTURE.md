# ARQUITETURA — NEXUS WORKSPACE

## Padrão Arquitetural

- **MVT (Model-View-Template)**: Django nativo
- **Service Layer**: Lógica de negócio isolada das Views
- **Repository Pattern**: Acesso a dados abstraído (quando aplicável)
- **SOLID**: Princípios aplicados em toda a codebase

## Multi-tenancy

Estratégia: **Company-scoped via ForeignKey**

- Cada modelo de negócio possui FK para \Company\
- Cada queryset é filtrado automaticamente pela empresa do usuário logado
- Não utiliza schemas separados no PostgreSQL (complexidade desnecessária)

## Fluxo de Autenticação

`
Fase 1 (Vol 01-16): Django Sessions
Fase 2 (Vol 16+):   JWT via djangorestframework-simplejwt
`

## Estrutura de Apps Django

`
backend/
├── config/         # Settings, URLs raiz, WSGI/ASGI
├── apps/
│   ├── accounts/   # Auth, User, Profile
│   ├── companies/  # Company, Plan
│   ├── teams/      # Team, TeamMember
│   ├── clients/    # Client, Contact, Interaction
│   ├── products/   # Product, Category, Stock
│   ├── quotes/     # Quote, QuoteItem
│   ├── projects/   # Project, Stage, Member
│   ├── kanban/     # Board, List, Card
│   ├── files/      # File, FilePermission
│   ├── calendar/   # Event, Reminder
│   └── dashboard/  # Analytics, KPI
└── core/           # Mixins, utils, base classes
`

## Decisões de Arquitetura (ADRs)

Ver MASTER_BACKLOG.md seção de ADRs.
