# Architecture

SERB follows a layered web application structure with a static frontend and a synchronous FastAPI backend.

## High-Level Topology

```mermaid
flowchart LR
    Browser["Browser UI"] --> Nginx["Nginx"]
    Nginx --> Frontend["Static frontend files"]
    Nginx --> API["FastAPI /api/v1"]
    API --> Postgres["PostgreSQL"]
    API --> Redis["Redis"]
```

## Main Directories

- `app/main.py`: FastAPI application, router registration, CORS, global exception handler, health endpoint.
- `app/api/v1/`: HTTP routes for auth, tournaments, and matches.
- `app/api/deps.py`: database session dependency and bearer-token authentication dependency.
- `app/services/`: business logic for authentication, tournament lifecycle, bracket generation, and match reporting.
- `app/services/bracket_strategies.py`: Strategy pattern implementation for tournament formats.
- `app/repositories/`: database access helpers for users, tournaments, and matches.
- `app/models/models.py`: SQLAlchemy ORM models.
- `app/schemas/`: request and response models.
- `app/core/`: settings and security helpers.
- `app/cache/redis_client.py`: Redis connection factory for session storage.
- `frontend/`: static HTML, CSS, and JavaScript.
- `nginx/default.conf`: reverse proxy and static file configuration.
- `migrations/`: SQL migration files.
- `tests/`: unit tests for services, strategies, repositories, and endpoint-level behavior.

## Request Flow

1. The browser calls the frontend hosted by Nginx.
2. Frontend JavaScript sends requests to `/api/v1/...`.
3. Nginx proxies `/api/`, `/docs`, `/openapi.json`, and `/health` to the FastAPI container.
4. FastAPI routes delegate work to service functions.
5. Services use repository helpers and SQLAlchemy sessions to read and write PostgreSQL.
6. Authentication helpers store and validate token presence in Redis.

## Backend Layers

### API layer

The router layer is intentionally thin:

- `auth.py` handles register and login.
- `tournaments.py` handles creation, listing, join, start, bracket retrieval, and deletion.
- `matches.py` handles score reporting.

### Service layer

The service layer contains the real application rules:

- `auth.py` checks duplicate emails, hashes passwords, and creates tokens.
- `tournaments.py` validates formats and participant counts, starts tournaments, builds bracket responses, computes standings, and finalizes tournaments.
- `matches.py` records scores, picks a winner, advances winners, routes losers in double elimination, and triggers completion checks.

### Repository layer

Repositories are small wrappers around SQLAlchemy queries. They do not contain much business logic; most rules live in services.

## Tournament Format Engine

SERB uses the Strategy pattern for bracket generation through `BracketStrategyFactory`.

Implemented strategies:

- `SingleEliminationStrategy`
- `DoubleEliminationStrategy`
- `RoundRobinStrategy`
- `SwissStrategy`
- `FreeForAllStrategy`
- `LeaderboardStrategy`

The active start flow in `app/services/tournaments.py` selects a strategy using the tournament `format` field and calls `generate()`.

## Bracket Response Shapes

Different formats return different structures from `GET /api/v1/tournaments/{id}/bracket`:

- Single elimination: `rounds`
- Double elimination: `upper_rounds`, `lower_rounds`, `finals`
- Round robin: `rounds`, `standings`
- Swiss: `rounds`, `standings`
- Free for all: `rounds`, `groups`, `standings`, `advancers`
- Leaderboard: `rounds`, `standings`

## Authentication Design

Authentication is a combination of JWT and Redis-backed session presence:

- `create_access_token()` signs a JWT and stores `session:{token}` in Redis with TTL.
- `decode_token()` verifies the JWT and checks that the token still exists in Redis.
- Protected endpoints use `HTTPBearer` and `get_current_user()`.

There is no logout endpoint in the current API, so sessions expire by TTL.

## Frontend Notes

The frontend is a static multi-page app backed by `frontend/app.js`.

Current client-side storage:

- `token` in `localStorage`
- `email` in `localStorage`
- tournament covers in `localStorage`

The frontend has richer bracket rendering for single elimination and general round/grid views for the other supported formats.

## Important Implementation Notes

- Tournament ownership is not modeled in the database.
- Any authenticated user can currently report a match result.
- Tournament deletion requires authentication, but there is no ownership or role check yet.
- Swiss bracket generation is not fully read-only: requesting the bracket can create the next Swiss round.
- The API uses a global exception handler that returns HTTP 500 with `{"detail": str(exc)}` for unhandled exceptions.

