# FAQ

## Which tournament formats are implemented?

The backend currently supports:

- single elimination
- double elimination
- round robin
- Swiss
- free for all
- leaderboard

These formats are registered in `BracketStrategyFactory` and are accepted by tournament creation.

## Why can I not start a tournament?

Common reasons from the current service logic:

- the tournament is not in `registration` status
- fewer than 2 participants are registered
- `planned_participants` is set and the exact count has not been reached yet
- the format is unsupported

## Do I need to log in for every action?

No. In the current API:

- login is required for joining a tournament
- login is required for deleting a tournament
- login is required for reporting a match
- login is not required for creating, listing, starting, or viewing tournaments

## Why do brackets show participant IDs instead of nicknames?

Bracket responses return participant IDs such as `participant1_id`, `participant2_id`, and `winner_participant_id`. The frontend renders those IDs directly and does not currently expand them to user nicknames.

## Where are tournament cover images stored?

Only in the browser that uploaded them. The frontend saves covers to `localStorage`; there is no backend upload endpoint or database column for tournament media.

## Why does Docker Compose start, but the app still behaves like columns are missing?

Because the current Compose setup auto-loads only `migrations/001_init.sql` into PostgreSQL. The application code also expects changes from migrations `002` through `005`, so those must be applied manually or replaced with a full schema initialization.

## How are Swiss rounds created?

Swiss rounds are created lazily. When all existing Swiss matches are finished, requesting the bracket endpoint can generate the next round automatically.

## Are draws supported?

Not cleanly. The API accepts equal scores, but the current server logic treats `participant2_id` as the winner when `score1` is not greater than `score2`. The single-elimination modal in the frontend blocks ties, but that check is only in the browser.

## Does `free_for_all` create a playoff bracket after groups?

No. The current implementation creates group matches, computes standings, and returns a list of advancers. It does not generate a second-stage knockout bracket.

## Is tournament ownership enforced?

No. The database has no tournament owner field, and the delete route contains a TODO comment about future owner or role checks. Right now, any authenticated user can call the delete endpoint, and any authenticated user can report match scores.
