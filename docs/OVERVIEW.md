# Overview

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07, updated 2026-12-07 for Supabase. If this file and the code disagree, fix one of them in the same commit.

TripSplit will be a React (Vite) app with an Express API on Vercel serverless and Supabase (Postgres + Realtime) for data and live sync, in one GitHub repo, deployed as one Vercel Hobby project at zero cost. Submissions close **8 Dec 2026, 18:00 IST**, which leaves about 17 hours from when this plan was written (00:30 IST). Set your own target of 17:30 IST.

- **Stack:** React 18 + Vite, Tailwind CSS, TanStack Query, React Router, Recharts (charts), dnd-kit (drag to reorder stops), Express 4, `@supabase/supabase-js`, Zod (validation), Vitest (unit tests). The language is JavaScript (ESM). TypeScript is optional; with only one day, JavaScript plus Zod is quicker.
- **Free tiers only:** Supabase Free (500 MB Postgres, Realtime), Vercel Hobby (static frontend plus Express as one serverless function), OpenStreetMap/Leaflet for maps (no key), and optionally the Gemini API free tier for suggestions.
- **Non-negotiables from the brief:** the money logic is deterministic and stored as integer paise, with unit tests; no keys committed; `.env.example`; a live public URL; a README with screenshots; a prefilled demo trip.
- **Existing skeleton:** the old Next.js folders under `src/` in `E:\vs code files\TripSplit` get replaced by the layout in `STRUCTURE.md`. The `domain` idea is kept and moved to `shared/domain`. The `supabase/` folder is kept and holds the SQL migrations.
