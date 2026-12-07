# Auth

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07, updated 2026-12-07 for Supabase. If this file and the code disagree, fix one of them in the same commit.

**Decision:** keep the guest JWT issued by our own Express API. Supabase Auth (anonymous or magic link) is **not** used. See `DECISIONS.md` for why.

Auth is a free, name-only guest login with a signed JWT. There are no passwords, emails or third-party providers, so evaluators can get in within seconds.

1. `POST /api/auth/guest { name }` inserts a row in `app_users` and returns a JWT signed with `JWT_SECRET` (HS256, 30-day expiry) holding `{ sub: userId, name }`.
2. The client stores the token in `localStorage` and sends it as a Bearer header. On a new device, the user simply enters a name again.
3. Trip access is decided per request by middleware: `requireMember` loads the `members` row for `(trip_id, user_id)` and attaches it to `req`; `requireAdmin` also checks `role = 'admin'`. Knowing a trip id is not enough; you must have joined.
4. **Demo personas:** for the demo trip only, a "View as" switcher issues tokens for Aman, Riya, Karan and Neha, so evaluators can test multi-user behaviour in two browser windows. This is easy only because we mint our own tokens.
5. **Database side:** the browser never gets table access. Every table has RLS enabled with no policies, so the publishable key reads nothing; Express uses the secret key, which bypasses RLS. The browser uses the publishable key only to join Realtime Broadcast channels (see `ARCHITECTURE.md`).

## Why not Supabase Auth

- Anonymous sign-in would work, but "View as Riya" for the demo would need minting Supabase sessions for other users, which the free hosted setup doesn't make simple.
- Magic links need email delivery (Supabase's built-in sender is rate-limited to a few emails an hour) and slow evaluators down.
- Using our own JWT keeps one auth system, already covered by the `requireMember` / `requireAdmin` middleware.

Tradeoff: anyone can pick any name, and a cleared browser loses its identity. That is acceptable for a hackathon. A good extra, if time allows, is a one-time recovery code, or Google sign-in through Supabase Auth's free tier, plugged in as another `AuthProvider` behind the same middleware (verify the Supabase session, then look up or create the `app_users` row).
