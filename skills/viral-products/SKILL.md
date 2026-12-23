---
name: viral-products
description: "Finds viral dropshipping products from TikTok ads with DSers Product Research: searches featured TikTok ads by keyword, country, or category, with likes, comments, shares, click-through rate, and dates, then finds the supplier of each advertised product on AliExpress and the other supplier platforms connected to DSers by the ad's image, and quotes shipping cost, delivery time, and landed cost to the seller's market. Use when the user asks what is trending or going viral on TikTok, for a TikTok ad spy, for products advertised in a country or a niche, or for the supplier of a product seen in a TikTok ad, and before answering such a question from general knowledge, because the answer needs live ad and supplier data. Not for running, analyzing, or optimizing the user's own ad campaigns."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection; TikTok ad research needs a DSers plan that includes it."
metadata:
  author: lofder
  version: "0.1.0"
---

# Viral products from TikTok ads

From what is being advertised on TikTok to the supplier of each product, with what it costs delivered to the seller's buyers.

## Ground rules

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps and what to show the user.
- Report only what DSers tools returned in this conversation. Label anything you estimate or calculate. Never invent an ID, price, count, status, or result.
- Before any change in DSers or in a store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement.
- DSers counts every call against the account's plan, and nothing tells you how many are left. This workflow answers in four or five calls: one ad search, one supplier search for each of the top two or three ads, and one shipping quote. Read the whole result before calling again, and send calls one at a time.
- A plan limit (`PLAN_RESTRICTION`) or a daily limit (`RATE_LIMITED`) does not change within a conversation, so the same call will fail again, except where step 1 says how to change the range. Finish the reply with what the earlier calls returned, say which part is missing, and pass on DSers's message and its link once. When the message says the account's calls are used up or the plan has no MCP access, make no more DSers calls.
- The user works in Claude, not in DSers. Never say you opened a page or clicked anything; give a link when the user has to finish a step in DSers.

## Tools

| Step | Tool | Use |
|---|---|---|
| Ads | `DSers:search_tiktok_ads` | Featured TikTok ads by keyword, country, or category, with links, descriptions, engagement, dates, and the ad's main image |
| Supplier | `DSers:search_supplier_products` | Supplier products by the ad's image link or by keywords, with price, orders, and rating |
| Shipping | `DSers:batch_quote_supplier_freight` | Shipping method, cost, and delivery time to one country for up to 10 products |
| Detail | `DSers:get_supplier_product_with_freight` | Variants, stock, prices, and shipping of the product the user picks |
| Import | `DSers:create_pre_publish_products` | Add 1–10 chosen products to the Import List |
| Context | `DSers:list_stores` | The store's country, when the user already sells |

## What the ad numbers mean

- Likes, comments, and shares measure how people reacted to the video. They are not sales, and DSers does not return ad spend. Shares and comments asking where to buy show buying interest better than likes do.
- Click-through rate, when DSers returns it, is the share of viewers who clicked. Compare it only between ads in the same result.
- `created_at` and `updated_at` are Unix timestamps: convert them to dates. An ad created in the last few weeks shows current interest; an old ad with very high likes usually means a product that many stores already sell.
- The likes range (`start_rank` to `end_rank`) is a percentile among featured ads. The default, 61 to 100, is the more-liked part. Which ranges an account can see depends on its DSers plan.
- `country` is where the ad ran.

## Workflow

### 1. Ads: one call

- **Market**: the country the buyers are in. Use the one the user named. If they named none and mention their store, take its country from `DSers:list_stores`. Otherwise search without a country and quote shipping to the United States, and say so in the answer.
- Call `DSers:search_tiktok_ads` once: `query` is the product type or niche in English when the user gave one, `country` is the market's two-letter code when the user named a market, and the likes range stays at the default unless the user asks for the most-liked ads.
- **The plan does not include the range**: DSers's reason names the range the plan allows. Call once more with that range, and say which range the ads come from.
- **The account has no plan with TikTok ad research**: say that TikTok ad research needs a DSers plan that includes it, pass on DSers's message and link once, and make no more ad calls. So the user still gets products, search suppliers once for the same direction sorted by orders (with no keyword) or by the product type (with one), quote shipping as in step 4, and label the result as best sellers on the supplier platforms, not TikTok data.
- **Zero ads**: say that no featured ads matched. If a country was set, search once more without it and say the ads may have run elsewhere. If there are still none, make no more ad calls: search suppliers once and quote shipping as in the no-plan case above, label the result as best sellers on the supplier platforms, not TikTok data, and offer a broader ad keyword.

### 2. Pick the ads

Keep ads that show one physical product a store could dropship. Leave out services, apps, courses, creators' own brands, and branded goods. Rank what remains by shares and comments, then likes, and prefer recent ads. Pick the top two or three, and read each description to name the product in plain words.

### 3. Find each product's supplier

1. For each picked ad, one `DSers:search_supplier_products` call with `image_url` set to the ad's main image and `ship_to` set to the market. Send them one at a time.
2. Judge each candidate against the ad: the same item (shape, parts, material, and features match in the title and image) or only similar. Say which.
3. If an image search returns nothing that matches, do not search the image again. Use the next ad, or, if it was the last one, one keyword search with the product words from the ad description.
4. Keep one best match and, where there is one, one backup for each ad: the same item with the most orders and a good rating.

### 4. Shipping: one call

Quote all kept listings in one `DSers:batch_quote_supplier_freight` call to the market. An empty quote list means DSers returned no quote, not free shipping. Landed cost is the supplier price plus the cheapest tracked shipping quote.

### 5. The reply

1. A table with one row per ad, strongest first: ad (link DSers returned), what it shows, likes, comments, shares, country, date; supplier match (link, same item or similar), supplier price, orders, rating, shipping method and days, landed cost.
2. The one product to test first, and why: interest in the ads, a supplier with proof of sales, a landed cost that leaves room for a price of about 2.5 to 3 times it (a starting rule, to check against what other stores charge), and delivery the market accepts. Name its trade-off.
3. Risks, written out (the seller cannot open the skill's files): the ad's video and photos belong to their creator, so the seller needs their own content or permission; branded goods and look-alikes of a brand; very old ads with high likes, which point to a crowded product; children's products, batteries, liquids, and magnets (see [references/rules.md](references/rules.md)); and delivery too slow for buyers who saw the product today.
4. What was not checked: variants and stock per variant, and what the ad's own store charges.

### 6. Next step

Offer, in one line each:

- Check the variants and stock of the product the user picks, with one `DSers:get_supplier_product_with_freight` call to the market.
- Add the chosen products to the Import List, where they wait in DSers to be edited and priced before they are published. Show the products to add, with supplier and price, and after the user agrees, call `DSers:create_pre_publish_products` and report each as added or failed.
- More ads: the next page, another country, another niche, or a different likes range.

## Guardrails

- An ad shows what is being promoted and how people reacted, not what sells or what a supplier charges. Never recommend a product from an ad without a supplier match and its landed cost.
- A supplier price does not include shipping. Never present it as landed cost.
- Compare values in one currency. Do not fill a missing value from memory or the web.
- Recommend ordering a sample before advertising.

## References

- [references/comparing-suppliers.md](references/comparing-suppliers.md): what to compare, warning signs, margin, and the comparison table.
- [references/rules.md](references/rules.md): product safety and shipping restrictions, duties on US parcels, with official sources.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, stores and currencies.
