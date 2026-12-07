# Folder structure

## Target layout, built in task M01

Stack: React (Vite) client, Express on Vercel serverless, Supabase (Postgres + Realtime). Full explanation in `docs/ARCHITECTURE.md` and `docs/SOLID.md`.

```text
TripSplit/
  CLAUDE.md                   # rules for every work session; read first
  docs/                       # the spec: tasks, requirements, architecture, money rules, API...
    screenshots/              # README screenshots
  supabase/
    migrations/               # ★ SQL migrations, numbered: 0001_init.sql, 0002_functions.sql, ...
    seed.sql                  # stays a comment only; demo data is built by server/seed/demoTrip.js
  api/index.js                # Vercel function: export default createApp(container)
  server/
    app.js                    # createApp(deps): express(), middleware, routes, error handler
    container.js              # composition root: supabase client -> repos -> services -> controllers
    config/env.js             # reads + validates env once (Zod)
    db/supabase.js            # one server-side Supabase client (secret key), cached on globalThis
    realtime/broadcaster.js   # sends "trip changed" pings on Supabase Realtime Broadcast
    middleware/               # auth (JWT), requireMember, requireAdmin, validate(schema), errorHandler
    repositories/             # data access only, one per table; map snake_case rows <-> camelCase objects
    services/                 # business rules: Trip, Member, Route, Expense, Balance, Summary, Activity, Suggest
    controllers/              # HTTP in/out only
    routes/                   # URL -> middleware -> controller, one file per resource
    validation/               # Zod request schemas
    errors/                   # AppError, NotFound, Forbidden, Conflict(409), ValidationError
    seed/demoTrip.js          # Rajasthan demo trip, built through the services
  shared/
    domain/                   # ★ pure money functions, no I/O, fully unit tested
      money.js eligibility.js balances.js settlement.js summary.js
      splits/                 # strategy registry: index.js equal.js exact.js
      __tests__/
    constants/                # categories.js, travelModes.js (registries)
  client/                     # Vite + React
    src/app/                  # router, providers (QueryClient, Auth)
    src/features/             # trips/ route/ expenses/ balances/ people/ summary/ (api.js, hooks, components each)
    src/components/ui/        # Button, Card, Sheet, Chip, Skeleton, EmptyState, Toast
    src/lib/                  # apiClient.js, format.js, realtime.js (Supabase client, publishable key)
  vercel.json  package.json  .env.example  .gitignore  README.md
```

## Leftover skeleton (to reshape in M01)

These folders came from an earlier Next.js plan. They hold only placeholders. Don't add code to them.

| Old path | What happens in M01 |
|---|---|
| `src/lib/domain/*.ts` | Ideas move to `shared/domain/*.js` (split.ts becomes `splits/`); delete the .ts stubs |
| `src/app/`, `src/components/`, `src/hooks/`, `src/config/` | Replaced by `client/src/app`, `client/src/features`, `client/src/components/ui`, `shared/constants` |
| `src/lib/data/`, `src/server/actions/`, `src/lib/validation/` | Replaced by `server/repositories`, `server/services`, `server/controllers`, `server/validation` |
| `src/lib/supabase/` | Replaced by `server/db/supabase.js` (server) and `client/src/lib/realtime.js` (browser) |
| `src/lib/utils/`, `src/types/` | Replaced by `client/src/lib` |
| `supabase/` | **Kept.** `migrations/` gets real SQL from M02; `seed.sql` becomes a one-line comment pointing to `server/seed/demoTrip.js` |
| `public/` | Moves to `client/public` |
| `tests/e2e/` | Removed unless e2e tests are added later |
| `docs/screenshots/` | Kept |
