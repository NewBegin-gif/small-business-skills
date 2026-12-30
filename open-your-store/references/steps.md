# Start here and check the cart

Background for the assistant, from the free handbook by Marketing & Sales Software, 28 December 2026. "We" and "our" mean the reviewers, not you. "You" means the user. Prices were true on the date next to them. Read them again on the maker's own page before the user decides. Use what you need and do not paste the whole file.

Read the safe setup in steps.md first. Checks 1 to 8 and 11 are there. Checks 9 and 10 are in checks-before-paying.md. Use what-goes-wrong.md to record results. App prices are not given.

## Before you start

This book is for people who run a Shopify store and make their own offers, such as discounts, bundles, free shipping or gifts. You do not need to know code.

## Start here: five minutes, no setup

Go shopping in your own store, in a private browser window, so that you are not logged in. Not open yet? Use **Online Store > Preview store**. Choose a product you want to sell this week. Write down the price you expect in the cart before entering a code, then the checkout total you expect with your offer, code, shipping and tax.

| Do this | You should see | If not |
|---|---|---|
| Open the product page | The price, your offer and a buy button | No price or no button: check 11. No offer: check 5 |
| Click **Add to cart** and open the cart | The same product, at the price you wrote down | Empty cart: check 11. Wrong discount: check 2, 3 or 5. Gift or paid option: check 6 or 7 |
| Go to checkout. Use a made-up name and address and `test@example.com`. Enter your code if you have one and choose a shipping method | The checkout total you wrote down and every payment method available for this order under your rules | Code: check 1. Shipping: check 4. Missing payment method or a message: check 8 |
| **Stop. Do not pay** | No order | |

Our own store failed at the first row. A guest saw no price and no buy button.

## Where to go next

This plan starts with mistakes that can cost you a whole order. The numbers are minutes. In the first 30 minutes, check up to four offers. If the 120-minute plan includes checks 8, 1 and 4 and a 25-minute main offer check, use the 15-minute version of check 1. You stop at the total every time.

| You have | Do this |
|---|---|
| **30 minutes** | The five minutes above. Check 11, steps 2 and 3 (10). Check 10, part 1 (3). Check 5, step 4, for the offers you have now (3 each) |
| **60 minutes** | Add check 8 (20) if you use a rule that blocks orders or hides a payment method. No such rule? Add check 1 (25) |
| **120 minutes** | Add check 1 if you skipped it, check 4 (25) if you promise free shipping, and the check for your main offer: 2, 3, 6 or 7 (15 to 25) |

Can you make a safe test payment? Then add check 9 (10) and part 2 of check 10 (7).

## The safe setup

**Stop at the total.** That is the rule in this book. Only check 9 and parts of checks 1, 7 and 10 go further.

**Is your store open?** Test the offers that customers can already use, and leave their settings alone. Make a new offer only for a test item. Never try out a new checkout rule in an open store.

**The test product.** Go to **Products > Add product** and fill in:

| Field | Value | Field | Value |
|---|---|---|---|
| Title | Checkout test item | Inventory tracking | Off |
| Price | 50.00 | Shipping (physical product) | On |
| Charge tax | Off | Status | **Unlisted** |

Some checks give you another name and price. An Unlisted product stays out of your collections and search, but an app can still show it. Check **Collections** after you save, because apps can add the item to theirs.

To open the item, type `/products/checkout-test-item` after your store address. The exact address is in the product, under **Search engine listing**. For a closed store or a test payment, start from **Online Store > Preview store**. Do not use the **Preview** button on the product: our checkout then said "Checkout isn't available in preview".

**The test customer.** Use the name Test Buyer, the email address `test@example.com` and a made-up address in a country you ship to. No shipping method at checkout? Then change the address first.

**The test payment.** Never use a real card. If a test order can reach an app that ships, invoices or sends email by itself, do not pay at all.

| Your store | Route | Card that works | Card that fails |
|---|---|---|---|
| Open, with Shopify Payments | Test mode for your own checkout | 4242 4242 4242 4242 | 4000 0000 0000 0002 |
| Not open yet | Shopify's test gateway | `1` | `2` |
| Open, without Shopify Payments | None. Stop at the total | | |

- **Test mode for your own checkout:** go to checkout in the preview of your store. In the bar at the bottom, click **Test mode Off**, then **Turn on**. Pay only when the bar says **Test mode On**. Shopify says that live sales continue. We have not run this route.
- **Test gateway:** never in an open store, because customers cannot pay by card while it is on. Go to **Settings > Payments** and switch off any other card provider. Search the providers for "Bogus" and activate **Test payment gateway**. Switch your own provider back on before you open. We paid this way. Ours was already on, so these steps come from Shopify's help page.

Use any future date and any three digits. Shopify says you need a paid plan for both routes. Our development store did not need one for the test gateway.

**For every check**

1. Start with an empty cart and no old codes.
2. Make a test code work only on the test item if the check allows it. A code for the whole order works for anyone who types it, even if it ends today. If that is a risk, skip that step in an open store.
3. Never ship a test order, and clean up the same evening. The leftovers in checks 10 and 11 were our own.

## Who made this book, and how

This book is published by Marketing & Sales Software, a sister site of AIBuilder Marketplace. We ran the tests between 16 November and 28 December 2026 in our own Shopify development store, a test store without real customers. An AI assistant did the clicking and helped to write this book, under our rules. It used made-up customers and no real card, and it kept dated screenshots. "We saw" means that it was on the screen in that store. If a step comes from Shopify's help pages, or if we did not test something, the text says so.

Find the app tests in tool-cards.md. All amounts are in US dollars. In another currency, write down your own prices, shipping and expected total.

Shopify pages we read on 28 December 2026: [test orders](https://help.shopify.com/en/manual/checkout-settings/test-orders), [the test gateway](https://help.shopify.com/en/manual/checkout-settings/test-orders/payments-test-mode), [processing a test order](https://help.shopify.com/en/manual/checkout-settings/test-orders/processing-test-order), [testing Shopify Payments](https://help.shopify.com/en/manual/payments/shopify-payments/testing-shopify-payments) and [product status](https://help.shopify.com/en/manual/products/product-status).

This is our own guide. Shopify did not write or check it.

## Check 1: do your bundle, code and free shipping work together?

Only if the discounts can combine and the discounted cart still meets the shipping minimum. With Express shipping selected, a cart of **$80.00** became **$87.00** after we added a 10% code. The code took off $8.00, pushed the cart below the minimum for free shipping and brought back $15.00.

Standard cost nothing both before and after the code in this test. A customer who picks Standard pays $72.00, and nothing seems wrong. That is how a free method hides this problem. So choose the method that costs money, every time you look at a total.

Time: about 25 minutes. Short on time? Do rounds 1 and 3, and only change the settings in round 2. That takes about 15.

We ran the four rounds on 27 December 2026 and the fix again on 28 December, in our own Shopify development store. An AI assistant did the clicking under our rules.

## How to do this in a live store

- **Your bundle, code and free shipping are live:** put your own bundle in the cart and choose a method that costs money. Write down the total, enter the code and compare. Change no settings. Round 3 tells you what the result means.
- **They start later, or you want to see every step:** use the test discounts below. The two codes work on your whole store for anyone who types them. So before you save, add a few random characters to both and set the end date to today. Is even that a risk? Then do not make them in an open store.

## Step 1: the test item (2 minutes)

Make *Checkout test item* of $50.00, as in “The safe setup” in steps.md.

## Step 2: three discounts (5 minutes)

| Name | Type, under **Discounts** | Settings |
|---|---|---|
| Check bundle | Amount off products, **automatic** (no code) | Reduce the price by 20%, only on *Checkout test item*, minimum quantity 2 |
| CHECKTEN | Amount off order, **code** | Reduce the order by 10% |
| CHECKSHIP | Free shipping, **code** | Minimum purchase amount 75.00 |

The tables below use these short names. Leave **Combinations** alone for now. That section says which other discounts may be used with this one.

## Step 3: the cart (3 minutes)

Start with an empty cart and no codes. Open the test item, add **2** and go to checkout. Fill in the test customer and choose a method that **costs money**. Ours was Express at $15.00. Use your own price in its place. Is all your shipping free? Then skip the CHECKSHIP rows.

No **Add to cart** button? Do Check 11 first. We had that problem too, and put the two items directly in the cart.

## Round 1: the default settings

| Do this | You should see |
|---|---|
| Look at the order summary | $100.00 crossed out, $80.00 with the label Check bundle, and $15.00 shipping. Total **$95.00** |
| Enter CHECKTEN | "CHECKTEN couldn't be used with your existing discounts." Still $95.00 |
| Enter CHECKSHIP | "CHECKSHIP couldn't be used with your existing discounts." Still $95.00 |

**What it means:** Shopify says that discounts do not combine until you allow it, and that the best one for the customer counts. Mail a 10% code during a 20% bundle, and bundle buyers get this message.

## Round 2: allow it on one side

Open **Check bundle**. Under **Combinations**, tick **Order discounts** and **Shipping discounts**, and save. Short version? Go to round 3. Otherwise, enter CHECKTEN again.

**You should see** the same refusal, because both discounts must allow each other.

## Round 3: allow it on all sides

| Discount | Tick under **Combinations** |
|---|---|
| Check bundle | Order discounts and Shipping discounts |
| CHECKTEN | Product discounts and Shipping discounts |
| CHECKSHIP | Product discounts and Order discounts |

Save all three. Start a fresh checkout with 2 items and the paid method. Remove any code with the x next to its name.

| Do this | You should see |
|---|---|
| Enter CHECKSHIP | $15.00 crossed out, shipping FREE. Total **$80.00** |
| Enter CHECKTEN too. Check that the paid method is still selected | $8.00 off, but shipping is $15.00 again. Total **$87.00** |
| Enter CHECKSHIP once more | "CHECKSHIP discount code isn't valid for the items in your cart" |

**What it means:** Shopify checks the minimum after the other discounts. Your items now count for $72.00, less than $75.00, so free shipping is gone. The screen hides it: the **Subtotal** line still says $80.00, and the message blames the items. If your paid method costs less than $8.00, the total goes down. The free shipping you promised is gone all the same.

## Round 4: a cart that stays above the minimum

Change the quantity to **3**, go back to checkout and choose the paid method again. Enter a code again if it is missing. In our test CHECKSHIP came back by itself.

| Line | Amount |
|---|---|
| 3 x $50.00 | $150.00 |
| Check bundle, 20% reduction | -$30.00 |
| CHECKTEN, 10% of the remaining $120.00 | -$12.00 |
| Paid method with CHECKSHIP | FREE |
| **Total** | **$108.00** |

You can stop here. To see the order as well, you need a safe test payment, as in “The safe setup” in steps.md. Do Check 9 with this cart first if you also want to see a declined card. If an extra offer appears after you pay, decline it (Check 10). Our order said $108.00 and Paid.

## How to fix it

1. **Lower the minimum of your free shipping code,** so your most common cart stays above it after discounts. Prove it in this order:

| Do this | You should see |
|---|---|
| Change the minimum of CHECKSHIP to 70.00, save and reload the page | 70.00. Ours showed the old amount until we reloaded |
| Start a fresh checkout with 2 items. Remove CHECKSHIP if present, enter CHECKTEN if missing, and select the paid method | Shipping $15.00. Total **$87.00** |
| Add CHECKSHIP and change nothing else | $15.00 crossed out, with CHECKSHIP under it. Total **$72.00** |

We fooled ourselves the same way. In our first proof of $72.00, Standard was selected, and that is free without any code. So look for the crossed-out price, not for the total.

2. **Do not let the 10% code combine with free shipping,** and say so in your email.
3. **Keep the minimum and state it exactly:** "Free shipping with this code on $75 or more after discounts."

We tested option 1. The other two are general tips.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| No bundle price with 2 items | The discount is not active, or not linked to the test item | Status, product and minimum quantity |
| A code is refused in either of the first two rows of round 3 | One of the three still blocks the others | The **Combinations** of all three |
| A discount you did not make here | Another automatic discount or an app is active | **Discounts**, filter on Active |
| Totals differ by a few percent | Tax on the item or on shipping | Your tax settings |

## Clean up

1. Empty the cart. Deactivate only the discounts you created for this test. If you made a test item, set it to Draft after the last check that uses it.
2. Did you place a test order? Never ship it. Shopify lets you [delete orders](https://help.shopify.com/en/manual/checkout-settings/test-orders/processing-test-order) made with its test gateway or with Shopify Payments test mode. Switch that test setting off and check your normal payment methods.

## Check 2: does your quantity offer keep its promise?

Our product page offered two snowboards for $1,414.71. We put the same two boards in the cart without using the offer box, the block where a customer picks 1, 2 or 3. The checkout asked **$1,571.90**, the full price. That is $157.19 more than the page promised.

The bundle app behind that offer gave its discount only to items added through its own box. A second bundle app gave it as soon as the items were in the cart, even with no box on the page. Your product page does not tell you which kind you have.

Time: about 25 minutes (our estimate). You need the app or Shopify discount that runs your quantity offer. We tested both apps on 14 December 2026 in our own Shopify development store. An AI assistant did the clicking under our rules.

## How to do this in a live store

Filling your own cart changes nothing for your customers. Stop at the checkout, before the payment.

- **Your offer is live:** use the real product and start at step 3. Leave the settings alone.
- **Your offer starts later:** use a test item, in steps 1 and 2. Do not switch the real offer on early.

## Step 1: make a test item (3 minutes)

Make a product as in “The safe setup” in steps.md, with the title *Quantity test item* and the price **35.00**.

## Step 2: put an offer on it (5 minutes)

Cut the price by 10% for 2 items and 15% for 3, only on *Quantity test item*. Check before you save that the offer is not set to all products.

- **In an app:** if the app cannot find the item, stop. Do not put a test offer on a real product, because customers can use it. Wait until your real offer is live and start at step 3. We have not tried an Unlisted item in a bundle app.
- **With Shopify's own discounts:** go to **Discounts > Create discount > Amount off products** and select **Automatic discount**, a discount without a code. Enter 10%, add the item under **Specific products** and set **Minimum quantity of items** to 2. Make a second one with 15% and a minimum of 3. Shopify says it applies the best one when two cannot be combined. We tested one, not two together.

## Step 3: buy 1, 2 and 3 through the offer (6 minutes)

Start with an empty cart and no codes. These amounts are for the test item. With your own product, write down the promised prices first.

| Do this | You should see |
|---|---|
| Read the offer box. No box? Skip this row and use the normal quantity field | 1 for $35.00, 2 for $63.00, 3 for $89.25 |
| Choose 1 and add it to the cart | $35.00, no discount |
| Empty the cart, choose 2 and add | $70.00 becomes $63.00 |
| Empty the cart, choose 3 and add | $105.00 becomes $89.25 |
| Go to checkout with 3 | $89.25 before shipping |
| Go back and change 3 to 1 | $35.00, no discount |

With a $35.00 shirt, our second app gave $63.00 and $89.25 in the cart and $89.25 at checkout. With the first app, the discount stopped when we went from 2 boards to 1.

## Step 4: buy 2 without the offer box (6 minutes)

Empty the cart before every row. Use the same size each time, and check that there are exactly 2 in the cart. Write down the promise, the cart and the checkout. Only try the ways your store has.

| Do this | You should see |
|---|---|
| Set the normal quantity field to 2 and add | $63.00 in the cart and at checkout |
| Add 1 with the normal **Add to cart** button, then change it to 2 in the cart | The same |
| With a real product: click the quick add button on a collection page twice | The offer price for 2 |
| With a real product: open a link from your emails that fills the cart. Shopify calls this a cart permalink | The offer price for the quantity in the link |

We put our two boards directly in the cart, without a button on the page. So these four ways are yours to test.

## What it means

- **The promised price every way:** the discount follows the cart. Your promise holds.
- **Full price every way:** the offer is not active, or it belongs to another item.
- **Full price only without the box:** the discount is tied to the box. Our two boards cost $1,414.72 with it and $1,571.90 without it.
- **One cent apart:** rounding. Our page said $1,414.71, a 10% saving on the pair. Our cart said $1,414.72, which is what you get if you round the price of each board first. A price such as $35.00 avoids it, because 10% of that is exactly $3.50.

## How to fix it

1. **Use a discount that counts what is in the cart,** such as Shopify's automatic discount. On 27 December we added two $50.00 items directly to the cart, and the 20% discount for 2 or more still worked: $100.00 became $80.00. Try it on the test item first, with every quantity you advertise and every code you mail. On your real product, switch the app's offer off before you switch this one on. Shopify does not show it on the product page by itself, so write it in your description.
2. **Keep the app and ask its developer:** "Does your discount also work when a customer adds two items with the normal button, a quick add button or a cart permalink?"
3. **Say where the discount is.** Put "Choose 2 or 3 here to get the discount" next to the box, and do not mail cart links for that product.

We tested option 1 with one quantity. The others are general tips. Repeat step 4 after every change.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| No offer box | You use Shopify's own discounts, or the app is not switched on in your theme | Do step 4 anyway. The discount can still work: see Check 5 |
| More discount than you promised | Another automatic discount or a code counts too | The labels in the cart, then **Discounts**, filter on Active |
| No price or no **Add to cart** button | An app, or code from a removed app, hides them | Check 11 |

## Clean up

1. Empty the cart. Did you only use your live offer? Then you are done.
2. Switch off the test offer or both test discounts. Add 2 test items again. You should see $70.00 and no discount.
3. Empty the cart again and set the test item to Draft.

## Check 3: what does your offer do to a product that is already on sale?

Two snowboards cost **$1,273.25** at our checkout. Before the sale they cost $1,771.90. A sale of 11%, an offer of 10% and a code of 10% together cut the price by about 28%. And the offer hid part of it: it crossed out $1,571.90, not the old $1,771.90.

This check shows where your extra discount starts, how low your price can go, and which old price your customer sees.

Time: about 25 minutes (our estimate). You need the app or Shopify discount that runs your offer. We tested one offer app and one code on 14 December 2026, in our own Shopify development store. An AI assistant did the clicking under our rules.

## How to do this in a live store

Work with a test item, a test offer and a test code. Leave your live offers alone and stop at the checkout total. The code works on your whole store for anyone who types it. So before you save it, add a few random characters and set the end date to today.

## Step 1: make a test item on sale (3 minutes)

Make a product as in “The safe setup” in steps.md, with the title *Sale test item*, the price **80.00** and the compare-at price **100.00**, which is Shopify's name for the old price. Click **Compare-at** in the **Price** section to fill it in.

## Step 2: make an offer and a code (5 minutes)

| Name | Where | Settings |
|---|---|---|
| Sale check | Where you make your real offer: your app, or **Discounts > Amount off products**, automatic | 10% reduction for 2 or more items, only on *Sale test item* |
| SALECHECK10 | **Discounts > Amount off order**, code | Reduce the order by 10% |

Leave **Combinations** alone for now. That section says which other discounts may be used with this one. Can your app not find the item? Then do not put a test offer on a real product. Go to step 4 with your live offer.

## Step 3: find the starting price (7 minutes)

With only the offer, the price for 2 tells you where the 10% started:

| Price for 2 | How you get there | What to do |
|---|---|---|
| **$144.00** | The sale price, $160.00, minus 10% | This is normal. Work out your lowest price below |
| **$160.00** | The sale price, no discount | Check that the offer is active. If it is, it skips items on sale |
| **$180.00** | The old price, $200.00, minus 10% | This is $20.00 more than without the offer. Keep sale items out of it |

Start with an empty cart and no codes.

| Do this | You should see |
|---|---|
| Open the test item | $80.00, with $100.00 crossed out |
| Add 2, through your offer box if you have one, and go to checkout | The name of your offer and $144.00 before shipping, if it works like ours |
| Enter SALECHECK10 | Still $144.00. Read the label to see which of the two counts, because each one alone gives this price |
| Open the code, tick **Product discounts** under **Combinations** and save. Is your offer a Shopify discount? Then tick **Order discounts** there too. Start a fresh checkout with 2 items and the code | Both names, and **$129.60** |

With our app, changing the code was enough. This is what we saw with two snowboards:

| Two boards | Price | Below the old price |
|---|---|---|
| Old price | $1,771.90 | |
| Sale price | $1,571.90 | 11% |
| With the offer | $1,414.72 | 20% |
| With the offer and the code | $1,273.25 | 28% |

Each discount started from what was left after the one before. Shopify's page on sale prices does not say where a discount starts, so test every app you use.

## Step 4: read the crossed-out prices (4 minutes)

| Look here | You should see |
|---|---|
| Product page | $100.00 crossed out |
| Offer box, for 2 | $200.00 if it uses the old price, $160.00 if it uses the sale price. Ours used the sale price |
| Checkout | $160.00 crossed out, going by Shopify's page. We did not record it |

With a live offer on a sale product, read the same places and leave the settings alone. An offer after payment can cross out a price too, even without a discount: see Check 10.

## What it means

**Your margin.** The three discounts multiply: 0.80 x 0.90 x 0.90 = 0.648. Your customer pays $64.80 for an item that was $100.00.

**Your customer's trust.** A crossed-out price is a claim: this used to cost more. Our board had an old price of $885.95, but the offer crossed out $785.95 per board. A customer who does the division finds two old prices for one product, and has to guess which one is true. We did not measure how customers react. This is our own judgment.

## How to fix it

1. **Set your lowest price first.** Say you never want less than $75.00 for the test item. 75 / 80 = 0.9375, so all extra discounts together can take off 6.25% at most. An offer of 6% leaves $75.20. Add a 10% code, and you are at $67.68.
2. **Do not let the code stack.** Leave **Product discounts** unticked in the code. Then one of the two counts, and it can be the code: in our store two boards cost $1,414.71. Hold that against your lowest price too. A 10% code alone takes $80.00 to $72.00.
3. **Keep sale items out of the offer.** Go to **Products > Collections > Add collection**. Click **Add condition**, choose **Compare at price** and **is not set**, and save. Let your offer apply to that collection only. Our offer app had this on its paid plans. One catch: a product gets in as soon as one size or color has no old price, so test both kinds.
4. **Show one old price, and make it true.** Only use a compare-at price that you really charged. Clear the field when the sale ends. Do not type 0, because Shopify does not treat $0.00 as empty. Ask your app whether the offer can cross out the compare-at price.

We tested option 2. Option 3 comes from Shopify's help pages, and we have not tried it. The others are general tips.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| No crossed-out price on the product page | The compare-at price is not higher than the price, or your theme does not show it | Both price fields, then your theme settings |
| Still $144.00 after the last row of step 3 | The offer does not allow the code, or you are in the old checkout | **Combinations** of the offer, then a fresh checkout |
| Another price | Another automatic discount counts too, or a cent is rounded | The names next to the discounts. For one cent: Check 2 |

## Clean up

1. Deactivate the code and the test offer. Check that your live offers are still on.
2. Empty the cart. Set the test item to Draft.

## Check 4: does your free shipping bar match your checkout?

A cart in our test store held $35.00. The bar said "Free shipping unlocked." The checkout charged **$8.00** for shipping. We caused this one ourselves: we set the bar to $30, while our store ships free from $70.00.

The opposite happened with $750, the amount the app had suggested. A cart of $70.00 was "$680.00 away from free shipping," while the checkout already shipped it for free.

Even with the right amount in the bar, a 10% code turned a $70.00 order into **$71.00**.

A free shipping bar is the strip that says how much more a customer must spend. It shows an amount that you or your app filled in, while your checkout follows your shipping rates.

Time: about 25 minutes (our estimate). You need a bar, or another text that promises free shipping above an amount. We ran steps 3 to 5 on 28 December 2026 in our own Shopify development store, with one cart app. An AI assistant did the clicking under our rules. The menus in step 1 come from Shopify's help pages.

## How to do this in a live store

Leave your bar and your shipping rates as they are. A wrong amount, like our $30, would be visible to every visitor. Stop at the checkout total. Use the test customer from “The safe setup” in steps.md, with an address in a country where your promise counts.

## Step 1: write down the real rule (5 minutes)

Go to **Settings > Shipping and delivery**. Shopify is moving stores to a new system, so you see one of two screens:

- **Shipping profiles**, which are sets of shipping rules for groups of products. Open the one with your normal products and find the shipping zone, a group of countries. Click the menu next to the shipping method, then **Edit shipping option**. Look at **Offer free shipping** and its minimum amount.
- **Shipping options**, sorted by market, a group of countries you sell to. Go to **Markets**, open the market and click **Shipping**. The field is called **Minimum order amount**.

Write down the amount, the shipping method, the countries and the products it counts for. Leave without saving. Nothing there? Look for a rate with price steps, or for a free shipping discount under **Discounts**. Or let the checkout in step 3 tell you. Does it take a code? Then use that code in step 3 too.

## Step 2: make two test items (4 minutes)

Make them as in “The safe setup” in steps.md, with these prices:

| Title | Our example | Your price |
|---|---|---|
| Shipping test A | 63.50 | A little below your limit |
| Shipping test B | 70.00 | Exactly your limit |

We reached the same totals with other products.

## Step 3: test below and at the limit (5 minutes)

Start with an empty cart and no codes. Keep the same address and shipping method.

| Do this | You should see |
|---|---|
| Add A and read the bar | "$6.50 away from free shipping" |
| Go to checkout and choose the method from step 1 | Shipping $8.00. Total $71.50 |
| Empty the cart, add B and read the bar | "Free shipping unlocked" |
| Go to checkout and look at the same method | Shipping FREE. Total $70.00 |

Our bar was on $70, and Standard cost $8.00. Your bar can use other words.

## Step 4: add a 10% code (5 minutes)

Use a 10% code you already have. Or make one that works only on *Shipping test B*, so nobody can use it for a real product: **Discounts > Amount off products**, with **Discount code** and **Specific products**. Ours was a code for the whole order.

| Do this | You should see |
|---|---|
| Enter the code at checkout, with B in the cart | The name of the code, $7.00 off and $8.00 shipping. Total **$71.00**. For you: B, minus the discount, plus your shipping price |
| Go back to the cart. If it has a field for codes, enter it there too. Read the bar | "$7.00 away," once the code is in the cart |

Shopify's help page gives the reason: the checkout uses the cart value after discounts. Our checkout only said "The shipping options have changed for your order. Review your selection."

**Which carts are at risk?** For a 10% code, divide your limit by 0.90. For $70.00 that is about $77.78. Every cart from $70.00 up to that amount loses free shipping when the code is used. With our $8.00 rate they all get more expensive, from $1.00 at $70.00 to about $0.22 right below $77.78. We measured the $70.00 cart. The rest is arithmetic, and rounding can move the last cent.

## Step 5: find the other texts (3 minutes)

Look for the amount in your cart, header, footer, product pages, shipping policy and emails.

We had only changed the bar. It said "Free shipping unlocked" while the bottom still said "Free over $750".

## What it means

| Your bar is | Your customer |
|---|---|
| Too high, like $750 | Does not know that shipping is already free |
| Too low, like $30 | Gets a promise that the checkout breaks |
| Equal to your limit | Gets the truth, until a code lowers the cart |

An app can fill in a starting amount. We saw $800, $750 and $50.00, while our store ships free from $70.00. Our cart app does warn next to the field: "Must match your store's free shipping rule."

## How to fix it

1. **Set the bar to the amount from step 1.** We changed $750 to $70, and bar and checkout agreed. Our cart app can also copy your shipping rate. That needs extra access, which we did not give, so we have not tested it.
2. **Correct every text from step 5.**
3. **Make room for your code.** Choose one:
   - Give the code a minimum purchase of $78.00. After a 10% cut, $70.20 is left. Smaller carts cannot use the code.
   - Lower the limit in Shopify and in the bar, until your most common cart stays above it with the code. More carts then ship free, so count that cost first.
   - Say it in words: "Free Standard shipping on $70 or more after discounts."

We tested fix 1. Fix 3 is arithmetic and general advice. Start a fresh checkout after every change, because Shopify says that an abandoned checkout keeps its old rates.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| Free shipping with A | Another free rate or a free shipping discount is active | The other rates for that country, and **Discounts**, filter on Active |
| Shipping is still charged with B | The limit counts for another method, country or group of products | Step 1, then a normal product at the same address |
| The 10% code is refused | It does not combine with your free shipping code | Check 1, round 3 |
| The bar does not move when you enter the code | The code is not in the cart, or the bar does not count discounts | Say it in words, as under fix 3 |

## Clean up

Deactivate the code if you made one. Empty the cart. Set both items to Draft.

## Check 5: is your offer really showing?

Our product page showed no offer. Three $35.00 shirts still came to **$89.25** at checkout. That is **$15.75** off, and the page never mentioned it.

The opposite happens too: your app calls the offer live, and no customer can see it. This check finds both.

Time: about 20 minutes with a test offer, or 3 minutes for each offer you already have (our estimate). Already selling? Start at step 4. You need permission to edit products, discounts and your theme.

We tested five apps in our own Shopify development store between 16 November and 26 December 2026. An AI assistant did the clicking under our rules.

## How to do this in a live store

Look at live offers in a private browser window and stop at the checkout total. Customers notice nothing. Save nothing in your live theme while you test.

Put a new offer on an **Unlisted** test item only. Shopify warns that some search or recommendation apps may still show such an item.

One term: an **app embed** is a switch in your theme that lets an app show something in your store. You save the offer in the app, but the switch is in the theme.

## Step 1: make a test offer (8 minutes)

Make a test item as in “The safe setup” in steps.md, called **Offer check shirt**, for **35.00**. Then make one offer for it: **Save 15% when you buy 3**. Before you save, check that the offer is for this item only.

- **In an app:** write down the status and every line about your theme. Cannot select the test item? Go to step 4.
- **Without an app:** go to **Discounts > Create discount > Amount off products** and choose **Automatic discount**, a discount without a code. Enter 15%, select only this item and set **Minimum quantity of items** to 3. We did not test this route.

## Step 2: look as a customer (5 minutes)

Start with an empty cart in a private window. Type `/products/offer-check-shirt` after your store address. Store not open yet? Open it as in “The safe setup” in steps.md.

| Do this | You should see |
|---|---|
| Read the product page down to the footer | With an app: 3 shirts for $89.25. Without an app: no offer. Shopify says you need an app or custom work to show it here |
| Put 3 in the cart, through the offer if there is one | **$89.25** instead of $105.00, with the name of your offer |
| Go to checkout | $89.25 before shipping |

## Step 3: read your result

| Product page | Cart and checkout | What to do |
|---|---|---|
| Offer | Discount | It works, if the total is what you promised |
| No offer | No discount | Right if the offer should be off. If not, do fix A |
| No offer | Discount | You give a discount that nobody can see. Do fix B |
| Offer | No discount, or another price at checkout | Your page promises what customers do not get. Do check 2 |

## Step 4: now your real offers (3 minutes each)

Start with the offer in your sale email. Include the offers that you think are off. For each one, repeat step 2 with the real product and the number of items you promise. A gift may show only in the cart. Ours did.

| Offer, and what the app says | Page | Cart | Checkout |
|---|---|---|---|
| Ours: 3 shirts, 15% discount, "created" | No offer | $89.25 | $89.25 |
| Yours: | | | |

Then go to **Discounts** and filter on active, automatic discounts. Apps can add their own: one of ours had DO NOT DELETE in its name. Leave a discount you do not know alone, and do check 11.

## What it means

**"Live" is about the app, not about your store.** Four apps called our offer live, active or published while the switch in the theme was off. All four also told us that something was missing, in a second line such as "Not visible" or "not activated yet". With the switch on, each offer appeared in the theme preview.

**Hidden is not the same as off.** The app that took off the $15.75 had its switch off too. It asked us to activate it in the theme, but we did not see it say that the discount was already running. Another app only gave its discount through its own offer box (check 2). The cart tells you which kind you have.

## How to fix it

**Fix A: you want the offer, but it does not show or work**

1. Check the status, dates, products and quantity in the offer.
2. Is it from an app? Go to **Online Store**, find the theme with the label **Live** and click **Edit theme**. Click the **App embeds** icon in the sidebar and search for your app.
3. Turn the switch on and look at the preview. The switch counts for the whole app, so look for its other offers too.
4. Click **Save** only if customers may see all of them. Then repeat step 2.

**Fix B: the offer does not show, but the discount works**

- **Keep it:** show the offer where customers choose the number of items. For an app, do fix A. For a discount from Shopify itself, write it in the product description.
- **Stop it:** turn the offer off in the app, or open the Shopify discount and click **Deactivate**. Empty the cart and add the same products and quantities again. Check that the discount is gone. For 3 test shirts, expect **$105.00**. The switch in the theme is not enough: ours was off, and the discount still worked. We did not test an off button, only removing the app.

**Another theme for your sale?** Shopify says you have to activate your apps again there, because "they won't be active by default". Repeat this check right after you publish it.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| The switch is on, but there is no offer | Another product, a later start date, or a missing block on the page | The offer. Then **Add block** in the theme editor, under Apps |
| Only part of the offer shows | The switch is off. Our preorder app then showed the choice "Preorder", but not "Ships as soon as possible" | Fix A |
| The offer is at the very bottom of the page | One app put it there, below the reviews | The position setting in the app |
| An offer is gone | The theme, the dates or your app plan changed | All three |

## Clean up

1. Close the theme editor without saving. Empty the cart.
2. Did you make a test offer? Turn it off, and check that 3 shirts cost $105.00 again. Set the test item to Draft.

## Check 6: what happens to the free gift when the cart changes?

Buy two snowboards, get a free ski wax. That was our offer. Then we took one board out of the cart.

The wax went from free to **$24.95**. We saw no message, in the cart or at checkout. With both boards gone, the checkout still asked **$32.95** for the wax and its shipping. We stopped before payment.

Time: about 15 minutes (our estimate). You need permission to create products and discounts. No gift app? Steps 2 and 3 have a route without one.

We did this on 26 and 28 December 2026 in our own Shopify development store, with a bundle app that adds the gift by itself. An AI assistant did the clicking under our rules.

## How to do this in a live store

- **Your gift offer is already running:** leave its settings alone. Use your real products in a private browser window, and go to step 3 with your own prices.
- **Your gift offer is new:** link it to the two test items below and to nothing else. If the app cannot do that, do not try it in your live store. Shopify warns that some search or recommendation apps may still show an **Unlisted** item.

Use the test customer from “The safe setup” in steps.md and stop at the checkout total.

## Step 1: make two test items (5 minutes)

Make them as in “The safe setup” in steps.md, both with the status **Unlisted**.

| Title | Price |
|---|---|
| Gift check board | 629.95 |
| Gift check wax | 24.95 |

These were our own prices, so you can compare to the cent.

## Step 2: make the offer (5 minutes)

**With an app:** buy 2 boards, save 10% and get 1 wax at no charge. Check that the wax is really in the offer. Our template for a free gift opened without one.

**Without an app:** go to **Discounts > Create discount > Buy X get Y** and choose **Automatic discount**, a discount without a code. Under **Customer buys**, set a minimum quantity of 2 and add the board. Under **Customer gets**, set 1, add the wax and select **Free**. Set the maximum number of uses per order to 1. We did not test this route.

## Step 3: change the cart (5 minutes)

Start with an empty cart. The test item is at `/products/gift-check-board` after your store address.

- **With an app:** add 2 boards through the offer. Check whether the app adds the wax.
- **Without an app:** add 2 boards and 1 wax yourself. Shopify says the free item "is never automatically added to the cart". There is no 10% discount, so expect **$1,259.90** in row 1. Expect the wax to stay in rows 2 and 3, because you put it there. What counts is that it costs $24.95 again.

Look at the checkout after rows 1, 2 and 3, and come back to the same cart.

| | Do this | You should see | We saw, with an app |
|---|---|---|---|
| 1 | Put 2 boards in the cart | $1,133.92, with a free wax | The same, also at checkout |
| 2 | Change 2 boards to 1 | $629.95 and no wax, or a clear message that the wax now costs money | **Wax $24.95, total $654.90, no message** |
| 3 | Take out the last board | An empty cart | **Wax $24.95 plus $8.00 shipping, total $32.95** |
| 4 | Empty the cart and do row 1 again. Then change the wax from 1 to 2 | One free, one for $24.95 | The same, in the cart only |

Our store charges $8.00 for shipping, and nothing from $70.00. If yours differs, compare the item prices.

## What it means

Look at row 2 first. Your customer still wants the board and remembers the wax as free.

| The gift | What it means | What to do |
|---|---|---|
| Gone | The app takes it out | Check that its price is gone too. Then you are done |
| Still there, at its normal price | Your customer can pay for something they did not choose | The fixes below |
| Still there, and free | You give it away without the sale | First look at the gift's own price and the rule of the offer |

The signs we saw were small: the label of the offer and the crossed-out price disappeared. We looked right away, after 2 and 8 seconds, and after reloading the cart page.

## How to fix it

1. **Let the app take the gift out.** Look for a setting about customers who no longer qualify. We found none in our app, but we did not open every screen. Ask support: "If a customer removes the product that earned the gift, can your app take the gift out too? If not, can it show a message?"
2. **Put the price in the name of the gift,** because the name goes along to the checkout. For example: "Ski wax (free with 2 boards, otherwise $24.95)". Do you also sell the wax by itself? Make a separate product for the gift.
3. **Let customers add the gift themselves,** with the Shopify discount from step 2. Some will forget it, so mention it on the product page.

We did not test these fixes. Repeat rows 1 to 3 after a change.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| No wax in row 1 | The offer has no gift, or you did not add the boards through the offer | The offer. No offer on the page? See check 5 |
| A difference of 1 cent | Rounding. Our page said $1,133.91, the cart and checkout $1,133.92 | See check 2 |
| The gift is sold out | Shopify says customers cannot use its gift discount when the free product is at zero | The stock of the gift, before your sale |

## Clean up

1. Empty the cart.
2. Did you make a test offer? Turn it off and set both test items to Draft. Leave your real offer on.
3. Your test can show up under **Orders > Abandoned checkouts**. You can leave it there.

## Check 7: do a paid option and its text reach the checkout?

"Gold engraving (+$27.50) (+ $27.50)". That is what our product page said. Add it up and you expect to pay **$55.00** extra. The checkout asked $27.50.

All six prices we checked were right. The words were not. And a name can still get lost after the sale: Shopify says its standard order emails leave out extra fields like this one.

Time: about 20 minutes, plus 10 for a test order (our estimate). You need permission to edit products. No options app? Step 2 has a route without one.

We did round 1 and part of round 2 on 22 December 2026 in our own Shopify development store, with an app for product options. An AI assistant did the clicking under our rules. Round 3 comes from Shopify's documentation.

## How to do this in a live store

- **You already sell with options:** use the real product in a private browser window, with your own prices and name limit. Skip steps 1 and 2, and stop at the checkout total.
- **Your options are new:** link them to the test item below and to nothing else. If the app cannot do that, do not try it in your live store. Shopify warns that some search or recommendation apps may still show an **Unlisted** item.
- **Round 3 is a test order.** Do it only if you can stop the shipping, the invoice and the engraving. If not, check your next real order before the work starts.

## Step 1: make a test item (3 minutes)

Make a test item as in “The safe setup” in steps.md. Call it **Option check board** and set the price to **699.95**.

## Step 2: add the options (7 minutes)

| Option | Type | Settings |
|---|---|---|
| Engraving | Drop-down menu | No engraving; Standard engraving, +15.00; Gold engraving, +27.50 |
| Name to engrave | Text field | Required, at most 12 characters, only visible with Standard or Gold |

Check the status of the options: ours started as Draft. Not on the page? Use the preview in the theme editor, as in check 5, and leave your live theme as it is.

**Without an app:** make Engraving a **variant** option in the product, with the prices 699.95, 714.95 and 727.45. A variant is a version of a product with its own price. This route only checks the price, so skip everything about the name. We did not test it.

## Round 1: the product page (4 minutes)

Write down what each choice should cost. Open your real product if you skipped steps 1 and 2. If you made the test board, open `/products/option-check-board` after your store address.

| Do this | You should see |
|---|---|
| Choose No engraving | **$699.95**, and no text field |
| Choose Standard engraving | **$714.95**, and the text field |
| Choose Gold engraving | **$727.45** |
| Read each choice as a customer would | The surcharge once |
| Leave the name empty and click **Add to cart** | A message, and nothing in the cart. Ours said "Please enter a value" |
| Type `ANNA AND MARK 26`, which is 16 characters | The field stops at `ANNA AND MAR`, or a message says it is too long |

Our field cut a text of 16 characters to 12. Would your customer notice? Clear the long name before round 2.

## Round 2: the cart and the checkout (4 minutes)

| Do this | You should see |
|---|---|
| Start with an empty cart. Add Gold with the name `ANNA` | **$727.45**, with Gold and ANNA |
| Go to checkout | $727.45 before shipping, with Gold and ANNA |
| Go back. Add Standard with `MARK`, and one board without engraving | Three lines, together **$2,142.35** |
| Read each line, in the cart and at checkout | ANNA with Gold, MARK with Standard, no name on the third, all in normal words |

Use two names, because a correct total can hide a swap. We did not try that, and we saw the three lines in the cart only.

The words in our cart and checkout were technical: "engraving: gold" and "name_to_engrave:" with the text behind it.

## Round 3: the order (10 minutes, not tested)

Empty the cart. Order one Gold board with the name `ANNA`, with the test payment from “The safe setup” in steps.md. Use your own email address, because you need the real confirmation. Shopify says a preview uses sample data.

| Do this | You should see |
|---|---|
| Open the order under **Orders** | Gold and ANNA. Missing? Fix 6 |
| Open the confirmation and your own new-order email | Gold and ANNA. Missing? Shopify's default templates leave them out. Fix 4 |
| Open what your engraver reads, such as the packing slip | Gold and ANNA. Missing? Fix 5 |

## What it means

- **Another price at checkout** is the most urgent. Take the option offline until it is solved.
- **A double surcharge** makes the option look twice as expensive as it is.
- **A name that gets lost** leaves you with a paid engraving and no text.

## How to fix it

1. **Double surcharge:** take the amount out of the name of the choice and keep it in the price field. In our test the app's AI helper had typed it into the name, and the app added it again.
2. **Technical words:** look in the option for a second name next to the label. If there is none, ask the app's support.
3. **Name cut off:** put the limit in the label: "Name to engrave (12 characters at most, spaces count)".
4. **Name missing from an email:** go to **Settings > Notifications**, open the email and click **Edit code**. Shopify says the template needs the `line.properties` variable.
5. **Name missing from the packing slip:** the template is under **Settings > Shipping and delivery**, in **Documents**. Shopify's variable for it is `line_item.properties`. Until it works, give the engraver the name yourself.
6. **Name missing from the order:** stop selling the option. Shopify says the field is then not connected to the add-to-cart form. Tell the app's support how you added the item and where you last saw the name.

Get help before you edit a template, and keep a copy of the old one. We did not test these fixes. Repeat the round that failed.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| The surcharge is on the page, but not in the cart | The amount is only in the name of the choice | The price field |
| A real order comes in without a name | Shopify says items from a quick-add button or a draft order (one you make by hand) might miss the field | The quick-add button on your collection pages |

## Clean up

1. Empty the cart.
2. Did you make a test item? Remove its options and set it to Draft.
3. Did you place a test order? Do not ship or engrave it. Turn off the test payment and check that your normal payment methods are back.

## Check 8: does your checkout rule act at the right amount?

Our rule said to hide a payment method on orders above $100. The app marked it ACTIVE. At **$600.00** the payment method was still there.

A second rule had to block orders above $500. At $600.00 the checkout showed a red message: "This order can't be completed with the current checkout details. Please review them and try again." At $24.95 it did not. The message does not mention the $500 limit.

A checkout rule is a condition that an app adds to your checkout. When an order meets it, a payment method disappears or a message blocks the order. This check shows on which side of its limit your rule acts.

Time: about 20 minutes for one rule (our estimate). You need the app that runs your rule, and the test product and test customer from “The safe setup” in steps.md. You stop before payment.

We tried both rules on 16 November 2026 in our own Shopify development store. An AI assistant did the clicking under our rules. We did not test the exact limit, run the four carts below or try to pay.

## How to do this in a live store

- **Your rule is already on:** leave it alone. You only open a checkout with your test item and look.
- **Your rule is new:** never try it out in a store that is selling. One wrong word in the condition can stop every customer. Test it in a store that is not open yet. No such store? Do step 1 and ask the maker of the app to confirm it. Our app also has a test status for rules. We did not try it.
- **Your new rule passed and goes live:** run the carts again right away. If a cart fails, check what the rule protects before switching it off.

## Step 1: write down what the rule should do (3 minutes)

Copy the condition from your app, word for word. Ours said "Order total amount is greater than USD500". Then find your kind of condition here. "Acts" means that the payment method is gone or the message appears.

| Condition | Below the limit | At the limit | Above the limit |
|---|---|---|---|
| Greater than | Nothing | Nothing | Acts |
| At least | Nothing | Acts | Acts |
| Less than | Acts | Nothing | Nothing |
| At most | Acts | Acts | Nothing |

"No orders under $25" is a "less than" rule. It acts at $24.99 and does nothing at $25.00.

Shopify keeps its own lists of rules, so check that yours is there. Rules that block an order are under **Settings > Checkout > Checkout rules**. Rules for payment methods are under **Settings > Payments > Payment method customizations**. Is yours missing? Ask the maker of the app, because some apps manage rules on their own pages. We looked only in the app.

## Step 2: run the carts (12 minutes)

The example has a limit of $100. For your own rule, use one cent below your limit, the limit itself and one cent above it.

Before each cart, change the price of *Checkout test item*. In **Shipping**, turn **Physical product** off for carts 1 to 3 and on for cart 4. Save before adding the item. Empty the cart, remove any code and add 1 item. Start a fresh checkout, using the same address whenever asked. Carts 1 to 3 should have no shipping charge.

| Cart | Price | You should see |
|---|---|---|
| 1 | 99.99 | The result for "Below". Write down every payment method by name |
| 2 | 100.00 | The result for "At" |
| 3 | 100.01 | The result for "Above". Compare the payment methods with cart 1 |
| 4 | 99.00, so your limit minus $1. Physical product **on**, and a shipping method that costs more than $1 | The result for "Below", unless your rule counts shipping |

Did cart 4 give the result for "Above"? With $8.00 shipping its total is $107.00. Now lower the price until price plus shipping stays below the limit. A price of 90.00 makes $98.00. If the result changes to "Below", your rule counts shipping.

## What it means

- **Every cart matches the table:** your rule works. Look twice at cart 2, because two items of $50.00 make exactly $100.00.
- **Nothing ever happens:** look for a second condition, such as a product or a customer tag. Does your cart meet every condition? Then the rule does not work, whatever the app says. We changed the text that our payment rule looks for twice, and it still did nothing.
- **The payment method is missing in every cart:** you have nothing to compare. Check the address and your payment settings first.
- **The message does not mention the limit:** your customer cannot know that taking out one item would solve it. That can cost you the order.

## How to fix it

**A payment rule does nothing**

1. Compare the name in the rule with the name at checkout, letter by letter.
2. Ask the maker of the app if the rule can change that method on your plan and in your country. Shopify says that in the United States and Canada only stores on Shopify Plus, its plan for large companies, can change credit card fields. Our app gave a similar warning, and our test method was shown as a card. That may be why our rule failed, but we did not find the cause.
3. Do not count on the rule until it works. You can switch off an extra payment method, but never your only one, and small orders lose it too.

**The message explains nothing**

Put the limit where customers see it before checkout, such as the cart page: "We take online orders up to $500. Contact us for a larger order." Some apps let you write your own message, ours only in the paid plans. We tested neither.

**The rule acts at the wrong amount**

If this is a test rule, switch it off. If it protects a live store, check which orders or payment methods would become available before disabling it. Test the correction as a new rule in a store that is not open yet. Run carts 1, 2 and 3 again, and cart 4 if shipping counts.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| The total is not the price you set | A discount, tax or an old cart | Empty the cart and open a new checkout |
| Nothing in carts 1 to 3, and your rule also looks at the country or the shipping method | Without shipping, checkout asks for no shipping address | Switch **Physical product** on and use a free method if you have one. Do not create one for this |

## Clean up

1. Switch off only the rules you made for this test. At the end of our session, our $500 rule was still on.
2. Set the test item back to 50.00 with **Physical product** on, or to Draft if you are done.
3. Empty the cart. Open a checkout with a normal product and compare the payment methods by name.

## Check 11: what did your removed apps leave behind?

A guest could not buy from the product page in our test store. On 14 December 2026 that page said "Login to view prices", and two snowboards for **$1,414.71** did not go into the cart. The cause was code in our theme from an app that hides prices. By 27 December that app was gone from our list of installed apps. Its code still hid the price and the buy button.

We had also removed a membership app on 17 November. On 27 December, **40 days later**, its 10% discount on all orders was still Active. Could a member still get it? We did not test that.

Time: about 25 minutes (our estimate). Step 1 takes 5 minutes and you do not have to log in. For the other steps you need permission to open apps, discounts and theme code.

This happened in our own Shopify development store. An AI assistant did the clicking under our rules.

## How to do this in a live store

In steps 1 to 3 you only look. In step 4 you search a copy of your theme. You change no code and publish nothing.

## Step 1: buy as a guest, up to the total (5 minutes)

Open your store in a private browser window. Choose three products that are in stock and that a guest may buy: a normal one, one on sale and one with a choice such as size. Empty the cart before each one.

| Do this | You should see |
|---|---|
| Open the product page. Choose a size that is in stock | A price, and a buy button that you can click |
| Click **Add to cart** | The product in the cart, at the price from the page |
| Go to checkout as the test customer and stop at the total | That price, minus your offers, plus shipping and tax |

## Step 2: list the apps you removed (5 minutes)

Go to **Settings > Apps**. Shopify's help page describes two tabs, **Installed** and **Uninstalled**. Write down the names on the second one. Is the list long? Start with apps that changed prices, product pages or the cart.

## Step 3: check your active discounts (5 minutes)

| Do this | You should see |
|---|---|
| Go to **Discounts** and filter on status **Active** | Only discounts you can explain |
| Write down for each one: who made it, who can use it, do we still want it | Three answers. Our leftover was called "Member 10 off" |
| Is an answer missing? Compare the name with both app lists and ask your team | An app you still use, or a possible leftover |

Leave discounts of apps you still use alone, even if they look odd. One of ours has "DO NOT DELETE" in its name.

## Step 4: search your theme for old code (10 minutes)

You only look for names. The menu names come from Shopify's help pages.

1. Go to **Online Store**. Open the menu next to your theme and click **Duplicate**. The new one is called "Copy of" and the name of your theme. No room for another theme? Ask a developer, and do not delete one for this.
2. Open the menu next to the **copy** and click **Edit code**.
3. Click the **Search** icon on the left. Type the name of a removed app, then a short form of it. Our leftover files started with a short form.
4. Did you see a strange text in step 1? Search for that text too.

Write down the file names you find. A name does not prove that the code still runs. No results do not prove that your theme is clean.

## What five removed apps left in our store

| Kind of app | What stayed behind | What a guest noticed |
|---|---|---|
| App that hides prices | Code in the theme | No price and no buy button |
| Membership app | An active discount | Nothing in our own carts |
| Product options app | One hidden line in the page: "Failed to render app block" | Nothing |
| Quantity discount app | We only checked the cart | The discount was gone. Two shirts went from $63.00 back to $70.00 |
| Cart app | No code that we found | The old cart was back, with the same items |

## What it means

**Removing an app does not always remove what it made.** Shopify says that some apps add code to your theme that stays there. Its uninstall window told us: "After uninstalling, any data managed by the app, such as discounts, will be deleted." The quantity discount stopped right away. The member discount stayed in the list.

**It is not always the app's fault.** The app that hides prices tells you to switch off all its rules on its own cleanup page first. We have no record that this was done in our store.

## How to fix it

**A discount you cannot explain**

Ask your team who it is for. Should it end? Open it, click **Deactivate** and confirm. Shopify says you can activate it again later. If nobody knows, leave it on and ask the maker of the app. We have not switched ours off. Shopify's page does not say if that always works after the app is gone.

**Old code in your theme**

Do not change files yourself. Send the maker of the app or a developer the product link, what you did, what you saw and the file names. Ask them to try the fix in the copy, and repeat step 1 in its **Preview**.

That is how we found our cause. With one file emptied in the copy, the two boards went into the cart for $1,414.72, one cent more because of rounding. We have not published that copy. Before you publish one, compare your home page, a collection and the cart. Check if someone changed the live theme after you made the copy. Shopify moves your old theme to **Draft themes**, so you can go back.

**The next time you remove an app**

Switch off its offers, rules and discounts first, and follow the maker's steps. Then uninstall it and do steps 1 and 3 on the same day.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| No price as a guest, but a price when you are logged in | A rule that hides prices from guests | Is that what you want? If not, check the apps you still use, then step 4 |
| A price, but the cart stays empty | Old code, or an app you still use | A preview of the product in another theme. Shopify says that if it works there, your theme's code may be the cause |

## Clean up

Empty the cart. Keep the copy of your theme while someone is working on the problem. Ask your team before you delete it, because a deleted theme does not come back.
