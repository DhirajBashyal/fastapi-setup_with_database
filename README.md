# bizchat-ai-fastapi

FastAPI backend for Bizchat-AI

## Local development setup

1. Install build tools
```
sudo apt install build-essential
```

For windows, install [choco](https://chocolatey.org/install) and in the administrative
shell run following command to install `make`
```
choco install make
```

2. Install uv
```
curl -LsSf https://astral.sh/uv/0.7.0/install.sh | sh
```

For windows, run the following command in administrative shell
```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/0.7.0/install.ps1 | iex"
```


3. Install packages
```
make install
```

4. Start development server
```
make dev

# After database is created by docker compose

make migrate
```
Development server should be running at `http://localhost:8080/docs`

5. Make sure to run following commands before pushing
```
make format
make lint
make mypy
make test
```

To add any new dependency in the project
```
uv add <package-name>
```

## Creating migration file

Run following command to generate migration file
```
uv run alembic revision --autogenerate -m <meaningful-migration-name>
```

Applying the migration
```
uv run alembic upgrade head
```