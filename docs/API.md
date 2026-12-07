# API endpoints

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07. If this file and the code disagree, fix one of them in the same commit.

All routes sit under `/api`, take and return JSON, and need `Authorization: Bearer <token>` except the three marked public. "Member" means any member of the trip; "Admin" means a trip admin. Writes on a closed trip return 423 except reopen and settlement marks.

| Method | Path | Who | Purpose |
|---|---|---|---|
| POST | `/auth/guest` | Public | `{ name }` creates a user and returns `{ token, user }` |
| GET | `/me/trips` | Signed in | My trips with role and status |
| POST | `/trips` | Signed in | Create trip; creator becomes admin; origin and destination stops created |
| GET | `/trips/join/:code` | Public | Trip preview for the join page |
| POST | `/trips/join/:code` | Signed in | Join; server sets `joinedAt = now` |
| GET | `/trips/:id` | Member | Full state: trip, members, stops, expenses, balances, `rev` |
| GET | `/trips/:id/rev` | Member | `{ rev }`; used only as the fallback when Realtime is down |
| PATCH | `/trips/:id` | Admin | Edit name, dates, currency (with `version`) |
| POST | `/trips/:id/close` | Admin | Compute and store settlement; status closed |
| POST | `/trips/:id/reopen` | Admin | Reopen; clears unpaid settlements |
| POST | `/trips/:id/members` | Admin | Add placeholder member `{ displayName, joinedAt }` |
| PATCH | `/trips/:id/members/:mid` | Admin | Role, `joinedAt`, `leftAt` (with `version`) |
| DELETE | `/trips/:id/members/me` | Member | Leave trip (sets `leftAt = now`, keeps history) |
| POST | `/trips/:id/stops` | Member | Add stop `{ name, afterStopId, ... }`; server computes `order` |
| PATCH | `/trips/:id/stops/:sid` | Member | Edit fields, `modeToNext`, or move `{ afterStopId }` (with `version`) |
| DELETE | `/trips/:id/stops/:sid` | Member | Remove stop (origin and destination protected) |
| POST | `/trips/:id/expenses` | Member | Create; server computes shares and checks eligibility |
| PATCH | `/trips/:id/expenses/:eid` | Creator or Admin | Edit (with `version`); 409 on conflict |
| DELETE | `/trips/:id/expenses/:eid` | Creator or Admin | Soft delete |
| GET | `/trips/:id/summary` | Member | Totals, per person, categories, days, paid vs consumed, settlement |
| PATCH | `/trips/:id/settlements/:sid` | Payer, payee or Admin | Mark paid or unpaid |
| GET | `/trips/:id/activity` | Member | Recent activity feed |
| POST | `/demo` | Public | Seed (or reset) a fresh demo trip and return a token for Aman |
| GET | `/trips/:id/stops/:sid/suggest` | Member | Extra: Gemini tips for a stop, cached, with fallback |

Every successful write also sends a Realtime Broadcast ping `{ rev }` on channel `trip:<id>` (see `ARCHITECTURE.md`).

Status codes: 400 validation, 401 no token, 403 not a member or not an admin, 404 not found, 409 version conflict, 423 trip closed.
