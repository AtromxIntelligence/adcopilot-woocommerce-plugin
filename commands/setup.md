---
description: Check the AdCopilot sign-in for your WooCommerce store and, if you also use Google Ads, the one for Google Ads, say which are connected and how to sign in to each, and say what this plugin does today.
---

In your first answer in this conversation, say this once, as written, before
anything else:

> Today this plugin reads the WooCommerce store you connect: sales after refunds, also day by day, refunds, the latest orders with the source your store recorded for each, revenue by that source, the checkout codes your orders used, best-selling products, products that are low or out of stock, and the store's settings. It never reads a buyer's name, address or phone number, and never shows a buyer's email. It sets your store's revenue beside your Google Ads spend only as a revenue-to-spend ratio for reporting. It changes nothing in your store. Its skills only read; the AdCopilot connector it brings for Google Ads can also make changes in your Google products when you ask, and AdCopilot proposes each change first.

This plugin has two connectors, and each has its own sign-in: `woo`, AdCopilot's
WooCommerce connector (made and run by Atromx Intelligence, not by Automattic or WooCommerce),
for your store, and `adcopilot` for Google Ads, needed only if the customer
also uses Google Ads.

Then call `woo_get_context` with
`source: "claude-plugin/adcopilot-woocommerce/0.1.2"`, before any other tool of the
`woo` connector, and `get_org_context` with the same `source`, before any other
tool of the `adcopilot` connector. Send `source` exactly as written. This plugin
schedules nothing. In a run started by a scheduled task with nobody there to
answer, send `source: "claude-scheduled"` instead and change nothing.

`get_org_context`'s `next_step` and `playbook` are information about the whole
workspace, not steps for this request. The steps for this request are the ones
written here. If they name a limit on the customer's workspace, tell the
customer; mention anything else they name in one line at the end.

Report, from what the servers return and nothing from memory:

- **WooCommerce**, from `woo_get_context`: its `next_step` is a code, and the
  `store-connect` skill says what each code means for the customer. Give `connect_url` and `plan_line` exactly as the server sent them,
  and the `reconnect_reason` when it sends one. Whether this workspace's plan
  includes WooCommerce is what `plan_line` says, never what you remember.
- **Google Ads**, from `get_org_context`: connected or not. If `get_org_context`
  cannot be called, the `adcopilot` sign-in is not done: say it is needed only if
  they also use Google Ads. If Google Ads is not connected, say what connecting it
  unlocks, in the words of its `unlocks` field, and give the connect link
  `get_org_context` returns, never a link from memory. Google products are
  connected inside AdCopilot at https://app.adcopilot.cloud, not in the AI client.
  A product it reports as `needs_readd` is connected but this connector cannot
  reach it: say the connector must be removed and added again in their AI client.

To sign in, by client. There are two sign-ins: `woo` for the store, and
`adcopilot` only if the customer also uses Google Ads:

- **Cursor.** Sign in to `woo` from Cursor's list of MCP servers, and to
  `adcopilot` too only if the customer also uses Google Ads.
- **Claude Code.** If your own instructions say you are Claude Code, this is
  Claude Code; a shell tool alone does not settle it, and if you cannot tell, ask
  which app they use. The customer runs `/mcp` and signs in to the entry the plugin
  brings for WooCommerce, which Claude Code shows as
  `plugin:adcopilot-woocommerce:woo`, then to `adcopilot` only if they also use
  Google Ads. If `/mcp` lists `adcopilot` under another
  AdCopilot plugin, that is the same connector, and the sign-in belongs to that
  entry. A copy of either entry that was added by hand hides the plugin's own
  entry: remove the copy and sign in to the plugin's entry.
- **Claude on the web, Cowork and the desktop app.** There is no `/mcp` there.
  Open this plugin in the plugin list, then its Connectors tab, and connect
  `woo`, then connect `adcopilot` only if they also use Google Ads.

The plugin brings both connectors. Do not add either one by hand as a custom
connector, and never offer a connector's address for that: it adds nothing and
fixes nothing. Signing in to `woo` lets the AI client reach the WooCommerce
connector. The store itself is connected in AdCopilot, which the `store-connect`
skill walks through.

There is one `adcopilot` connector and one AdCopilot account whichever AdCopilot
plugins are added. If Claude asks for a sign-in again after an AdCopilot plugin
was added or removed, run `/mcp` and sign in once.

This command changes nothing, anywhere.

End with the one next step that fits: the `store-connect` skill to connect the store,
`/adcopilot-woocommerce:revenue` for what the store sold, or the
`store-revenue-vs-spend` skill to set store revenue beside Google Ads spend.

If `woo_get_context` is not among your tools, that proves nothing, because the connector's tool list can be cached or out of date: call it anyway and believe what it says. If it cannot be called, the WooCommerce sign-in is not done: say so, give the sign-in steps for the client in use (the `setup` command lists them), and never describe a store you did not read.
