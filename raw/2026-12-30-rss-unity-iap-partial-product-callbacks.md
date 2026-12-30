---
source: "https://dev.to/_21fd064819ff1707b8060/unity-iap-gave-me-every-price-i-needed-then-my-shop-showed-an-error-1fek"
title: "Unity IAP gave me every price I needed. Then my shop showed an error."
author: "BT_Sun"
date_published: "2026-12-29"
date_clipped: "2026-12-30"
category: "Game Development / Unity"
source_type: "rss"
---

# Unity IAP gave me every price I needed. Then my shop showed an error.

I just shipped **Sprout Estate**, a farming game where you grow turnips, craft gear at the smithy and send a hero up a tower.

I had six in-app purchases approved on iOS. I checked the prices. All six were right.

Then I fed Unity IAP a test response with exactly those six products. Here’s what I saw in the shop.

> Couldn't load shop items.

The prices were right there in memory. Why couldn’t I see any of them in the shop?

## I was still asking for the basket

![The Harvest Basket and the Hero Switch Ticket in Sprout Estate. Players now spend gems on both.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2F9qskccix6nqpvoorqdhq.png)

Once you’ve got a few fields of turnips, tapping each one to harvest it gets old. The basket lets you do the whole lot in one go.

I originally set it up as an in-app purchase, along with a ticket that lets you switch heroes without waiting. Before launch I decided to let players spend gems on both. I never even submitted the original listings for review on iOS.

The old product IDs still had a job to do. The game needed to recognize the basket during a restore and know what to deliver if an unfinished ticket order came through. So I’d kept both IDs in the list the game asks the store about.

Eight IDs on the way out. Six products on the way back. Exactly what I expected.

What I hadn’t expected was to hear back twice.

![One fetch returned six products and then reported two missing IDs. My old handler changed the whole shop from Ready to Failed.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fyjmhxphgxkhmk5uw0xt9.png)

In the case I reproduced with Unity IAP 5.6.2, the first callback gave me the six products it found. My code saved the prices and put the shop in `Ready`.

Then came a failure callback for the two missing IDs. My handler set the entire shop to `Failed`. At that point the UI showed an error in place of the products, even though it had everything it needed to sell them.

## My fake store was too polite

It would either give me products or tell me the request had failed. It never did both, so I could run my shop tests all day and never see this happen.

Here’s the bit I changed in the fake. By this point `products` holds the items it found, and `missing` is true if it skipped any.

```csharp
if (products.Count > 0 || !missing)
    ProductsFetched?.Invoke(products.ToArray());
if (missing)
    ProductsFetchFailed?.Invoke("mock_missing_products");
```

Put an `else` between those two `if` statements and the bug disappears from my tests again.

In the game, I now check each product before adding it to the shop. Is it still for sale? Is it available? Did I get a price I can show? If even one product makes it through, the shop is ready.

That left me with a line in the failure handler that looks a little odd on its own.

```csharp
if (Connection == StoreConnection.Ready) return;
```

What if the shop worked a minute ago and the next request really did fail?

## I took the medium pack off the shelf

First I left out a product I actually sell.

![Illustration of the test shop. Small and large gem packs are available. Only the medium pack is unavailable.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fbnr7nkrcx0k8iyxj36j2.png)

I tapped the small gem pack and got the mock purchase dialog. I cancelled it. Only the medium pack was marked unavailable. I put it back in the response, tapped Retry and watched the price come back.

Now I had a shop full of good prices. I made the next request fail for every single ID and tried to buy something.

This time I wanted to see the error.

Retry clears the old prices and puts the shop back in `Connecting` before asking again. With no products coming back, nothing sets it to `Ready`, so the failure gets through and the purchase stops before the payment dialog opens.

That little guard assumes one request at a time. If two overlap, the state alone can’t tell me which request a callback belongs to.

All of that went into the release notes as “a fix for the shop.”
