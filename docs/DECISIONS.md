# Decisions log

Newest at the bottom. Add a line whenever VED changes or confirms a design choice.

| Date | Decision | Why |
|---|---|---|
| 2026-12-07 | MERN (React + Vite, Express, MongoDB Atlas M0) on one Vercel Hobby project, replacing the earlier Next.js + Supabase idea | VED's choice; zero budget, free tiers only |
| 2026-12-07 | JavaScript (ESM) + Zod, not TypeScript | Faster in a one-day build |
| 2026-12-07 | Multi-user sync by 4-second polling on `GET /trips/:id/rev`, paused when the tab is hidden | Vercel functions can't hold WebSockets; no extra account or key |
| 2026-12-07 | Optimistic concurrency with `version` (409 on conflict) and fractional `order` keys for stops | No lost updates when two people edit at once |
| 2026-12-07 | Guest name-only login with a signed JWT | Evaluators get in within seconds; no third-party auth |
| 2026-12-07 | SOLID layered design, money logic in `shared/domain` | VED asked for SOLID throughout |
| 2026-12-07 | Build as 36 sequential micro-tasks, each leaving the app working | VED's request |
| 2026-12-07 | Don't start the build until VED says so | VED's instruction |
| 2026-12-07 | **Database switched from MongoDB Atlas to Supabase Postgres** (replaces the MERN row above). Frontend stays React + Vite; backend stays Express on Vercel serverless with the same SOLID layers; repositories use `@supabase/supabase-js` with the server-only secret key; schema lives in `supabase/migrations/*.sql`; the old `supabase/` folder is kept | VED's choice; still free tiers only (Supabase Free + Vercel Hobby) |
| 2026-12-07 | Live sync by **Supabase Realtime Broadcast** pings `{ rev }` on channel `trip:<id>`, sent from Express over HTTP; clients refetch through the API. Fallback: `GET /trips/:id/rev` every 15 s only while Realtime is down (replaces the 4-second polling row above) | True push for free; no table data on the public channel; works from serverless |
| 2026-12-07 | **Auth: keep our own guest JWT; don't use Supabase Auth** (anonymous or magic link). All tables have RLS on with no policies; only Express (secret key) reads data | Simplest; keeps one auth system and the demo "View as" personas; magic links need rate-limited email |
| 2026-12-07 | Expense shares stored as `jsonb` on the expense row; categories, travel modes and split types are `text` checked by Zod against the `shared/` registries, not Postgres enums | One row per expense keeps `version` checks simple; new modes or split types need no migration |
| 2026-12-07 | Stop `position` is `text collate "C"` | Fractional-index keys must sort byte by byte |
