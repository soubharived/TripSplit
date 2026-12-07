# SOLID design

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07. If this file and the code disagree, fix one of them in the same commit.

Each request passes through four layers, and each layer depends only on the one below it through an injected interface: **route → controller → service → repository → Supabase (Postgres)**. Money maths sits outside all of them in `shared/domain` as pure functions. A new feature is added as a new strategy, service or route file, without editing tested code.

| Layer | Knows about | Never does | Example |
|---|---|---|---|
| Route | URL, middleware order | Business logic | `router.post('/:tripId/expenses', auth, requireMember, validate(createExpense), c.create)` |
| Controller | `req`/`res`, status codes | Touch the database, do maths | `const exp = await expenseService.create(req.trip, req.member, req.body); res.status(201).json(exp)` |
| Service | Business rules, permissions, orchestration | Read `req`, import supabase-js or write SQL | `ExpenseService.create` checks eligibility, picks the split strategy, saves, bumps trip `rev`, logs activity |
| Repository | One table's queries; snake_case ↔ camelCase mapping | Business rules | `ExpenseRepo.updateIfVersion(id, version, patch)` returns `null` on conflict |
| Domain (shared) | Integers and plain objects | I/O of any kind | `computeShares`, `isEligible`, `netBalances`, `settle` |

## How each principle shows up

- **S, single responsibility:** one reason to change per file. `BalanceService` only aggregates; the settlement algorithm lives in `shared/domain/settlement.js`; formatting money lives in `client/src/lib/format.js`.
- **O, open/closed:** split types and travel modes are registries. Adding "split by percentage" means adding `splits/percent.js` and one line in `splits/index.js`. `ExpenseService`, the API and the existing tests stay unchanged. Adding a "ferry" mode is one entry in `constants/travelModes.js`, and the Zod enum and the UI chips read from that list.
- **L, Liskov substitution:** every split strategy honours the same contract: `validate(input, participants)` throws a `ValidationError` or passes, and `compute(amount, input, participants)` returns `[{ memberId, amount }]` whose amounts sum exactly to `amount`. One shared contract test runs against every registered strategy, so a new strategy can't break that promise.
- **I, interface segregation:** small, focused interfaces. Services receive only the repositories they use (`SummaryService` gets read-only `ExpenseRepo` and `MemberRepo`, not the whole database). On the client, each feature folder exposes only its own hooks (`useExpenses`, `useAddExpense`).
- **D, dependency inversion:** services depend on repository objects (and a `broadcaster`) passed into their constructor, not on supabase-js imports. `server/container.js` is the only place that wires real implementations together. Tests pass in-memory fake repositories, so service rules are tested without a database.

```js
// shared/domain/splits/index.js  (strategy registry)
import equal from './equal.js';
import exact from './exact.js';
export const splitStrategies = { equal, exact };          // add percent here later
export function computeShares(type, amount, input, participants) {
  const s = splitStrategies[type];
  if (!s) throw new ValidationError(`Unknown split type ${type}`);
  s.validate(amount, input, participants);
  return s.compute(amount, input, participants);
}

// server/container.js  (composition root)
export function buildContainer({ db, broadcaster, clock = () => new Date() }) {
  // db = server-side Supabase client (secret key); broadcaster = SupabaseBroadcaster or a no-op in tests
  const repos = {
    trips: new TripRepo(db), members: new MemberRepo(db),
    stops: new StopRepo(db), expenses: new ExpenseRepo(db),
    activity: new ActivityRepo(db),
  };
  const activity = new ActivityService({ activity: repos.activity, trips: repos.trips, broadcaster });
  const expenses = new ExpenseService({ expenses: repos.expenses, members: repos.members, activity, clock });
  // ...other services
  return { controllers: { expenses: new ExpenseController(expenses), /* ... */ } };
}
```

## Cross-cutting rules that keep it easy to change

- **Errors:** services throw typed errors (`NotFound`, `Forbidden`, `Conflict`, `ValidationError`). One `errorHandler` middleware maps them to HTTP codes and a single JSON shape `{ error: { code, message, details } }`.
- **Validation at the edge:** Zod schemas in `server/validation` check every request body before the controller runs. Services can trust their inputs.
- **Config once:** `config/env.js` validates env vars at start-up and fails fast with a clear message.
- **Side effects in one place:** every write goes through `ActivityService.record()`, which also bumps `trips.rev` (SQL function) and sends the Realtime ping. Sync, the activity feed and future notifications all hang off this one hook.
- **Client by feature:** each `client/src/features/<name>` folder owns its API calls, hooks and components, so a new feature is a new folder plus one route and one tab.
- **Scaling later:** because services only see repositories, moving to a paid Supabase tier, adding caching, or swapping Realtime Broadcast for another push service (behind the `Broadcaster` interface) is a change in `container.js` or one class, not a rewrite.
