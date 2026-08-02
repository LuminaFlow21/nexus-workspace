# PADRÕES DE CÓDIGO — NEXUS WORKSPACE

## Python

- Estilo: PEP 8
- Formatador: black (linha max: 88)
- Linter: ruff
- Imports: isort

## Nomenclatura

| Tipo | Padrão | Exemplo |
|---|---|---|
| Variáveis | snake_case | user_name |
| Funções | snake_case | get_user_by_email |
| Classes | PascalCase | UserProfile |
| Constants | UPPER_SNAKE | MAX_FILE_SIZE |
| Apps Django | snake_case | user_accounts |
| Models | PascalCase singular | Company, UserProfile |
| URLs | kebab-case | /user-profile/edit/ |
| Templates | snake_case.html | user_list.html |

## Commits Semânticos

`
feat: adiciona sistema de login
fix: corrige validação de email
docs: atualiza README do Vol 03
test: adiciona testes de autenticação
refactor: extrai lógica de permissão para service
style: formata arquivos com black
chore: atualiza dependências
`

## Estrutura de Views Django

`python
# Sempre separar:
# - Views: apenas HTTP request/response
# - Services: lógica de negócio
# - Models: apenas dados e comportamento de dados
`
"@ | Set-Content "c:\Users\Caveira Soliver\Documents\Nexus Workspace\docs\CODING_STANDARDS.md" -Encoding UTF8

# docs/GIT_FLOW.md
@"
# GIT FLOW — NEXUS WORKSPACE

## Branches

| Branch | Propósito |
|---|---|
| main | Código de produção estável |
| develop | Integração contínua |
| feature/vol-XX-descricao | Features de cada volume |
| fix/descricao | Correções de bugs |
| docs/descricao | Apenas documentação |

## Fluxo por Task

1. Criar branch: \git checkout -b feature/vol-01-django-setup\
2. Desenvolver a task
3. Commitar com semântica: \git commit -m 'feat: configura projeto Django base'\
4. Push para origin: \git push origin feature/vol-01-django-setup\
5. Abrir Pull Request para develop
6. Code review
7. Merge

## Padrão de Commit

\\\
tipo(escopo): descrição curta

Corpo explicativo (opcional)

Refs: #task-id
\\\

## Exemplos

\\\
feat(auth): implementa sistema de login com sessão Django
fix(users): corrige bug na validação de email duplicado
docs(vol-03): adiciona documentação da autenticação
test(auth): adiciona testes de login e logout
\\\
"@ | Set-Content "c:\Users\Caveira Soliver\Documents\Nexus Workspace\docs\GIT_FLOW.md" -Encoding UTF8

# docs/ROADMAP_PROGRESS.md
@"
# PROGRESSO DO ROADMAP — NEXUS WORKSPACE

> Última atualização: 2026-08-02

## Status Geral

- **Volume atual:** Vol 00 — Engenharia do Projeto
- **Progresso total:** 0%

## Volumes

| Volume | Status | Início | Conclusão |
|---|---|---|---|
| Vol 00 — Engenharia | 🔄 Em andamento | 2026-08-02 | — |
| Vol 01 — Fundação | ⏳ Aguardando | — | — |
| Vol 02 — Banco | ⏳ Aguardando | — | — |
| Vol 03 — Autenticação | ⏳ Aguardando | — | — |
| Vol 04 — Interface | ⏳ Aguardando | — | — |
| Vol 05 — Empresas | ⏳ Aguardando | — | — |
| Vol 06 — Usuários | ⏳ Aguardando | — | — |
| Vol 07 — Equipes | ⏳ Aguardando | — | — |
| Vol 08 — Clientes | ⏳ Aguardando | — | — |
| Vol 09 — Produtos | ⏳ Aguardando | — | — |
| Vol 10 — Orçamentos | ⏳ Aguardando | — | — |
| Vol 11 — Projetos | ⏳ Aguardando | — | — |
| Vol 12 — Kanban | ⏳ Aguardando | — | — |
| Vol 13 — Arquivos | ⏳ Aguardando | — | — |
| Vol 14 — Calendário | ⏳ Aguardando | — | — |
| Vol 15 — Dashboard | ⏳ Aguardando | — | — |
| Vol 16 — API REST | ⏳ Aguardando | — | — |
| Vol 17 — Frontend React | ⏳ Aguardando | — | — |
| Vol 18 — Testes | ⏳ Aguardando | — | — |
| Vol 19 — DevOps | ⏳ Aguardando | — | — |
| Vol 20 — Performance | ⏳ Aguardando | — | — |
| Vol 21 — Segurança | ⏳ Aguardando | — | — |
| Vol 22 — Qualidade | ⏳ Aguardando | — | — |
| Vol 23 — Portfólio | ⏳ Aguardando | — | — |
| Vol 24 — Empregabilidade | ⏳ Aguardando | — | — |
