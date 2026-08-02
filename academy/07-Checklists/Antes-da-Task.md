# TEMPLATE DE COMMIT

## Formato
\\\
tipo(escopo): descrição curta em imperativo

[Corpo opcional — O QUE e POR QUÊ, não como]

Refs: #task-id
\\\

## Tipos
- feat: nova funcionalidade
- fix: correção de bug
- docs: apenas documentação
- test: adição/correção de testes
- refactor: refatoração sem mudança de comportamento
- style: formatação, ponto e vírgula, etc
- chore: atualizações de build/dependências

## Exemplos
\\\
feat(auth): implementa login com sessão Django
fix(users): corrige validação de email duplicado
test(auth): adiciona testes de autenticação completos
refactor(services): extrai lógica de negócio da view para service
docs(vol-03): documenta sistema de autenticação
\\\
"@ | Set-Content "c:\Users\Caveira Soliver\Documents\Nexus Workspace\academy\06-Templates\COMMIT_TEMPLATE.md" -Encoding UTF8

# ============================================================
# 07-Checklists
# ============================================================
@"
# ANTES DA TASK

Use antes de começar qualquer task.

- [ ] Lí o objetivo completo da task
- [ ] Entendo o contexto e por que esta task existe
- [ ] Verifiquei as dependências (task anterior concluída)
- [ ] Entendo quais arquivos serão criados e alterados
- [ ] Entendo o fluxo completo de funcionamento
- [ ] Criei a branch correta: feature/vol-XX-descricao
- [ ] Tenho o ambiente rodando (Docker up)
- [ ] Revisei o código existente relacionado
