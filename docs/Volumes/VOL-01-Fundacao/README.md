# VOL-01 — Fundação

> **Objetivo:** Fazer o projeto existir e rodar localmente.
> **Entrega:** http://localhost:8000 respondendo com Django + PostgreSQL rodando em Docker.
> **Primeiro código de produção do projeto.**

---

## Por que este volume existe?

Antes de construir qualquer funcionalidade, o projeto precisa de um **ambiente profissional** funcionando.

Isso significa:
- Python instalado e configurado corretamente
- Django rodando com PostgreSQL (não SQLite)
- Docker para isolar o ambiente (funciona em qualquer máquina)
- Git conectado ao GitHub
- Settings organizados por ambiente (dev vs produção)
- pytest configurado desde o primeiro dia

Sem esse alicerce, cada volume futuro terá problemas de configuração.

## Status

🔄 Em andamento

## Épicos

| # | Épico | Tasks | Status |
|---|---|---|---|
| E01.1 | Configuração do Ambiente de Desenvolvimento | 4 | ⏳ |
| E01.2 | Repositório Git e GitHub | 2 | ⏳ |
| E01.3 | Projeto Django e Estrutura Inicial | 5 | ⏳ |
| E01.4 | PostgreSQL e Conexão com Django | 3 | ⏳ |
| E01.5 | Docker e Docker Compose (Ambiente Dev) | 4 | ⏳ |
| E01.6 | Configuração de Settings por Ambiente | 3 | ⏳ |
| E01.7 | Primeiros Testes e CI Base | 2 | ⏳ |

**Total: 23 tasks**

## Entrega final do volume

Ao concluir o Vol 01, você terá:

`
✅ Python 3.12 instalado
✅ VS Code configurado com extensões Python
✅ Git + GitHub configurados
✅ Docker e Docker Compose instalados
✅ Projeto Django criado com estrutura profissional
✅ PostgreSQL conectado ao Django (dentro do Docker)
✅ django.test passando no terminal
✅ docker-compose up → sistema rodando em localhost:8000
✅ Primeiro commit semântico no GitHub
`

## Critérios de Conclusão do Volume

- [ ] \docker-compose up\ levanta todos os serviços sem erros
- [ ] http://localhost:8000 retorna a página Django
- [ ] \pytest\ roda e todos os testes passam
- [ ] Código está no GitHub na branch develop
- [ ] Settings de dev e produção separados
- [ ] .env.example atualizado com todas as variáveis necessárias
