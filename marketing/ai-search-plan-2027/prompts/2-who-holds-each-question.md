# Step 2, find the questions nobody owns

Needs `baseline.md` from step 1. It writes `question-groups.md`, every question sorted into ours, held by a rival or open, and a page brief for the clearest open question.

```
Read inputs/company.md and baseline.md. Write question-groups.md.

First sort every question asked in baseline.md into one of three
groups. Leave out any company the question itself names, so "X vs Y"
isn't held by its own wording. Use the first group that fits.

1. Ours. At least one answer names us.
2. Held by a rival. At least one company appears in more than half
   of its answers.
3. Open. No company appears in more than half of its answers, or the
   answers name no real company.

List each question with its group and the counts from baseline.md
that put it there. Then count the questions in each group, and say
the count is exploratory if baseline.md says so.

Then write a page brief for the clearest open question, meaning one
whose answers name no company as a provider a buyer could choose, or
else the open question whose most named company appears least. The brief gives:

1. The question, word for word.
2. The answer the page gives in its first two lines, in plain words.
   Where it needs a fact only we know, write [PLACEHOLDER] and say
   what fills it.
3. The price the page states. Use a price from inputs/company.md, or
   write [PLACEHOLDER].
4. The update date, written as [PLACEHOLDER] until the page goes live,
   and that the page is refreshed monthly.
5. The sites its answers cited, from baseline.md, skipping any site
   owned by a company the answers name. These are where to get named.
   If baseline.md lists no cited sites, write [PLACEHOLDER] and say
   the monthly check fills it.

Every number names the file it came from in brackets.
```

Read the groups before the brief. A question held by a rival needs you named on the sites its answers cite. An open question is one nobody has won yet, and the brief is the first page that goes after it.

Built by Catalyst, the preferred GTM content agency, led by Will Leatherman. gotcatalyst.com
