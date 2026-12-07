# Deploy and env setup

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07, updated 2026-12-07 for Supabase. If this file and the code disagree, fix one of them in the same commit.

Deploy within the first hour with a "hello" page and an `/api/health` route, then let every push to `main` redeploy. A live URL early protects you from the dead-link penalty.

## One-time setup (all free)

1. **GitHub:** create a public repo `tripsplit` and push the scaffold.
2. **Supabase:** create a project on the Free plan (region: Mumbai `ap-south-1`, closest to the demo audience). From Project Settings → API keys, copy the project URL, the **publishable** key (`sb_publishable_...`) and a **secret** key (`sb_secret_...`). If the project only shows the legacy `anon` / `service_role` keys, those work the same way in the same env vars.
3. **Schema:** apply `supabase/migrations/*.sql` in order, either by pasting each file into the SQL Editor, or with the CLI: `npx supabase login`, `npx supabase link --project-ref <ref>`, `npx supabase db push`. Re-run nothing by hand that a migration already did; a schema change is always a new numbered file.
4. **Vercel:** "Add New Project", import the GitHub repo, and keep the root directory as the repo root. Add the env vars below for Production and Preview.
5. **Gemini (optional extra):** create a free API key in Google AI Studio.

## vercel.json

```json
{
  "buildCommand": "npm run build -w client",
  "outputDirectory": "client/dist",
  "rewrites": [
    { "source": "/api/(.*)", "destination": "/api" },
    { "source": "/((?!api/).*)", "destination": "/index.html" }
  ]
}
```

`api/index.js` builds the app once per cold start and exports it: `export default createApp(buildContainer(...))`. `db/supabase.js` caches the Supabase client on `globalThis`, so warm invocations reuse it. supabase-js uses HTTPS, so there are no database connections to run out of.

## Environment variables

```bash
# .env.example  (copy to .env; never commit .env)
# Server only, never prefix with VITE_
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_SECRET_KEY=sb_secret_xxxxxxxx
JWT_SECRET=change-me-to-a-long-random-string
DEMO_ENABLED=true
GEMINI_API_KEY=            # optional; suggestions are hidden if empty
# Client (public)
VITE_SUPABASE_URL=https://<project-ref>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_xxxxxxxx
```

`.gitignore` must list `.env`, `.env.*` (except `.env.example`), `node_modules`, `dist` and `supabase/.temp/`. Before submitting, run `git log -p | grep -iE "sb_secret_|service_role|eyJhbGci"` to be sure no secret key was ever committed. The publishable key is public by design, but still only lives in env vars, not in code.

## Free-tier limits to respect

- Supabase Free: 500 MB database, 2 free projects, Realtime with a few hundred concurrent connections and a monthly message quota, which is far more than a hackathon needs. **A Free project is paused after about a week with no activity**, so open the live site the day before and the morning of judging, and unpause it from the dashboard if needed.
- Vercel Hobby is for non-commercial use, which fits a hackathon. Keep each request short: no long loops or waits in a function.
- The 15-second `rev` fallback check runs only while Realtime is down and the tab is visible, so function invocations stay low.
