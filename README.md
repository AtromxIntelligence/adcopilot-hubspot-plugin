# AdCopilot for HubSpot

HubSpot CRM revenue and leads in your AI client, through AdCopilot. This plugin
gives Claude the steps to read the HubSpot account you connect, without changing it, as
counts and totals (revenue, pipeline and form conversions by the traffic source
HubSpot recorded; new contacts from every source and from paid search alone),
and to set HubSpot's revenue beside your Google Ads spend as a revenue-to-spend
ratio for reporting.
It works through two connectors: a HubSpot connector, which reads your HubSpot
account, and the AdCopilot connector for your Google products, which you need
only if you also use Google Ads.

Made by Atromx Intelligence (https://adcopilot.cloud). Not affiliated with or endorsed by HubSpot, Inc. HubSpot is a trademark of HubSpot, Inc. Not related to other products named AdCopilot.

## What it does today

- **Reads your HubSpot account, read only, as counts and totals**
  (`hubspot_get_context`, `hubspot_revenue_summary`): which account is
  connected, with its currency and time zone; closed-won revenue in a period
  and the open pipeline now, per currency and by pipeline.
- **Groups revenue and pipeline by the source HubSpot recorded, and counts new
  contacts** (`hubspot_revenue_by_source`, `hubspot_lead_counts`,
  `hubspot_lifecycle_funnel`, `hubspot_form_conversions`): paid search against
  organic search, referrals, direct traffic and the rest; new contacts by
  lifecycle stage and how many reached each stage, from every source and from
  paid search alone; and which forms turn visitors into contacts, by source.
- **Sets HubSpot's revenue beside Google Ads spend** for the same dates
  (`hubspot_paid_search_pipeline`, `hubspot_revenue_daily`, and `get_org_context`
  and `performance_report` on the AdCopilot connector): two figures from two
  systems, each named, campaign by campaign where HubSpot recorded the Google
  campaign's name (a name over 80 characters is shown unmatched), and a
  revenue-to-spend ratio for reporting. The two are never
  added together.
- **Checks whether HubSpot captures Google Ads traffic**
  (`hubspot_tracking_health`): how many paid-search contacts carry a Google ad
  click id and how many deals carry a recorded source, as counts and shares, and
  which of HubSpot's own screens to open for auto-tracking and conversion events.
- **Counts HubSpot leads, where your HubSpot plan has them**
  (`hubspot_leads_counts`): leads created in a period, on Sales Hub Professional
  or Enterprise, by the pipeline and stage each is in now, given as HubSpot's
  own ids, counts only. A lead here is HubSpot's Leads object, not a new contact.

## What it does not read

Every skill and command opens with this, once:

> Today this plugin reads the HubSpot account you connect, as counts and totals: closed-won revenue, the open pipeline and form conversions by the traffic source HubSpot recorded, closed-won revenue day by day, new contacts and the lifecycle funnel from every source and from paid search alone, whether HubSpot captures the Google ad click id on paid-search contacts, and new leads by stage where your HubSpot plan has them. It never returns a person's name, an email, a phone number, a deal or company name or a click id. It sets HubSpot's figures beside your Google Ads spend, each named with its own source, and gives a revenue-to-spend ratio for reporting only. It changes nothing in HubSpot. Its skills only read; the AdCopilot connector it brings for Google Ads can also make changes in your Google products when you ask, and AdCopilot proposes each change first.

From HubSpot it never returns a person's name, an email, a phone number, a deal
or company name, an owner, a page address or a click id's value, and it reads no
form submission, note or conversation. Amounts are HubSpot's own, in their own
currencies, never converted. Dates are HubSpot's, in your HubSpot account's time
zone. The source is HubSpot's own record of each contact's visit, which people can
edit by hand: it is not a measurement of AdCopilot's and not proof that an ad
caused a sale.

## Plans

The plugin is free (MIT). The AdCopilot connector is a hosted service.

HubSpot reporting in AdCopilot is not part of the Free plan. The HubSpot
connector's own answer says what your workspace's plan includes.

## Install

**Claude on the web, Cowork and the desktop app.** Open Customize, then Plugins,
search for AdCopilot for HubSpot, and Add it. Then open the plugin's Connectors
tab, Connect `hs` and sign in. Connect `adcopilot` too only if you also use
Google Ads.

**Claude Code.** Run `/plugin marketplace add AtromxIntelligence/adcopilot-hubspot-plugin`,
then `/plugin install adcopilot-hubspot@adcopilot-hubspot-plugin`, then `/mcp` to
sign in to `hs`, which Claude Code shows as `plugin:adcopilot-hubspot:hs`. Sign in
to `adcopilot` too only if you also use Google Ads.

**Then, once,** connect your HubSpot login: the `setup` command gives you the
link. AdCopilot asks HubSpot for read access to deals and contacts and to their
property definitions, and to leads where your HubSpot plan has them. HubSpot
decides who in your HubSpot account may install an app; if its screen refuses,
ask a Super Admin of your HubSpot account. Only if you also use Google Ads,
connect it in AdCopilot at https://app.adcopilot.cloud.

## Already use another AdCopilot plugin?

The `adcopilot` connector is one connector and one AdCopilot account, whichever
AdCopilot plugins you add. Every AdCopilot plugin points at the same address for
it, so your AI client treats them as one connector. In Claude Code, `/mcp` shows
it once, under whichever AdCopilot plugin loaded first, and the sign-in belongs to
that entry. If Claude asks you to sign in again after you add or remove an
AdCopilot plugin, run `/mcp` and sign in once. The `hs` connector belongs to this
plugin and has its own sign-in.

## What you get

Two commands. `setup` checks both sign-ins and says what is connected, and
`pipeline` follows the `hubspot-pipeline-by-source` skill. In Claude Code they are
named `/adcopilot-hubspot:setup` and `/adcopilot-hubspot:pipeline`.

Four skills. `hubspot-connect` connects your HubSpot login and passes on the link,
the plan line and any reconnect reason exactly as the HubSpot connector sends
them. `hubspot-pipeline-by-source` reports revenue and pipeline by
the source HubSpot recorded, new contacts from every source and from paid
search alone, and HubSpot's Leads by stage where your plan has
them. `hubspot-google-join` sets HubSpot's revenue beside your
Google Ads spend for the same dates. `hubspot-tracking-check` checks whether
HubSpot captures your Google Ads traffic. Every skill that uses a tool starts with
its connector's first call, `get_org_context` or `hubspot_get_context`.

Every figure it shows from HubSpot is HubSpot's, and every figure from Google Ads
is Google's. A figure you give it is labelled as yours.

## Example prompts

- "How much closed-won revenue did HubSpot record last month, by traffic source?"
- "How many new contacts came in last month, by lifecycle stage?"
- "Which of my HubSpot forms turn visitors into contacts?"
- "Set HubSpot's paid-search pipeline beside my Google Ads spend, campaign by campaign."
- "Is HubSpot capturing the Google click id on my paid-search contacts?"
- "How many HubSpot leads were created last month, by stage?"

## What it will not do

- Change anything in HubSpot. The HubSpot connector only reads.
- Return a person's name, email or phone number, deal or company names, or click
  ids.
- Add HubSpot figures to Google figures, convert currencies, or call the ratio
  attribution or a return on the ads. It never says an ad caused a sale.
- Save HubSpot figures in AdCopilot, or pass them to another AdCopilot tool.
- Send conversions to Google Ads, change anything in Google Ads, or delete
  anything, from its own skills and commands: they only read. The AdCopilot
  connector it brings can make changes in your Google products when you ask,
  each proposed first (see Data).
- Read HubSpot's ads settings or conversion events: no API offers them, so the
  `hubspot-tracking-check` skill asks you to open those screens.

## Data

The plugin is instructions only: it runs no code and sends nothing anywhere itself. The AdCopilot connector at mcp.adcopilot.cloud reads and, when you ask, writes your Google products through Google's APIs with your Google sign-in. AdCopilot proposes each change first. For a hard stop, set your AI client to ask before AdCopilot's write tools: Needs approval in Claude; in Cursor, set the run mode to Allowlist and keep them off the allowlist (Cursor's cloud agents never ask).

The HubSpot connector at mcp.adcopilot.cloud/hubspot/mcp reads your HubSpot deals
and contacts, and your leads where your HubSpot plan has them, with your own
HubSpot sign-in, read only, and returns counts and totals. AdCopilot keeps your
HubSpot sign-in and your HubSpot account's id, name, currency, time zone and
hosting location, encrypted, and a 180-day log of which tool ran, with no HubSpot
data in it. It keeps no deals, no contacts, no leads and no results. Every 6 days, on its own, it reads your HubSpot account's details and
renews HubSpot's sign-in. Disconnecting in AdCopilot deletes the HubSpot sign-in
at once; when no other AdCopilot connection holds that HubSpot account, AdCopilot
also removes its app from it, and HubSpot may email that account's admins about
it. AdCopilot is AI-powered: your AI assistant is made by a separate company, and
its terms and your settings there decide how long it keeps what it is sent. What
it says from HubSpot results may be wrong, so check it before you act on it.
AdCopilot does not train AI models on HubSpot data.

HubSpot's help pages that this plugin names are for you to read.
Privacy policy: https://adcopilot.cloud/privacy. Terms:
https://adcopilot.cloud/terms. Documentation: https://adcopilot.cloud/docs/.

## Support

Open an issue at https://github.com/AtromxIntelligence/adcopilot-hubspot-plugin/issues,
or write to support@adcopilot.cloud.

To report a security problem, write to support@adcopilot.cloud rather than opening a public issue.

## Version

**0.1.3 (2026-12-21)**: wording only. The listing, this README, the `setup` command and the skills say exactly what can change: the HubSpot connector only reads your HubSpot account, and the AdCopilot connector the plugin also brings can make changes in your Google products when you ask, each proposed first. The skills and commands still only read. What the connectors do is unchanged.

**0.1.2 (2026-12-18)**: wording only. Sign in to `hs` first: this README, the `setup` command and the skills put the HubSpot connector first, and the `adcopilot` sign-in only if you also use Google Ads. `hubspot-google-join` says its Google Ads side needs that sign-in, and `hubspot-connect` says who can switch on a HubSpot account in AdCopilot. The older approval wording is gone. What the connectors do is unchanged.

**0.1.1 (2026-12-11)**: wording only. The skills and commands say in words where to go, instead of web addresses and commands to type; the links and install steps stay in this README and in the plugin's listing. The sentences and links the HubSpot connector sends are shown to you as text, and the skills no longer suggest adding another connector. What the plugin reads, the tools it uses, and what it never does did not change.

**0.1.0 (2026-12-08, written against AdCopilot v2.46.45, live since 2026-11-26)**: the first release. The `hs` connector at https://mcp.adcopilot.cloud/hubspot/mcp beside `adcopilot`, with ten tools, all read only: `hubspot_get_context` and nine reads of your HubSpot account, as counts and totals. Four skills, `hubspot-connect`, `hubspot-pipeline-by-source`, `hubspot-google-join` and `hubspot-tracking-check`, and two commands, `setup` and `pipeline`. HubSpot's help pages were read on 27 October 2026.

## Licence

MIT. See the LICENSE file.
