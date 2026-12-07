# Money rules

> Source: build plan Claude Doc (https://claude.ai/artifact/7WFF4vR2ca4ufh6vFj2ir2), copied 2026-12-07. If this file and the code disagree, fix one of them in the same commit.

All money is stored and computed as integer paise (₹1 = 100), so there are no floating-point errors. Every function below is pure, lives in `shared/domain`, and has unit tests. No LLM ever touches these numbers.

## Parsing

`toPaise("2400.50")` parses the string by splitting on the decimal point (never `parseFloat * 100`) and rejects more than two decimals, negatives and zero. `formatMoney(paise, currency)` is the only display path.

## Eligibility (late joiners and early leavers)

A member is eligible for an expense when the expense's day is on or after their join day and, if they left, on or before their leave day. Days are compared as `dayKey` strings in the trip timezone, so "joined on Day 4" means every Day 4 expense counts, and nothing from Days 1 to 3 does.

- **Form default:** only eligible members are preselected. Ineligible members show greyed out with "joined 10 Dec" or "left 11 Dec".
- **Server check:** a non-admin request that includes an ineligible member is rejected with 400. An admin may include them, and the server records them in `overrideMemberIds` so the expense shows an "admin override" badge.
- **Leaving later:** when an admin sets `leftAt`, the server lists equal-split expenses dated after it that still include that person and offers to recompute them without that person. Expenses are never changed silently.
- **Fixed costs:** the admin enters the explicit list of people who must pay (for example, the hotel for Aman, Riya and Karan), so the time rule is not applied. That list is the rule.

## Split strategies and rounding

- **Equal:** with total T paise and n participants, each gets `floor(T / n)`, and the remainder `r = T mod n` goes 1 paisa each to the first r participants in a fixed order (sorted by `joinedAt`, then member id). The result is deterministic, and the shares always sum to T. Example: ₹100 split three ways is 10000 paise, which gives 3334, 3333 and 3333.
- **Exact:** the user enters each amount, and the server checks that each is at least zero and that they sum exactly to T. The form shows "₹120 left to assign" until the sum matches.
- **Later strategies** (percent, shares/weights) use the same largest-remainder method and plug into the registry (see SOLID design).

## Balances

For each member: `paid` is the sum of expenses they paid, `consumed` is the sum of their shares, and `net = paid - consumed`. A positive net means they are owed money; a negative net means they owe. If the payer is also in the split, their own share counts as consumed, which cancels that part of what they paid, so they are never owed money by themselves. The sum of all nets is always exactly 0, and a test checks this on every case.

## Settlement (minimised transactions)

1. Compute nets. Drop zeros. Split into creditors (net > 0) and debtors (net < 0).
2. Sort each list by amount, largest first, with ties broken by member id so the result is deterministic.
3. Match the largest debtor with the largest creditor. The payment is the smaller of the two amounts. Reduce both, drop whoever reaches 0, and re-sort.
4. Repeat until both lists are empty.

This needs at most n − 1 payments. Circular debts disappear in step 1: if A owes B ₹500, B owes C ₹500 and C owes A ₹500, every net is 0, so there are no payments. Finding the true minimum number of payments is NP-hard in general; the greedy method is the standard choice. An optional exact-pair pass (a debtor and a creditor with equal amounts settle first) often saves one more payment.

## Worked example: the brief's Rajasthan trip

| Expense | Payer | Split among | Shares |
|---|---|---|---|
| Jaipur hotel ₹9,000 (fixed cost, Day 1) | Aman | Aman, Riya, Karan | ₹3,000 each |
| Dinner ₹2,400 (Day 2) | Riya | Aman, Riya, Karan | ₹800 each |
| Scooter rental ₹1,200 (Day 4) | Karan | Aman, Riya, Karan, Neha | ₹300 each |

Neha joins on Day 4, so she is not eligible for the hotel or the dinner.

| Person | Paid | Consumed | Net |
|---|---|---|---|
| Aman | ₹9,000 | ₹4,100 | +₹4,900 |
| Riya | ₹2,400 | ₹4,100 | −₹1,700 |
| Karan | ₹1,200 | ₹4,100 | −₹2,900 |
| Neha | ₹0 | ₹300 | −₹300 |

The nets sum to 0. The settlement is three payments: Karan pays Aman ₹2,900, Riya pays Aman ₹1,700, and Neha pays Aman ₹300.

## Unit tests to write first

- Equal split for 1, 2, 3 and 7 people, including ₹100 / 3 and ₹0.01 / 2. Shares always sum to the total.
- Exact split: mismatch rejected, a zero share allowed, a negative rejected.
- Eligibility: joined Day 4 excluded from Day 2, included on Day 4; left Day 5 excluded from Day 6; admin override allowed.
- Payer inside the split; payer outside the split.
- Nets sum to 0 over a random set of 200 generated expenses (property-style test).
- Settlement: the Rajasthan example, a three-way cycle giving no payments, everyone even giving no payments, and a payment count never above n − 1.
