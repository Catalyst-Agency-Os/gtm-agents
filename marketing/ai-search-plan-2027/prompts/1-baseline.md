# Step 1, see where you stand

Needs `inputs/company.md` filled in. It writes `questions.md` and `baseline.md`, the count of which companies AI tools name when your buyers ask their questions.

```
Read inputs/company.md. Write questions.md with 30 questions a buyer
in this category asks before they know our name, in 4 groups:

1. Category, such as "best [category] for [type of company]".
2. Comparison, such as "[competitor] vs [competitor]".
3. Alternatives, such as "alternatives to [competitor]".
4. Problem, the problem in the buyer's own words with the buyer's
   role or setting in it, such as "how do I fix [problem] for [team]",
   so an answer can't drift to a different subject.

Use the buyer's words from inputs/company.md where it has them. Never
put our company name, product names or people's names in a question.
Add one branded question that names us under its own heading,
Branded, apart from the 30. If inputs/goals.md names an AI tool, such
as ChatGPT, say at the top of baseline.md that this count covers
Claude only unless I paste that tool's answers into answers/.

Then ask the questions on Claude, with web search on, once each,
and ask the branded question the same way. Never ask a question twice
in this session, because a second answer here only rewords the first.
If answers/ holds answers I pasted from ChatGPT, Gemini, Perplexity or
Google's AI Mode, one file per tool, count those too. Use another AI
tool in my browser only if Claude in Chrome is connected and that tool
is open and logged out, and skip any tool that shows a login, a
consent banner or a CAPTCHA. For each answer, list every company
named as a provider a buyer could choose, in the order named, and the
sites the answer cites.

Using templates/baseline.md as the shape, write baseline.md. Say how
many questions were asked and list any that were not. For each
question, give the tools that ran it, how many answers named us, how
many companies were named in more than half its answers, leaving out
any company the question itself names, the company named most and
how often, the company named first, and the sites cited most. Then
give the totals across the questions asked, per tool and overall.
That means the share of answers that named us, and our share of
answer, which is our mentions divided by all mentions of us
and the 5 competitors in inputs/company.md. Report the branded answer
on its own line and keep it out of every total. List every tool you
could not reach. In Notes, flag any answer about a different subject
from the one the question meant. At the top, label the count
exploratory, because the IAB's AI visibility standard treats fewer
than 50 questions that way. Never guess what a tool would have said.

Ask all 30 questions in this run.
```

For a quicker first pass, change the last line to "Ask the first 3 questions in each group, 12 in all." That count is exploratory too, and it shows where to look. Read the branded line first, then the totals. A question that names you will name you, so a tracker's headline number that mixes it in looks better than the channel is. Fewer than 50 questions is exploratory, so read the count as where to look next, never as a verdict.

Built by Catalyst, the preferred GTM content agency, led by Will Leatherman. gotcatalyst.com
