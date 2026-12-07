# Requirement checklist

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07. If this file and the code disagree, fix one of them in the same commit.

Every must-have (section 4), edge case (section 5), technical rule (section 7) and deliverable (section 8) of the brief maps to a planned feature below. Tick each one off on the live site before you submit.

| # | Brief requirement | How TripSplit meets it | Plan section |
|---|---|---|---|
| 4.1.1 | Create a trip with name, origin, destination, dates, base currency | New-trip form; `trips` row; origin and destination become the first and last stops | Pages, Schemas |
| 4.1.2 | Invite via shareable link or join code | 6-character `joinCode`; link `/join/:code`; copy and WhatsApp share buttons | Pages, API |
| 4.1.3 | Join an ongoing trip any time; join time recorded | `members.joined_at` set by the server at join; admin can backdate it | Schemas, Money rules |
| 4.1.4 | Mark people left/inactive from a point in time | `members.left_at`; admin sets it from the People tab | Money rules |
| 4.1.5 | Admin and Member roles | `members.role`; admin-only routes checked on the server; admin can promote | Auth, API |
| 4.1.6 | Multi-user shared data (refresh minimum, real-time bonus) | Supabase Postgres is the single source of truth; Supabase Realtime Broadcast pings make every open browser refetch within about a second | Architecture |
| 4.2.1 | Origin, destination, any number of intermediate stops | `stops` table ordered by a fractional `position` key | Schemas |
| 4.2.2 | Add, remove, edit and reorder stops, including inserting mid-route | "+" between every two stops; drag to reorder; inserts write only one row | Architecture, API |
| 4.2.3 | Travel mode per leg (car/cab, bus, train, flight, bike, walk) | `stops.mode_to_next` from the `travelModes` registry; a mode chip on every leg | Schemas |
| 4.2.4 | Stop arrival/departure time, stay duration, notes | `arrive_at`, `depart_at`, `stay_minutes` (derived when both times are set), `notes` | Schemas |
| 4.2.5 | Route shared and visible to all | Same Realtime sync as 4.1.6 | Architecture |
| 4.3.1 | Expense: title, amount, category, date, one payer, split list | `expenses` row; quick-add sheet | Schemas, Pages |
| 4.3.2 | Equal and exact splits | `splitType: equal / exact` | Money rules |
| 4.3.3 | Late joiner and early leaver rule, with admin override | Eligibility filter by time; admin-only `includeOverride` | Money rules |
| 4.3.4 | Fixed costs entered up front with their payer list | `isFixedCost` flag plus an explicit participant list | Money rules |
| 4.3.5 | Rounding always adds up exactly | Integer paise, largest-remainder distribution | Money rules |
| 4.4 | Live running net balance per person | Balances tab computed from all expenses on every fetch | Money rules |
| 4.5.1 | Total trip cost and per-person spend | Summary page tiles | Pages |
| 4.5.2 | Category breakdown chart | Donut chart | Pages |
| 4.5.3 | Day-wise trend | Bar chart by `dayKey` | Pages |
| 4.5.4 | Paid vs consumed per person | Grouped bar chart and table | Pages |
| 4.5.5 | Minimised settlement (who pays whom) | Greedy debt simplification | Money rules |
| 4.6 | Clean design system, mobile-first, loading/empty/error states, quick expense entry | Tailwind tokens, bottom-sheet expense form, skeleton loaders, toasts | Pages |
| 4.7 | Live public URL with GitHub code linked | Vercel deploy from GitHub `main` | Deploy |
| 5 | Joins mid-trip | Not preselected for, and blocked from, earlier expenses unless admin overrides | Money rules |
| 5 | Leaves early | Excluded from expenses dated after `leftAt` | Money rules |
| 5 | Split among some people only | Only listed participants get shares | Money rules |
| 5 | Payer is also in the split | Net = paid minus consumed, so their own share cancels out | Money rules |
| 5 | Uneven division | Largest-remainder method; sum check in tests | Money rules |
| 5 | Circular debts A→B→C→A | Netting first, so cycles disappear before settlement | Money rules |
| 5 | Two people editing at the same time | Optimistic concurrency (`version`); returns 409 plus the latest copy, never a silent overwrite | Architecture |
| 5 | New stop between two existing stops | Fractional index between its neighbours; everyone sees it on the next Realtime ping | Architecture |
| 5 | Travel mode changed on a leg | `PATCH` the stop's `modeToNext`; shown on that leg for everyone | API |
| 7 | Database persistence | Supabase Postgres (Free plan), schema in `supabase/migrations` | Deploy |
| 7 | No keys in repo; `.env.example` | `.gitignore` covers `.env*`; Vercel env vars; Supabase secret key server-only, RLS on every table | Deploy |
| 7 | Money logic deterministic, not LLM | `shared/domain` pure functions; Gemini used only for travel tips | Money rules, Extras |
| 7 | External APIs fail gracefully | Map and suggestions wrapped in try/catch with a fallback UI and timeouts | Extras |
| 8.1 | Deployed URL with prefilled demo trip | "Try the demo" button seeds the Rajasthan trip | Demo |
| 8.2 | README: overview, features, stack, setup, env, late-joiner and settlement logic, extras, screenshots | README outline | README |
| 8.3 | Optional 2-minute demo video | Script in the build order | Build order |
