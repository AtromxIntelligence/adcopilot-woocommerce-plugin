# AdCopilot for WooCommerce®

WooCommerce® store revenue in your AI client, through AdCopilot. This plugin gives
Claude the steps to read the WooCommerce store you connect, without changing it, and to set
its revenue beside your Google Ads spend as a revenue-to-spend ratio for
reporting. It works through two connectors: the AdCopilot connector, which reaches
your Google products, and AdCopilot's WooCommerce connector (`woo`), made and run by Atromx Intelligence, not by Automattic or WooCommerce, which reads your store.

Made by Atromx Intelligence (https://adcopilot.cloud). Not affiliated with or endorsed by Automattic Inc. WooCommerce® and its associated designs are trademarks of Automattic Inc. Not related to other products named AdCopilot.

## What it does today

- **Reads your WooCommerce store, read only** (`woo_get_context`, `woo_stores`,
  `woo_store_status`): which store is connected, its currency and time zone, its
  WooCommerce version, and whether its orders carry a recorded source.
- **Reports what the store sold** (`woo_revenue_summary`, `woo_revenue_daily`,
  `woo_refunds`, `woo_top_products`, `woo_list_orders`): sales after refunds for a
  period, one total per currency, beside WooCommerce's own sales report; the same
  sales day by day; refunds; the best-selling products by units; and the latest
  orders with their amount, status, date and the source the store recorded.
- **Checks checkout codes and stock** (`woo_coupons`, `woo_low_stock`): whether a
  code shoppers enter at checkout was used, by how many orders, what they came to
  and how much it took off; and the published products that are out of stock, on
  backorder or low, best sellers first.
- **Groups revenue by the source the store recorded** (`woo_revenue_by_source`):
  WooCommerce's own record of the visit before each order, by source type,
  `utm_source`, `utm_medium` or `utm_campaign`, with a count of the orders that
  have no recorded source.
- **Sets store revenue beside Google Ads spend** for the same dates
  (`get_org_context` and `performance_report` on the AdCopilot connector): two
  figures from two systems, each named, and a revenue-to-spend ratio for
  reporting. The two are never added together.

## What it does not read

Every skill and command opens with this, once:

> Today this plugin reads the WooCommerce store you connect: sales after refunds, also day by day, refunds, the latest orders with the source your store recorded for each, revenue by that source, the checkout codes your orders used, best-selling products, products that are low or out of stock, and the store's settings. It never reads a buyer's name, address or phone number, and never shows a buyer's email. It sets your store's revenue beside your Google Ads spend only as a revenue-to-spend ratio for reporting. It changes nothing in your store. Its skills only read; the AdCopilot connector it brings for Google Ads can also make changes in your Google products when you ask, and AdCopilot proposes each change first.

From the store it never asks for a buyer's name, address, phone number or IP
address, an order's notes, or its payment link or transaction id. It checks
whether a checkout code is limited to certain buyers' emails, but never keeps or
shows those emails. Of an order's line items it reads only how many items there are,
and of its payment only the payment method. Amounts are the store's own, in its
own currencies, never
converted. Dates are the store's, in its time zone. The source on an order is
WooCommerce's own last-click record of the visit before the order (WooCommerce 8.5
and later), not a measurement of AdCopilot's and not proof that an ad caused a
sale.

## Plans

The plugin is free (MIT). The AdCopilot connector is a hosted service.

Reading a WooCommerce store is not part of the Free plan. On Free, the
workspace owner can try it free for 5 days, once, where its page or the Billing
page offers one. The WooCommerce connector's own answer says what your
workspace's plan includes.

## Install

**Claude on the web, Cowork and the desktop app.** Open Customize, then Plugins,
search for AdCopilot for WooCommerce, and Add it. Then open the plugin's
Connectors tab, Connect `woo` and sign in. Connect `adcopilot` too only if you
also use Google Ads.

**Claude Code.** Run `/plugin marketplace add AtromxIntelligence/adcopilot-woocommerce-plugin`,
then `/plugin install adcopilot-woocommerce@adcopilot-woocommerce-plugin`, then
`/mcp` to sign in to `woo`, which Claude Code shows as
`plugin:adcopilot-woocommerce:woo`. Sign in to `adcopilot` too only if you also
use Google Ads.

**Then, once,** connect your store: the `setup` command gives you the link. Your
store needs an https address, WordPress permalinks that are not set to Plain, and
a host that passes the Authorization header through to WordPress. The store asks
you, on its own page, to approve a read-only key for AdCopilot. Approve it only
for a connect you started yourself. If you also use Google Ads, connect it in
AdCopilot at https://app.adcopilot.cloud.

## Already use another AdCopilot plugin?

The `adcopilot` connector is one connector and one AdCopilot account, whichever
AdCopilot plugins you add. Every AdCopilot plugin points at the same address for
it, so your AI client treats them as one connector. In Claude Code, `/mcp` shows
it once, under whichever AdCopilot plugin loaded first, and the sign-in belongs to
that entry. If Claude asks you to sign in again after you add or remove an
AdCopilot plugin, run `/mcp` and sign in once. The `woo` connector belongs to this
plugin and has its own sign-in.

## What you get

Two commands. `setup` checks both sign-ins and says what is connected, and
`revenue` follows the `store-revenue` skill. In Claude Code they are named
`/adcopilot-woocommerce:setup` and `/adcopilot-woocommerce:revenue`.

Three skills. `store-connect` connects your store and passes on the link, the plan
line and any reconnect reason exactly as the WooCommerce connector sends them; it
also says what your store needs and where the key lives on it. `store-revenue`
reports what the store sold, also day by day, its refunds, its best sellers, the
checkout codes its orders used and the products that are low or out of stock.
`store-revenue-vs-spend` sets the store's revenue beside your Google Ads spend for
the same dates. Every skill that uses a tool starts with its connector's first
call, `get_org_context` or `woo_get_context`.

Every figure it shows from the store is the store's, and every figure from Google
Ads is Google's. A figure you give it is labelled as yours.

## Example prompts

- "How much did my WooCommerce store sell last month after refunds?"
- "Which products sold the most units in the last 30 days?"
- "Show my latest orders and where each one came from."
- "Group my store's revenue by the source WooCommerce recorded."
- "Show my store's sales day by day for the last two weeks."
- "Did the checkout code in my ads get used last week, and what did those orders come to?"
- "Which of my products are out of stock or running low?"
- "Set my store's revenue beside my Google Ads spend for last week."

## What it will not do

- Change anything in your store. The WooCommerce connector only reads.
- Read buyers' names, addresses or phone numbers, or show a buyer's email.
- Add store figures to Google figures, convert currencies, or call the ratio
  attribution or a return on the ads. It never says an ad caused a sale.
- Save store figures in AdCopilot, or pass them to another AdCopilot tool.
- Change anything in Google Ads, or delete anything, from its own skills and
  commands: they only read. The AdCopilot connector it brings can make changes
  in your Google products when you ask, each proposed first (see Data).
- Read more than one store per person.

## Data

The plugin is instructions only: it runs no code and sends nothing anywhere itself. The AdCopilot connector at mcp.adcopilot.cloud reads and, when you ask, writes your Google products through Google's APIs with your Google sign-in. AdCopilot proposes each change first. For a hard stop, set your AI client to ask before AdCopilot's write tools: Needs approval in Claude; in Cursor, set the run mode to Allowlist and keep them off the allowlist (Cursor's cloud agents never ask).

The WooCommerce connector at mcp.adcopilot.cloud/woocommerce/mcp reads your store
with a read-only key that you approve on the store's own page, and changes nothing
in the store. AdCopilot keeps the key and your store's address, name, currency and
time zone, encrypted, and a 180-day log of which tool ran, with no order data in
it. It keeps no orders and no results. Every 6 days, on its own, it checks that
the key still works. One store per person for now: connecting another store
replaces this one. Disconnecting in AdCopilot deletes the key AdCopilot holds at
once. A copy can still be read from AdCopilot's backups for up to 14 days; after
that, no backup copy can be read. To remove the key from your store too, delete
"AdCopilot - API" (followed by the date it was made) under
WooCommerce > Settings > Advanced > REST API.
AdCopilot is AI-powered: your AI assistant is made by a separate company, and its
terms and your settings there decide how long it keeps what it is sent. What it
says from store results may be wrong, so check it before you act on it. AdCopilot
does not train AI models on store data.

Privacy policy: https://adcopilot.cloud/privacy. Terms:
https://adcopilot.cloud/terms. Documentation: https://adcopilot.cloud/docs/.

## Support

Open an issue at https://github.com/AtromxIntelligence/adcopilot-woocommerce-plugin/issues,
or write to support@adcopilot.cloud.

To report a security problem, write to support@adcopilot.cloud rather than opening a public issue.

## Version

**0.1.2 (2026-12-21)**: wording only. The listing, this README, the `setup` command and the skills say who makes the `woo` connector (AdCopilot's own, made and run by Atromx Intelligence, not by Automattic or WooCommerce), and say exactly what can change: the store's connector only reads, and the AdCopilot connector the plugin also brings can make changes in your Google products when you ask, each proposed first. The skills and commands still only read. What the connectors do is unchanged.

**0.1.1 (2026-12-18)**: wording only. Sign in to `woo` first: this README, the `setup` command and the skills put the store's connector first, and the `adcopilot` sign-in only if you also use Google Ads. `store-revenue-vs-spend` calls `woo_get_context` first and says its Google Ads side needs that sign-in, and a store switches on by itself when it is connected, if the plan allows it. The older approval wording is gone. What the connectors do is unchanged.

**0.1.0 (2026-11-25, written against AdCopilot v2.46.44)**: the first release. The `woo` connector at https://mcp.adcopilot.cloud/woocommerce/mcp beside `adcopilot`, with eleven tools, all read only. Three skills, `store-connect`, `store-revenue` and `store-revenue-vs-spend`, and two commands, `setup` and `revenue`. WooCommerce's pages were read on 27 October 2026.

## Licence

MIT. See the LICENSE file.
