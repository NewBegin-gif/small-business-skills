# Skills that do the job with you

Eight skills for an AI assistant such as Claude, Claude Code or Codex. Each one turns a free handbook into a working session. The assistant asks for your numbers, does the sums, writes the message and goes through the checks with you. It also tells you when you need no tool.

| Skill | Say something like | You end with |
|---|---|---|
| `get-quote-signed` | "I need this quote signed today" | A quote on its way, a corrected version handled well, or a plan that fits your numbers |
| `stop-missed-calls` | "Customers keep going to voicemail" | A phone that rings, a greeting, quick replies, and the sum that shows if a tool pays |
| `shopify-product-page-check` | "People look at my product but don't buy" | The top question answered on the page, with a number in it |
| `secure-small-business` | "I use the same password everywhere" or "I think I was hacked" | Seven steps with a check after each, or first aid |
| `open-your-store` | "Why does my Shopify checkout cost more after a code?" | A guest checkout checked against your promise, with a fix and a list of what to test again |
| `get-the-second-order` | "Why do my Shopify customers buy only once?" | A repeat rate, a fix or follow-up email, and the number of extra orders a code must bring |
| `answer-repeat-questions` | "Why do we keep answering the same questions?" | Saved replies, one person responsible for each question and a check on whether a bot saves time |
| `switch-web-host-or-stay` | "My hosting bill jumped. Should I move?" | A comparison of full bills through the same date, a page fix or a plan to move safely |

## What is in a skill

A folder with a `SKILL.md`, the working method, and a folder `references` with menus, texts, prices and limits. The assistant opens those only when it needs them. There are no scripts in the skills, and nothing in them installs or sends anything. It is plain text, so read it before you use it. That is a good habit with any skill.

## Install

We took these steps from the official help pages on 28 December 2026. **We did not try them ourselves.** Menus can differ.

**Claude, in the browser or the app.** Skills need code execution, which you switch on under Settings > Capabilities.
1. Make a ZIP of one skill folder, for example `get-quote-signed`. Keep the folder name as it is.
2. Click **Plugins** in the sidebar, then **Add > Upload plugin**, and choose the ZIP. If your sidebar says **Customize**, go to **Customize > Skills**, click **+**, then **Create skill > Upload a skill**.
3. Check in your list of skills that it is switched on.

In a team or company account, the owner may have to allow this.

**Claude Code.** Copy the skill folder to `~/.claude/skills/` for all your projects, or to `.claude/skills/` inside one project. Ask your question, or type `/get-quote-signed`. Not in the list? Type `/reload-skills`.

**Codex.** Copy the skill folder to `~/.agents/skills/`, or to `.agents/skills/` in your repository. Type `$` to pick the skill, or `/skills` to see the list. If it does not appear, restart Codex.

**ChatGPT.** OpenAI's help page says that uploading skills is for Business, Enterprise, Healthcare and Edu accounts, if the administrator allows it: **Plugins > Skills > Add > Upload from your computer**.

**Any other assistant.** Attach `SKILL.md` and the files in `references` to a chat, and write: "Work through this with me. Start with your first question."

## Good to know

- **You stay in charge.** The skills tell the assistant to ask before every action that sends, changes, publishes or pays. Your assistant may have its own settings for that, so check those too.
- **Never type passwords, login codes or tax numbers in the chat.**
- **Prices have a reading date.** They were read between August and December 2026, and they change. The skills tell the assistant to read the price again on the maker's own page before you decide.
- **An assistant can make mistakes,** also with a good skill. Check amounts and names yourself before you send something.
- Nothing here is legal, tax or security advice for your own case.

## Who made this

Independent review sites for business software. Office Software Marketplace made `get-quote-signed` and `secure-small-business`, ZeroTouch Support made `stop-missed-calls` and `answer-repeat-questions`, and Marketing & Sales Software made `shopify-product-page-check`, `open-your-store` and `get-the-second-order`. AIBuilder Marketplace made `switch-web-host-or-stay`.

## How it was tested

**The tools.** An AI assistant tested tools in our own accounts, under our rules, and noted what it saw and on which date. Some tools we only read about. Each skill says which is which, and what we did not check. A few makers gave us free access for a test, and the text says so where it happened.

**The skills.** An AI assistant played each skill through with made-up users: one who wants the tool at once, one who does not know the numbers, one who needs no tool. We repaired what went wrong. A second assistant also tried the first four skills. A fresh assistant tested the other four on paper with four new cases each, including changing monthly figures and requests beyond the evidence. It checked the claims against the handbooks. No real customer has used them for us yet. A script recomputed the sums in the eight `SKILL.md` files.

## Use and share

You may copy, change and share these skills, also for your work. Say where they came from ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Found a mistake? Open an issue here.

## How we are paid

The skills link only to our own reviews. **Those reviews contain partner links that may earn us a commission** if you buy through them. The assistant has to tell you this when it gives you such a link. A maker cannot buy a place in a skill. We leave partner discount codes out, because they expire: a running offer is in the review.
