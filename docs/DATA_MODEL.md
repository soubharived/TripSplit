# Data model (Supabase Postgres)

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07, updated 2026-12-07 for Supabase. If this file and the code disagree, fix one of them in the same commit.

Seven tables, created by SQL files in `supabase/migrations/`. All money columns are `bigint` paise (₹1 = 100), never `numeric` or floats. All times are `timestamptz` (UTC), and the trip `timezone` (default `Asia/Kolkata`) is used to work out each expense's `day_key`. Columns are snake_case; repositories map them to camelCase objects, so services and `shared/domain` never see SQL names.

## `0001_init.sql`

```sql
create extension if not exists pgcrypto;  -- gen_random_uuid()

create table app_users (
  id          uuid primary key default gen_random_uuid(),
  name        text not null check (length(name) between 1 and 40),
  created_at  timestamptz not null default now()
);

create table trips (
  id           uuid primary key default gen_random_uuid(),
  name         text not null,
  origin       text not null,
  destination  text not null,
  start_date   date not null,
  end_date     date not null check (end_date >= start_date),
  currency     char(3) not null default 'INR',
  timezone     text not null default 'Asia/Kolkata',
  join_code    char(6) not null unique,          -- no 0/O/1/I
  status       text not null default 'open' check (status in ('open','closed')),
  closed_at    timestamptz,
  created_by   uuid not null references app_users(id),
  rev          bigint not null default 0,        -- bumped on every write; sent in Realtime pings
  version      int not null default 1,
  is_demo      boolean not null default false,
  created_at   timestamptz not null default now()
);

create table members (
  id            uuid primary key default gen_random_uuid(),
  trip_id       uuid not null references trips(id) on delete cascade,
  user_id       uuid references app_users(id),   -- null = placeholder person added by admin
  display_name  text not null,
  role          text not null default 'member' check (role in ('admin','member')),
  joined_at     timestamptz not null default now(),
  left_at       timestamptz check (left_at is null or left_at >= joined_at),
  version       int not null default 1,
  unique (trip_id, user_id)                      -- several null user_ids allowed (placeholders)
);

create table stops (
  id            uuid primary key default gen_random_uuid(),
  trip_id       uuid not null references trips(id) on delete cascade,
  name          text not null,
  position      text collate "C" not null,       -- fractional index; "C" = byte order
  arrive_at     timestamptz,
  depart_at     timestamptz,
  stay_minutes  int check (stay_minutes >= 0),
  notes         text,
  mode_to_next  text,                            -- validated against shared/constants/travelModes.js
  lat           double precision,                -- optional, map extra
  lng           double precision,
  version       int not null default 1
);

create table expenses (
  id                  uuid primary key default gen_random_uuid(),
  trip_id             uuid not null references trips(id) on delete cascade,
  title               text not null,
  amount              bigint not null check (amount > 0),   -- paise
  category            text not null,                        -- validated against shared/constants/categories.js
  spent_at            timestamptz not null,
  day_key             date not null,                        -- spent_at in trip timezone
  paid_by             uuid not null references members(id),
  split_type          text not null,                        -- key in the split strategy registry
  shares              jsonb not null,                       -- [{ "memberId": uuid, "amount": int }], sums to amount
  is_fixed_cost       boolean not null default false,
  override_member_ids uuid[] not null default '{}',         -- ineligible people the admin included
  created_by          uuid not null references members(id),
  version             int not null default 1,
  deleted_at          timestamptz,
  created_at          timestamptz not null default now()
);

create table settlements (
  id          uuid primary key default gen_random_uuid(),
  trip_id     uuid not null references trips(id) on delete cascade,
  from_member uuid not null references members(id),
  to_member   uuid not null references members(id),
  amount      bigint not null check (amount > 0),
  paid_at     timestamptz
);

create table activity (
  id        bigint generated always as identity primary key,
  trip_id   uuid not null references trips(id) on delete cascade,
  actor     uuid references members(id),
  type      text not null,
  text      text not null,
  at        timestamptz not null default now()
);

create index on members (trip_id);
create index on stops (trip_id, position);
create index on expenses (trip_id, spent_at) where deleted_at is null;
create index on settlements (trip_id);
create index on activity (trip_id, at desc);

-- Lock the tables: the publishable key can read nothing. Express uses the secret key (bypasses RLS).
alter table app_users   enable row level security;
alter table trips       enable row level security;
alter table members     enable row level security;
alter table stops       enable row level security;
alter table expenses    enable row level security;
alter table settlements enable row level security;
alter table activity    enable row level security;
```

`mode_to_next`, `category` and `split_type` are plain `text`, not Postgres enums, on purpose: the allowed values come from the registries in `shared/` (open/closed principle), and Zod checks them at the API edge. Adding "ferry" or a "percent" split needs no migration.

`shares` is `jsonb` on the expense row rather than a separate table, so an expense and its shares are one row: one insert, and one `version`-checked update with no transaction needed. The server always recomputes shares and checks the sum before saving.

## `0002_functions.sql` (atomic operations, called with `supabase.rpc`)

| Function | What it does |
|---|---|
| `bump_trip_rev(p_trip uuid) returns bigint` | `update trips set rev = rev + 1 where id = p_trip returning rev` |
| `close_trip(p_trip uuid, p_settlements jsonb) returns void` | In one transaction: delete unpaid settlements, insert the new ones, set `status = 'closed'`, `closed_at = now()` |
| `reopen_trip(p_trip uuid) returns void` | Delete unpaid settlements, set `status = 'open'`, `closed_at = null` |

The settlement list itself is computed in JavaScript by `shared/domain/settlement.js`; SQL only stores it. No money maths lives in SQL. Grant `execute` on these functions to `service_role` only, and revoke it from `anon` and `authenticated`.

## Why members are their own table

Join and leave times belong to a person's membership in one trip, not to the user, and a placeholder member (someone without the app) has no user at all. Expenses refer to `members.id`, never `app_users.id`.
