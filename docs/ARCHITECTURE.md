# Architecture

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07, updated 2026-12-07 for Supabase. If this file and the code disagree, fix one of them in the same commit.

One repo and one Vercel project: Vite builds the React app to static files, and `api/index.js` exposes the whole Express app as a single serverless function behind `/api/*`. Express talks to **Supabase Postgres** through `@supabase/supabase-js` with the server-only secret key. The browser never queries tables; it only calls `/api` and listens on a Supabase Realtime channel for "something changed" pings. Money logic lives in `shared/domain`, so the server (source of truth) and the expense form (live split preview) run the same code.

## Folder layout

See `STRUCTURE.md` for the full tree. The parts that matter here:

```text
supabase/migrations/      # SQL schema, numbered files, applied in order
server/db/supabase.js     # createClient(SUPABASE_URL, SUPABASE_SECRET_KEY, { auth: { persistSession: false } }), cached on globalThis
server/repositories/      # the only code that calls supabase.from(...) or supabase.rpc(...)
server/realtime/broadcaster.js   # Broadcaster interface: tripChanged(tripId, { rev })
client/src/lib/realtime.js       # browser Supabase client (publishable key) used ONLY for Realtime
```

The root `package.json` uses npm workspaces (`client`, `server`, `shared`). Locally, `npm run dev` runs Vite on 5173 and Express on 3001, with Vite proxying `/api`. Local dev uses the same free cloud Supabase project (no Docker needed).

## Why supabase-js instead of a raw Postgres driver

Vercel functions start and stop constantly. supabase-js talks to Postgres over HTTPS (PostgREST), so there is no connection pool to exhaust and nothing to keep warm. Anything that must be atomic (bumping `rev`, closing a trip with its settlements) is a small SQL function in a migration, called with `supabase.rpc(...)`.

## Multi-user sync (Supabase Realtime Broadcast)

- Every write goes through `ActivityService.record()`, which inserts an `activity` row and calls the SQL function `bump_trip_rev(trip_id)` (atomic `rev = rev + 1`, returns the new value).
- It then calls `broadcaster.tripChanged(tripId, { rev })`, which sends a Broadcast message on channel `trip:<tripId>`, event `changed`, over Supabase's HTTP endpoint (`channel.httpSend` / the Realtime REST broadcast API). No socket is held by the serverless function.
- The client subscribes to `trip:<tripId>` with the publishable key. On a `changed` message with a newer `rev`, it invalidates the TanStack Query cache for that trip and fetches `GET /api/trips/:id` and the latest activity, which drives the "Riya added Dinner ₹2,400" toast.
- **The payload is only `{ rev }`.** No names, amounts or rows travel over the public channel; real data always comes through the authenticated API. Trip ids are random UUIDs, so channel names can't be guessed.
- **Fallback:** if the Realtime connection drops or never connects, the client falls back to checking `GET /api/trips/:id/rev` every 15 seconds while the tab is visible, and always refetches on window focus. So sync degrades, never breaks.
- A failed broadcast is logged and ignored; it never fails the user's write.

Why Broadcast and not Postgres Changes: Postgres Changes would need RLS policies that let browsers read table rows, which means a second auth system inside Postgres. Broadcast pings keep all data access behind Express and the same JWT checks.

## Concurrent edits without data loss

- **Separate rows:** each expense and each stop is its own row, so two people adding at once never collide.
- **Optimistic concurrency:** every editable row has `version int`. An update runs `update ... set ..., version = version + 1 where id = $id and version = $version` (supabase-js: `.update(patch).eq('id', id).eq('version', v).select().maybeSingle()`). No row back means someone else edited first, and the API returns **409** with the latest copy. The client shows "Riya just changed this" and reloads the form.
- **Fractional ordering for stops:** `position` is a text key from the `fractional-indexing` package, stored with `collate "C"` so Postgres sorts it byte by byte exactly like the library expects. Inserting between A and B writes one key between theirs, so a reorder or insert touches only one row and two simultaneous inserts both survive.
- **Server-side recompute:** shares are always recomputed on the server from the request; client numbers are only a preview.
- **Atomic multi-row writes** (close trip plus settlements, reopen) run inside one SQL function, so they either fully happen or not at all.
