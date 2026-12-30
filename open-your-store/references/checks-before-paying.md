# Declined cards and offers after payment

Background for the assistant, from the free handbook by Marketing & Sales Software, 28 December 2026. "We" and "our" mean the reviewers, not you. "You" means the user. Prices were true on the date next to them. Read them again on the maker's own page before the user decides. Use what you need and do not paste the whole file.

Read the safe setup in steps.md first. Checks 1 to 8 and 11 are there. Checks 9 and 10 are in checks-before-paying.md. Use what-goes-wrong.md to record results. App prices are not given.

## Check 9: what does your customer see when a card is declined?

We made the **$108.00** payment from check 1 fail on purpose. The cart, both codes and the total were still there. The card fields were empty. In your store, would a customer have to rebuild the offer to try again?

Time: about 10 minutes (our estimate). This is the only check that you cannot do without a test payment. “The safe setup” in steps.md explains the safe routes. No safe route? Do point 2 under "How to fix it" and mark this check as untested.

We did this on 27 December 2026 in our own Shopify development store, with Shopify's test gateway. An AI assistant did the clicking under our rules.

## How to do this in a live store

- Never use a real card. Never switch on the test gateway in a store that is selling.
- The check ends with a test order. If that order can reach an app that ships, invoices or sends email by itself, do not start.
- **Open store with Shopify Payments:** go to checkout from the preview of your store, as in “The safe setup” in steps.md. Pay only when the bar at the bottom says **Test mode On**. Card 4000 0000 0000 0002 fails and 4242 4242 4242 4242 works. This comes from Shopify's help page. We have not run it.
- **Store that is not open yet:** on the test gateway, card number `2` fails and `1` works. We used these.

## Choose one cart

- **You are in check 1, round 4:** keep that checkout. The reviewers saw $108.00. Use your own total.
- **You start here:** empty the cart and make a code that works only on your test item, so nobody can use it for a real product. Go to **Discounts > Create discount > Amount off products**. Select **Discount code**, call it CHECKDECLINE and enter 10%. Under **Specific products**, add only *Checkout test item*. Put 3 of them in the cart, go to checkout and enter the code. $150.00 minus $15.00 is **$135.00**, plus your shipping.

We used the first cart. Three items, the bundle and both codes gave a total of $108.00. Shipping fell from $15.00 to zero. Total savings were $57.00.

## The check

| Do this | You should see |
|---|---|
| Write down the items, the codes, the shipping method and its price, the total and the total savings | $108.00, or $135.00 plus shipping |
| Pay with the card that fails | A message, and no thank-you page |
| Read the message as if you were the customer | Test gateway: "There was an issue processing your payment. Try again or use a different payment method." With Shopify Payments it can be "Your card was declined" |
| Compare every line with your note | The same. Do not look at the total alone. A lost code can hide behind a cheaper shipping method |
| Look at the card fields | Empty. The card has to be typed again |
| Open **Orders** in another tab | No new order. Shopify says a failed payment usually creates none. If there is one, stop here |
| Go back to the same checkout and pay with the card that works | The thank-you page. If an offer comes first, that is check 10. Decline it |
| Open **Orders** again | One paid order with the total from your note. Ours said $108.00 and Paid |

## What it means

- **Everything is still there:** a second try costs your customer a minute, not the discount.
- **The message gives no reason.** Shopify says that the customer's bank decides about a declined card.
- **It says "use a different payment method".** That helps only if your checkout offers one.

## How to fix it

1. **Is there only one way to pay?** Add a second one under **Settings > Payments**. If a method is missing that should be there, do check 8.
2. **Look up real failed payments during the sale.** Go to **Orders > Abandoned checkouts**, open a checkout and click the failed payment in its **Timeline**. The **Message** field can show what the bank said. Shopify adds a checkout to this list after ten minutes, and you can email that customer a link to it. Do not count on the automatic reminder: by default, Shopify sends it only to people who subscribed to your marketing. This list shows why payments fail. It does not show if the cart survived.
3. **Is the message unclear?** In **Online Store**, open the menu next to your theme and click **Edit default theme content**. Checkout texts are under **Checkout & system**. Changes to payment errors do not show in Shop Pay, Shopify's own express checkout.

Points 2 and 3 come from Shopify's help pages. We did not test these fixes.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| A line changed after the failed payment | The offer does not survive a second try | Repeat with a new cart. If it happens again, do check 1 |
| "... discount code has already been used" | The first try still holds a code with a limit. Shopify says a decline should release it | **Orders**, for an order from the first try. Note the message before you change the code |
| "Too many attempts" | A temporary limit | Shopify says to wait a few minutes |
| Shopify Payments, and no **Test mode On** in the bar | This can be a real payment | Stop. Do not type a card |

## Clean up

1. Switch off the test payment you switched on, and check that your normal payment methods are active.
2. Deactivate CHECKDECLINE only if you created it for this test. If you came from check 1, return there for any remaining tests before doing its cleanup.
3. Do not ship the test order. Shopify lets you delete it. Set the test item to Draft after the last check that uses it.

## Check 10: what does your customer see after paying?

On 16 November 2026 we made an extra offer in our test store: a snowboard for **$785.95**, shown right after payment. It had a countdown clock and the text "Only available for a limited time!". After the test we left it on.

On 27 December, 41 days later, we placed a test order of $108.00. There was the old offer again, clock included.

The screen between the payment and the thank-you page is called the **post-purchase page**. You do not see it unless you buy in your own store. Your customers do.

Time: about 10 minutes (our estimate). Part 1 takes 3 minutes, needs no payment and is safe in a live store. Part 2 needs a safe test payment, as described in “The safe setup” in steps.md. If you do not have one, stop after part 1 and mark part 2 as untested.

We ran these tests in our own Shopify development store, with Shopify's test gateway. An AI assistant did the clicking under our rules.

## Part 1: read the settings, without paying

| Do this | You should see |
|---|---|
| Go to **Settings > Checkout** and look for **Post-purchase page**. In our store it read "Use an app to add features at checkout after payment" | **None**, or an app you know. If this part is missing, Shopify says no app has been set up for it. Check your upsell apps anyway |
| Open that app and every other upsell app you have. Go to the list of offers | No offer is on that you forgot. Shopify uses one app at a time, so an old offer in another app can come back when you switch |
| For each offer that is on, write down the product, both prices, the shipping and which products trigger it | Prices and shipping that you still want to give |

## Part 2: place a test order

**Did you just do check 9?** Use the result only if the retry succeeded with a product that triggers the offer. Compare it with your notes from part 1.

**Does your test item trigger the offer?** Look at your notes. Ours was set to all products. If yours is not, a screen without an offer tells you nothing. Leave the offer settings alone. Choose a product that triggers the offer and check the safety warning below before ordering. If the test order reduces inventory, restore only the units deducted for that order, and only once. Shopify's pages do not say if a test order lowers it.

**Can a test order reach an app** that ships, invoices or sends email by itself? Then stop after part 1.

| Do this | You should see |
|---|---|
| Start with an empty cart. Add 1 item, fill in the test customer and choose a shipping method | $50.00 for the test item, plus your shipping. Write down the total |
| Pay with the test card from “The safe setup” in steps.md, not with an express button such as Shop Pay. Shopify Payments? Look for **Test mode On** first | The payment goes through |
| Look at the first screen that comes up. Do not click yet | The thank-you page, or an offer that you still want to make |
| Is there an offer? Take a screenshot. Then click the button that says no, not the pay button. Ours was **Decline offer** | The thank-you page |
| Open **Orders** | Only the product you ordered, at the total you wrote down. On 16 November ours stayed $699.95 after we declined |

## What our offer said

| The customer read | What we know |
|---|---|
| "Hurry! This exclusive deal expires in: 14:58" | The same offer, again with a clock, was there 41 days later. We did not wait for a clock to reach zero |
| $785.95, next to a crossed-out $885.95 | The offer was set to "No discount". The crossed-out amount was the product's **compare-at price**, the old price that you fill in on a product |

## What it means

- **You see an old offer:** customers who trigger it can still get it, with the settings you chose back then. Ours came with free shipping.
- **You see no offer:** that does not prove that everything is off. Shopify says the offer does not show with Shop Pay, Apple Pay or Google Pay, with extra methods such as local or installment payments, with a subscription in the order, or with duties and multiple currencies. We do not know if test mode in Shopify Payments shows it. Part 1 counts more.

## How to fix it

1. **Switch the old offer off** in the app.
2. **Do you want no offers after payment at all?** Choose **None** under **Settings > Checkout** and save.
3. **Do you want to keep the offer?** Check its price and shipping. Take out the clock and the words "limited time" if there is no real end date.

Then do part 1 again, and part 2 if you can pay safely. We did not test these fixes.

## If you see something else

| You see | Likely reason | Check this |
|---|---|---|
| An offer on the thank-you page itself | An app has a block on that page | **Settings > Checkout**, then **Edit** next to your configuration, then **Apps**, then the **Added** tab |
| No offer, but you do want one | Another app is selected, or your product does not trigger it | Your notes from part 1 |
| The order says **On hold** | An offer may still be open | Shopify says that ends when the customer answers, or after one hour. Still on hold? Then there is another reason |

## Clean up

Only if you placed a test order: do not ship it. Shopify lets you delete it. Switch off the test payment you switched on, and check your normal payment methods. Set only a dedicated test item to Draft. Leave any real product you ordered at its original status.
