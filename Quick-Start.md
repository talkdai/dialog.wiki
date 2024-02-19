## Running the project

To run the project, we have a very straightforward approach: you just need to copy and paste our docker-compose available below:

```yml
version: '3.8'
services:
  pgvector:
    image: ankane/pgvector:latest
    ports:
      - 5432:5432
    environment:
      POSTGRES_USER: talkdai
      POSTGRES_PASSWORD: talkdai
      POSTGRES_DB: talkdai
    volumes:
      - ./pgvector:/var/lib/postgresql/data
      - ./db-ext-pgvector.sql:/docker-entrypoint-initdb.d/db-ext-pgvector.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -q -d talkdai -U talkdai"]
      interval: 10s
      timeout: 5s
      retries: 5
  talkd:
    image: ghcr.io/talkdai/dialog:latest
    ports:
      - 8000:8000
    env_file:
      - .env
    depends_on:
      pgvector:
        condition: service_healthy
    volumes:
      - ./data:/data/
```

And create a new file in the same folder called: `db-ext-pgvector.sql` with the following content:

```psql
CREATE EXTENSION IF NOT EXISTS pgvector;
```

Your .env file should have the following keys:

```
DATABASE_URL=postgresql://talkdai:talkdai@pgvector/talkdai
OPENAI_API_KEY=sk-KEY_HERE
DIALOG_DATA_PATH=/data/your-knowledge-base.csv
PROJECT_CONFIG=/data/your-prompt-config.toml
```

### Docker

The **dialog** docker image is distributed in [GitHub Container Registry](https://github.com/orgs/talkdai/packages/container/package/dialog) with the tag `latest`.

**image:** `docker pull ghcr.io/talkdai/dialog:latest`

### dev container

If you are using VSCode, you can use the [devcontainer](.devcontainer) to run the project.

When we upload the environment into devcontainer, we upload the following containers:

- `db`: container with the postgres database with **pgvector** extension
- `dialog`: container with the api (the project)

We don't upload the application when the container is started. To upload the application, run the `make run` command inside the container console (bash).

> Remember to generate the embedding vectors and create the `.env` file based on the `.env.sample` file before uploading the application.

```sh
make load-data path="know-base-path.csv"
make run
```

## Local Development

We've used Python and bundled packages with `poetry`, now it's up to you - ⚠️ we're not yet at the point of explaining in depth how to develop and contribute, [`Makefile`](Makefile) may help you.

> **notes:** we recommend using `docker-compose` to develop the project or please proceed with setting up the local environment at **your own risk**.

### Creating new/altering tables or columns

If you need to create new tables or columns, you need to run the following command:

```bash
docker compose exec web alembic revision --autogenerate
```

Then, with the generated file already modified with the operations you would like to perform, run the following command:

```bash
docker compose exec web alembic upgrade head
```

In order to the newly created table become available in SQLAlchemy, you need to add the following lines to the file `src/models/__init__.py`:

```python
class TableNameInSingular(Base):
    __table__ = Table(
        "your_db_table_name",
        Base.metadata,
        psql_autoload=True,
        autoload_with=engine,
        extend_existing=True
    )
    __tablename__ = "your_db_table_name"
```