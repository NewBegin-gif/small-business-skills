# The steps, with menus and texts

Background for the assistant, from the free handbook by Marketing & Sales Software, 28 December 2026. "We" and "our" mean the reviewers, not you. "You" means the user. Prices were true on the date next to them. Read them again on the maker's own page before the user decides. Use what you need and do not paste the whole file.

"Step" numbers are in steps.md, "check" numbers in checks-before-paying.md, prices and dates per tool in tool-cards.md, and the worksheet in what-goes-wrong.md.

Eight steps, about 75 minutes (our estimate). They cost nothing. The menu names come from Shopify's help pages, which we read on 28 December 2026.

### Step 1: let Shopify pick the product (5 minutes)

Go to **Analytics > Reports**. Click the **Category** filter and choose **Behavior**. Open the report **Products with low add-to-cart rate**.

You should see products with 20 or more sessions. A session is one visit. The add-to-cart rate is the share of those visits in which the product went into the cart. The lowest rate is on top.

Choose one product from the top of the list that you want to sell. Write down the rate, the number of sessions and today's date.

**Is the report empty?** Choose a longer period. The data starts on 21 September 2026. Still empty? Take the product that people ask you about most.

Then open **Searches with no results** or **Top online store searches with no results**. Your store showed nothing for these words. Write down the ones that belong to your product.

### Step 2: collect the real questions (10 minutes)

Search your inbox, chat and social messages for the product name. Copy the last ten questions word for word. Count each one under the closest question in step 3. You end with something like: size 5, returns 3, in use 2.

Then look at your returns. "Too small" on a return is the size question, asked too late.

### Step 3: be the visitor (10 minutes)

Open the product on your phone in a private browser window. Use the real page, not the preview in your admin. Give each question 20 seconds, then write down a score. Skip a question that does not fit your product.

```text
PRODUCT PAGE CHECK
0 = not on this page
1 = vague, half an answer, or on another page
2 = the whole answer, and it is true

1. Will it fit me, or fit in my space? Asked ___ Score ___
2. What does it look like on a person, or in use? Asked ___ Score ___
3. When will I have it? Asked ___ Score ___
4. What does shipping cost? Asked ___ Score ___
5. Can I send it back, until when, and who pays? Asked ___ Score ___
6. What exactly is in the box? Asked ___ Score ___
7. Can I get it with my name, logo or color? Asked ___ Score ___
8. Can I read it in my language? Asked ___ Score ___
9. What do other buyers say? Asked ___ Score ___
```

"Asked" is the count from step 2. If nobody asked, write 1: a visitor can leave without asking.

**An example of scoring.** A test product, a snowboard, with a badge app that puts three badges under the buttons.

Our scores for the part of the page around the photo and the buttons:

- **Size: 0.** There are five colors and no length.
- **In use: 0.** The photo shows the board, with nothing to compare it to.
- **Shipping cost: 1.** "Free Shipping" does not say to which country.
- **Sending it back: 1.** "Return with Ease" has no number of days and no price.

Three badges, and not one 2.

### Step 4: turn the scores into a short list (5 minutes)

A promise that is not true goes first, whatever its score. After that, a question that many people ask and your page does not answer goes to the top.

```text
Points = times asked x (2 - score)

In a spreadsheet: question in A, times asked in B, score in C.
In D2, and copy it down:
=B2*(2-C2)
Sort the whole table by column D, highest first.
```

An example with made-up counts:

| Question | Asked | Score | Points |
|---|---|---|---|
| Will it fit me? | 5 | 0 | 10 |
| What does it look like in use? | 2 | 0 | 4 |
| Can I send it back? | 3 | 1 | 3 |
| Can I read it in my language? | 1 (nobody asked) | 1 | 1 |

This page gets a size table first. Keep the top three. With equal points, take what you can answer in a sentence first. A photo comes next, an app last. Leave colors and buttons alone until your top three score a 2. Is everything a 2 already? Stop here. This page has its answers.

### Step 5: write answers with a number in them (15 minutes)

The texts in the first column were in our test store. We wrote the first one ourselves. The answers in the last column are examples.

| Our test store said | The visitor still asks | Write this instead |
|---|---|---|
| "Yes, we ship to most countries. Shipping costs show at checkout." | To mine? For how much? | "We ship to the US and Canada. US: $8, 3 to 5 business days after we ship." |
| "Easy Returns. Return with Ease." | How many days? Who pays? | "Send it back within 30 days of delivery. The return label costs you $7." |
| "Free Shipping. No Extra Costs." | From what amount? | "Free shipping in the US from $70." |
| A size chart with 69 for size M, and no unit | Inches or centimeters? | "Size M is 27 in (69 cm) long, measured flat." |

Now fill in your own:

```text
FIT, clothes: Size ___ is ___ in (___ cm) long and ___ in (___ cm) wide, measured flat. The person in photo 2 is ___ ft ___ in (___ cm) tall and wears size ___.
FIT, other things: It is ___ in (___ cm) wide, ___ in (___ cm) deep and ___ in (___ cm) high. It weighs ___ lb (___ kg).
DELIVERY: We ship within ___ business days. After that it takes ___ to ___ business days to [country]. Shipping costs $___ and is free from $___.
RETURNS: Send it back within ___ days of delivery. The return label costs you $___.
IN THE BOX: ___
NAME OR LOGO: We can add your ___. It costs $___ and adds ___ days.
```

Every line needs a number or a name. "Fast," "easy" and "true to size" do not count. Delete a line you cannot keep.

**If you sell in the US:** the Federal Trade Commission (FTC) says you need a reasonable basis for a shipping time you state. If you state none, you need a reasonable basis to believe that you can ship within 30 days.

**If you sell to the EU:** Shopify's help page names a 14-day right of withdrawal, the right to send an online order back. Since 19 June 2026, customers must be able to use it online. Shopify's page on [return rules](https://help.shopify.com/en/manual/fulfillment/managing-orders/returns/return-rules) shows where to set that up.

This is not legal advice. Ask a lawyer what applies to your store.

### Step 6: put the answers on the page (10 minutes)

First copy your theme. Go to **Online Store**, click the **...** button of your theme and choose **Duplicate**. That is your way back. Your product description is not in it, so paste the old text into a document.

What you save from here on is live at once.

**What differs per product** (fit, in the box) goes at the top of the product description. Open your product under **Products**. For sizes, click **Insert table** in the description. You start with one row and one column. Click the button again to add rows and columns.

**What is the same for every product** (delivery, returns) goes in the product template. That is the layout your products share. Is the answer different for even one of them, such as a large item? Then put it in the descriptions instead.

1. Go to **Online Store** and click **Edit theme**.
2. In the menu at the top, choose **Products > Default product**.
3. In the **Product information** section, click **Add block > Collapsible row**. That is a line that opens when you tap it.
4. Type the visitor's question as the heading. Put your answer in the row content.
5. Click **Save**.

You should now see your answers on every product that uses this template. Check two products on your phone.

Shopify can link to your shipping policy on the product page, but a link is only a 1. Your return policy and delivery dates come at the checkout. That is late for a visitor with a question.

| If you see | Likely reason | Do this |
|---|---|---|
| No **Collapsible row** | Blocks depend on your theme | Put all your answers in the description |
| The text in the editor, but not on your phone | You did not save, or the product has another template | Open the product and look at **Theme template** |

**Many products with different sizes?** Shopify explains how to make a [pop-up size chart](https://help.shopify.com/en/manual/custom-data/metafields/pop-up-tutorial) without an app. You write each chart as a page and link it to its products. Forget a product, and its pop-up opens blank.

**Is language in your top three?** Go to **Settings > Languages > Add language**. Shopify then installs its own free app, Translate & Adapt. Open it under **Apps**, choose the language and click **Translate now**. Let someone who speaks the language read your page before you publish it.

### Step 7: take three photos (15 minutes)

1. The product on a person, or in use. A friend will do. For clothes, their height and size go in your FIT line.
2. The product next to something everybody knows, such as a hand or a door.
3. The detail that people ask about most.

Put the first one right after your main photo.

Do not use an AI picture for this. The person in it does not exist, so it proves nothing about size.

No photos from customers? Ask ten recent buyers, one by one:

```text
Hi [name], you bought [product] from us in [month]. Could you send us a photo of it in use, and one sentence about the size? Good or bad, both help the next buyer. May we show your photo and your sentence on the product page?
```

### Step 8: ask someone who has never seen it (5 minutes)

```text
Look at this page on your phone for one minute. Then put it away and tell me:
1. Which size would you order, and why?
2. When would you have it?
3. What does it cost to send it back?
```

Is your top question another one? Swap it in. Check what you hear against the facts. If a number is wrong, ask where they read it and rewrite that line. If you hear "it was in there somewhere," go back to step 5.

After 14 days, open the report from step 1 again and compare the rate with the 14 days before. Change nothing else on that page in the meantime. At 20 sessions, one extra cart is already 5 percentage points. And a higher rate does not tell you why it went up.
