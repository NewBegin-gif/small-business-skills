# The steps, with menus and texts

Background for the assistant, from the free handbook by ZeroTouch Support, 28 December 2026. "We" and "our" mean the reviewers, not you. "You" means the user. Prices were true on the date next to them. Read them again on the maker's own page before the user decides. Use what you need and do not paste the whole file.

"Step" numbers are in steps.md, "check" numbers in checks-before-paying.md, prices and dates per tool in tool-cards.md, and the worksheet in what-goes-wrong.md.

## Do this first: seven steps, nothing to buy

About three hours now and half an hour in two weeks, with the mail program you have.

We read the menus on the makers' help pages on 28 December 2026 and did not click through them. The times are estimates.

### Step 1: sort a hundred questions (40 minutes)

Take the last hundred questions from your inbox. A customer who writes three times about one thing is one question. In Gmail, type this in the search bar, with your own address:

```text
to:help@example.com newer_than:60d
```

Fewer than a hundred? Change 60 to 120. In other mail programs, sort by date and count back. Do customers call as well? Note those questions for a week and count them apart.

Make a sheet with the headings in row 1 and one question per line below:

| A: Question | B: Topic | C: Channel | D: Moment |
|---|---|---|---|
| "When will my order leave?" | Sending | Email | Waiting |
| "Do you have helmets?" | Range | Chat | Before buying |

In D, write where the customer was: before buying, waiting for the order or after delivery. Use the same word for the same topic every time. List each topic once in column F, from F2 down. In Google Sheets, put this in G2 and copy it down:

```text
=COUNTIF(B$2:B$101,F2)
```

**You should see** how often each topic comes back. Sort F and G by that number and draw a line under the tenth topic. Add up the numbers above it: that is B in your worksheet.

Did you sort fewer than a hundred? Divide by the number you sorted and multiply by 100.

Look at column C as well. Did ninety of the hundred come by email? Then a chat window on your site answers none of those ninety.

### Step 2: write the ten answers (60 minutes)

Every tool needs these texts too. Write out the three kinds that went wrong in our tests:

| The text says | The customer asks | So add |
|---|---|---|
| Orders before 3 pm leave the same day | "I ordered on Tuesday at 4 pm" | "Then it leaves on Wednesday" |
| 37-day warranty | "It broke after a month" | "One month is covered" |
| Nothing | "Do you sell helmets?" | "No, we do not", if that is so |

Here are ten to start with, written for a shop. Swap every topic that is not in your own top ten. Fill in the brackets, also in the examples, because a wrong example is a promise.

The law can give your customer more rights than your rules do. Have a lawyer check answers 4 to 7 first.

```text
**1. Where is my order?**
Your order [number] left us on [Tuesday, March 2]. Follow it here: [link]. Not there by [Friday, March 5]? Reply to this email and we will trace it [the same day].

**2. When will it leave?**
Order before [3 pm] on a working day and it leaves that day. Later orders leave on the next working day. Example: ordered on [Tuesday at 4 pm], it leaves on [Wednesday]. Ordered on [Friday at 4 pm], it leaves on [Monday].

**3. Do you ship to me, and what does it cost?**
We ship to [countries]. It costs [amount], and nothing for orders above [amount]. [We do not ship to other countries.]

**4. Can I return it?**
Yes, within [30] days after delivery, if it is [unused]. Example: delivered on [March 1], send it back by [March 31]. Start here: [link]. The return costs you [amount]. We cannot take back [items].

**5. When do I get my money back?**
Within [5] working days after your parcel reaches us, in the way you paid. Is it later than that? Reply with your order number and we will check it [today].

**6. It broke. Am I covered?**
Yes, for [24] months from delivery. Example: delivered in [March 2027], covered until [March 2029]. Send us a photo and your order number. You hear within [1] working day what we will do.

**7. Can I change or cancel my order?**
Yes, until it leaves us. Reply with your order number and the change. Has it left already? Then our return rules apply: [link].

**8. Can I have an invoice?**
Yes, download it here: [link]. You need your order number and the email address you ordered with.

**9. Do you sell [product]?**
No, we do not sell [product]. The closest thing we have is [product and link].

**10. Can I talk to a person?**
Yes. Our team answers from Monday to Friday between [9 am and 5 pm], within [4] working hours, at [address]. [We do not have a phone line.]
```

**Check:** give a colleague answer 2 and ask when an order from Friday at 4 pm leaves. And if Monday is a holiday? Nobody should have to calculate or guess.

### Step 3: save them where you type (15 minutes)

**Gmail, on a computer.** Go to **Settings > See all settings > Advanced**. Next to **Templates**, click **Enable**, then **Save Changes**. Click **Compose**, paste your first answer and choose **More options > Templates > Save draft as template > Save as new template**.

**You should see** it under **Insert template** the next time you open that menu.

**The new Outlook for Windows.** Start a new email. On the **Message** tab, open **My Templates** and choose **+Template**. Give it a title, paste the text and save. Is the menu missing? Your subscription must include it, and your organization must allow add-ins.

Number the names, such as "02 When will it leave". Keep the master copy in one shared document. Change that one first, and then every copy.

### Step 4: put the answer where the question arises (30 minutes)

Column D tells you where the customer was. Put one or two lines there.

| Question | The customer is looking at | Put the answer |
|---|---|---|
| Shipping cost, countries | The product page | Next to the price |
| When will it leave? | The order confirmation | In the first line |
| Where is my order? | The shipping email | Tracking link in the first line |
| Can I return it? | Product page, delivery email | The number of days, with a link |
| Do you sell helmets? | The category page | "We do not sell helmets", in one line |
| Can I talk to a person? | The contact page | Hours and reply time, above the form |

On Shopify, Shopify Inbox shows ready-made answers in a chat window. We read the menus and did not try them. Go to **Sales channels > Inbox > Chat settings** and click **Create instant answer**. Leave its AI agent off, so that the customer gets exactly your text.

### Step 5: one question, one name (15 minutes)

An answer goes out twice when you cannot see that a colleague has started.

| Your mail | How to put a name on a question |
|---|---|
| Google, for work | Make your support address a Google Group. Is it a normal mailbox now? Then your administrator has to free the address first. Under **Group settings**, select **Collaborative Inbox** and turn on conversation history. Then click **Take**, or **Assign** to a colleague |
| Microsoft 365 | Let an administrator make a shared mailbox under **Teams & Groups > Shared mailboxes**. It needs no license up to 50 GB. Make one folder per person and move the question there before you type |
| One Gmail account that you share | Stop sharing the password. Go to **Settings > See all settings > Accounts and Import** and grant your colleague access. Make one label per person |

No **Take** button? Your administrator has to turn on Groups for Business. Until then, use a shared list: question, name, next step, time.

**You should see** at a glance what nobody has picked up. In a Collaborative Inbox, search with **Assigned to > Not assigned**. Then agree on this:

```text
**How we answer**

1. Put your name on a question before you type.
2. No name? It belongs to the person on duty: [A] on Monday, Wednesday and Friday, [B] on Tuesday and Thursday. If one is away, the other takes over.
3. Every customer gets an answer within [4] working hours, or a date for the answer.
4. Waiting for a supplier or a colleague? Your name stays on it, with a date.
5. A note to a colleague is not an answer to the customer.
6. At [11 am] and [4 pm] the person on duty checks what has no name, and what is due before the next check.
7. Typed the same answer three times? Make it a ready-made text.
```

### Step 6: say when you will answer (10 minutes)

In Gmail, go to **Settings > See all settings > General** and select **Vacation responder on**. Each person gets it once, and again if they write after four days. Test it from another address.

```text
**Subject: We have your message**
Thank you, your message has arrived. A person reads it on working days between [9 am and 5 pm]. Within [4] working hours you have an answer, or you know when it comes.
Maybe you do not have to wait:
Where is my order? [link]
When will it leave? [link]
How do I return something? [link]
Do you want to add something? Reply to this email, so that everything stays together.
```

### Step 7: count again after two weeks (30 minutes)

Sort the next hundred questions on a new tab, with the same topics.

| You see | Do this |
|---|---|
| A topic has shrunk | Leave it |
| A topic is as big as before | The answer is unclear or in the wrong place. Go back to steps 2 and 4 |
| Few repeats, but you are still behind | You need a better inbox, not a bot |
| Many repeats, and they are simple | Now a bot can help. Your ten texts are ready |

### Before you buy a bot: how much checking can you afford?

The maker bills what it calls closed. You gain only what nobody had to finish. Use the numbers of your trial, for one month. No trial yet? Guess low.

| Line | Fill in | Made-up example | You |
|---|---|---|---|
| F | Questions that nobody had to finish | 75 | |
| G | Questions that the maker bills | 75 | |
| H | Extra cost: new seats, plus G × price | $60 + 75 × $0.75 = $116.25 | |
| I | Minutes you gain: F × C | 300 | |
| J | Minutes that pay the bill: H ÷ D × 60 | 279 | |
| **K** | **Minutes left for checking: I minus J** | **21** | |

The example is Help Scout from month 4, with two new seats. Leave out seats that you already pay for.

So 21 minutes a month are left to read what the bot wrote. If the maker bills 90 questions instead of 75, you pay $127.50. Then you are 6 minutes short before you have read one answer.

## One page to print

Tick what is done.

**Without a tool**

- [ ] A hundred questions sorted. In the top ten: ________
- [ ] Ten answers written, with an example for each date and time
- [ ] What we do not sell or offer is written down too
- [ ] The answers are in our mailbox and where the question arises
- [ ] Every question gets a name before someone types
- [ ] On duty: ________ When away: ________
- [ ] Customers know when we answer
- [ ] Counted again on ________ In the top ten: ________

**Before the trial**

- [ ] The eight questions answered in writing
- [ ] We know how to cancel. The trial ends on ________

**During the trial**

- [ ] Twelve questions asked. Made-up answers: ________
- [ ] One answer changed, and the bot followed
- [ ] A person reached by day in ________ seconds, and tried at night
- [ ] The bot says that it is a bot
- [ ] Limit set at $ ________ and automatic upgrades checked
- [ ] Data exported. The conversations are in it: yes / no

**Decision**

- [ ] Minutes left for checking (line K): ________
- [ ] Keep, test again or cancel. Decided by ________ on ________
