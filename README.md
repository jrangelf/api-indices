# api-indices — API REST de índices econômicos e correção monetária

API baseada em FastAPI para consulta de indexadores econômicos e tabelas de correção monetária e juros do ecossistema PNRJ.

## 1. Sobre o projeto

O sistema PNRJ coleta e processa dados econômicos, armazenando os resultados no PostgreSQL. A API disponibiliza esses dados para outras aplicações por meio de requisições HTTP.

```text
Banco Central → Sistema PNRJ → PostgreSQL → API REST → Aplicações clientes
```

### Funcionalidades

- Consulta de IPCA, IPCA-15, INPC, TR, SELIC, SELIC COPOM e IGPM.
- Consulta de tabelas de correção monetária e juros.
- Consultas mensais, históricas e por intervalo de datas.
- Consulta ao catálogo de tabelas e aos registros de atualização.
- Validação de parâmetros e registro de eventos.
- Documentação interativa via Swagger e ReDoc.

## 2. Tecnologias

| Componente | Tecnologia |
|---|---|
| API | Python 3, FastAPI e Uvicorn |
| ORM | SQLAlchemy |
| Banco | PostgreSQL 15 (`postgres:15-trixie`) |
| Driver | psycopg2-binary |
| Configuração | python-decouple |
| Infraestrutura | Docker e Docker Compose |
| Logs | logging |

## 3. Estrutura do projeto

```text
api-indices/
├── api/
│   ├── main.py
│   ├── models.py
│   ├── database.py
│   ├── constantes.py
│   ├── debug.py
│   ├── tools.py
│   ├── routers/
│   │   └── tabelas.py
│   ├── requirements.txt
│   ├── dockerfile.api
│   └── .env
├── pgsqlapi/
│   ├── dockerfile.pgsqlapi
│   ├── backup/                 # Backups locais
│   ├── db/                     # Dados persistentes
│   ├── README_BACKUP_RESTORE.md
│   └── README_COLLATION.md
├── env/
│   └── pgsqlapi.env
├── docker-compose.yml
├── .gitignore
└── README.md
```

Os diretórios de dados e backups não devem ser enviados ao GitHub.

## 4. Instalação e execução com Docker

Procedimento destinado principalmente a uma instalação nova em Linux (Ubuntu). Execute os comandos na raiz do projeto, salvo indicação contrária. O fluxo de instalação foi testado em uma VM Ubuntu 24.04.

### 4.1. Pré-requisitos

Git, Docker Engine e Docker Compose v2 instalados, acesso à internet, espaço para as imagens e para o banco restaurado, portas 5438 e 8004 livres e permissão para executar Docker. Confira:

```bash
git --version
docker --version
docker compose version
```

### 4.2. Clonar o projeto

```bash
git clone https://github.com/jrangelf/api-indices.git
cd api-indices
```

`git clone` copia o repositório; `cd` entra no diretório. Não é necessária chave SSH para clonar um repositório público via HTTPS.

### 4.3. Configurar as variáveis de ambiente

Confira os arquivos de configuração existentes, sem sobrescrevê-los desnecessariamente.

Exemplo de `env/pgsqlapi.env`:

```env
POSTGRES_PASSWORD=admin
POSTGRES_USER=postgres
POSTGRES_DB=indices
PGDATA=/var/lib/postgresql/data/pgdata
```

Preserve o `PGDATA` configurado no projeto, especialmente para bancos existentes. As variáveis de inicialização do PostgreSQL não alteram automaticamente usuários e senhas de um banco já inicializado.

Exemplo de `api/.env`:

```env
SQLALCHEMY_DB_URL="postgresql+psycopg2://postgres:admin@pgsqlapi:5432/indices"
```

O prefixo `postgresql+psycopg2` seleciona explicitamente o driver instalado e evita a tentativa de carregar o módulo `psycopg` (Psycopg 3). `pgsqlapi` é o nome do serviço na rede Docker. A porta interna é 5432, podendo ser omitida na URL.

A senha `admin` é apenas um exemplo de desenvolvimento. Altere-a nos dois arquivos antes de iniciar uma instalação real; não versione credenciais reais. Se a senha contiver caracteres reservados, codifique-os adequadamente na URL.

### 4.4. Criar a rede compartilhada

```bash
docker network create indices
```

A rede é externa ao Compose e permite a comunicação entre os serviços. Se já existir, reutilize-a. Para conferir: `docker network inspect indices`.

### 4.5. Construir as imagens

```bash
docker compose build
```

Constrói as imagens dos serviços definidos no `docker-compose.yml`.

### 4.6. Iniciar somente o PostgreSQL

```bash
docker compose up -d pgsqlapi
```

`up` cria e inicia o serviço; `-d` executa em segundo plano. Aguarde a inicialização e confira:

```bash
docker exec pgsqlapi pg_isready -U postgres -d indices
```

`docker exec` executa um comando no container; `-U` identifica o usuário e `-d` o banco. Prossiga quando o PostgreSQL estiver aceitando conexões.

### 4.7. Ajustar as permissões do diretório de backup

Ao iniciar o serviço PostgreSQL, o Docker Compose cria automaticamente o diretório `pgsqlapi/backup`, caso ainda não exista. Em uma instalação nova, ele pode pertencer ao usuário `root`, impedindo que o usuário do host copie arquivos para esse local.

Execute na raiz do projeto, após iniciar o PostgreSQL:

```bash
sudo chown "$USER":"$(id -gn)" pgsqlapi/backup
```

- `sudo`: executa o comando com privilégios administrativos.
- `chown`: altera o proprietário e o grupo do diretório.
- `$USER`: identifica o usuário atual.
- `$(id -gn)`: identifica o grupo principal do usuário atual.

Confira o resultado:

```bash
ls -ld pgsqlapi/backup
```

O proprietário deve ser o usuário atual, com permissão de escrita no diretório. Se necessário, use `chmod u+rwx pgsqlapi/backup` para garantir acesso ao proprietário.

Não utilize `chmod 777` nem altere as permissões do diretório `pgsqlapi/db`. Para gerar backups diretamente em `/db/backup` dentro do container, consulte o documento de backup e verifique as permissões do usuário que executa o dump.

### 4.8. Baixar o backup

Acesse a pasta de backups no Google Drive:

**[Download dos backups PostgreSQL](https://drive.google.com/drive/folders/12yFiQFJUrG57_DCVXtMtn_X_c5rDDrYj?usp=sharing)**

Selecione o backup SQL desejado, preferencialmente o mais recente e validado. Copie-o para `pgsqlapi/backup/`. Exemplo, ajustando o caminho de origem:

```bash
cp ~/Downloads/indices_28-11-2026_135512.sql pgsqlapi/backup/
ls -lh pgsqlapi/backup/
```

`cp` copia o arquivo; `ls -lh` mostra os arquivos e seus tamanhos em formato legível. O nome do backup é ilustrativo: use o arquivo efetivamente baixado.

### 4.9. Restaurar o banco

Este procedimento pressupõe um banco novo e vazio e um backup no formato SQL textual. Não execute sobre um banco com dados importantes sem antes fazer um backup e consultar o procedimento completo.

```bash
docker exec -i pgsqlapi psql -U postgres -d indices \
  -v ON_ERROR_STOP=1 --single-transaction -f - \
  < pgsqlapi/backup/indices_28-11-2026_135512.sql
```

Substitua o nome do arquivo pelo backup baixado.

| Argumento | Finalidade |
|---|---|
| `-i` | Mantém aberta a entrada padrão do container. |
| `psql` | Cliente PostgreSQL para executar o SQL. |
| `-U postgres` | Usuário do banco. |
| `-d indices` | Banco de destino. |
| `-v ON_ERROR_STOP=1` | Interrompe a execução ao encontrar erro SQL. |
| `--single-transaction` | Agrupa a execução em uma transação, para dumps compatíveis. |
| `-f -` | Lê o script pela entrada padrão; necessário para este uso de transação única. |
| `<` | Redireciona o arquivo SQL do host para a entrada padrão. |

Imediatamente após a restauração, execute `echo $?`. O código 0 indica conclusão sem erro reportado pelo comando; não substitui a conferência dos dados.

Consulte [Backup e restauração](pgsqlapi/README_BACKUP_RESTORE.md) para procedimentos completos e tratamento de bancos existentes.

### 4.10. Verificar o banco restaurado

```bash
docker exec pgsqlapi psql -U postgres -d indices -c '\dt'
docker exec pgsqlapi psql -U postgres -d indices -c 'SELECT COUNT(*) FROM selic;'
```

`-c` executa um comando no cliente. Confira as tabelas e compare as contagens com as esperadas para o backup utilizado. Na instalação de teste, a tabela SELIC retornou 381 registros.

Verifique também a collation:

```bash
docker exec pgsqlapi psql -U postgres -d indices -c "SELECT datname, datcollversion, pg_database_collation_actual_version(oid) AS versao_atual FROM pg_database WHERE datname = 'indices';"
```

As versões registrada e atual devem ser compatíveis. Em caso de divergência, consulte [Correção de collation](pgsqlapi/README_COLLATION.md) antes de atualizar metadados. No teste, ambas apresentaram 2.41.

Atualize as estatísticas utilizadas pelo planejador de consultas:

```bash
docker exec pgsqlapi psql -U postgres -d indices -c 'ANALYZE;'
```

### 4.11. Iniciar a API

```bash
docker compose up -d api
```

Confira o estado e os logs:

```bash
docker compose ps
docker compose logs --tail=50 api
```

`ps` lista os serviços; `--tail=50` limita a saída às últimas 50 linhas de log.

### 4.12. Testar a API

Abra no navegador da máquina onde está executando o Docker:

- [Swagger](http://localhost:8004/docs)
- [ReDoc](http://localhost:8004/redoc)

Teste também uma consulta que dependa do banco:

```bash
curl -f http://localhost:8004/selic
```

`-f` indica falha para respostas HTTP de erro. Confira se o JSON contém os dados esperados. Para acessar a API a partir de outra máquina, substitua `localhost` pelo endereço do host e configure a rede/firewall adequadamente.

## 5. Infraestrutura Docker

| Serviço Compose | Container | Imagem | Porta host → container |
|---|---|---|---|
| pgsqlapi | pgsqlapi | pgsqlapi:latest | 5438 → 5432 |
| api | api-indice | api-indice:latest | 8004 → 8004 |

| Diretório no host | Diretório no container | Finalidade |
|---|---|---|
| `./pgsqlapi/db` | `/var/lib/postgresql/data` | Persistência do PostgreSQL |
| `./pgsqlapi/backup` | `/db/backup` | Backups |
| `./api` | `/api` | Código da API |

Ambos os serviços utilizam a rede externa `indices`. O serviço PostgreSQL tem política de reinício `always`; a API utiliza `on-failure`.

## 6. Consultas e endpoints

A aplicação recebe requisições HTTP, consulta o PostgreSQL com sessões SQLAlchemy e serializa os resultados em JSON.

| Consulta GET | Exemplo |
|---|---|
| Histórico | `/ipca` |
| Mês e ano | `/ipca/3/2024` |
| Intervalo | `/selic/periodo?mes_inicial=1&ano_inicial=2023&mes_final=12&ano_final=2023` |
| Resumo BCB | `/bcb` |
| Catálogo de tabelas | `/descricao_tabelas` |
| Nomes das tabelas | `/nome_tabelas` |
| Catálogo de indexadores | `/indexadores` |
| Atualizações | `/logatualizacao` |
| Correção PNRJ | `/t200_tabela_PNRJ` |
| Juros da poupança | `/t300_juros_poupanca/4/2024` |

As famílias de tabelas incluem os indexadores do BCB, séries PNRJ nas faixas 200 e 400 e juros na faixa 300, incluindo séries de crédito. Consulte o Swagger para o catálogo efetivamente disponível e os parâmetros de cada rota.

```bash
curl http://localhost:8004/bcb
curl http://localhost:8004/ipca/3/2024
curl 'http://localhost:8004/selic/periodo?mes_inicial=1&ano_inicial=2023&mes_final=12&ano_final=2023'
```

Erros de período podem resultar em HTTP 400; registros inexistentes normalmente retornam 404. Há comportamentos legados documentados para algumas tabelas (T406 e T408). As datas são apresentadas no formato DD/MM/AAAA.

## 7. Desenvolvimento local sem container da API

Com Python e PostgreSQL disponíveis, execute na pasta `api`:

```bash
cd api
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Configure `api/.env` para o endereço do banco. Se o PostgreSQL estiver no container publicado na máquina local, utilize `localhost:5438`; se estiver instalado diretamente no host com configuração padrão, utilize `localhost:5432`. Preserve o driver `postgresql+psycopg2`.

```bash
uvicorn main:app --reload --port 8004
```

Evite iniciar duas instâncias na mesma porta. O modo `--reload` é destinado ao desenvolvimento. Este modo de instalação não fez parte do teste integral da VM.

## 8. Administração e manutenção

Comandos úteis na raiz do projeto:

| Comando | Finalidade |
|---|---|
| `docker compose ps` | Consultar serviços |
| `docker compose logs -f api` | Acompanhar logs da API |
| `docker compose restart api` | Reiniciar a API após ajustes de configuração |
| `docker compose stop` | Parar os serviços sem removê-los |
| `docker compose up -d` | Iniciar os serviços existentes |
| `docker compose down` | Remover containers do projeto, preservando os diretórios bind mount |

Alterações de dependências ou Dockerfiles podem exigir reconstrução da imagem. Não exclua os diretórios persistentes para resolver problemas de inicialização sem um backup validado.

### Documentação complementar

- [Backup e restauração do PostgreSQL](pgsqlapi/README_BACKUP_RESTORE.md)
- [Correção de collation do PostgreSQL](pgsqlapi/README_COLLATION.md)

## 9. Integração com o PNRJ e pontos de atenção

O PNRJ é responsável pela alimentação e cálculo das séries; a API faz a disponibilização dos resultados. A atualização automática dos índices depende do sistema responsável por essa alimentação, não apenas da instalação da API.

- Não publique as portas do banco ou da API indiscriminadamente na internet.
- Utilize credenciais próprias e HTTPS em produção.
- Mantenha backups independentes do GitHub e teste sua restauração.
- A criação automática de tabelas via SQLAlchemy não substitui migrações controladas de esquema.
- Revise as versões das dependências e o modo de recarga automática antes de um deploy de produção.
- Não versione arquivos SQL de backup, dados persistentes, logs ou credenciais reais.

## 10. Contribuição

Crie uma branch para as alterações, revise os arquivos preparados, faça o commit e envie a branch ao GitHub para revisão por Pull Request, quando aplicável.

## 11. Licença

O README anterior informa licença MIT. Consulte o arquivo [LICENSE](LICENSE), caso disponível no repositório.

---

Parte do ecossistema PNRJ — dados econômicos do [Banco Central do Brasil](https://www.bcb.gov.br/).
