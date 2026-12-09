# Candidates (local) — Famous Last Words Before Prod Breaks

All lengths verified with Python `len()`; gate is 1–140 characters.

## L1 (109)
All tests pass, so I deployed straight to prod — the tests were mocking the database, the users, and reality.

## L2 (79)
I merged my own pull request after asking myself to review it. LGTM, obviously.

## L3 (72)
Ran DROP TABLE users on prod to free up space. The users were the bloat.

## L4 (82)
I chmod 777'd the whole server so nothing would ever get a permission error again.

## L5 (92)
Replaced the entire auth system with a comment saying TODO: add auth later. Shipping it now.

## L6 (104)
I set every timeout to zero so the app would never hang again. It never runs either, but hey — no hangs.

## L7 (86)
I asked the model to review my code and it said LGTM, so I shipped it. I am the model.

## L8 (97)
I auto-scaled prod down to zero instances to save money. Zero instances, zero errors, zero users.

## L9 (99)
I cleaned up prod by deleting every file not modified in the last year. The database was from 2019.

## L10 (91)
I turned off all the alerts so on-call would stop complaining. Silence is a kind of uptime.

## Hermes candidates (recounted with Python — all counts in CANDIDATES-HERMES.md verified correct)
- H1 (100): I replaced all strict types with `any` so the build passes, everything else is just runtime details.
- H2 (99): Mocked out production DB in tests so successfully I deleted the connection string to prevent leaks.
- H3 (99): I refactored 10,000 lines of legacy spaghetti into 3 lines of recursive regex. What could go wrong?
- H4 (87): Removed node_modules and all unused dependencies; app starts instantly now, zero bloat!
- H5 (87): Hardcoded production secrets in the source so we don't depend on missing env variables.
- H6 (79): Removed await from all database calls; latency dropped to 0ms across the board!
- H7 (82): Added infinite exponential backoff to handle all DB outages automatically forever.
- H8 (84): Disabling all ESLint rules and compiler warnings fixed every single error instantly.
