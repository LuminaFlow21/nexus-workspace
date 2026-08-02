# MASTER BACKLOG — NEXUS WORKSPACE
> **Versão:** 1.0.0 | **Criado em:** 2026-08-02 | **Status:** Aguardando Aprovação

---

## ⚠️ ANÁLISE CRÍTICA DA ARQUITETURA PROPOSTA

Antes do backlog, registrei os problemas identificados, as decisões tomadas e as justificativas.
Esta seção é o contrato arquitetural do projeto.

---

### 🔴 PROBLEMAS IDENTIFICADOS E CORREÇÕES APLICADAS

#### Problema 1 — Volume 02 (Banco de Dados) antes da Autenticação
**Original:** Vol 02 cria "todas as entidades" antes de qualquer código existir.
**Problema:** Criar o banco completo antes de ter a fundação rodando é waterfall puro. Em projetos reais, o banco cresce junto com as features.
**Decisão:** Vol 02 cria **apenas o schema base** (tabelas de empresa, usuário e tenant). O banco cresce incrementalmente a partir do Vol 05.

#### Problema 2 — Vol 16 (API REST) separado do desenvolvimento das features
**Original:** API é criada no Vol 16, depois de tudo pronto.
**Problema:** Construir 15 volumes de funcionalidades sem API e depois "transformar tudo em API" é um antipadrão grave. Reescrita massiva, dívida técnica enorme.
**Decisão:** Cada módulo de negócio (Vol 05–15) já nasce com suas **views Django + endpoints DRF básicos**. O Vol 16 faz a **consolidação e profissionalização da API** (JWT, Swagger, versionamento, paginação avançada), não a criação do zero.

#### Problema 3 — Vol 17 (React) como bloco único no final
**Original:** React em um único volume depois de tudo.
**Problema:** Um volume só para React que precisa cobrir dashboard, login, CRUDs, Kanban e gráficos é irreal em termos de escopo.
**Decisão:** Vol 17 é dividido em **épicos bem definidos por tela**. React consome a API que já foi construída e consolidada no Vol 16.

#### Problema 4 — Vol 18 (Testes) no final
**Original:** Testes como volume único no final do projeto.
**Problema:** Testes no final não ensinam TDD, não garantem qualidade e criam débito massivo.
**Decisão:** **Cada volume de feature (05–15) inclui épico de testes**. O Vol 18 faz o **fechamento de cobertura, CI e testes de integração e carga**. Testes são incrementais desde o Vol 01.

#### Problema 5 — Segurança e Performance como volumes tardios (20 e 21)
**Original:** Segurança e performance aparecem apenas no final.
**Problema:** Adicionar segurança no final é como construir uma casa e depois tentar adicionar a fundação.
**Decisão:** Segurança básica (CSRF, autenticação, permissões) é implementada nos volumes respectivos. Vol 21 faz **auditoria e hardening**. Vol 20 faz **profiling e otimização** com dados reais.

#### Problema 6 — Vol 00 sem entregáveis concretos
**Original:** "Nenhuma linha de código."
**Problema:** Correto como filosofia, mas precisa produzir artefatos concretos e verificáveis.
**Decisão:** Vol 00 entrega: DER completo, wireframes, ADRs, estrutura de pastas, convenções de código, Git Flow e templates de documentação.

---

### 🟡 LACUNAS IDENTIFICADAS E PREENCHIDAS

| Lacuna | Solução |
|---|---|
| Não havia épico de Notificações | Adicionado no Vol 11 (Projetos) |
| Não havia épico de Logs de Auditoria | Adicionado no Vol 22 (Qualidade) |
| Sem estratégia de Multi-tenancy | Definida no Vol 02: tenant por empresa via Company FK |
| Sem épico de Onboarding | Adicionado no Vol 05 (Empresas) |
| React sem gerenciamento de estado | Definido no Vol 17: Context API + React Query |
| Docker apenas no Vol 19 | Docker básico aparece no Vol 01 (dev environment) |

---

### 🟢 DECISÕES ARQUITETURAIS DEFINITIVAS

```
Multi-tenancy:   Company-scoped via ForeignKey
Auth:            Django Sessions (Vol 03) → JWT via DRF (Vol 16)
API:             Django REST Framework em todos os módulos
Frontend:        Django Templates (Vol 04) → React SPA (Vol 17)
Estado React:    Context API + React Query (sem Redux)
Upload:          django-storages local (dev) → S3-compatible (Vol 19)
PDF:             WeasyPrint
Cache:           Redis (Vol 20)
Task Queue:      Celery + Redis (Vol 20)
Testes:          pytest-django desde o Vol 01
Linter:          ruff + black + isort
```

---

## 📊 MARCOS DE EMPREGABILIDADE

| Marco | Volume | O que você terá |
|---|---|---|
| 🥉 Júnior Viável | Vol 03 | Django + PostgreSQL + Auth + Git funcionando |
| 🥈 Júnior Forte | Vol 10 | SaaS com CRM, Produtos, Orçamentos e PDF |
| 🥇 Pleno Competitivo | Vol 16 | API REST completa, JWT, Swagger, DRF |
| 🏆 Diferenciado | Vol 19 | Docker, Nginx, Gunicorn, Deploy real |
| 💎 Full Stack Sênior | Vol 22 | React + Testes + Performance + Segurança |
| 🚀 Portfólio de Elite | Vol 24 | Projeto documentado, publicado e apresentável |

---

## 📋 MASTER BACKLOG COMPLETO

---

## VOL-00 — Engenharia do Projeto
> Código: Zero. Entrega: projeto completamente documentado.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E00.1 | Definição de Escopo e Funcionalidades | 3 | — |
| E00.2 | Modelagem do Banco de Dados (DER) | 4 | E00.1 |
| E00.3 | Wireframes e Fluxos de Tela | 4 | E00.1 |
| E00.4 | Definição de Arquitetura | 3 | E00.2 |
| E00.5 | Estrutura de Pastas e Convenções | 2 | E00.4 |
| E00.6 | Git Flow e Processo de Trabalho | 2 | E00.5 |
| E00.7 | Templates e Documentação Base | 3 | E00.6 |

**Tasks:** ~21 | **Épicos:** 7

---

## VOL-01 — Fundação
> Entrega: http://localhost:8000 com Django rodando em Docker.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E01.1 | Configuração do Ambiente de Desenvolvimento | 4 | Vol 00 |
| E01.2 | Repositório Git e GitHub | 2 | E01.1 |
| E01.3 | Projeto Django e Estrutura Inicial | 5 | E01.2 |
| E01.4 | PostgreSQL e Conexão com Django | 3 | E01.3 |
| E01.5 | Docker e Docker Compose (Ambiente Dev) | 4 | E01.4 |
| E01.6 | Configuração de Settings por Ambiente | 3 | E01.5 |
| E01.7 | Primeiros Testes e CI Base | 2 | E01.6 |

**Tasks:** ~23 | **Épicos:** 7

---

## VOL-02 — Banco de Dados Base
> Entrega: Schema multi-tenant base com migrations e admin funcional.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E02.1 | Model Company (Tenant Base) | 3 | Vol 01 |
| E02.2 | Model User Customizado | 4 | E02.1 |
| E02.3 | Relacionamentos Base e Constraints | 3 | E02.2 |
| E02.4 | Índices e Otimizações Iniciais | 2 | E02.3 |
| E02.5 | Django Admin Base | 3 | E02.4 |
| E02.6 | Fixtures e Dados de Seed | 2 | E02.5 |

**Tasks:** ~17 | **Épicos:** 6

---

## VOL-03 — Autenticação
> Entrega: Cadastro, login, logout, recuperação de senha e perfil funcionando.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E03.1 | Sistema de Cadastro de Usuário | 4 | Vol 02 |
| E03.2 | Sistema de Login e Logout | 3 | E03.1 |
| E03.3 | Sessões e Segurança de Acesso | 3 | E03.2 |
| E03.4 | Recuperação e Redefinição de Senha | 4 | E03.3 |
| E03.5 | Perfil do Usuário e Avatar | 4 | E03.4 |
| E03.6 | Sistema de Permissões Base | 4 | E03.5 |
| E03.7 | Testes de Autenticação | 3 | E03.6 |

**Tasks:** ~25 | **Épicos:** 7

> 🥉 **MARCO: Júnior Viável** — Django + PostgreSQL + Auth + Git funcionando

---

## VOL-04 — Interface Base
> Entrega: Layout, sidebar, navbar, tema escuro, sistema de componentes CSS.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E04.1 | Design System e Tokens CSS | 3 | Vol 03 |
| E04.2 | Layout Base (Sidebar + Navbar) | 4 | E04.1 |
| E04.3 | Tema Escuro e Alternância | 3 | E04.2 |
| E04.4 | Componentes Base (Cards, Buttons, Forms, Tables) | 5 | E04.3 |
| E04.5 | Sistema de Mensagens e Feedback (Toasts, Alerts) | 3 | E04.4 |
| E04.6 | Responsividade e Mobile | 3 | E04.5 |
| E04.7 | Dashboard Placeholder (Shell) | 2 | E04.6 |

**Tasks:** ~23 | **Épicos:** 7

---

## VOL-05 — Empresas
> Entrega: CRUD de empresas, configurações, planos e onboarding.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E05.1 | CRUD de Empresas | 5 | Vol 04 |
| E05.2 | Configurações da Empresa | 4 | E05.1 |
| E05.3 | Upload de Logo da Empresa | 3 | E05.2 |
| E05.4 | Sistema de Planos e Limites | 4 | E05.3 |
| E05.5 | Onboarding — Primeiro Acesso | 3 | E05.4 |
| E05.6 | Admin Django para Empresas | 2 | E05.5 |
| E05.7 | Testes do Módulo Empresa | 3 | E05.6 |

**Tasks:** ~24 | **Épicos:** 7

---

## VOL-06 — Usuários
> Entrega: CRUD de usuários, perfis, roles, convites, pesquisa e filtros.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E06.1 | CRUD de Usuários (Gestão Interna) | 5 | Vol 05 |
| E06.2 | Perfis Detalhados de Usuários | 3 | E06.1 |
| E06.3 | Sistema de Roles e Permissões por Empresa | 5 | E06.2 |
| E06.4 | Convite de Usuários por E-mail | 4 | E06.3 |
| E06.5 | Pesquisa e Filtros de Usuários | 3 | E06.4 |
| E06.6 | Testes do Módulo Usuários | 3 | E06.5 |

**Tasks:** ~23 | **Épicos:** 6

---

## VOL-07 — Equipes
> Entrega: Times, membros, papéis e permissões por equipe.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E07.1 | CRUD de Equipes | 4 | Vol 06 |
| E07.2 | Membros e Papéis nas Equipes | 4 | E07.1 |
| E07.3 | Permissões por Equipe | 4 | E07.2 |
| E07.4 | Listagem e Pesquisa de Equipes | 2 | E07.3 |
| E07.5 | Testes do Módulo Equipes | 3 | E07.4 |

**Tasks:** ~17 | **Épicos:** 5

---

## VOL-08 — Clientes
> Entrega: CRM básico, CRUD PF/PJ, histórico e importação CSV.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E08.1 | CRUD de Clientes (PF e PJ) | 5 | Vol 07 |
| E08.2 | Endereço e Dados de Contato | 3 | E08.1 |
| E08.3 | Pesquisa e Filtros Avançados | 3 | E08.2 |
| E08.4 | Histórico de Interações | 4 | E08.3 |
| E08.5 | Importação de Clientes via CSV | 3 | E08.4 |
| E08.6 | Testes do Módulo Clientes | 3 | E08.5 |

**Tasks:** ~21 | **Épicos:** 6

---

## VOL-09 — Produtos
> Entrega: Catálogo de produtos, categorias, imagens e estoque básico.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E09.1 | CRUD de Categorias de Produtos | 3 | Vol 08 |
| E09.2 | CRUD de Produtos e Serviços | 5 | E09.1 |
| E09.3 | Upload de Imagens de Produtos | 3 | E09.2 |
| E09.4 | Controle de Estoque Básico | 4 | E09.3 |
| E09.5 | Pesquisa e Filtros de Produtos | 3 | E09.4 |
| E09.6 | Testes do Módulo Produtos | 3 | E09.5 |

**Tasks:** ~21 | **Épicos:** 6

---

## VOL-10 — Orçamentos
> Entrega: Orçamentos com itens, cálculos, PDF, status e histórico.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E10.1 | CRUD de Orçamentos | 5 | Vol 09 + Vol 08 |
| E10.2 | Itens do Orçamento e Cálculos | 4 | E10.1 |
| E10.3 | Geração de PDF (WeasyPrint) | 4 | E10.2 |
| E10.4 | Fluxo de Status e Aprovação | 4 | E10.3 |
| E10.5 | Histórico e Versões de Orçamentos | 3 | E10.4 |
| E10.6 | Envio por E-mail | 3 | E10.5 |
| E10.7 | Testes do Módulo Orçamentos | 4 | E10.6 |

**Tasks:** ~27 | **Épicos:** 7

> 🥈 **MARCO: Júnior Forte** — SaaS com CRM + Produtos + Orçamentos + PDF

---

## VOL-11 — Projetos
> Entrega: Projetos, etapas, membros, status e notificações.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E11.1 | CRUD de Projetos | 5 | Vol 10 |
| E11.2 | Etapas e Marcos do Projeto | 4 | E11.1 |
| E11.3 | Membros e Papéis no Projeto | 3 | E11.2 |
| E11.4 | Status e Ciclo de Vida do Projeto | 3 | E11.3 |
| E11.5 | Sistema de Notificações Internas | 4 | E11.4 |
| E11.6 | Vinculação com Orçamentos e Clientes | 2 | E11.5 |
| E11.7 | Testes do Módulo Projetos | 3 | E11.6 |

**Tasks:** ~24 | **Épicos:** 7

---

## VOL-12 — Kanban
> Entrega: Quadros, listas, cards, drag and drop, labels e comentários.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E12.1 | CRUD de Quadros Kanban | 4 | Vol 11 |
| E12.2 | CRUD de Listas (Colunas) | 3 | E12.1 |
| E12.3 | CRUD de Cards (Tarefas) | 5 | E12.2 |
| E12.4 | Drag and Drop de Cards | 4 | E12.3 |
| E12.5 | Labels, Responsáveis e Datas nos Cards | 4 | E12.4 |
| E12.6 | Comentários nos Cards | 3 | E12.5 |
| E12.7 | Testes do Módulo Kanban | 3 | E12.6 |

**Tasks:** ~26 | **Épicos:** 7

---

## VOL-13 — Arquivos
> Entrega: Upload, preview, download e permissões de arquivos.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E13.1 | Upload de Arquivos (django-storages local) | 4 | Vol 12 |
| E13.2 | Vinculação de Arquivos a Entidades | 3 | E13.1 |
| E13.3 | Preview de Arquivos no Browser | 4 | E13.2 |
| E13.4 | Download e Controle de Acesso | 3 | E13.3 |
| E13.5 | Gerenciador de Arquivos por Projeto | 3 | E13.4 |
| E13.6 | Testes do Módulo Arquivos | 3 | E13.5 |

**Tasks:** ~20 | **Épicos:** 6

---

## VOL-14 — Calendário
> Entrega: Calendário visual, eventos, vinculação com projetos e lembretes.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E14.1 | CRUD de Eventos | 4 | Vol 13 |
| E14.2 | Calendário Visual (FullCalendar.js) | 4 | E14.1 |
| E14.3 | Vinculação com Projetos e Cards | 3 | E14.2 |
| E14.4 | Lembretes e Notificações | 3 | E14.3 |
| E14.5 | Filtros por Equipe e Usuário | 2 | E14.4 |
| E14.6 | Testes do Módulo Calendário | 3 | E14.5 |

**Tasks:** ~19 | **Épicos:** 6

---

## VOL-15 — Dashboard
> Entrega: KPIs, gráficos Chart.js, métricas reais e filtros.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E15.1 | KPIs e Métricas Gerais | 4 | Vol 14 |
| E15.2 | Gráficos de Projetos e Orçamentos | 4 | E15.1 |
| E15.3 | Gráficos de Clientes e Produtos | 3 | E15.2 |
| E15.4 | Filtros Temporais e por Empresa | 3 | E15.3 |
| E15.5 | Widgets Customizáveis | 3 | E15.4 |
| E15.6 | Testes do Módulo Dashboard | 2 | E15.5 |

**Tasks:** ~19 | **Épicos:** 6

---

## VOL-16 — API REST
> Entrega: API com JWT, Swagger, versionamento, paginação e throttling.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E16.1 | Autenticação JWT (simplejwt) | 4 | Vol 15 |
| E16.2 | Serializers Profissionais e Aninhados | 5 | E16.1 |
| E16.3 | ViewSets e Routers DRF | 4 | E16.2 |
| E16.4 | Documentação Swagger (drf-spectacular) | 3 | E16.3 |
| E16.5 | Paginação, Filtros e Ordenação Avançados | 4 | E16.4 |
| E16.6 | Versionamento da API | 3 | E16.5 |
| E16.7 | Rate Limiting e Throttling | 3 | E16.6 |
| E16.8 | Testes da API | 4 | E16.7 |

**Tasks:** ~30 | **Épicos:** 8

> 🥇 **MARCO: Pleno Competitivo** — API REST completa, JWT, Swagger, DRF profissional

---

## VOL-17 — Frontend React
> Entrega: SPA React completo consumindo toda a API.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E17.1 | Setup React (Vite) e Estrutura | 4 | Vol 16 |
| E17.2 | Autenticação React (JWT + Context API) | 5 | E17.1 |
| E17.3 | Layout Base e Roteamento (React Router) | 4 | E17.2 |
| E17.4 | Gerenciamento de Estado (React Query) | 4 | E17.3 |
| E17.5 | Telas de Empresas e Usuários | 5 | E17.4 |
| E17.6 | Telas de Clientes e Produtos | 5 | E17.5 |
| E17.7 | Telas de Orçamentos (com Preview PDF) | 5 | E17.6 |
| E17.8 | Telas de Projetos e Kanban (Drag and Drop) | 6 | E17.7 |
| E17.9 | Telas de Arquivos e Calendário | 5 | E17.8 |
| E17.10 | Dashboard React com Gráficos (Recharts) | 5 | E17.9 |

**Tasks:** ~48 | **Épicos:** 10

---

## VOL-18 — Testes
> Entrega: Cobertura >80%, CI no GitHub Actions, testes de integração.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E18.1 | Auditoria de Cobertura de Testes | 3 | Vol 17 |
| E18.2 | Testes de Integração (API End-to-End) | 5 | E18.1 |
| E18.3 | Testes de Carga (Locust) | 3 | E18.2 |
| E18.4 | CI com GitHub Actions | 4 | E18.3 |
| E18.5 | Fixtures e Factories (factory_boy) | 3 | E18.4 |
| E18.6 | Relatório de Qualidade | 2 | E18.5 |

**Tasks:** ~20 | **Épicos:** 6

---

## VOL-19 — DevOps
> Entrega: Docker Compose produção, Gunicorn, Nginx, HTTPS e deploy automatizado.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E19.1 | Docker Compose de Produção | 4 | Vol 18 |
| E19.2 | Configuração do Gunicorn | 3 | E19.1 |
| E19.3 | Configuração do Nginx | 4 | E19.2 |
| E19.4 | HTTPS com Let's Encrypt | 3 | E19.3 |
| E19.5 | Variáveis de Ambiente e Secrets | 3 | E19.4 |
| E19.6 | Storage S3-Compatible para Arquivos | 3 | E19.5 |
| E19.7 | Pipeline de Deploy (GitHub Actions) | 4 | E19.6 |
| E19.8 | Backup e Recovery do Banco | 3 | E19.7 |

**Tasks:** ~27 | **Épicos:** 8

> 🏆 **MARCO: Diferenciado** — Docker, Nginx, Gunicorn, Deploy real e automatizado

---

## VOL-20 — Performance
> Entrega: Queries otimizadas, Redis cache, Celery para tasks assíncronas.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E20.1 | Profiling e Detecção de Gargalos | 3 | Vol 19 |
| E20.2 | Otimização de Queries Django | 4 | E20.1 |
| E20.3 | Cache com Redis (django-redis) | 4 | E20.2 |
| E20.4 | Celery para Tarefas Assíncronas (PDF, E-mail) | 5 | E20.3 |
| E20.5 | Otimização de Assets Frontend | 3 | E20.4 |
| E20.6 | Monitoramento com Django Debug Toolbar | 2 | E20.5 |

**Tasks:** ~21 | **Épicos:** 6

---

## VOL-21 — Segurança
> Entrega: OWASP checklist aplicado, headers de segurança e logs de auditoria.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E21.1 | Auditoria de Autenticação e Sessões | 3 | Vol 20 |
| E21.2 | Proteção CSRF, XSS e SQL Injection | 3 | E21.1 |
| E21.3 | Security Headers (django-csp, HSTS) | 3 | E21.2 |
| E21.4 | Rate Limiting e Proteção Força Bruta | 3 | E21.3 |
| E21.5 | Logs de Auditoria e Rastreabilidade | 4 | E21.4 |
| E21.6 | Gestão de Secrets e Variáveis Sensíveis | 2 | E21.5 |
| E21.7 | Testes de Segurança (Bandit) | 3 | E21.6 |

**Tasks:** ~21 | **Épicos:** 7

---

## VOL-22 — Qualidade
> Entrega: Codebase limpo, SOLID, Service Layer, Repository Pattern, linters.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E22.1 | Aplicação de SOLID no Backend | 4 | Vol 21 |
| E22.2 | Service Layer — Separação de Responsabilidades | 5 | E22.1 |
| E22.3 | Repository Pattern nos Módulos Principais | 4 | E22.2 |
| E22.4 | Configuração de Linters (ruff, black, isort) | 3 | E22.3 |
| E22.5 | Logging Estruturado | 3 | E22.4 |
| E22.6 | Documentação Técnica Final (docstrings, type hints) | 4 | E22.5 |
| E22.7 | Code Review Final e Refatoração | 3 | E22.6 |

**Tasks:** ~26 | **Épicos:** 7

> 💎 **MARCO: Full Stack Sênior** — React + Testes + Performance + Segurança + Arquitetura limpa

---

## VOL-23 — Portfólio
> Entrega: README de elite, landing page, diagramas C4 e documentação pública.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E23.1 | README de Elite (badges, screenshots, GIF demo) | 4 | Vol 22 |
| E23.2 | Landing Page do Projeto (HTML/CSS) | 5 | E23.1 |
| E23.3 | Diagramas de Arquitetura (C4 Model) | 3 | E23.2 |
| E23.4 | Documentação Técnica Pública | 3 | E23.3 |
| E23.5 | Case Study — Decisões e Aprendizados | 2 | E23.4 |

**Tasks:** ~17 | **Épicos:** 5

---

## VOL-24 — Empregabilidade
> Entrega: Currículo, LinkedIn, GitHub e mock interviews prontos.

| # | Épico | Tasks Est. | Dependências |
|---|---|---|---|
| E24.1 | Currículo Técnico Baseado no Projeto | 3 | Vol 23 |
| E24.2 | LinkedIn com Projeto em Destaque | 3 | E24.1 |
| E24.3 | GitHub Profile e Repositório de Elite | 3 | E24.2 |
| E24.4 | Mock Interviews Técnicas | 4 | E24.3 |
| E24.5 | Desafios LeetCode Relacionados às Features | 3 | E24.4 |
| E24.6 | Plano de Ação para Aplicação de Vagas | 2 | E24.5 |

**Tasks:** ~18 | **Épicos:** 6

> 🚀 **MARCO: Portfólio de Elite** — Projeto publicado e apresentável em qualquer entrevista

---

## 📊 RESUMO EXECUTIVO

| Categoria | Quantidade |
|---|---|
| **Volumes** | 25 (Vol 00 ao Vol 24) |
| **Épicos** | 162 |
| **Tasks Estimadas** | ~551 |
| **Subtasks Estimadas** | ~1.100–1.650 |
| **Duração Estimada** | 10–18 meses (dedicação parcial) |

---

## ⚙️ DECISÕES TÉCNICAS CONSOLIDADAS (ADRs)

| Decisão | Escolha | Justificativa |
|---|---|---|
| Multi-tenancy | Company FK em todos os models | Simples, seguro, suficiente para o escopo |
| Auth Fase 1 | Django Sessions | Nativo, seguro, sem overhead |
| Auth Fase 2 | JWT (simplejwt) | Para o React SPA consumir a API |
| PDF | WeasyPrint | Python puro, sem dependências de browser |
| Cache | Redis + django-redis | Padrão de mercado |
| Task Queue | Celery + Redis | Para PDF, email e tasks pesadas |
| Frontend Fase 1 | Django Templates + CSS | Aprender render server-side primeiro |
| Frontend Fase 2 | React + Vite | SPA profissional consumindo a API |
| Estado React | Context API + React Query | Sem over-engineering (sem Redux) |
| Testes | pytest-django + factory_boy | Padrão Python profissional |
| Linter | ruff + black + isort | Stack moderna de qualidade |
| Drag and Drop | @dnd-kit/core (React) | Mais moderno que react-beautiful-dnd |
| Gráficos Backend | Chart.js via CDN | Simples para templates Django |
| Gráficos React | Recharts | Componentes React nativos |
| Calendário | FullCalendar.js | Mais completo e extensível |
| Upload Fase 1 | django-storages local | Desenvolvimento simples |
| Upload Fase 2 | S3-compatible | Produção escalável (Vol 19) |

---

*Este documento é o contrato arquitetural do Nexus Workspace.*
*Nenhuma decisão aqui deve ser alterada sem registro formal de motivo.*
*Versão: 1.0.0 — Aprovação Pendente*
