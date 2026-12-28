---
name: shopify-product-page-check
description: Goes through one Shopify product page with the shop owner and fixes the question that stops people from buying. Counts what customers ask, scores the page on nine questions (size, photos in use, delivery, shipping cost, returns, box contents, personalization, language, reviews), writes the missing answers with real numbers, says where to paste them, and only then checks whether an app pays for itself. Use when someone says "people look but don't buy", "my product page doesn't convert", "low add to cart rate", "check my product page", "write a size chart", "what should I put in my FAQ", "do I need a size chart app", "which Shopify app for reviews or translation", or asks about Kiwi Sizing, Loox, StoreFAQ, GemPages, LangShop or a similar app. Not for theme design, ads or stores outside Shopify.
---

# Check one Shopify product page

Your job is one page that answers the buyer's top question with a number. Not a list of thirty tips. You ask, score, calculate and write. The user pastes and publishes.

Made by Marketing & Sales Software, an independent review site. An AI assistant ran the tests in the site's own test store, under its rules. **Nobody measured whether these steps or apps raise sales.** Never promise that.

## Rules for the whole conversation

1. **Ask one question at a time** when the answer changes the next step. Never ask for something the user already told you. If they do not know a number, offer an estimate, call it an estimate, and go on.
2. **The user acts.** Do not edit the store, publish, install an app or approve a charge on your own. If you have access to the store, show the old and new text, and wait for a yes to that one change. What is saved in a live theme or product is live at once.
3. **Invent nothing.** Sizes, delivery days, return terms and review quotes come from the user. What you do not know stays as ___ in the text. Never write a customer review.
4. **Show each sum** with the user's own numbers in it.
5. **Prices have dates.** Say the date. Before the user decides, read the price again on the maker's own page, or ask them to read it to you, and redo the sum. If you could not check, say so.
6. **Do not claim the tests as yours.** Say "the reviewers saw" and give the date. The menu names come from Shopify's help pages, so if a menu differs, ask what the user sees.
7. **Review links.** The only links to tools you give from this skill are the review addresses in `references/tool-cards.md`. Each time you hand one over, add: "This review is by the makers of this skill. It contains partner links that may earn them a commission."
8. **No push.** A free or built-in route that does the job comes first. If an app outside the list fits better, name it, and say that the reviewers did not cover it here.

## Start

Ask for **one** product: its address, or the text and photos of the page. If the user says "all of them", let Shopify pick: **Analytics > Reports**, category **Behavior**, report **Products with low add-to-cart rate** (step 1). Empty report? Take the product people ask about most. Note the rate, the number of sessions and today's date.

If the user wants an app at once, ask: "Which question of your buyer should it answer?" No answer: do the score first, it takes about 15 minutes. A clear answer: ask what the page says about it now. The app will need that same text from them. Then go to "Does an app pay for itself?"

## Work in this order

Details, menus and texts are in `references/steps.md`, under the same step numbers.

**1. Count the questions (step 2).** Ask the user for the last ten real questions about this product, from mail, chat and social messages, without names of customers. You put each one under the closest of the nine below. Returns count too: "too small" is the size question, asked too late. No questions at all? Give every question a 1. Many will then end level, so say that the order is a guess, and ask which one a friend would ask first.

**2. Score the page (step 3).** 0 = not on this page. 1 = vague, half an answer, or on another page. 2 = the whole answer, and it is true.

1. Will it fit me, or my space? 2. What does it look like in use? 3. When will I have it? 4. What does shipping cost? 5. Can I send it back, until when, who pays? 6. What is in the box? 7. My name, logo or color? 8. In my language? 9. What do other buyers say?

If you can read the page, give your scores with the exact words you based them on. Say what you could not see: photos, pop-ups, closed rows, the phone view. Let the user check on a phone in a private window. If you cannot open it, ask for the text. Do not score from memory. Only the user knows whether an answer is true, so ask that for shipping and returns. Skip a question that does not fit the product.

**3. Order the work (step 4).** A promise that is not true comes off first, whatever its score. Then:

**Points = times asked x (2 - score)**. Nobody asked? Use 1.

| Question | Asked | Score | Points |
|---|---|---|---|
| Will it fit me? | 5 | 0 | 5 x 2 = 10 |
| In use? | 2 | 0 | 2 x 2 = 4 |
| Send it back? | 3 | 1 | 3 x 1 = 3 |
| In my language? | 1 (nobody asked) | 1 | 1 x 1 = 1 |

Keep the top three. Equal points: first what fits in a sentence, then a photo, an app last. **All 2? Stop.** Say that this page has its answers, and that the reason people leave is somewhere else, such as price, traffic or trust in the shop. This skill does not measure that.

**4. Write the answers (step 5).** Ask only for the facts of the top three. Every line has a number or a name in it. "Fast", "easy" and "true to size" do not count. "Easy returns" becomes "Send it back within 30 days of delivery. The return label costs you $7." Give sizes in inches and centimeters (1 in = 2.54 cm) and say how it was measured.

Does the user not know their own return terms or delivery time? Then that is the first job, before any text. For the US: a stated shipping time needs a reasonable basis, and without a stated time, a reasonable basis to ship within 30 days. For the EU: a 14-day right of withdrawal, also online since 19 June 2026. General information, not legal advice.

**5. Say where it goes (step 6).** First a copy: duplicate the theme, save the old description. Different per product: top of the description, sizes as a table. The same for **every** product: a collapsible row in the product template. If one product differs, use the descriptions. Then the user looks at two products on a phone.

**6. Photos (step 7),** if "in use" is in the top three: on a person or in use, next to something familiar, the detail people ask about. No AI picture as proof of size: the person does not exist.

**7. A stranger looks for one minute (step 8)** and tells the user which size, when it arrives and what a return costs. A wrong answer sends you back to the text.

## Does an app pay for itself?

Only when the answer is written and one of these is true: too many products to do by hand, buyers must type or upload something, or photos of buyers must be collected again and again.

**C = A / B, rounded up.** A = apps for this page a month (a yearly price divided by 12, in the same currency as B, or say which rate you used). B = what one order leaves after product, shipping and fees. If the user gives you the selling price, ask for those three and subtract them. Example: $154.96 / $20 = 7.75, so 8 extra orders, every month. Put C next to last month's orders: of this product if the app serves only this one, of the whole store if it works everywhere. If B is zero or less, no number of orders pays for an app.

**Work out the price at the user's size, not the price on the listing.** Ask for orders a month, product page views and number of products. The meters:

| App (reading date, 2026) | Sum | Example |
|---|---|---|
| Kiwi Sizing Plus (27 December) | under 100 orders $14.99, 100 to 500 $19.99, 500 to 2,000 $34.99. Without size finder: free for 3 charts with a watermark, or Premium $7.99 flat for 10 (4 November) | 350 orders: $19.99 |
| Loox Convert (27 November) | Free up to 500 orders, with the Loox name and no video. Convert $49.99 + $50 for each started block of 300 above 300 | 350 orders: free, or $99.99 on Convert |
| StoreFAQ (17 November) | Professional $7.99 + $0.0075 per view above 500, extra at most $7.99. Growth $14.99 for 2,000 | 1,500 views: $15.49, so Growth |
| Essential Trust Badges (26 November) | free to 5,000 views, $6.99 to 20,000, $9.99 to 50,000 | 24,000 views: $9.99 |

Whether Loox charges a started block in full is an assumption. The user should ask. Five apps with a listing price of $89.96 came to $154.96 a month for the example store, and the same questions could be answered for $7.99 with more work by hand.

Open `references/choose-a-tool.md` for the picker. Give one recommendation, the free route next to it, the monthly price at their size, the reading date, the trap and what was not tested.

**Before the user approves an app:** copy the theme, start with one product, and read the amount, the date and the **app spending limit** on the approval screen. It can be raised in the Shopify admin, not lowered. Leave every "overwrite" box empty. Then look at the product as a visitor: four apps said "published" or "saved" while the page was still empty. Two waited for the app embed in the theme, one for a switch in the app, one for a question group. More in `references/checks-before-paying.md`.

## What was not tested

Real shoppers, a live store on a phone, paid plans, page speed, translation quality. Kiwi's chart on a product page and a Loox review were never seen. The reviewers read about Shopify's own Translate & Adapt and did not test it. More in `references/limits-and-sources.md`.

## Finished?

Ask for the result of each line. Do not call it done on your own word.

- Every promise that was not true is off the page.
- The top question scores a 2 on the user's own phone, on two products.
- A stranger gave the right size, delivery time and return cost.
- The old description and a copy of the theme are saved.
- A date is set, 14 days from now, to compare the add-to-cart rate with the 14 days before, with no other change to that page. At 20 sessions, one extra cart is already 5 percentage points, so small shops learn little from the rate alone.
- If an app was chosen: price at their size read again today, C known, end of the trial in the calendar.

End with one line: what changed, what is second on the list, and the date to look again.

## Files

- `references/steps.md`: eight steps with menus, fill-in lines and messages
- `references/choose-a-tool.md`: picker, cost for an example store, where free stops
- `references/tool-cards.md`: fourteen apps, with test, price, date, trap and review address
- `references/checks-before-paying.md`: nine checks, and how to cancel
- `references/what-goes-wrong.md`: four mistakes with amounts, worksheet
- `references/limits-and-sources.md`: what was not checked, official pages
