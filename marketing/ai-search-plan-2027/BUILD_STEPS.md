# The five steps

Build one step at a time and read what it made before the next. When something comes out wrong, you then know which step to go back to. Every prompt below is also in `prompts/`, so you can rerun any step on its own.

What you're building is the one-page pitch that gets an AI search line into your 2027 budget. Your buyers ask AI tools who to shortlist before they ever talk to sales, and your analytics can't see it. So the pitch shows where AI names you and where it names a rival, puts a number on what that's costing you, and asks for a line funded from a channel that isn't working, with a monthly count to prove it. Steps 1 to 4 build the page. Step 5, after the session, puts the count on a schedule.

## Before step 1, open the folder

Fill in the three files in `inputs/` first. Then open the Claude desktop app, switch to Cowork and choose this folder as the one to work in. Cowork reads `CLAUDE.md` first, without being told to. That file carries the rule the whole pitch depends on, which is that every number names the file it came from and nothing is invented.

## 1. See where you show up

You get `questions.md`, 30 questions your buyers ask before they know your name, and `baseline.md`, which companies AI tools name when those questions are asked. It's the evidence the pitch stands on. One question typed into ChatGPT once tells you little, because the same prompt returns the same brand list under 1 time in 100. Many different questions asked once each give a steadier read than one question asked many times.

The prompt asks Claude, with web search on, once per question. A second answer in the same session only rewords the first, so repeats come from the monthly check in step 5, which runs in its own session each month. Two other routes add AI tools, and both are optional. You can paste answers you collected by hand from ChatGPT, Gemini, Perplexity or Google's AI Mode into `answers/`, one file per tool. Or, with Claude in Chrome connected, Claude can ask a tool that is open and logged out in your browser. If leadership asked about ChatGPT, paste ChatGPT's answers into `answers/` before you run this, or the pitch's first line will say ChatGPT wasn't asked.

In our test run, 15 answers took about 70 seconds of tool time, so all 30 questions and the branded one come to roughly 3 minutes. Cowork is slower, so leave 15 minutes or more. For a first pass, change the last line of the prompt to "Ask the first 3 questions in each group, 12 in all."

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

Open `baseline.md` and read three things. The branded line sits apart from the totals, because a question that names you will name you. The per-question table shows which questions name the same few companies in nearly every answer and which name nobody. And the label at the top says exploratory, because 30 is under the IAB's line of 50 questions. A wider count, across more questions and more AI tools, is what turns it into a number you'd defend on its own.

## 2. Find the questions nobody owns

You get `question-groups.md`, every question sorted into ours, held by a rival or open, and a page brief for the clearest open question. Most tech buyers shortlist three products or fewer, so a question a rival holds is a spot on the list already taken, and an open question is one you can still win. For any company short of famous, AI looks you up rather than answering from memory, so the pages it reads decide whether you get named.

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

Read the groups before the brief. The brief is the first page you'd build. It answers that exact question in its first two lines, states a real price, carries a recent date and lists the sites to get named on. Fill each `[PLACEHOLDER]` from what only you know.

## 3. Calculate what it's costing you

You get `cost.md`, an estimate of the new revenue AI search touches each year and how much of it goes past you. Leadership funds a cost it can see. "We're invisible in ChatGPT" rarely gets a budget, and a number in your own revenue terms does.

```
Read inputs/budget-2027.md and question-groups.md. Write cost.md, an
estimate of the new revenue AI search touches each year and how much
of it goes past us today. Work it out one line of arithmetic under
each step.

1. New revenue a year. Add up the first meetings in the channel table
   of inputs/budget-2027.md. If they cover fewer than 12 months, scale
   them to 12 and show it. Then multiply by the win rate and the
   average first-year deal value in its "Your pipeline" section.
2. The part AI search touches. Multiply by 26%, the share of B2B
   buyers who used an LLM to find vendors (6sense, 4,611 B2B buyers,
   2026-11-02).
3. Split that by the three groups in question-groups.md. Each group's
   share is its count of questions divided by all the questions in
   the three groups. Held by a rival is what it is costing us. Open
   is what nobody has won yet. Ours is what we already get.

Label the whole file an estimate at the top. Under the numbers, write
the one assumption it rests on, that a group's share of the buyer
questions stands for its share of the deals AI search touches, and
say the count is exploratory if question-groups.md says so. If a
number the estimate needs is blank, write [PLACEHOLDER] and stop at
that step.
```

Read the assumption line before the numbers. The estimate treats each group's share of your buyer questions as its share of the deals AI search touches, so it shows the size of the problem and stays out of any forecast. Check the win rate and deal value against your CRM before the review.

## 4. Build the one-pager you pitch

You get `pitch-2027.md`, one page for whoever signs off the budget. The person in the room with you usually isn't the one writing the check, so the page has to make the case on its own. It runs the problem, what it's costing you, what you win first, the ask and how you'll prove it.

```
Read every file in inputs/, baseline.md, question-groups.md and
cost.md. Using templates/pitch-2027.md as the shape, write
pitch-2027.md, one page written for the person who signs off the
budget, in this order:

1. The first line. If inputs/goals.md holds the question leadership
   asked, answer it in one line, and say which AI tools the count
   covers. If the question names a tool the count didn't ask, say so.
2. The problem. How many of our buyer questions a rival holds today,
   with the two clearest, and the share of answers that name us, from
   baseline.md, labelled exploratory.
3. What it's costing us. The estimate from cost.md, held by a rival
   and open, with its one assumption. Call it an estimate.
4. What we win first. The open questions, the three clearest first,
   meaning those that name no company, then those whose most named
   company appears least, starting with the one briefed in
   question-groups.md. Give each the one piece of work it needs. A
   page that answers that exact question in its first lines, states a
   price and carries a recent update date. Then the questions a rival holds, where the
   work is getting named on the sites their answers cite, skipping any
   site owned by a company the answer names. If baseline.md lists no
   cited sites, write [PLACEHOLDER] and say the monthly check fills it.
5. The ask. Work out the cost per first meeting for every channel in
   inputs/budget-2027.md from its 2026 spend, skipping any marked
   committed and any with a blank meeting count. The channel with the
   highest cost per first meeting funds the line, and a channel with
   zero meetings comes first. Its planned 2027 spend is the total.
   Measurement is the monthly tracking cost times 12. Time is the
   hours a month times the loaded hourly cost times 12. Split what is
   left between our own pages and mentions on other sites by the open
   and held by a rival counts in question-groups.md. Show the arithmetic.
6. How we'll prove it. One number reported every month, how many
   buyer questions name us, with our name kept out of them. Beside it,
   the "how did you hear about us" answers that name an AI tool, AI
   referral sessions in GA4 as a floor, and the AI report in Search
   Console, which shows impressions with no clicks. A monthly check
   reruns the count, and a change counts once it holds for three
   months. Say what stays with a person.
7. How it ties to our goals. One line per goal in inputs/goals.md.

Every number names the file it came from in brackets. Keep every
[PLACEHOLDER]. Keep it to one page, and leave out anything the files
don't support.
```

Read the first line out loud, then pick any number and open the file its brackets name. It should be there, or the arithmetic under it should show how it was worked out. Replace every `[PLACEHOLDER]` before the review, or leave it and say what fills it.

## 5. After the session, schedule the check

This is the proof plan in the pitch, run for you. You get the `monthly-ai-search-check` skill, a scheduled task that runs it at 09:00 on the first day of every month, and `agent-tasks.md`, what the task runs and what still needs a person. Nobody on your team has the hours to rerun the questions every month by hand, and a measurement line that stops after January is no line at all.

```
Turn step 1 into a skill called monthly-ai-search-check. Write it as
skills/monthly-ai-search-check/SKILL.md, with a name and a one line
description at the top. It asks the same questions in questions.md
that step 1 asked, never new ones, once each on Claude with web search
on, plus the branded question. It counts any answers I pasted into
answers/ that month, and uses a browser tool only the way step 1
does. It writes the count to runs/<YYYY-MM>/baseline.md in the shape
of templates/baseline.md, so no month overwrites another. It sorts
every question into the three groups in question-groups.md and lists
any question that changed group, or where we appeared or dropped out. It
labels every change as one to watch, never as proof, until it holds
for three months in a row. It ends every run with three lines, which
are the tools that ran, our share of answers this month and last
month, and how many questions changed group. It never publishes,
sends or logs in to anything.

Then make it a scheduled task called monthly-ai-search-check that
runs at 09:00 on the first day of every month, cron 0 9 1 * *. The
task starts with no memory of this session, so write this folder's
full path and the path to skills/monthly-ai-search-check/SKILL.md
into the task's instructions. If the task needs a web page, name the
page's URL in the task.

Last, write agent-tasks.md with two lists. The first is what the
scheduled task runs every month. The second is what still needs a
person, with one line each on why.
```

A finished version ships as `skills/monthly-ai-search-check/SKILL.example.md`, so compare yours with it. Then open the scheduled task and check that its instructions name this folder's full path and the skill file, because the task starts with no memory of today. Then open `agent-tasks.md`. Choosing which questions matter, approving any page before it goes live, deciding whether a change in the count is real and cutting a channel all stay with a person.

This folder sits on your computer, so the scheduled task runs only while the computer is awake and the Claude app is open. The monthly run counts Claude, plus any answers you paste into `answers/` that month. It uses a browser tool only if Claude in Chrome is set up and that tool is left logged out, because nobody is there to clear a login or a banner. Run it once on demand from the scheduled list first and read what it writes. If that run stops to ask permission, choose always allow for reading and writing files in this folder, because a monthly run that stops on a question waits for a click nobody gives. To run the skill in any Cowork session, add it to your Claude account where skills live in settings, by uploading the folder. Typing `run monthly-ai-search-check` is then enough.

## You now have

- `questions.md`, the buyer questions you'll ask every month
- `baseline.md`, which companies AI tools name for each one today, the branded question kept apart
- `question-groups.md`, the questions sorted by who holds them, with a brief for the first page
- `cost.md`, an estimate of what it's costing you
- `pitch-2027.md`, the one page you take to whoever signs off the budget
- After step 5, the `monthly-ai-search-check` skill on a monthly schedule, and `agent-tasks.md`
- `2027-ai-search-budget-guide.md`, the long version, with a one-page table to fill in

Built by Catalyst, the preferred GTM content agency, led by Will Leatherman. gotcatalyst.com
