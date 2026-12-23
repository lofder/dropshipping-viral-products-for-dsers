# Viral Products & TikTok Ad Spy for Dropshipping with DSers

Find viral dropshipping products in TikTok ads and source them with DSers: see featured ads by niche and country with likes, comments, and shares, match each advertised product to an AliExpress, 1688, or Alibaba supplier by image, and get shipping cost and landed cost to your market.

A product going viral on TikTok is only half an answer: you still need to know who supplies it, what it costs delivered to your buyers, and whether it is already everywhere. This plugin goes from the ad to the supplier in one Claude conversation, with your own DSers account:

- **Ads**: featured TikTok ads from DSers Product Research, by niche, keyword, or country, with likes, comments, shares, click-through rate, and dates.
- **The supplier**: Claude searches AliExpress, Alibaba.com, and 1688 with each ad's image, and says whether a listing is the same item or only similar.
- **Real costs**: shipping cost and delivery time to your market and the landed cost of each match.
- **What to test**: the product with the strongest case, the trade-off, and the risks, such as an ad that has run for months or a branded look-alike.
- **Into DSers**: after you agree in the chat, the products you choose are added to your DSers Import List.

An ad shows what is being promoted and how people reacted, not what sells. TikTok ad research needs a DSers plan that includes it; on accounts without it, Claude says so and shows best sellers from the supplier platforms instead, labeled as such.

Before Claude changes anything in DSers or in your store, it shows what will change and waits for you to agree in the chat.

This plugin is not an official DSers release: the official DSers listing in the Claude directory is the [DSers connector](https://claude.ai/directory/dsers). It connects to [DSers MCP](#dsers-mcp), the official MCP server from DSers, and three reference files of its skill come from the [DSers plugin](https://github.com/dsers/claude-dsers-plugin), used under its MIT license.

## What's included

- **DSers MCP**: a connection to `https://ai.dsers.com/mcp`, the same server as the [DSers connector in the Claude directory](https://claude.ai/directory/dsers). You sign in to DSers with OAuth.
- **Skill**:

| Skill | What it helps with |
| --- | --- |
| viral-products | Viral products from TikTok ads: featured ads with engagement and dates, the supplier of each advertised product found by image, shipping and landed cost to your market; chosen products added to the Import List |

The DSers connection also gives Claude the DSers tools for the rest of a dropship store's daily work, such as editing and publishing listings, pricing, supplier mapping, orders, and tracking. This plugin adds a skill only for finding viral products in TikTok ads and their suppliers.

## Try it

- "What pet products are going viral in TikTok ads in the US right now?"
- "Show me the most-liked TikTok ads for kitchen gadgets and find their suppliers."
- "Which products are being advertised on TikTok in the UK? I ship from the UK only."
- "Find the supplier of the product in this TikTok ad and tell me what it costs delivered to Canada."

## Install

**Claude (web, desktop, and Cowork)**: once the plugin is listed in the Claude directory, open Customize → Plugins, search for Viral Products & TikTok Ad Spy for Dropshipping with DSers, and add it. Then connect DSers from the plugin's Connectors tab and sign in to DSers. On Team and Enterprise plans, an owner may need to add the plugin for the organization first.

**Claude Code**: run `/plugin install dropshipping-viral-products-for-dsers --marketplace lofder/dropshipping-viral-products-for-dsers`.

On Claude Code versions before 2.1.275, run `/plugin marketplace add lofder/dropshipping-viral-products-for-dsers` first, then `/plugin install dropshipping-viral-products-for-dsers@dropshipping-viral-products-for-dsers`.

Then run `/mcp`, select the DSers server, and sign in to DSers in the browser window that opens.

You never paste a password or API key into Claude. Check the connection with a read-only request:

> Show my DSers plan and list my connected stores. Do not make any changes.

## Requirements

- A DSers account. [Sign up](https://accounts.dsers.com/accounts/register?utm_source=claude_plugin&utm_medium=ai_assistant&utm_campaign=dsers_viral_products&utm_content=readme)
- A DSers plan that includes MCP Connection ([DSers MCP documentation](https://www.dsers.com/en/mcp-server), [DSers pricing page](https://www.dsers.com/pricing)). DSers asks you to connect a store before you choose a plan.
- At least one Shopify or Wix store connected in DSers.

## Stores and suppliers

From the [DSers integrations page](https://www.dsers.com/en/integration):

- **Sales channels**: DSers supports Shopify, Wix, WooCommerce, eBay, TikTok Shop, Amazon, Walmart, Big Cartel, Jumpseller, Cartpanda, Square, Ecwid, BigCommerce, Squarespace, SHOPLINE, LPQV, Magento, Genstore.ai, and CSV workflows. Check the channel list inside DSers for the latest availability.
- **Sourcing**: DSers supports sourcing workflows for AliExpress, Alibaba.com, 1688, and the DSers Verified Agent Network.

DSers MCP needs at least one Shopify or Wix store connected in DSers ([DSers MCP documentation](https://www.dsers.com/en/mcp-server)).

## About DSers

From the [DSers listing in the Claude directory](https://claude.ai/directory/dsers):

DSers is an ecommerce platform founded in 2018 that helps sellers spend less time on repetitive operations and more time building their business — supporting dropshipping and wholesale through connected sourcing, automation, and fulfillment workflows. As an official Alibaba Group partner, DSers supports 10M+ dropshippers, with 100M+ SKUs in the product pool and 300M+ orders processed. DSers supports sourcing across AliExpress, 1688.com, Alibaba.com, and the DSers Agent Network, giving sellers transparent options as their sourcing needs evolve.

Technology should understand more, automate more, and stay dependable—so people can focus on judgment, creativity, relationships, and growth. [More about DSers](https://www.dsers.com/en/about-us)

## DSers MCP

From the same listing:

DSers MCP is the official MCP server from DSers for AI-powered dropshipping automation. Connect Claude to DSers and move from product discovery to listings, store operations, orders, fulfillment, and delivery tracking — all in one conversation.

What you can do with DSers MCP:

- **Discover products and logistics**: Search by keyword or image, inspect supplier products, compare logistics by country, and monitor supplier-product changes.
- **Build and optimize import drafts**: Create import-list products, then edit content, images, options, variants, prices, organization, and categories before launch.
- **Configure stores and publish**: Connect or reauthorize stores, create Shopify shipping profiles, resolve logistics choices, and publish through tracked jobs.
- **Operate catalogs and mappings**: Inspect live products, update price or stock, import store products, and manage Basic, Advanced, or AI-assisted supplier mappings.
- **Run orders and supplier fulfillment**: Validate addresses, update order details, and place or cancel supplier orders.
- **Control tracking and buyer updates**: Inspect package events, refresh supplier tracking, synchronize or replace store tracking numbers, and send buyer notifications.

DSers MCP works alongside the DSers dashboard. [DSers MCP documentation](https://www.dsers.com/en/mcp-server)

## Data, network, and approvals

- The plugin contains one skill and a connection to `https://ai.dsers.com/mcp`. It has no scripts, hooks, agents, or background processes.
- The plugin sends nothing to its publisher: it has no analytics, telemetry, or server of its own.
- When DSers is connected, Claude sends requests to DSers under your DSers sign-in, and DSers processes that data under its [privacy policy](https://www.dsers.com/en/privacy).
- Requests through this plugin's DSers connection carry one extra header, `X-Plugin-Source: dropshipping-viral-products-for-dsers@0.1.0`, so DSers can tell which plugin a connection came from. The value is fixed and does not change with later versions. The header contains nothing about you, your store, or your conversations.
- The DSers connection gives Claude all DSers tools, including write operations such as placing supplier orders, changing prices, and publishing listings. The skill in this plugin makes one kind of change, adding products to your Import List, and asks for your agreement in the chat first. Claude's own tool permission prompts still apply.

## Troubleshooting

- **No DSers tools**: in Claude Code, run `/mcp` and check that the DSers server is connected; sign in if it asks. In the Claude apps, check that DSers is connected under Customize → Connectors.
- **Plan or permission errors**: Claude reports the message DSers returns. If it says your plan does not include MCP Connection, see the [DSers pricing page](https://www.dsers.com/pricing).
- **Wrong DSers account**: disconnect DSers, sign out of DSers in the browser, then connect again and sign in with the account you want.

## Remove

- **Claude Code**: `/plugin uninstall dropshipping-viral-products-for-dsers@dropshipping-viral-products-for-dsers`
- **Claude apps**: remove the plugin under Customize → Plugins and disconnect DSers under Customize → Connectors.

## Support

- DSers account, plan, and DSers MCP questions: [DSers Help Center](https://help.dsers.com/) or support@dserspro.com
- Plugin issues: [GitHub Issues](https://github.com/lofder/dropshipping-viral-products-for-dsers/issues)

## License

[MIT](LICENSE)
