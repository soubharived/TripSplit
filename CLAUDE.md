# CLAUDE.md: rules for working on TripSplit

Read this file first, every session. Then open `docs/TASKS.md` and find the **Current task**.

## What this is

TripSplit: a collaborative group trip planner with fair expense splitting, built solo in one day for the GDG IIT Patna x Hack2Skill PromptWars hackathon. Submissions close **8 Dec 2026, 18:00 IST** (target 17:30 IST, feature freeze 15:30 IST).

## Ground rules

1. **Don't start the build until VED says so.** Until then, only docs may change.
2. **One micro-task at a time**, in the order of `docs/TASKS.md`. Each task must leave the app running, tests green, build green, one commit, pushed. Tick it off and update **Current task** when done.
3. **Stack is fixed (free tiers only):** React 18 + Vite, Tailwind, TanStack Query, React Router, Recharts, dnd-kit; Express 4 on Vercel serverless, Zod; Supabase (Postgres for data, Realtime Broadcast for live sync) through `@supabase/supabase-js`; Vitest. JavaScript (ESM), no TypeScript. Supabase Free plan + one Vercel Hobby project (static client plus Express as one serverless function). Schema changes only as SQL files in `supabase/migrations/`. Don't add a paid service, a new framework or a second backend without asking.
4. **SOLID, layered:** route → controller → service → repository → Supabase (Postgres). Only repositories touch the Supabase client. Money maths lives only in `shared/domain` as pure functions. Services get repositories through their constructor; `server/container.js` is the only wiring point. See `docs/SOLID.md`.
5. **Money is deterministic.** Integer paise everywhere, never floats, never `parseFloat * 100`. No LLM, no randomness in any money path. Shares always sum exactly to the total. Write the tests first. See `docs/MONEY_RULES.md`.
6. **The Supabase secret key is server-only.** It lives in `SUPABASE_SECRET_KEY`, is read only in `server/config/env.js`, and never gets a `VITE_` prefix. The browser only ever sees the publishable key. Every table has RLS on with no policies, so the publishable key can read nothing; all data goes through Express.
7. **No secrets in git.** Real values go in `.env` (git-ignored) and Vercel env vars. `.env.example` lists keys with placeholder values only. Never print a secret in a commit, log or doc.
8. **External APIs fail gracefully** (Nominatim, Gemini): timeout, fallback UI, hidden when the key is missing.
9. **Docs are the spec.** If you must change a design decision, ask VED, then update the doc and `docs/DECISIONS.md` in the same commit.

## Where things are

| Need | File |
|---|---|
| Ordered task list with done criteria | `docs/TASKS.md` |
| Brief requirement → feature map (final check) | `docs/REQUIREMENTS.md` |
| Folder layout, Realtime sync, concurrency | `docs/ARCHITECTURE.md` |
| SOLID layers, registries, container | `docs/SOLID.md` |
| Routes, pages, user flow, UI checklist | `docs/PAGES_AND_UI.md` |
| Postgres tables, indexes, SQL functions | `docs/DATA_MODEL.md` |
| REST endpoints, roles, status codes | `docs/API.md` |
| Split, late-joiner, rounding, balances, settlement, tests | `docs/MONEY_RULES.md` |
| Guest JWT login, demo personas | `docs/AUTH.md` |
| Supabase, Vercel, `vercel.json`, env vars, free-tier limits | `docs/DEPLOY.md` |
| Demo seed trip, extras priority, README outline | `docs/DEMO_EXTRAS_README.md` |
| Decisions made and why | `docs/DECISIONS.md` |
| Current folder map | `STRUCTURE.md` |

## Commands (available after M01)

- `npm install` at the repo root (npm workspaces: `client`, `server`, `shared`)
- `npm run dev`: Vite on 5173, Express on 3001, Vite proxies `/api`
- `npm test`: Vitest
- `npm run build`: client build to `client/dist`

## Current state

Docs only. The folders under `src/` are a leftover Next.js skeleton; task M01 replaces them with the layout in `STRUCTURE.md`, so don't add code to them. The `supabase/` folder is **kept**: `supabase/migrations/` holds the SQL migrations (first one written in M02).
