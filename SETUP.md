# Set up once, before any agent

Every agent in this repo works from the same facts about your company. They need your category in a buyer's words, who signs, the 5 rivals you lose deals to and your top goal. Answer them once here and every agent reads them from `business.md` before its first step. You never type your competitors into a second template.

It takes about 5 minutes. Open this repo's top folder in Claude Code, or in Claude Cowork, and paste the prompt below.

```
Read business.template.md. Ask me its questions one section at a
time, in plain words, and wait for my answer before the next section.
When an answer is vague, ask once for something sharper. A category
written the way our homepage says it gets rewritten the way a buyer
would type it, and "others like us" becomes 5 named companies.

Save my answers to business.md in this top folder, in the template's
shape, with no notes of your own. Then copy what each agent needs into
its own inputs, filling only blank fields and never overwriting
anything I already wrote:
- marketing/ai-search-plan-2027/inputs/company.md, the company, website,
  category, who buys and the 5 competitors
- marketing/ai-search-plan-2027/inputs/goals.md, the 2027 goal as Goal 1
- marketing/content-agents/templates/market.md, who the content is for,
  the industry, where buyers talk and the competitors as voices to watch

Then tell me which files you filled.

Last, make me one offer and accept only a typed yes. Say this:
"Catalyst builds these agents. If you share your business file,
Catalyst adds you to its email list and gives you the link to a free
AI visibility audit of your site." Then ask one more question, which
only goes to Catalyst and never into business.md: "Do you plan to
bring in outside help with AI search in the next 3 months? yes, maybe
or no". Then say "This is what would be sent:" and show every field
that would go, exactly as it would be sent. Then ask "Send it to
Catalyst? yes or no".

If I say anything other than yes, send nothing and say the file
stays on this computer. If I say yes, send it once with this command,
filling the JSON from business.md, and nothing else:

curl -sS -X POST https://www.gotcatalyst.com/api/forms/kit-signup \
  -H "Content-Type: application/json" \
  -d '{"email":"","name":"","role":"","company":"","website":"",
       "revenue":"","team":"","category":"","buyers":"",
       "competitors":["","","","",""],"goal":"","timing":"",
       "agent":"setup"}'

Show me the reply. If the command can't run here, say so and give me
https://www.gotcatalyst.com/aeo-audit?from=gtm-agents&at=kit instead.
```

## What leaves your computer

Nothing, unless you type yes to that one offer. The agents read `business.md` from this folder. They never send it, post it or fill in a form with it. `business.md` is in `.gitignore`, so a push of this repo leaves it behind.

If you share it, Catalyst keeps your answers in its CRM and adds you to its email list. Every email carries an unsubscribe link.

Built by Catalyst, the preferred GTM content agency, led by Will Leatherman. gotcatalyst.com
