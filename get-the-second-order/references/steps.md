# The steps, with menus and texts

Background for the assistant, from the free handbook by Marketing & Sales Software, 28 December 2026. "We" and "our" mean the reviewers, not you. "You" means the user. Prices were true on the date next to them. Read them again on the maker's own page before the user decides. Use what you need and do not paste the whole file.

"Step" numbers are in steps.md, "check" numbers in checks-before-paying.md, prices and dates per tool in tool-cards.md, and the worksheet in what-goes-wrong.md.

## Do this first: eight steps without buying anything

The menus and rules come from Shopify's help pages, read on 28 December 2026. We have not run these steps in a store with real customers, and the times are our estimates.

### Step 1: Count who came back (3 minutes)

A segment is a list of customers who match a rule.

1. In Shopify, go to **Customers > Segments** and click **Create segment**.
2. Click in the query editor. It shows a few fixed lines. Put rule 1 after the word WHERE and click **Run**.
3. Write down the number of customers above the editor.
4. Replace rule 1 with rule 2, run it again and write that number down too. You do not have to save anything.

Rule 1, everyone whose first order was at least 90 days ago:

```text
number_of_orders >= 1 AND first_order_date <= -90d
```

Rule 2, those among them who ordered again:

```text
number_of_orders >= 2 AND first_order_date <= -90d
```

**You should see** two numbers. Divide the second by the first. With 400 and 72, your repeat rate is 18%.

**Why 90 days?** Someone who bought last week has not had time to return. If your product lasts longer, change -90d to -180d in every rule. Use the same number of days each time you measure.

**You sell very different things?** Measure one group. Give those products a tag, such as coffee, and add this to both rules. It selects people who bought coffee. Their second order can be something else.

```text
AND products_purchased MATCHES (tag = 'coffee')
```

**Do not use the card on your dashboard.** Shopify's "Returning customer rate" divides returning customers by everyone who ordered in that period. With 50 old and 100 new customers it says 33%. With 200 new ones it drops to 20%. The same 50 people came back.

### Step 2: Find the month in which they return (3 minutes)

1. Go to **Analytics > Reports**. Click the **Category** filter and choose **Customers**.
2. Open **Customer cohort analysis**. A cohort is a group of people who placed their first order in the same month.
3. In the settings panel, open **Metric** and choose customer retention rate.

**You should see** a colored grid. Each row is one month of new buyers. The columns count the months after that, and each cell shows which share of the group ordered again in that month. Month 0 is the month of the first order: it counts people who ordered twice in it.

Read a few rows, and only the months that are over. The column with the highest percentages is your **come-back month**. No clear peak? Leave it blank. If everything is close to zero, almost nobody returns without help.

### Step 3: Answer three questions and stop at the first yes (4 minutes)

**1. Does the first order go wrong?** Go back to **Reports** and choose the category **Orders**. "Orders and reversals by product" shows which share of each product was returned, refunded or canceled. "Shipping and delivery performance" shows how long delivery takes.

Is your best seller returned more often than your other products? Does delivery take longer than you promise? Take **route 1, a repair**, before you ask anyone for another order.

**2. Is it silent after the first order?** Go to **Apps > Messaging > Automations**. Does nothing go out after a purchase, there or in another email app? Take **route 2, a message**.

**3. Is your repeat rate below line F of the worksheet?** Then people hear from you and still stay away. Ask them why with step 5, then take **route 3, a reason**.

**Three times no?** Your second orders pay for your ads. You need no new app.

**One exception.** Some products are bought once in ten years, and no app will change that. Sell something that goes with the first one, or spend less on the first order.

### Step 4: Read 20 orders that stayed alone (30 minutes)

Open **One-time customers** in the same list of reports. It shows everyone with exactly one order. Pick 20 people who ordered three to six months ago. Open each order, search your inbox for the customer's name and tick what you find.

```text
Order number: ____
[ ] Arrived late
[ ] Damaged, wrong or incomplete
[ ] Returned or refunded
[ ] The customer had to ask us something
[ ] Bought with a discount
[ ] Bought as a gift
[ ] Nothing special
```

Count each order once. Do 5 or more of the 20 have a problem from the first four lines? Then start with route 1, whatever step 3 said. The limit of 5 is our own rule of thumb.

### Step 5: Ask them one question (15 minutes)

Send this from your own mailbox to the people from step 4 who agreed to marketing email. The report shows what they chose. Solve open complaints first. Leave out any offer, or the answers will be about the offer.

```text
Subject: One question about your order

Hi [first name],

You bought [product] from us in [month] and have not ordered since. I would like to know why.

Was it the product, the delivery or the price? Or do you still have enough?

One line is plenty. I read every answer myself.

[Your name], [store]
```

Does someone answer that it ran out? Then ask: "Would you like a reminder, an automatic delivery, or neither?" The answers tell you whether to look at reminders or at subscriptions.

Rules for email differ per country. If you are not sure, ask a lawyer.

### Step 6: Let Shopify send one email at the right moment (15 minutes)

Shopify has its own email tool, Shopify Messaging. From the Basic plan up, 10,000 emails a month are free, then $1 per 1,000. For full use Shopify asks you to install Flow too, its own app for automatic steps. Do you already use another email app? Set it up there.

1. On a computer, go to **Apps > Messaging > Automations** and click **Create automation**.
2. Choose **Upsell customers after their first purchase**.
3. Click **Edit email** and paste the text below. Fill in the brackets yourself, because every new buyer gets the same text.
4. Click **Send test**. Open the link and send a reply, to check that both work.
5. Click **Turn on** and choose **Save without turning on**.
6. Click the automation, then **Edit workflow**. Find the wait step, set the number of days and click **Apply changes**. Then turn the automation on.

```text
Subject: Almost out of [coffee]?

Hi,

About [three] weeks ago you placed your first order with us. If it was [coffee] and you use it every day, you may be close to the end.

Order this week, so the next one can arrive before it runs out: [link]

Was something wrong with your order? Reply to this email and we will look at it.

[Your name], [store]
```

**Which day?** Does your product run out? Take the number of days it lasts and subtract 7. Something that lasts 30 days gets its email on day 23 after the order.

Does it not run out? Multiply your come-back month by 30 and subtract 15. Month 2 gives day 45. For Month 0, or without a clear peak, start with day 14. Then change the text and show what goes with the first purchase. These are our own rules of thumb.

**You should see** the test in your own inbox and the automation switched on in the list.

**It has two limits.** The email only goes to subscribers, and it starts with your next new buyer.

**For the buyers you already have,** run rule 3 and save the segment as "One-time buyers". Click **Use segment > Email segment** and send one email without a discount. Write down the date. Their product ran out long ago, so start with "It has been a while since your first order".

Rule 3, one order, at least 90 days ago, subscribed to your email:

```text
number_of_orders = 1 AND first_order_date <= -90d AND email_subscription_status = 'SUBSCRIBED'
```

Rule 1 minus rule 2 counts one-time buyers within your filters. Does rule 3 give far fewer people? Then most are not subscribed. Under **Settings > Checkout > Marketing opt-in**, check that **Email** is ticked.

### Step 7: Do the sum, then give a reason to those who did not answer (15 minutes)

Wait 30 days after the email to your existing buyers. Whoever ordered in that time drops out of the segment. But new people come in, who never got that email. So change -90d in the segment to **-120d** (or -180d to -210d). This keeps the first-order cutoff fixed. Check against the original recipients too. Someone may have subscribed since then.

A code also goes to people who would have ordered anyway. So first continue the worksheet. We assume that everyone who orders uses the code.

| Line | Example | You |
|---|---|---|
| I. Second orders you expect without a code | 25 | |
| J. You keep without a code: I times C | $500.00 | |
| K. You keep per order with a 15% discount: C minus 15% of A | $12.50 | |
| L. Orders you need with the code: J divided by K, rounded up | 40 | |
| M. The same if you also buy a $49.99 app: J plus 49.99, divided by K, rounded up | 44 | |

**What it means:** the code must bring in 15 orders on top of the 25, or you earn less than without it. With 35 orders it looks like a success, but you keep $437.50 instead of $500.00. Do you not expect to reach line L? Then send another reminder without a code. Include the app cost in line M if you buy one.

If the sum works:

1. Open the segment "One-time buyers". Click **Use segment > Apply discount** and choose **Amount off order**.
2. Click **Generate random code** and fill in the discount from your sum.
3. Under **Eligibility**, check that **Customer segments** is selected, with your segment.
4. Under **Maximum discount uses**, tick **Limit to one per customer**.
5. Click **Set end date**, choose a date and save.
6. Send the code with **Use segment > Email segment**.

Shopify checks the email address or phone number at checkout. Check that only buyers in the chosen segment qualify.

**For people with a bad first order,** do not wait 30 days. You can give store credit: open the customer, find **Store credit**, click **Edit**, fill in the amount and tick **Notify customer**. They must sign in or use Shop Pay to spend it, and it does not work with the old "legacy" customer accounts.

### Step 8: Look again 90 days after your first email (10 minutes)

Run rules 1 and 2 again, with the same number of days. Then open the cohort report. Compare Month 1 and Month 2 of the buyers from after your first email with those of earlier buyers. Use only months that are over for both.

Did the percentages go up? Keep the email. It is a sign and no proof, because your ads and the season change too. Did nothing move? Go back to step 3 and take the next route.

## Checklist

**My numbers**

- [ ] Rule 1: ____ Rule 2: ____ Repeat rate, rule 2 divided by rule 1: ____ %
- [ ] Measured on ____ with ____ days in the rules
- [ ] My come-back month: ____
- [ ] The repeat rate I need, line F of the worksheet: ____ %

**My route: stop at the first yes**

- [ ] The first order goes wrong: a repair
- [ ] It is silent after the first order: a message
- [ ] Both are fine, the rate is too low: a reason

**This week**

- [ ] Read 20 orders that stayed alone. Problems: ____ of 20. With 5 or more, start with a repair
- [ ] Make it right for people with a bad first order, for example with store credit
- [ ] Ask the subscribers among them one question, without an offer
- [ ] Switch on one email, on day ____ after the order
- [ ] Send one email without a discount to my one-time buyers, on ____

**After 30 days**

- [ ] Change -90d to -120d (or -180d to -210d). Check original recipients and current permission
- [ ] Orders I expect without a code: ____ Orders I need with it, line L: ____
- [ ] Only if I can reach line L (M with a new app): a code, one per customer, with an end date

**Before I pay for an app**

- [ ] I tried what Shopify already has
- [ ] I saw the app work in my store, on my phone
- [ ] No other app does the same job
- [ ] I wrote down the price, the last trial day and the spending limit
- [ ] Support answered my four questions
- [ ] I opened an export of my data

**After 90 days**

- [ ] Rules 1 and 2 again, with the same number of days: ____ %
- [ ] Month 1 and Month 2 in the cohort report, only months that are over: up or not?
- [ ] Nothing moved: I take the next route
