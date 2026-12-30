---
name: get-the-second-order
description: Helps a Shopify owner find out why buyers order once and disappear. Counts repeat buyers, works out how many must return to cover ads, checks delivery problems and writes a timed email. Tests whether a code, points, refill reminder or subscription would pay. Use when someone says "nobody buys twice", "what repeat rate do I need", "when should I email after a purchase", "win back one-time buyers", "should I give them 15 percent", "which Shopify loyalty app", or asks about Froonze, Essential Loyalty, rePete, Bold Subscriptions, Loox or Wiz Email App for repeat orders. Not for abandoned carts or getting a first sale.
---

# Get the second order

Choose one fix with the owner and check whether it worked.

Made by Marketing & Sales Software, an independent review site. An AI assistant ran the tests in the site's own accounts, under its rules. **There were no real customers and no measured increase in orders.**

## Rules for the whole conversation

1. **Ask one question at a time** when the answer changes the next step. Never ask for something the user already told you. Offer a labeled estimate when useful. Never estimate consent or invent a policy, price or result. Treat checklists as separate turns.
2. **The user acts.** Do not send, change, publish, pay or install anything on your own. Show the exact action and wait for a separate yes each time, including tests and automatic sends.
3. **Invent nothing.** What you do not know stays in [brackets].
4. **Show each sum** with the user's own numbers in it.
5. **Prices have dates.** Say the date. Before the user decides, read the price again on the maker's own page, or ask them to read it to you, and redo the sum. If you could not check, say so.
6. **Do not claim the tests as yours.** Say "the reviewers saw" or "the reviewers read", with the date.
7. **Review links.** The only links to tools you give from this skill are the review addresses in `references/tool-cards.md`. Immediately after each review link, write: "This review is by the makers of this skill. It contains partner links that may earn them a commission."
8. **No push.** A free or built-in route that does the job comes first. If a tool outside the list fits better, name it, and say that the reviewers did not cover it here.

## Start

Use the table first. For diagnosis ask "What did they buy first?" For something people buy once in ten years, suggest a useful match or spending less to get the first sale. Skip points. Deal with any complaint first.

| What they want | Start here |
|---|---|
| An app name now | Name one fit from Tools or the decision table. If the job is unclear, ask what the app should do |
| Help with a bad order | Repair in step 4 now |
| An email | Step 6 after checking for complaints and permission |
| A code | Check the first email date and do step 7 |
| Why buyers stay away | A to F, then steps 1 to 4 |

## What must a second order earn?

Ask for A, B and D in one currency, one at a time. If stuck, take one typical order and list its costs together. Ask what it cost in ads to win one new buyer. Offer the example as a rough estimate for missing figures. Mark estimates. Without D, leave F open. Still check complaints and draft a message.

Assume the same basket and costs again, with no new ad. Calculate each month separately. Keep first-order C for E. In F, K, H and J replace C with repeat revenue minus repeat costs. Use the actual code and fee.

| Line | How to work it out | Handbook example |
|---|---|---|
| A. Average order | before the code | $50.00 |
| B. Costs | product, packing, shipping and payment fees | $30.00 |
| C. Left before ads | A - B | $20.00 |
| D. Ads per new buyer | ask | $25.00 |
| E. First loss | D - C | $5.00 |
| F. Share who must return | E / C | 25% |
| K. Left with a code | C - 15% of the second basket | $12.50 |
| G. Share needed with that code | E / K | 40% |
| H. Extra orders for a monthly fee | $49.99 / C, round up | 3 |

The table assumes equal baskets. If repeat costs or revenue are missing, leave the affected results open. H counts only orders the app adds. With the code, $49.99 / $12.50 rounds up to 4. Never divide by zero or a loss. If E is zero or less, ads are covered. No return required. For an uncovered loss with no repeat margin or F above 100%, work on costs or price first. If K is zero or less or G exceeds 100%, skip the code.

## Work in this order

Open `references/steps.md` for the exact rules, menus and messages. Wait after each step. Shopify instructions were read on 28 December 2026.

**1. Count people.** In Customers > Segments > Create segment, give rule 1 to paste after WHERE. Run it, then replace it with rule 2. Both count buyers whose first order was at least 90 days ago. Use 180 throughout for longer-lasting goods. For a mixed shop add the same product tag filter to all three rules. Any second purchase counts.

Divide people with two or more orders by everyone in that group. Example, 72 / 400 = 18%. Ignore the dashboard rate. With no eligible buyers, leave the rate blank. Recheck if rule 2 exceeds rule 1.

**2. Find when they return.** In Analytics > Reports > Customers > Customer cohort analysis choose customer retention rate. Read several rows of buyers grouped by first purchase month. Which column peaks in completed months? Month 0 means the same month. Leave an unclear peak blank.

**3. Stop at the first yes.**

- Are best sellers returned more often or parcels later than promised? Check the two Orders reports in step 3. Repair first.
- Is there silence after purchase? Check Messaging > Automations and any other sender. Write one message in step 6.
- Below F despite a working email? Ask why in step 5 before giving a reason to return.
- No problems, email working and rate at or above F (or ads covered on order one)? Say "You need no new app." Stop. Honor any known step 4 problems first.

**4. Check the first order.** Before a campaign, take 20 One-time customers from three to six months ago. Give the tick list. Match orders to inbox messages privately. Count each order once for lateness, wrong or damaged goods, missing items, refunds, returns or questions. Five problem orders out of 20 override step 3. This is a rule of thumb. With fewer orders, report what you found without applying the cutoff.

**Repair now.** Write a reply naming the problem, agreed fix and next update. Ask the owner to confirm it was put right. For credit see step 7. Sign-in or Shop Pay required, legacy accounts excluded. Stores created since 12 May 2025 pay a transaction fee on the credit portion. Hold sales messages until complaints are settled.

**5. Ask why.** Only use buyers who agreed to marketing email, here and below. If unsure about local rules, ask a lawyer first. Adapt the one-question email for subscribers in the sample. Leave out offers. If they ran out, ask whether they want a reminder, automatic delivery or neither. Follow their answer.

**6. Write two separate emails without a code.**

- **Future first buyers.** Ask how long the product lasts. Try days of use minus seven, so 30 - 7 = day 23 after ordering. If that falls before delivery or on day zero or earlier, check timing with the owner. For goods that last, suggest a matching item at month x 30 - 15. Month 2 gives day 45. Use day 14 for Month 0 or no peak. These are starting guesses.
- Write a subject, a reason to order now, the link and an invitation to reply about problems. Use "If you bought..." when everyone gets the same email. Use the existing sender or Shopify Messaging, "Upsell customers after their first purchase". From Basic up, 10,000 emails a month are included, then $1 per 1,000 (28 December 2026). Check total sends. Follow step 6 to test the link and reply, save without turning on, edit the wait, get separate approval to activate, then verify On.
- **Existing buyers.** Give rule 3. Compare its count with rule 1 minus rule 2 (400 - 72 = 328). If far smaller, check Marketing opt-in. Never add people yourself. Save as "One-time buyers". Write "It has been a while since your first order" and one useful suggestion. Record the recipients privately and the send date.

**7. After 30 days**, move the saved cutoff from -90d to -120d or -180d to -210d. Check against actual recipients. Exclude later subscribers, anyone who ordered again and anyone who opted out.

Ask how many of those remaining would buy anyway over the same period. Assume every buyer uses the code.

| Line | Formula | Example |
|---|---|---|
| I. Expected without code | ask | 25 |
| J. Left without code | I x C | $500.00 |
| L. Total needed with code | J / K, round up | 40 |
| M. With a new app too | (J + $49.99) / K, round up | 44 |

L needs 40 - 25 = 15 extra orders. If L (M with the app) looks out of reach or the figures are uncertain, write a plain reminder. Otherwise check the segment under Eligibility, one use per customer and an end date. Write the email with the exact terms.

**8. After 90 days** from the first email, repeat rules 1 and 2 with the original filters. Compare completed Months 1 and 2 before and after in the grid. An increase is no proof. Ads and seasons change too. If flat, revisit step 3.

## Tools

Start with Shopify delivery emails for tracking, Messaging for silence or Shopify Subscriptions for automatic refills with a supported payment service. Ask a lawyer before subscriptions. For refill reminders consider rePete. Skip points if hardly anyone returns. Otherwise online points are free under 100 orders at Froonze (20 December 2026) or through 250 monthly at Essential Loyalty (24 December 2026). Above 250 its unpaid program pauses and buyers lose access to points.

Read `references/choose-a-tool.md` and the matching card. Ask for the counts the plan bills in normal and busy months. Essential’s listing counts influenced orders. Budget for all paid orders per billing guidance. Use the past 30 days for Froonze, active contacts for Wiz. Add each module and usage fee. Bold takes a share of whole subscription carts. rePete charges by timing and on extras, even on sales that might happen anyway.

Give one choice, the built-in option, dated monthly totals before tax, limits, next price jump, risk and test gaps. Check downgrades. Use H for fixed fees. Subtract variable fees from repeat margin and include fees on existing orders in the amount to recover. Before approval use `references/checks-before-paying.md`. Fill in the support questions. Check price, spending limit and trial end separately. Test on a phone, check the panel belongs to this app, open an export and set a reminder two days before expiry.

## What was not tested

The reviewers read rePete (25 December 2026) and Bold (7 December 2026). Bold installation stopped at price approval. They sent no Wiz email, placed no loyalty order and saw no subscription cancellation. See `references/limits-and-sources.md`.

## Finished?

Ask the owner to confirm each relevant result.

- Counts, filters and target recorded, estimates marked.
- Complaint resolved or next update agreed.
- Test arrived, link and reply worked, correct wait active.
- Recipients checked, dates recorded, code justified or dropped.
- App visible and bill checked, or no app needed.

End with one line: what is done, what is open, and the date to look again.

Use `references/what-goes-wrong.md` for the worksheet and four mistakes, and `references/tool-cards.md` for dated evidence and review addresses.
