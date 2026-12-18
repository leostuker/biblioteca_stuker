# Biblioteca Stüker

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose.yaml-2496ED?logo=docker&logoColor=white)

Sistema web de catalogação e acervo pessoal de livros, leituras e empréstimos. Foi feito para substituir planilhas e serviços externos, centralizando o catálogo da biblioteca em um servidor próprio com busca rápida, ficha detalhada por obra e controle individual de leitura.

O backend usa FastAPI (`backend/main.py`) com PostgreSQL 16 via `psycopg2-binary` (sem ORM), organizado em rotas (`backend/rotas/`) e serviços (`backend/servicos/`), incluindo importação inicial de `dados/libib.csv` e busca por ISBN. O frontend usa renderização server-side com Jinja2 (`frontend/templates/`), HTML semântico e CSS puro (`frontend/static/style.css`).

## Sumário

- [Funcionalidades](#funcionalidades)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e execução](#instalação-e-execução)
- [Uso](#uso)
- [Testes](#testes)
- [Estrutura do projeto](#estrutura-do-projeto)

## Funcionalidades

- Catálogo em ordem alfabética com capa, autor, ano e status.
- Busca por texto livre (título, autor, ISBN) e filtro por tags temáticas.
- Ficha detalhada de cada livro com editora, páginas, formato, ISBN-10, ISBN-13 e sinopse.
- Estante pessoal (`Minhas Leituras`) com status de leitura (`Lendo`, `Quero Ler`, `Lido`, `Abandonado`), notas de 1 a 5 estrelas e resenhas.
- Autenticação com sessões assinadas (`itsdangerous`), registro de novos usuários e perfis.
- Controle de empréstimos informais com registro de destinatário, contato e devolução.
- Painel administrativo para cadastro, edição e exclusão de livros, empréstimos e gerenciamento de usuários.
- Carga automática inicial a partir de `dados/libib.csv`.

## Pré-requisitos

- Docker e Docker Compose

Variáveis de ambiente em `.env.example`:

| Variável | Padrão | Descrição |
|---|---|---|
| `DB_USER` | `leo` | Usuário do PostgreSQL |
| `DB_PASS` | `1998` | Senha do PostgreSQL |
| `DB_NAME` | `biblioteca_stuker` | Nome do banco |
| `DB_PORT` | `5433` | Porta exposta do PostgreSQL |
| `API_PORT` | `8001` | Porta exposta da aplicação |
| `SECRET_KEY` | `chave_secreta_biblioteca_stuker_1998` | Chave para assinar sessões (troque em produção) |
| `ADMIN_USER` | `leo` | Usuário administrador inicial |
| `ADMIN_PASS` | `1998` | Senha do administrador inicial |
| `ADMIN_NOME` | `Leonardo Stüker` | Nome exibido do administrador |
| `ADMIN_EMAIL` | `leo@stuker.dev` | E-mail do administrador |

## Instalação e execução

1. Clone o repositório e configure o `.env`:

```bash
git clone https://github.com/leostuker/biblioteca_stuker.git
cd biblioteca_stuker
cp .env.example .env
```

2. Ajuste `DB_PASS`, `ADMIN_PASS` e `SECRET_KEY` no `.env` se for expor fora da rede local.

3. Suba os containers:

```bash
docker compose up -d --build
```

O `compose.yaml` sobe `postgres` (`postgres:16-alpine`) e `api` (com healthcheck em `/health`), montando `./dados`, `./frontend` e `./backend` como volumes somente leitura. Acesse `http://localhost:8001`.

## Uso

Principais rotas definidas em `backend/rotas/` e `backend/main.py`:

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/health` | Verifica disponibilidade da aplicação |
| `GET` | `/` | Catálogo principal com busca e filtros |
| `GET` | `/livros/{id}` | Ficha detalhada da obra |
| `GET` / `POST` | `/login` | Autenticação de usuário |
| `GET` / `POST` | `/registro` | Cadastro de novo leitor |
| `GET` / `POST` | `/logout` | Encerra a sessão |
| `GET` | `/minhas-leituras` | Estante pessoal do usuário logado |
| `POST` | `/livros/{id}/status-leitura` | Atualiza status de leitura |
| `POST` | `/livros/{id}/resenha` | Salva nota e resenha |
| `GET` / `POST` | `/livros/novo` | Cadastro de livro (admin) |
| `GET` / `POST` | `/livros/{id}/editar` | Edição de livro (admin) |
| `POST` | `/livros/{id}/excluir` | Exclusão de livro (admin) |
| `GET` | `/emprestimos` | Lista de empréstimos (admin) |
| `POST` | `/emprestimos/novo` | Registra novo empréstimo (admin) |
| `POST` | `/emprestimos/{id}/devolver` | Marca devolução (admin) |
| `GET` | `/usuarios` | Gerenciamento de usuários (admin) |
| `POST` | `/usuarios/{id}/perfil` | Altera perfil do usuário (admin) |
| `POST` | `/usuarios/{id}/excluir` | Remove usuário (admin) |

## Testes

Execute os testes com `pytest` dentro da imagem do container:

```bash
docker run --rm -e PYTHONPATH=/app -v $(pwd)/tests:/app/tests biblioteca_stuker-api pytest -v tests/
```

Os testes cobrem parser CSV (`tests/test_csv_parser.py`), busca por ISBN (`tests/test_isbn_lookup.py`) e segurança (`tests/test_seguranca.py`).

## Estrutura do projeto

```text
biblioteca_stuker/
├── backend/
│   ├── main.py
│   ├── bd.py
│   ├── seguranca.py
│   ├── rotas/
│   │   ├── admin_rotas.py
│   │   ├── auth_rotas.py
│   │   ├── catalogo_rotas.py
│   │   └── leituras_rotas.py
│   └── servicos/
│       ├── emprestimos_servico.py
│       ├── importador_csv.py
│       ├── isbn_servico.py
│       ├── leituras_servico.py
│       ├── livros_servico.py
│       └── usuarios_servico.py
├── dados/
│   └── libib.csv
├── docs/
│   └── planejamento_busca_isbn.md
├── frontend/
│   ├── static/
│   └── templates/
├── tests/
├── Dockerfile
├── compose.yaml
├── requirements.txt
└── .env.example
```