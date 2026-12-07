# Build tasks (M01 to M36)

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07, updated 2026-12-07 for Supabase (Postgres + Realtime).

## How to use this file

1. Work on **exactly one task at a time**, top to bottom. Never start a task while an earlier one is unticked, unless the user says so.
2. Before starting, read the docs listed in the task's **Read** line.
3. A task is done only when its **Done when** check passes *and* the definition of done below passes.
4. When done: tick the box (`[x]`), set **Current task** below to the next one, add a line to the progress log, then commit with the task id in the message (e.g. `M05: equal and exact split strategies`).
5. If a task can't be finished as written, stop and tell the user instead of improvising a different design. Record the decision in `docs/DECISIONS.md`.

**Definition of done (every task):** `npm test` green · `npm run build` green · committed and pushed · live site still loads (from M03 onward).

**Current task:** M01 (build not started; waiting for VED's go-ahead)

**Hard stop:** at 15:30 IST on 8 Dec 2026, stop new features and jump to Phase 9. Cut extras from the bottom of Phase 8 first. Submissions close 18:00 IST; target 17:30 IST.

## Phase 0: Skeleton, database and live deploy (1 h)

Read: `docs/ARCHITECTURE.md`, `docs/DEPLOY.md`, `docs/DATA_MODEL.md`

- [ ] **M01** (20 min) Replace the old `src/` folders with the workspace layout (keep `supabase/`); Vite + React + Tailwind client; Express `createApp`; `shared/` package
  - Done when: `npm run dev` shows the landing page and `/api/health` returns ok
- [ ] **M02** (25 min) Create the Supabase project; write and apply `supabase/migrations/0001_init.sql` (all tables, indexes, RLS on) and `0002_functions.sql` (`bump_trip_rev`, `close_trip`, `reopen_trip`); `config/env.js`, `db/supabase.js` (cached), `errors/`, `errorHandler`, `container.js` stub
  - Done when: `/api/health` reports `db: up` (a `select` on `trips` via the secret key works); the publishable key gets no rows from `trips`; a thrown `NotFound` returns the JSON error shape
- [ ] **M03** (15 min) `api/index.js`, `vercel.json`, Vercel project and env vars (Supabase URL and keys)
  - Done when: Public URL shows the page and `/api/health` is ok

## Phase 1: Money domain, test-first (1 h 30 min)

Read: `docs/MONEY_RULES.md`, `docs/SOLID.md`

- [ ] **M04** (15 min) `money.js`: `toPaise`, `formatMoney`
  - Done when: Tests cover decimals, bad input, INR formatting
- [ ] **M05** (25 min) `splits/` registry with `equal` and `exact`, plus a contract test run on every strategy
  - Done when: ₹100 / 3 gives 3334, 3333, 3333; exact mismatch throws
- [ ] **M06** (15 min) `eligibility.js` by `dayKey`, with override
  - Done when: Late-joiner and early-leaver tests pass
- [ ] **M07** (15 min) `balances.js`
  - Done when: Payer-in-split test passes; nets sum to 0 over 200 random expenses
- [ ] **M08** (20 min) `settlement.js` (greedy, deterministic ties)
  - Done when: Rajasthan example gives 3 payments; a cycle gives 0

## Phase 2: Auth, trips and joining (1 h 35 min)

Read: `docs/AUTH.md`, `docs/API.md`, `docs/DATA_MODEL.md`, `docs/PAGES_AND_UI.md`

- [ ] **M09** (25 min) `app_users` repo and `UserService`; `POST /auth/guest`; auth middleware; client `/start`, `AuthProvider`, `apiClient`
  - Done when: Entering a name stores a token; reload keeps you signed in
- [ ] **M10** (30 min) `TripRepo`, `MemberRepo` and `TripService.create`; `POST /trips`, `GET /me/trips`; New trip and My trips pages
  - Done when: A created trip appears in My trips with an "Admin" badge
- [ ] **M11** (25 min) Join preview and join endpoints; `requireMember`, `requireAdmin`; `/join/:code` page and invite button
  - Done when: A second browser joins by link; `joinedAt` is saved; a non-member gets 403
- [ ] **M12** (15 min) Trip page shell with tabs; `GET /trips/:id`; `Skeleton`, `EmptyState`, `Toast` UI pieces
  - Done when: Each tab shows a loading state, then an empty state

## Phase 3: Route (1 h 15 min)

Read: `docs/DATA_MODEL.md` (stops), `docs/ARCHITECTURE.md` (concurrency), `docs/API.md`

- [ ] **M13** (20 min) `StopRepo` and `RouteService` with fractional `position` (`collate "C"`); origin and destination made on trip create
  - Done when: The Route tab lists Delhi → Udaipur
- [ ] **M14** (25 min) "+" between stops, edit sheet (arrive, depart, stay, notes), delete (ends protected)
  - Done when: Ajmer inserted between Jaipur and Pushkar stays in place after reload
- [ ] **M15** (15 min) Mode chips per leg from the `travelModes` registry
  - Done when: Changing Jaipur → Ajmer to cab persists and shows on that leg
- [ ] **M16** (15 min) Drag to reorder (dnd-kit); `version` check returns 409
  - Done when: Reorder persists; a stale edit shows the conflict message

## Phase 4: Expenses, balances and people (2 h 10 min)

Read: `docs/MONEY_RULES.md`, `docs/DATA_MODEL.md` (expenses, members), `docs/PAGES_AND_UI.md`

- [ ] **M17** (30 min) `ExpenseRepo` (shares as `jsonb`, `version`-checked update); `ExpenseService.create` with `computeShares`, eligibility and admin override; service tests with fake repos
  - Done when: Non-admin including a late joiner gets 400; admin gets an override badge
- [ ] **M18** (30 min) Quick-add bottom sheet: amount, title, category chips, payer, date, eligible people preselected, live share preview
  - Done when: An equal expense is saved in 4 taps on a 360 px screen
- [ ] **M19** (15 min) Exact split UI with a "left to assign" counter; fixed-cost toggle (admin)
  - Done when: Save stays disabled until amounts match; the hotel is saved as a fixed cost
- [ ] **M20** (20 min) Expense list grouped by day; edit and soft delete with `version`
  - Done when: Editing an expense someone else changed shows 409 and the latest copy
- [ ] **M21** (15 min) `BalanceService` and Balances tab, with settle preview
  - Done when: Numbers match the worked example
- [ ] **M22** (20 min) People tab: promote, set `leftAt` with the recompute offer, add a placeholder member, leave trip
  - Done when: Someone who left is greyed out for later expenses

## Phase 5: Multi-user sync with Supabase Realtime (45 min)

Read: `docs/ARCHITECTURE.md` (sync, concurrency)

- [ ] **M23** (30 min) `ActivityService.record` inserts activity, calls `bump_trip_rev`, then `broadcaster.tripChanged` (Supabase Realtime Broadcast over HTTP, payload `{ rev }` only); client `client/src/lib/realtime.js` + `useTripRealtime` hook subscribes to `trip:<id>` and invalidates queries; `GET /rev` fallback every 15 s only while Realtime is down; change toasts; Activity tab
  - Done when: A change in browser A shows in browser B within 2 seconds; with Realtime blocked it still shows within 15 seconds; a failed broadcast never fails the write
- [ ] **M24** (15 min) Two-window concurrency check
  - Done when: Two simultaneous stop inserts both survive; a simultaneous edit gives 409, not a lost update

## Phase 6: Close and summary (1 h 20 min)

Read: `docs/MONEY_RULES.md`, `docs/PAGES_AND_UI.md` (Summary), `docs/API.md`

- [ ] **M25** (20 min) `summary.js`: totals, per person, categories, days, paid vs consumed; tests
  - Done when: Tests pass on the demo data
- [ ] **M26** (15 min) Close and reopen through the `close_trip` / `reopen_trip` SQL functions (settlement rows written atomically); writes return 423 when closed
  - Done when: Closing locks the forms; reopening unlocks them
- [ ] **M27** (35 min) Summary page: tiles, category donut, day bars, paid vs consumed bars, settlement list
  - Done when: All five 4.5 items are visible on phone and desktop
- [ ] **M28** (10 min) Mark settlement paid, with progress
  - Done when: "2 of 3 settled" updates for everyone

## Phase 7: Demo (30 min)

Read: `docs/DEMO_EXTRAS_README.md` (Demo seed trip), `docs/AUTH.md` (demo personas)

- [ ] **M29** (30 min) Demo seed through the services; "Try the demo" button; "View as" switcher
  - Done when: One click opens a full Rajasthan trip on the live site

## Phase 8: Extras, cut from the bottom if late (1 h 30 min)

Read: `docs/DEMO_EXTRAS_README.md` (Extras)

- [ ] **M30** (20 min) WhatsApp share for invite and settlement; CSV export
  - Done when: The share opens WhatsApp with filled text; the CSV opens in Excel
- [ ] **M31** (35 min) Route map with Leaflet, OpenStreetMap and cached Nominatim geocoding
  - Done when: The map shows the route line; with geocoding blocked, the list still works
- [ ] **M32** (35 min) Gemini tips per stop, cached in a `stop_tips` table (new migration file), with timeout and fallback
  - Done when: Tips show for Jaipur; without a key the button is hidden

## Phase 9: Polish and submit (1 h 30 min)

Read: `docs/REQUIREMENTS.md`, `docs/DEMO_EXTRAS_README.md` (README outline), `docs/DEPLOY.md`

- [ ] **M33** (30 min) Responsive pass at 360, 768 and 1280 px; audit loading, empty and error states
  - Done when: No horizontal scroll; every list has an empty state
- [ ] **M34** (20 min) Run every section 5 edge case on the live site, using the requirement checklist
  - Done when: All rows pass
- [ ] **M35** (30 min) README, screenshots, `.env.example`, secret scan
  - Done when: README matches the outline; no Supabase secret key or `JWT_SECRET` anywhere in git history
- [ ] **M36** (10 min+) Optional 2-minute video (multi-stop route, late joiner, expenses, settlement), then submit URL and repo
  - Done when: Submitted by 17:30 IST

## Adding a feature later

Follow the same path every time: add a domain function or strategy with tests, then a new numbered SQL migration if the schema changes, then a repository method if needed, then a service method, then a controller and route, then a feature folder on the client. Nothing existing has to be edited except the registry or `container.js` line that wires the new piece in.

## Progress log

<!-- One line per finished task: date time IST · task id · short note · commit hash -->
