# Database

SERB uses PostgreSQL as its primary data store. The SQLAlchemy models live in `app/models/models.py`, and the SQL migration files live in `migrations/`.

## Schema Sources

- `migrations/001_init.sql`: base schema
- `migrations/002_add_format.sql`: adds tournament format
- `migrations/003_add_match_bracket.sql`: adds match bracket discriminator
- `migrations/004_add_loser_routing.sql`: adds loser routing for double elimination
- `migrations/005_add_planned_participants.sql`: adds planned participant count
- `schema.sql`: full schema snapshot with all of the above changes included

## Entity Relationships

```mermaid
erDiagram
    users ||--o{ tournament_participants : registers
    tournaments ||--o{ tournament_participants : contains
    tournaments ||--o{ matches : owns
    matches o|--o| matches : next_match
    matches o|--o| matches : loser_next_match
```

## Table: `users`

| Column | Type | Null | Notes |
| --- | --- | --- | --- |
| `id` | `SERIAL` / integer | No | Primary key |
| `email` | `VARCHAR(255)` | No | Unique |
| `password_hash` | `VARCHAR(255)` | No | BCrypt hash |
| `nickname` | `VARCHAR(255)` | No | Display name |
| `created_at` | `TIMESTAMP` | No | Defaults to current timestamp |

## Table: `tournaments`

| Column | Type | Null | Notes |
| --- | --- | --- | --- |
| `id` | `SERIAL` / integer | No | Primary key |
| `name` | `VARCHAR(255)` | No | Tournament name |
| `description` | `TEXT` | Yes | Optional description |
| `game` | `VARCHAR(255)` | No | Arbitrary game title |
| `status` | `VARCHAR(50)` | No | Runtime values include `draft`, `registration`, `running`, `finished` |
| `created_at` | `TIMESTAMP` | No | Creation time |
| `starts_at` | `TIMESTAMP` | Yes | Set when started |
| `format` | `VARCHAR` | No | Added by migration `002` |
| `planned_participants` | `INTEGER` | Yes | Added by migration `005` |

Current supported `format` values from application code:

- `single_elimination`
- `double_elimination`
- `round_robin`
- `swiss`
- `free_for_all`
- `leaderboard`

## Table: `tournament_participants`

| Column | Type | Null | Notes |
| --- | --- | --- | --- |
| `id` | `SERIAL` / integer | No | Primary key |
| `tournament_id` | `INTEGER` | No | FK to `tournaments.id` |
| `user_id` | `INTEGER` | No | FK to `users.id` |
| `seed` | `INTEGER` | Yes | Present in schema, not assigned by current API/service flow |
| `created_at` | `TIMESTAMP` | No | Registration time |

Constraints:

- foreign key to `tournaments` with `ON DELETE CASCADE`
- foreign key to `users` with `ON DELETE CASCADE`
- unique pair on `(tournament_id, user_id)`

## Table: `matches`

| Column | Type | Null | Notes |
| --- | --- | --- | --- |
| `id` | `SERIAL` / integer | No | Primary key |
| `tournament_id` | `INTEGER` | No | FK to `tournaments.id` |
| `round` | `INTEGER` | No | Round number or group index for `free_for_all` |
| `position_in_round` | `INTEGER` | No | Match slot inside the round |
| `participant1_id` | `INTEGER` | Yes | FK to `tournament_participants.id` |
| `participant2_id` | `INTEGER` | Yes | FK to `tournament_participants.id` |
| `score1` | `INTEGER` | Yes | Participant 1 score |
| `score2` | `INTEGER` | Yes | Participant 2 score |
| `winner_participant_id` | `INTEGER` | Yes | FK to `tournament_participants.id` |
| `status` | `VARCHAR(50)` | No | Runtime values include `scheduled`, `in_progress`, `finished` |
| `next_match_id` | `INTEGER` | Yes | Self-reference for winner progression |
| `next_match_slot` | `INTEGER` | Yes | Target slot in next match |
| `bracket` | `VARCHAR` | No | Added by migration `003` |
| `loser_next_match_id` | `INTEGER` | Yes | Added by migration `004` |
| `loser_next_match_slot` | `INTEGER` | Yes | Added by migration `004` |

Current `bracket` values used by the code:

- `upper`
- `lower`
- `finals`
- `round_robin`
- `swiss`
- `free_for_all`
- `leaderboard`

## ORM Relationships

Defined SQLAlchemy relationships:

- `User.participants`
- `Tournament.participants`
- `Tournament.matches`
- `TournamentParticipant.user`
- `TournamentParticipant.tournament`
- `Match.tournament`
- `Match.next_match`
- `Match.loser_next_match`
- `Match.participant1`
- `Match.participant2`
- `Match.winner`

## Notes on Data Integrity

- The schema uses plain string columns for `status`, `format`, and `bracket`; database-level SQL enums are not enforced.
- Deleting a tournament removes its participants and matches through repository logic and foreign key cascades.
- The database has no owner column on `tournaments`, so ownership and per-user authorization cannot currently be enforced.

