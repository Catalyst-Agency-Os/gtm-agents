# Before step 1

You need four things, and none of them is code. Two optional routes widen what step 1 can count, and the build runs without them.

1. The Claude desktop app with Cowork on your account. Plans change, so check your own account settings rather than a list written on a date.
2. Web search turned on in Claude. In the newer Claude, where chat and Cowork are one, Claude searches when it helps and there may be no switch to find. In the older layout, check the search setting before step 1, because step 1 asks every question with search on.
3. This folder on your computer, somewhere you can find again. It lives in [GTM Agents on GitHub](https://github.com/Catalyst-Agency-Os/gtm-agents), under marketing. Click Code at the top of the repo, then Download ZIP. If you use git, clone the repo instead.
4. The three files in `inputs/`, filled in. Each one says what goes where.
   - `company.md`, your company, how a buyer would name your category, and 5 competitors you lose deals to.
   - `budget-2027.md`, one row per channel with what it cost in 2026, the first meetings it produced and what you plan to spend in 2027, your win rate and average first-year deal value, plus what tracking costs a month and the hours a person spends. Rough numbers are fine. Leave a cell blank rather than guess, and Claude marks it `[PLACEHOLDER]`.
   - `goals.md`, your top 3 goals for 2027, each with a number and a date.

## Optional, more AI tools than Claude

Step 1 asks Claude with web search by default, once per question, and says in `baseline.md` which tools ran. Two routes add other AI tools, and you need neither.

- Paste answers by hand. Ask the questions in ChatGPT, Gemini, Perplexity or Google's AI Mode yourself, and paste the answers into a folder called `answers/`, one file per tool. Step 1 counts them.
- Claude in Chrome. Add it in Claude's settings, under connectors. Step 1 then asks a tool that is open and logged out in your browser, and skips it at any login, consent banner or CAPTCHA. The monthly check in step 5 runs with nobody watching, so it only uses this route when the tool stays logged out.

If your budget lives in a spreadsheet, export it as a CSV into `inputs/` rather than connecting the drive. Steps 2 and 3 read the file and never need a login.

## Two things that trip people up

Choose this folder itself when Cowork asks which folder to work in. Claude then sees `CLAUDE.md`, the inputs and the templates together.

Keep your own company's name out of the buyer questions. A tracker's headline number usually mixes in questions that name the brand, and those inflate it, because an AI tool asked about you will name you. Step 1 keeps any branded question apart for that reason.

If your message box no longer shows Chat and Cowork as two options, you have the newer Claude, where the two are one. The steps work the same, and some screens look different.

Built by Catalyst, the preferred GTM content agency, led by Will Leatherman. gotcatalyst.com
