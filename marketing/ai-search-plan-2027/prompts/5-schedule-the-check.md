# Step 5, after the session, schedule the check

Run this once step 1 has produced a `baseline.md` you trust. It saves step 1 as a skill, schedules it for the first day of every month and writes `agent-tasks.md`.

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

This folder sits on your computer, so the scheduled task runs only while the computer is awake and the Claude app is open. The monthly run counts Claude, plus any answers you paste into `answers/` that month. It uses a browser tool only if Claude in Chrome is set up and that tool is left logged out, because nobody is there to clear a login or a banner. Run the task once on demand from the scheduled list first and read what it writes. If that run stops to ask permission, choose always allow for reading and writing files in this folder, because a monthly run that stops on a question waits for a click nobody gives.

Built by Catalyst, the preferred GTM content agency, led by Will Leatherman. gotcatalyst.com
