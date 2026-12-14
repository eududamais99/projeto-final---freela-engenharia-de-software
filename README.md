**# Corte Certo — Sistema de Agendamento para Barbearias

Projeto freelance: aplicação web de agendamento de serviços para barbearias.
O cliente cria conta, escolhe o serviço e o horário, acompanha seus agendamentos
e visualiza um painel com resumo e gráfico.

**Desenvolvimento:** Eduardo Adelino Garcia Junior

## Stack

| Item | Tecnologia |
|---|---|
| Back-end | Python 3.12 + Flask (padrão **MVC**) |
| Banco de dados | PostgreSQL (produção) · SQLite (testes/dev) |
| Front-end | HTML, CSS e JavaScript puros (responsivo) |
| Testes | `unittest` (compatível com `pytest`) |
| Hospedagem | Render (web service + PostgreSQL) |

## Funcionalidades

- Cadastro, login e edição de perfil (com troca de senha)
- Catálogo de serviços da barbearia
- Criação de agendamentos com validação de data futura, horário comercial (08h–20h) e horário livre
- Listagem com paginação, busca, filtro por status e ordenação
- Conclusão, cancelamento e exclusão de agendamentos
- Painel com totais por status, por serviço e próximo horário
- Layout responsivo: tabelas viram cartões em telas pequenas

## Estrutura do repositório

```
backend/    app/models (M) · app/controllers (C) · app/db.py · app/validators.py · tests/
frontend/   index.html (V) · style.css · app.js
database/   schema.sql (tabelas, restrições, índices e carga inicial)
docs/       documentação do projeto
render.yaml configuração de deploy
```

**Model** (`backend/app/models`) concentra o SQL; **Controller** (`backend/app/controllers`)
recebe as requisições, valida e responde JSON; **View** é o front-end em `frontend/`, que consome a API.

## Como rodar localmente

```bash
cd backend
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m flask --app wsgi run --debug                  # http://127.0.0.1:5000 (usa SQLite local)
```

Para usar PostgreSQL localmente, defina:
`DATABASE_URL=postgresql://usuario:senha@localhost:5432/corte_certo`

## Testes

```bash
cd backend
python -m unittest -v      # ou: pytest
```

Cobrem validações (data futura, horário comercial, senha, e-mail), autenticação, perfil,
agendamentos, paginação/filtro/ordenação, isolamento entre usuários e dashboard.

## Deploy no Render

1. Suba este repositório no GitHub.
2. No Render: **New → Blueprint** e selecione o repositório (o `render.yaml` cria o web service e o PostgreSQL).
3. Aguarde o build; a URL gerada (ex.: `https://corte-certo.onrender.com`) é a aplicação em produção.

> O plano gratuito do PostgreSQL do Render expira após um período. Para um banco permanente
> gratuito, use Neon ou Supabase e cole a connection string na variável `DATABASE_URL`.

## API (resumo)

| Método e rota | Descrição |
|---|---|
| `POST /api/auth/register` · `/login` · `/logout` · `GET /api/auth/me` | Conta e sessão |
| `PUT /api/perfil` · `PUT /api/perfil/senha` | Editar dados e trocar senha |
| `GET /api/servicos` | Lista de serviços |
| `GET /api/agendamentos?pagina&por_pagina&q&status&ordem&direcao` | Listagem paginada, filtrada e ordenada |
| `POST /api/agendamentos` | Criar (data futura, 08h–20h, horário livre) |
| `PATCH /api/agendamentos/<id>/status` · `DELETE /api/agendamentos/<id>` | Concluir/cancelar e excluir |
| `GET /api/dashboard` | Totais por status, por serviço e próximo horário |

## Qualidade e robustez

- E-mail duplicado no perfil retorna 409 com mensagem clara (sem erro 500)
- Datas retroativas bloqueadas no front-end e no back-end
- Índices em `agendamentos (usuario_id, data_hora)` e `(status)` para manter o painel rápido
- Proteção contra duplo clique: botão desabilitado durante a requisição + índice único de horário ativo no banco

## Próximos passos (roadmap)

- Recuperação de senha por e-mail
- Upload de foto de perfil
- Exportação de relatórios em PDF
- Notificações em tempo real
- Tema escuro manual
- Integração com pagamentos**
