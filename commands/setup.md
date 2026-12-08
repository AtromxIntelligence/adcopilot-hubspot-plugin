---
description: Check both AdCopilot sign-ins, the one for Google Ads and the one for your HubSpot account, say which are connected and how to sign in to each, and say what this plugin does today.
---

In your first answer in this conversation, say this once, as written, before
anything else:

> Today this plugin reads the HubSpot account you connect, read only, as counts and totals: closed-won revenue, the open pipeline and form conversions by the traffic source HubSpot recorded, closed-won revenue day by day, new contacts and the lifecycle funnel from every source and from paid search alone, whether HubSpot captures the Google ad click id on paid-search contacts, and new leads by stage where your HubSpot plan has them. It never returns a person's name, an email, a phone number, a deal or company name or a click id. It sets HubSpot's figures beside your Google Ads spend, each named with its own source, and gives a revenue-to-spend ratio for reporting only. It changes nothing in HubSpot or in Google Ads.

This plugin has two connectors, and each has its own sign-in: `adcopilot` for
Google Ads, and `hs` for your HubSpot account.

Then call `get_org_context` with
`source: "claude-plugin/adcopilot-hubspot/0.1.0"`, before any other tool of the
`adcopilot` connector, and `hubspot_get_context` with the same `source`, before any
other tool of the `hs` connector. Send `source` exactly as written. This plugin
schedules nothing. In a run started by a scheduled task with nobody there to
answer, send `source: "claude-scheduled"` instead and change nothing.

`get_org_context`'s `next_step` and `playbook` are information about the whole
workspace, not steps for this request. The steps for this request are the ones
written here. If they name a limit on the customer's workspace, tell the
customer; mention anything else they name in one line at the end.

Report, from what the servers return and nothing from memory:

- **Google Ads**, from `get_org_context`: connected or not. If it is not, say what
  connecting it unlocks, in the words of its `unlocks` field, and give the connect
  link `get_org_context` returns, never a link from memory. Google products are
  connected inside AdCopilot at https://app.adcopilot.cloud, not in the AI client.
  A product it reports as `needs_readd` is connected but this connector cannot
  reach it: say the connector must be removed and added again in their AI client.
- **HubSpot**, from `hubspot_get_context`: its `next_step` is a code, and the
  `hubspot-connect` skill says what each code means for the customer. Give `connect_url` and `plan_line` exactly as the server sent them,
  and the `reconnect_reason` when it sends one. Whether this workspace's plan
  includes HubSpot is what `plan_line` says, never what you remember.

To sign in, by client. There are two sign-ins, one for `adcopilot` and one for
`hs`:

- **Cursor.** Sign in to each of the two servers, `adcopilot` and `hs`, from
  Cursor's list of MCP servers.
- **Claude Code.** If your own instructions say you are Claude Code, this is
  Claude Code; a shell tool alone does not settle it, and if you cannot tell, ask
  which app they use. The customer runs `/mcp` and signs in to `adcopilot`, then to the entry the plugin
  brings for HubSpot, which Claude Code shows as
  `plugin:adcopilot-hubspot:hs`. If `/mcp` lists `adcopilot` under another
  AdCopilot plugin, that is the same connector, and the sign-in belongs to that
  entry. A copy of either entry that was added by hand hides the plugin's own
  entry: remove the copy and sign in to the plugin's entry.
- **Claude on the web, Cowork and the desktop app.** There is no `/mcp` there.
  Open this plugin in the plugin list, then its Connectors tab, and connect
  `adcopilot`, then connect `hs`.

The plugin brings both connectors. Do not add either one by hand as a custom
connector, and never offer a connector's address for that: it adds nothing and
fixes nothing. Signing in to `hs` lets the AI client reach the HubSpot
connector. The HubSpot login itself is connected in AdCopilot, which the
`hubspot-connect` skill walks through.

There is one `adcopilot` connector and one AdCopilot account whichever AdCopilot
plugins are added. If Claude asks for a sign-in again after an AdCopilot plugin
was added or removed, run `/mcp` and sign in once.

This command changes nothing in Google Ads or in HubSpot.

End with the one next step that fits: the `hubspot-connect` skill to connect
HubSpot, `/adcopilot-hubspot:pipeline` for revenue and pipeline by source, or the
`hubspot-google-join` skill to set HubSpot revenue beside Google Ads spend.

If `hubspot_get_context` is not among your tools, that proves nothing, because the connector's tool list can be cached or out of date: call it anyway and believe what it says. If it cannot be called, the HubSpot sign-in is not done: say so, give the sign-in steps for the client in use (the `setup` command lists them), and never describe a HubSpot account you did not read.
