# Developer Guide

This page is for contributors working on the SERB codebase.

## Development Stack

- FastAPI
- SQLAlchemy ORM
- PostgreSQL
- Redis
- Nginx
- Plain HTML, CSS, and JavaScript frontend
- Pytest for unit tests

Pinned Python dependencies are listed in `requirements.txt`. The project currently pins `pydantic==1.10.15`, although `app/core/config.py` includes a compatibility import path for `pydantic-settings` when available.

## Project Layout

- `app/main.py`: app creation, middleware, routers, exception handling
- `app/core/config.py`: environment-driven settings
- `app/core/security.py`: password hashing, JWT issuance, token validation
- `app/api/deps.py`: DB session and authenticated user resolution
- `app/api/v1/`: route handlers
- `app/services/`: business rules
- `app/repositories/`: database queries
- `app/models/models.py`: SQLAlchemy models
- `app/schemas/`: Pydantic schemas
- `frontend/`: static UI
- `nginx/default.conf`: reverse proxy config
- `migrations/`: SQL migration files
- `tests/`: unit tests

## Local Development Workflow

Install dependencies:

```bash
pip install -r requirements.txt
```

Set environment variables with `.env`, then initialize PostgreSQL using either:

- the full snapshot `schema.sql`
- or the migration sequence `001_init.sql` through `005_add_planned_participants.sql`

Run the API:

```bash
uvicorn app.main:app --reload
```

Run tests:

```bash
pytest
```

## How the Backend Is Organized

### Routers

Routers are thin and mostly forward requests into services.

Examples:

- `app/api/v1/auth.py` uses `register_user()` and `authenticate_user()`
- `app/api/v1/tournaments.py` calls service functions and repository lookups
- `app/api/v1/matches.py` loads the match and then calls `report_match()`

### Services

Most application behavior lives in services:

- format validation
- participant limit validation
- tournament state transitions
- bracket creation
- standings calculation
- match progression
- tournament finalization

### Repositories

Repositories are intentionally small. If you need business rules, add them to services rather than to repositories.

## Tournament Strategy Extension

Bracket generation is designed around `BracketStrategyFactory`.

To add a new format:

1. Create a new strategy class in `app/services/bracket_strategies.py`.
2. Register it in `BracketStrategyFactory._strategies`.
3. Make sure `get_supported_formats()` exposes it.
4. Update bracket response handling in `app/services/tournaments.py` if the new format needs a custom output shape.
5. Update the frontend renderer in `frontend/app.js` if the new format needs a dedicated UI.
6. Add tests in `tests/test_bracket_strategies.py` and `tests/test_tournament_service.py`.

## Authentication Internals

Token creation flow:

1. `authenticate_user()` verifies credentials.
2. `create_access_token()` signs a JWT with `SECRET_KEY`.
3. The token is stored in Redis as `session:{token}` with TTL based on `ACCESS_TOKEN_EXPIRE_MINUTES`.

Protected request flow:

1. `HTTPBearer` extracts the token.
2. `decode_token()` verifies the JWT.
3. `decode_token()` checks that the Redis key still exists.
4. `get_current_user()` loads the user from PostgreSQL.

There is currently no logout endpoint and no token revocation endpoint beyond TTL expiration.

## Testing Notes

The tests are mostly service-level and strategy-level tests.

Important details:

- `tests/conftest.py` uses in-memory SQLite and `Base.metadata.create_all()`
- tests do not exercise PostgreSQL migrations directly
- auth-related tests mock Redis access

Because tests build schema from ORM models, they can still pass even if the Docker database was initialized with an incomplete SQL migration set.

## Current Implementation Caveats

### Migrations

`docker-compose.yml` initializes PostgreSQL only with `migrations/001_init.sql`. The later schema changes are required by the application and must be applied manually for a Docker-based environment.

### Authorization

The current API lacks ownership and role checks:

- tournament creation is public
- tournament start is public
- tournament deletion requires authentication but not ownership
- match reporting requires authentication but not match participation

### Swiss bracket side effect

`GET /api/v1/tournaments/{id}/bracket` can create the next Swiss round when the current Swiss round has fully finished. This means bracket retrieval is not purely read-only for Swiss tournaments.

### Draw handling

`report_match()` does not reject equal scores. With a tie, `participant2_id` becomes the winner by the current comparison logic. The single-elimination modal in the frontend blocks equal scores, but that is client-side validation only.

### Frontend storage

The browser stores:

- auth token
- current email
- tournament covers

Tournament cover images are not persisted in PostgreSQL or served by the backend.

### Data model gaps

- `Tournament` has no owner field
- `TournamentParticipant.seed` exists but is not assigned by the current API
- match and tournament statuses are string fields without database enum enforcement

## Useful Entry Points

Start reading the code here:

- `app/main.py`
- `app/api/v1/tournaments.py`
- `app/services/tournaments.py`
- `app/services/bracket_strategies.py`
- `frontend/app.js`
- `tests/test_tournament_service.py`

