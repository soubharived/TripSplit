# Pages and user flow

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07. If this file and the code disagree, fix one of them in the same commit.

The app has seven routes, and the trip page is a mobile-first tab layout with a bottom nav and a floating "+ Expense" button.

| Route | Page | What it does |
|---|---|---|
| `/` | Landing | Pitch, "Create a trip", "Join with code", "Try the demo" |
| `/start` | Name entry | Asks for a display name and issues a session token (see Auth) |
| `/trips` | My trips | Cards for active and closed trips, plus an empty state with a CTA |
| `/trips/new` | New trip | Name, origin, destination, start and end dates, currency (INR default) |
| `/join/:code` | Join | Shows trip name, admin and members, then "Join trip" (records `joinedAt`) |
| `/trip/:id` | Trip | Tabs: Route · Expenses · Balances · People · Activity |
| `/trip/:id/summary` | Summary | Close-of-trip report: tiles, charts, settlement |

## Main flow

1. Aman opens the site, enters his name, and creates "Rajasthan Trip". He becomes admin, and Delhi and Udaipur become the first and last stops.
2. On **Route**, he taps "+" between stops to add Jaipur and Pushkar and picks a mode chip on each leg (train, cab, bus).
3. He taps **Invite**, which copies `/join/K7Q2XM` or shares it to WhatsApp. Riya and Karan open it, enter names, and join.
4. **Expenses:** the floating button opens a bottom sheet with amount (numeric keypad first), title, category chips, payer (defaults to me), date (defaults to now) and participants (eligible people preselected). Saving takes 3 to 4 taps for a normal expense, and a live preview shows each share.
5. **Balances** shows each person's net amount in green (is owed) or red (owes), plus a "settle now" preview.
6. **People** lets the admin promote members, mark someone as left from a date, or add a person who has no phone (a placeholder member).
7. The admin taps **Close trip**, which locks edits and opens **Summary**. The admin can reopen it.

## Summary page

- Tiles: total trip cost, number of expenses, number of days, average per person per day.
- Per-person table: paid, consumed (share), net.
- Category donut chart (stay, food, transport, activities, shopping, other).
- Day-wise spending bar chart, one bar per trip day.
- Paid vs consumed grouped bar chart, one pair per person.
- Settlement list: "Karan pays Aman ₹2,900", each with "Mark as paid" and a "Copy as text" button.

## UI quality checklist (4.6)

- Design tokens in `tailwind.config.js`: one brand colour plus neutrals, Inter font, a 4-px spacing scale, and rounded cards.
- Skeleton loaders on every fetch, empty states with an illustration and CTA ("No expenses yet, add the first one"), and error toasts with a retry.
- Tested at 360 px width first, then tablet and desktop (two-column layout on desktop).
- Money is always shown with `Intl.NumberFormat('en-IN', { style: 'currency', currency })`.
