# Demo trip, extras and README

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07. If this file and the code disagree, fix one of them in the same commit.

## Demo seed trip

"Try the demo" calls `POST /api/demo`, which builds a fresh copy of the brief's scenario through the real services (so it obeys every rule) and signs you in as Aman. Each click makes a new copy, so evaluators never trip over each other's edits.

- **Trip:** "Rajasthan Trip", 6 days ending yesterday, INR. Status open, so evaluators can close it themselves.
- **Members:** Aman (admin, Day 1), Riya (Day 1), Karan (Day 1), Neha (joined Day 4).
- **Route:** Delhi →(train) Jaipur →(cab) Ajmer →(cab) Pushkar →(bus) Udaipur, with Ajmer marked "added Day 3" in the activity feed.
- **Expenses:** hotel ₹9,000 (fixed, Aman), dinner ₹2,400 (Riya), scooter ₹1,200 (Karan, four ways), plus about 8 more across categories and days so the charts look real, including one ₹1,000 / 3 to show rounding and one exact split.
- A "View as" switcher lets evaluators become Riya or Neha in another window and watch sync happen.

## Extras, in priority order

The brief scores usefulness over quantity, and extras count only if they work live and are listed in the README.

| Priority | Extra | Why it scores | Cost |
|---|---|---|---|
| 1 | Real-time sync (Supabase Realtime) with "Riya added…" toasts and an activity feed | Directly the 4.1.6 bonus | Low, already planned |
| 2 | Mark settlements as paid, with progress ("2 of 3 settled") | Closes the loop after settlement | Low |
| 3 | Share settlement and invite to WhatsApp (pre-filled text, `wa.me` link) | Fits how Indian groups actually settle | Low |
| 4 | Route map with Leaflet + OpenStreetMap, stops geocoded via Nominatim (cached, 1 request per second, fallback to list) | Matches the brief's sample scenario step 8 | Medium |
| 5 | Gemini travel tips per stop (places, local food, suggested travel time), cached in a `stop_tips` table (new migration), "suggestions only" label | GDG judges, matches step 8; never touches money | Medium |
| 6 | Trip budget with a progress bar and per-category spend | Useful at a glance | Low |
| 7 | CSV export of expenses and settlement | Practical | Low |
| 8 | Percent and shares split strategies | Shows the open/closed design working | Low |
| 9 | Installable PWA and dark mode | Phone-first polish | Low to medium |

All external calls (Nominatim, Gemini) use a timeout, return a friendly fallback on failure, and are hidden when their key is missing, so the core app keeps working.

## README outline

1. Title, one-line pitch, **live URL**, demo button note, and a hero screenshot.
2. Features: core (mapped to brief sections 4.1 to 4.5) and extras (the list above, only those that are live).
3. Tech stack and architecture: layered diagram (route → controller → service → repository), folder tree, Supabase Postgres schema, and how Realtime Broadcast pings drive live sync.
4. How the money works: integer paise, equal and exact splits with the rounding rule, the late-joiner and early-leaver rule with the admin override, balances, and the greedy settlement with the Rajasthan worked example.
5. Edge cases: the brief's section 5 table with how each is handled and which test covers it.
6. Setup: prerequisites, `npm install`, `.env` from `.env.example`, `npm run dev`, `npm test`.
7. Environment variables table.
8. Deploy steps (Supabase project, migrations, Vercel).
9. Screenshots: route, expense form, balances, summary charts, settlement, mobile views.
10. Declared open-source libraries and boilerplate, as the rules require.
11. Demo video link (optional).
