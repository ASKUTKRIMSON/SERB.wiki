# API

SERB exposes a REST API under `/api/v1`.

## Authentication

Protected endpoints expect a bearer token:

```http
Authorization: Bearer <access_token>
```

Current protection by endpoint:

- Public: create tournament, list tournaments, start tournament, get bracket, health
- Protected: register to tournament, delete tournament, report match result

Current authorization rules are minimal:

- Any authenticated user can join a tournament.
- Any authenticated user can report a match result.
- Any authenticated user can delete a tournament.

## Endpoint Summary

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/v1/auth/register` | No | Create a user |
| `POST` | `/api/v1/auth/login` | No | Issue access token |
| `POST` | `/api/v1/tournaments/` | No | Create a tournament |
| `GET` | `/api/v1/tournaments/` | No | List tournaments |
| `POST` | `/api/v1/tournaments/{tournament_id}/register` | Yes | Register current user as participant |
| `POST` | `/api/v1/tournaments/{tournament_id}/start` | No | Generate bracket and move tournament to `running` |
| `GET` | `/api/v1/tournaments/{tournament_id}/bracket` | No | Return bracket or standings data |
| `DELETE` | `/api/v1/tournaments/{tournament_id}` | Yes | Delete tournament, participants, and matches |
| `POST` | `/api/v1/matches/{match_id}/report` | Yes | Report a score and advance the winner |
| `GET` | `/health` | No | Health check |

## Auth Endpoints

### `POST /api/v1/auth/register`

Request body:

```json
{
  "email": "player@example.com",
  "password": "secret123",
  "nickname": "PlayerOne"
}
```

Rules:

- `email` must be a valid email.
- `password` must be at least 6 characters.
- email must be unique.

Response:

```json
{
  "id": 1,
  "email": "player@example.com",
  "nickname": "PlayerOne",
  "created_at": "2026-04-27T10:00:00"
}
```

### `POST /api/v1/auth/login`

Request body:

```json
{
  "email": "player@example.com",
  "password": "secret123"
}
```

Response:

```json
{
  "access_token": "<jwt>",
  "token_type": "bearer"
}
```

## Tournament Endpoints

### `POST /api/v1/tournaments/`

Request body:

```json
{
  "name": "Spring Cup",
  "description": "Campus qualifier",
  "game": "Chess",
  "format": "single_elimination",
  "planned_participants": 8
}
```

Rules:

- `format` must be one of the supported formats.
- `planned_participants`, when provided, must be between 2 and 10.
- the repository sets new tournaments to `registration` status.

Response fields:

- `id`
- `name`
- `description`
- `game`
- `format`
- `planned_participants`
- `status`
- `created_at`
- `starts_at`

### `GET /api/v1/tournaments/`

Returns tournaments ordered by `created_at DESC`.

### `POST /api/v1/tournaments/{tournament_id}/register`

Registers the current authenticated user into a tournament.

Rules:

- the tournament must exist
- the tournament status must be `registration`
- the same user cannot register twice
- if `planned_participants` is set, the limit cannot be exceeded

Response:

```json
{
  "id": 15,
  "user_id": 3,
  "tournament_id": 7,
  "seed": null,
  "created_at": "2026-04-27T10:05:00"
}
```

### `POST /api/v1/tournaments/{tournament_id}/start`

Starts a tournament and creates its initial matches.

Rules:

- the tournament must exist
- the tournament status must be `registration`
- if `planned_participants` is set, the number of registered participants must exactly match it

Response:

```json
{
  "tournament": {
    "id": 7,
    "name": "Spring Cup",
    "description": "Campus qualifier",
    "game": "Chess",
    "format": "single_elimination",
    "planned_participants": 8,
    "status": "running",
    "created_at": "2026-04-27T10:00:00",
    "starts_at": "2026-04-27T10:10:00"
  },
  "matches_created": 7
}
```

### `GET /api/v1/tournaments/{tournament_id}/bracket`

Returns bracket data shaped by tournament format.

Current response variants:

- Single elimination: `rounds`
- Double elimination: `upper_rounds`, `lower_rounds`, `finals`
- Round robin: `rounds`, `standings`
- Swiss: `rounds`, `standings`
- Free for all: `rounds`, `groups`, `standings`, `advancers`
- Leaderboard: `rounds`, `standings`

Important note for Swiss tournaments:

- this endpoint may create the next Swiss round when all currently scheduled Swiss matches are already finished

### `DELETE /api/v1/tournaments/{tournament_id}`

Deletes:

- all matches for the tournament
- all tournament participants
- the tournament record itself

Response: HTTP `204 No Content`

## Match Endpoint

### `POST /api/v1/matches/{match_id}/report`

Request body:

```json
{
  "score1": 3,
  "score2": 1
}
```

Behavior:

- the target match must exist
- the match cannot already be `finished`
- the winner is stored in `winner_participant_id`
- the winner is moved into `next_match_id` when applicable
- the loser is moved into `loser_next_match_id` in double elimination
- if no unfinished matches remain, the tournament is marked `finished`

Important scoring detail:

- the API does not reject equal scores
- with equal scores, the current implementation selects `participant2_id` as the winner because the winner is chosen with `score1 > score2 ? participant1 : participant2`

Response fields:

- `id`
- `round`
- `bracket`
- `position_in_round`
- `participant1_id`
- `participant2_id`
- `score1`
- `score2`
- `winner_participant_id`
- `status`
- `next_match_id`
- `next_match_slot`

## Health Check

### `GET /health`

Response:

```json
{
  "status": "ok",
  "service": "Tournament Service"
}
```

## Common Error Cases

- `400 Bad Request`: unsupported format, participant limit issues, duplicate registration, invalid tournament state, match already finished
- `401 Unauthorized`: invalid credentials or invalid token
- `404 Not Found`: missing tournament or match

