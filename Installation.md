# Installation

This page describes how to run SERB with Docker Compose and how to start it locally without Docker.

## Prerequisites

- Docker
- Docker Compose

Optional tools for manual database setup:

- `psql`
- Python 3.11 if you want to run the API directly

## Environment Variables

Copy the template and adjust values if needed:

```bash
cp .env.example .env
```

Available settings from `.env.example`:

- `DATABASE_URL`
- `SECRET_KEY`
- `PROJECT_NAME`
- `ACCESS_TOKEN_EXPIRE_MINUTES`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `POSTGRES_DB`

The Compose file also injects defaults for:

- `DATABASE_URL=postgresql+psycopg2://tournament:tournament@db:5432/tournaments`
- `REDIS_URL=redis://redis:6379/0`

## Run with Docker Compose

Start the stack:

```bash
docker compose up --build
```

Services in `docker-compose.yml`:

- `db`: PostgreSQL 15
- `api`: FastAPI application
- `redis`: Redis 7
- `nginx`: static frontend and reverse proxy

Published ports:

- `80` -> Nginx
- `5432` -> PostgreSQL
- `6379` -> Redis

## Database Initialization Note

The current `docker-compose.yml` mounts only `migrations/001_init.sql` into PostgreSQL initialization. The application code and ORM models expect additional schema changes from:

- `migrations/002_add_format.sql`
- `migrations/003_add_match_bracket.sql`
- `migrations/004_add_loser_routing.sql`
- `migrations/005_add_planned_participants.sql`

For a fresh Docker-based setup, apply those migrations manually after the stack is up:

```bash
psql "postgresql://tournament:tournament@localhost:5432/tournaments" -f migrations/002_add_format.sql
psql "postgresql://tournament:tournament@localhost:5432/tournaments" -f migrations/003_add_match_bracket.sql
psql "postgresql://tournament:tournament@localhost:5432/tournaments" -f migrations/004_add_loser_routing.sql
psql "postgresql://tournament:tournament@localhost:5432/tournaments" -f migrations/005_add_planned_participants.sql
```

If you need to recreate the database from scratch, remove the volume first:

```bash
docker compose down -v
```

## Verify the Stack

Open these endpoints after startup:

- `http://localhost/health`
- `http://localhost/docs`
- `http://localhost/`

Expected health response:

```json
{
  "status": "ok",
  "service": "Tournament Service"
}
```

## Local Run Without Docker

Install dependencies:

```bash
pip install -r requirements.txt
```

Initialize the database with the full schema snapshot:

```bash
psql "postgresql://tournament:tournament@localhost:5432/tournaments" -f schema.sql
```

If you use different database credentials, update both the `psql` command and the application's `DATABASE_URL` value in `.env`.

Start the API:

```bash
uvicorn app.main:app --reload
```

Serve the frontend separately from the `frontend/` directory if needed:

```bash
python -m http.server 8080
```

In local mode without Nginx, the API is normally available at `http://localhost:8000`.
