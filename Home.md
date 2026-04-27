# SERB Wiki

SERB is an online tournament tracking system built around a FastAPI backend, a static browser frontend, PostgreSQL for persistent data, Redis for token-backed sessions, and Nginx for HTTP routing.

The current codebase supports these core workflows:

- User registration and login with JWT access tokens.
- Tournament creation and listing.
- Participant registration for tournaments.
- Bracket generation for multiple tournament formats.
- Match result reporting with automatic winner advancement.
- Tournament deletion.

Supported tournament formats in the current implementation:

- `single_elimination`
- `double_elimination`
- `round_robin`
- `swiss`
- `free_for_all`
- `leaderboard`

## Quick Links

- [Installation](Installation)
- [Architecture](Architecture)
- [API](API)
- [Database](Database)
- [User Guide](User-Guide)
- [Developer Guide](Developer-Guide)
- [FAQ](FAQ)

## System Overview

The backend exposes REST endpoints under `/api/v1`. The frontend is a set of static HTML pages in `frontend/` and is served by Nginx. Nginx also proxies API calls to the FastAPI container.

Main public URLs when the Docker stack is running:

- `http://localhost/` for the frontend
- `http://localhost/docs` for Swagger UI
- `http://localhost/openapi.json` for the OpenAPI document
- `http://localhost/health` for the health check

## Typical Tournament Flow

1. Create a user account.
2. Log in and obtain a bearer token.
3. Create a tournament with a format and optional participant limit.
4. Register participants while the tournament is in `registration` status.
5. Start the tournament to generate matches.
6. Open the bracket or standings view.
7. Report match scores until the tournament is complete.

## Important Current Behaviors

- Tournament covers uploaded in the browser are stored only in browser `localStorage`; there is no backend file upload endpoint for them.
- Bracket views use tournament participant IDs, not player nicknames, because bracket responses expose participant references rather than expanded user profiles.
- Swiss rounds are generated lazily when the bracket endpoint is requested after all currently scheduled Swiss matches are finished.
- `free_for_all` returns group standings and a list of advancers, but it does not generate a follow-up playoff bracket.

