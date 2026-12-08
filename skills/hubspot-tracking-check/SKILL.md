---
name: hubspot-tracking-check
description: Check whether HubSpot is capturing the customer's Google Ads traffic - how many paid-search contacts carry a Google ad click id and how many deals carry a recorded source, as counts and shares - and walk them through what only HubSpot's own screens show, auto-tracking and the conversion events HubSpot sends to Google Ads. Use when the user asks whether HubSpot tracks their Google Ads, why paid-search deals or leads look low or have no campaign, whether click ids are captured, or which conversion events HubSpot syncs to Google Ads.
---

# Is HubSpot capturing Google Ads traffic?

The customer wants to know whether HubSpot records their Google Ads visits well
enough to report on. Part of the answer is a read from the HubSpot connector (the
`hs` entry); the rest is on HubSpot's own screens, which no API reads.

## First answer

In your first answer in this conversation, say this once, as written, before
anything else:

> Today this plugin reads the HubSpot account you connect, read only, as counts and totals: closed-won revenue, the open pipeline and form conversions by the traffic source HubSpot recorded, closed-won revenue day by day, new contacts and the lifecycle funnel from every source and from paid search alone, whether HubSpot captures the Google ad click id on paid-search contacts, and new leads by stage where your HubSpot plan has them. It never returns a person's name, an email, a phone number, a deal or company name or a click id. It sets HubSpot's figures beside your Google Ads spend, each named with its own source, and gives a revenue-to-spend ratio for reporting only. It changes nothing in HubSpot or in Google Ads.

Do not repeat it in later answers unless they ask what this plugin can do.

## Start

Call `hubspot_get_context` first, with
`source: "claude-plugin/adcopilot-hubspot/0.1.0"`. Send `source` exactly as
written. This plugin schedules nothing. In a run started by a scheduled task with
nobody there to answer, send `source: "claude-scheduled"` instead and change
nothing. Unless its `next_step` is `ready`, use the `hubspot-connect` skill's step for
that code and read nothing more: give no HubSpot figure you did not read.

## What to read

`hubspot_tracking_health`, once, for the period (the last 30 days in the HubSpot
account's time zone unless the customer names one). It counts it as one
operation. It gives:

- of the contacts created whose original source HubSpot records as paid search,
  how many carry a Google ad click id and how many do not, with the share;
- of the deals created, how many carry a recorded traffic source and how many do
  not, with the share.

Counts and shares only: a click id's value is never read or returned, and you
never ask for one.

## How to read the result

- Say each count and share as HubSpot recorded it, with the period, and name
  HubSpot as the source. Never call it a measurement of AdCopilot's.
- A low share of paid-search contacts with a click id can mean Google Ads
  auto-tagging is off, or that many paid-search contacts came from another search
  ad network, whose clicks carry no Google click id: pass on `click_id_note`. A low share of deals with a source means many
  deals were created without a contact's visit behind them, or by hand or import.
  Say what the figures show, and no more.
- The source is HubSpot's own record of each contact's visit (a deal carries its contact's), and people can edit it by hand; contacts imported or created through HubSpot's API land in offline sources. Say so when you quote a source, and never call it a measurement.
- Pass `ai_notice` on to the customer with your answer, in full or in your own words, every time you answer from a HubSpot result.

## What only HubSpot's screens show

There is no API for HubSpot's ads tool, so AdCopilot cannot read these. Ask the
customer to open them, and to tell you what they see. From HubSpot's help pages,
read 27 October 2026:

- **Auto-tracking.** In HubSpot, click the settings icon, then in the left
  sidebar Marketing, then Ads, and check that the Google Ads account is listed
  there with its Auto tracking switch on. HubSpot tracks
  Google Ads by adding a tracking template to each campaign, which also shows in
  Google Ads' change history. HubSpot counts only clicks made after auto-tracking
  was switched on.
- **Your own tracking at ad group or ad level.** HubSpot's template does not
  override tracking parameters set at ad group or ad level, so HubSpot cannot
  track those ads. A change of AdCopilot's to a tracking template or URL suffix
  can have the same effect: say so before any such change is proposed.
- **Renamed campaigns.** A Google Ads campaign renamed after auto-tracking began
  keeps its old name in HubSpot's tracking until someone updates it.
- **Conversion events.** In HubSpot, open Marketing, then Ads, then Events, to see
  which lifecycle-stage or form events HubSpot sends to Google Ads. HubSpot sends
  lifecycle-stage events with a fixed value, not the deal's amount.

HubSpot's own help pages, "Track and report on your Google ads in HubSpot", "Ad
tracking in HubSpot" and "Create and sync ad conversion events with your Google
Ads account", say the same, read 27 October 2026. HubSpot can change its screens:
if the customer cannot find one, send them to those pages by name in HubSpot's
Knowledge Base rather than guessing a path.

For record-level work, such as one deal, one contact or a note, the customer can add HubSpot's own connector to their AI client beside this one. This plugin never calls HubSpot's connector and never passes it anything.

## Never

- Never save a figure, or anything read from HubSpot, into AdCopilot: no session note and no profile field. Never pass one to another tool: not to `save_org_context`, not to `sheets_export`, and not to a Google Ads, Analytics, Search Console or Tag Manager tool. Answer the customer from them here.
- Never ask for, accept or repeat a click id, an email or any other contact detail.
- Never give a link from memory.

## Changes

This skill changes nothing in HubSpot or in Google Ads: it calls only tools
that read, and it deletes nothing. Every change is proposed first, with what it changes and how to
undo it, and is applied only after the customer's explicit yes in this
conversation; this skill proposes none. Changes in HubSpot's own screens are the
customer's to make there.

## What this cannot see

HubSpot's ads settings, its conversion events, the tracking template on each
Google Ads campaign, and single contacts or deals. Say which of these mattered to
the answer.

## What is next

Close with one next step: the `hubspot-google-join` skill once tracking looks
sound, or the one HubSpot screen above that the figures point to.
