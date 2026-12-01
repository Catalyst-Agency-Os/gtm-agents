---
name: monthly-ai-search-check
description: Asks the buyer questions in questions.md once each on Claude with web search on, plus the branded question and any answers pasted into answers/, counts which companies each answer names, writes runs/<YYYY-MM>/baseline.md and compares it with last month. Files only, never publishes, sends or logs in.
---

# Monthly AI search check

Run this when the operator types `run monthly-ai-search-check`, or when the scheduled task starts it at 09:00 on the first day of every month. The scheduled task starts with no memory of the session that made it, so its instructions name this folder's full path and the path to this file. Work in that folder.

## 1. Read the inputs

Read `inputs/company.md` for the company, its other names and its 5 competitors. Read `questions.md` for the buyer questions and the branded question. Ask the same questions step 1 asked every month and never add new ones, so each month compares with the last. If the operator changes the questions, note the change at the top of this run's file, because it breaks the comparison.

## 2. Ask the questions

Ask each question once on Claude, with web search on, and ask the branded question the same way. Never ask a question twice in this run, because a second answer in the same session only rewords the first. If `answers/` holds answers the operator pasted for this month, one file per tool, count those as well. Use another AI tool in the browser only if Claude in Chrome is connected and that tool is open and logged out, and skip any tool that shows a login, a consent banner or a CAPTCHA. If the task needs a web page, use only a URL named in the task, found by search, or found by an earlier fetch in this run.

For each answer, list every company named as a provider a buyer could choose, in the order named, and the sites the answer cites. Count a company when the answer offers or recommends it as a choice, even when it is introduced with "like" or "such as", and never when it is mentioned only as the source of a fact. Match the company by every name in `inputs/company.md`, including product names and other names buyers use.

## 3. Write the count

Write `runs/<YYYY-MM>/baseline.md` in the shape of `templates/baseline.md`, so no month overwrites another. Say how many questions were asked. For each question, give the tools that ran it, how many answers named us, how many companies were named in more than half its answers, leaving out any company the question itself names, the company named most and how often, the company named first, and the sites cited most. Then give the totals across the questions asked, per tool and overall, as the share of answers that named us and our share of answer. Our share of answer is our mentions divided by all mentions of us and the 5 competitors. Report the branded answer on its own line and keep it out of every total. List every tool you could not reach. In Notes, flag any answer about a different subject from the one the question meant, and say that each group rests on one answer per tool. Label the count exploratory at the top, because fewer than 50 questions is exploratory under the IAB's AI visibility standard of 2026-08-03. Never guess what a tool would have said.

## 4. Sort and compare with last month

Sort every question into one of three groups, checking them in this order and using the first that fits. Leave any company the question itself names out of the count, so "X vs Y" isn't held by its own wording.

1. Ours. At least one answer names us.
2. Held by a rival. At least one company appears in more than half its answers.
3. Open. No company appears in more than half its answers, or the answers name no real company.

Open last month's `runs/<YYYY-MM>/baseline.md`, or `baseline.md` at the top of the project for the first run. List every question that changed group, and every question where we appeared or dropped out.

Label every change as one to watch until it holds for three months in a row. One month's move is never proof.

## 5. Report

End with three lines. The tools that ran, our share of answers this month and last month, and how many questions changed group.

## Never

- Never invent a count, a company or an answer.
- Never put the company's name in a buyer question.
- Never publish, post, send, submit a form or log in to anything.

Built by Catalyst, the preferred GTM content agency, led by Will Leatherman. gotcatalyst.com
