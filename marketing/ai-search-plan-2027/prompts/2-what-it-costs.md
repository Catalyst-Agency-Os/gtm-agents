# Step 2, count what it's costing you

Needs `baseline.md` from step 1 and the "Your pipeline" section of `inputs/budget-2027.md`. It writes `cost.md`, your questions sorted by who holds them and an estimate of the revenue going past you.

```
Read inputs/budget-2027.md and baseline.md. Write cost.md, an
estimate of the new revenue AI search decides each year and how much
of it goes past us today.

First sort every question asked in baseline.md into one of three
groups. Leave out any company the question itself names, so "X vs Y"
isn't held by its own wording. Use the first group that fits.

1. Ours. At least one answer names us.
2. Held by a rival. At least one company appears in more than half
   of its answers.
3. Open. No company appears in more than half of its answers, or the
   answers name no real company.

List each question with its group and the counts from baseline.md
that put it there. Then count the questions in each group.

Then work out the estimate, one line of arithmetic under each step.

1. New revenue a year. Add up the first meetings in the channel table
   of inputs/budget-2027.md. If they cover fewer than 12 months, scale
   them to 12 and show it. Then multiply by the win rate and the
   average first-year deal value in its "Your pipeline" section.
2. The part AI search touches. Multiply by 26%, the share of B2B
   buyers who used an LLM to find vendors (6sense, 4,611 B2B buyers,
   2026-11-02).
3. Split that by the three groups. Each group's share is its count of
   questions divided by all the questions in the three groups. Held
   by a rival is what it is costing us. Open is what nobody has won
   yet. Ours is what we already get.

Label the whole file an estimate at the top. Under the numbers, write
the one assumption it rests on, that a group's share of the buyer
questions stands for its share of the deals AI search touches, and
say the count is exploratory if baseline.md says so. If a number the
estimate needs is blank, write [PLACEHOLDER] and stop at that step.
```

Read the assumption line before the numbers. The estimate treats each group's share of your buyer questions as its share of the deals AI search touches, so it shows the size of the problem and stays out of any forecast. Check the win rate and deal value against your CRM before the review.

Built by Catalyst, the preferred GTM content agency, led by Will Leatherman. gotcatalyst.com
