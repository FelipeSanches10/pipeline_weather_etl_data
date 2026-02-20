# Pipeline de Dados Climaticos de São Paulo

Projeto de pipeline ETL para coletar dados meteorológicos da API OpenWeatherMap, transformar em formato tabular e carregar em PostgreSQL, orquestrado com Apache Airflow (Docker Compose).

## Objetivo

Executar uma DAG chamada `weather_pipeline` que, a cada hora:

1. Extrai dados do clima de São Paulo (BR) via API.
2. Transforma o JSON em um `DataFrame` limpo.
3. Carrega os dados na tabela `sp_weather` no PostgreSQL.

## Arquitetura

- Orquestração: Apache Airflow `3.1.7`
- Executor: `CeleryExecutor`
- Broker: Redis
- Banco do Airflow e destino do ETL: PostgreSQL 16
- Linguagem: Python `>=3.12`

Fluxo da DAG:

`extract` -> `transform` -> `load`

## Estrutura do projeto

- `dags/weather_dag.py`: definição da DAG e tasks.
- `src/extract_data.py`: chamada da API e persistência do JSON.
- `src/transform_data.py`: normalização e transformação dos dados.
- `src/load_data.py`: conexão com PostgreSQL e carga via `to_sql`.
- `data/weather_data.json`: arquivo bruto extraído.
- `config/.env`: credenciais e parâmetros.
- `docker-compose.yaml`: infraestrutura local do Airflow.

## Como executar

### 1. Subir Airflow com Docker

```bash
docker compose up -d
```

Se for a primeira execução e precisar inicializar do zero:

```bash
docker compose down -v
docker compose up airflow-init
docker compose up -d
```

### 2. Acessar Airflow

- URL: `http://localhost:8080`
- Usuário/senha padrão (neste template): `airflow` / `airflow`

### 3. Ativar DAG

- DAG: `weather_pipeline`
- Despausar e acionar manualmente, ou aguardar o schedule (`0 */1 * * *`).

## Variáveis de ambiente

Arquivo principal: `config/.env`

Exemplo recomendado:

```env
API_KEY="SUA_API_KEY"
DB_HOST=postgres
DB_PORT=5432
DB_NAME=airflow
DB_USER=airflow
DB_PASSWORD=airflow
```

Observações:

- `DB_HOST=postgres` é obrigatório no ambiente Docker do Airflow.
- Campos legados (`user`, `password`, `database`) ainda são aceitos como fallback no código, mas prefira `DB_*`.

## Dependências Python

Definidas em `pyproject.toml`:

- `apache-airflow==3.1.7`
- `pandas`
- `requests`
- `sqlalchemy`
- `psycopg2-binary`
- `python-dotenv`

## O que foi corrigido nesta sessão

### 1) `ModuleNotFoundError: No module named 'extract_data'`

Problema:

- O DAG importava `extract_data` antes de garantir que `/opt/airflow/src` estivesse no `sys.path`.

Correção aplicada em `dags/weather_dag.py`:

- Inserção de `src` no `sys.path` **antes** dos imports locais.
- Padronização usando `project_root` + `src_path`.

Também foi corrigido:

- URL da API estava como string literal com `{API_KEY}`; agora usa f-string com a variável real.

### 2) `TypeError: 'depends_on_past' ... expects bool, got str 'False'`

Problema:

- `depends_on_past` estava como string em `default_args`.

Correção aplicada em `dags/weather_dag.py`:

- Alterado de `'False'` para `False`.

### 3) `OperationalError ... connection to server at "localhost" ... refused`

Problema:

- Dentro do container do Airflow, `localhost` aponta para o próprio container, não para o serviço Postgres.

Correções aplicadas:

- Em `src/load_data.py`:
  - Fallback de host alterado para `postgres`.
  - Priorização de variáveis `DB_*` com fallback para variáveis legadas.
  - Defaults seguros para ambiente local (`airflow/airflow/airflow`).

- Em `config/.env`:
  - adicionadas `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`.

## Arquivos alterados

- `dags/weather_dag.py`
- `src/load_data.py`
- `config/.env`
- `README.md`

## Comandos úteis

Reiniciar componentes do Airflow após mudanças em DAG/código/env:

```bash
docker compose restart airflow-scheduler airflow-worker airflow-dag-processor airflow-apiserver
```

Ver logs do scheduler:

```bash
docker compose logs -f airflow-scheduler
```

Ver logs do worker:

```bash
docker compose logs -f airflow-worker
```