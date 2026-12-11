# windsor.ai free trial: Does it need a credit card, how much can you sync, and what happens on day 31? (Full plan and price table)

Windsor.ai runs a 30-day free trial that costs $0 and never asks for a card. For those 30 days you get 10 data sources, 15 accounts, 5 destination tasks, daily refreshes and 30 days of data history, with every connector and every destination unlocked. On day 31 the account steps down to the Forever Free plan (1 data source, 1 account, 5 destination tasks) with no charge and no shutdown.

Three limits decide whether 30 days is enough to judge the product: historical backfill, hourly scheduling and the 30-day history window. All three sit behind paid tiers, and none of them show up during signup.

> **Quick version:** most readers should start on the free trial and decide inside the 30 days. If you already know you need backfill, the cheapest paid entry is Basic at $19/month billed annually ($23 monthly). If you need hourly refreshes or more than three platforms, the next step is Standard at $99/month annually ($118 monthly). 👉 [Start the free trial without a card]({source_url})

## Every Windsor.ai plan at a glance

| Plan | Price (annual / monthly) | Data sources | Accounts | Destination tasks & refresh | Get started |
| --- | --- | --- | --- | --- | --- |
| Free (first 30 days) | $0 | 10 | 15 | 5, daily | [Start free](https://windsor.ai/pricing?fpr=li-353182) |
| Forever Free (day 31 onward) | $0 | 1 | 1 | 5, daily | [Start free](https://windsor.ai/pricing?fpr=li-353182) |
| Basic | $19 / $23 | 3 | 75 | 5, daily; each backfill uses one slot | [Choose Basic](https://windsor.ai/pricing?fpr=li-353182) |
| Standard | $99 / $118 | 7 | 75 | Unlimited, daily or hourly | [Choose Standard](https://windsor.ai/pricing?fpr=li-353182) |
| Plus | $249 / $299 | 10 | 200 | Unlimited, daily or hourly | [Choose Plus](https://windsor.ai/pricing?fpr=li-353182) |
| Professional | $499 / $598 | 14 | 500 | Unlimited, down to every 15 minutes | [Choose Professional](https://windsor.ai/pricing?fpr=li-353182) |
| Enterprise | Quote | Up to 200 | Up to 50,000 | Unlimited | [Request a quote](https://windsor.ai/pricing?fpr=li-353182) |

Annual billing saves up to 17% against monthly on every paid tier. Users are capped at one on the free plans and unlimited from Basic upward. Enterprise adds SSO, white-labeling, a dedicated account manager (English, Spanish, German or Italian), custom connector development, onboarding paperwork such as NDAs and DPAs, and the option to pay by invoice.

Every plan, including the free ones, includes all connectors and all destinations, external authentication (send a link so a client authorises their own account), the Windsor MCP server for querying data inside Claude or ChatGPT, live chat support and read/write actions such as pausing campaigns or changing budgets.

## What the 30-day trial actually includes

The trial is the full product on a capacity leash. Ten data sources, fifteen accounts, five destination tasks. Destination tasks refresh daily, and backfills are not part of the package.

A destination task is one scheduled sync that loads one table into a warehouse, a database, an S3 bucket or Google Sheets. BI syncs work differently: Looker Studio and Power BI pull data through BI syncs, which are unlimited on every plan and don't count against the five tasks. If all your reporting lives in Looker Studio, the five-task cap won't touch you.

Five tasks is also not five sources. One BigQuery task can carry a Google Ads table, a Meta table and a GA4 table if you build them as separate tasks, but each task is a separate count. Loading six tables into BigQuery on Basic means six tasks, which is one over the limit.

## Three things the trial doesn't include

### Backfill needs Basic or above

The documentation is explicit: backfilling data by years, months or weeks requires Basic or higher. On the free trial you pull from a rolling 30-day window. If your evaluation depends on comparing this quarter to the same quarter last year, you can't complete it on the trial alone.

There is a second wrinkle on Basic. Each backfill occupies one of the five scheduled sync slots. Pulling two years of Google Ads history while keeping three live daily tables running puts you at the ceiling of what $19 buys.

### Hourly refresh needs Standard or above

Daily is the only cadence on the trial, on Forever Free and on Basic. Hourly scheduling starts at Standard ($99 annual), and 15-minute refreshes start at Professional ($499 annual). For a weekly reporting workflow daily is fine. For pacing checks on a live paid campaign, a day-old number is decoration.

### History stops at 30 days

The free plans retrieve only the last 30 days. Paid tiers go up to 10 years of history, which matters if you're building a warehouse table you intend to keep.

👉 [Compare what Basic unlocks against the free trial](https://windsor.ai/pricing?fpr=li-353182)

## Day 31: what actually happens to your account

Nothing dramatic. The account downgrades automatically to Forever Free: one data source, one account, five destination tasks, no charge, no shutdown, no card on file to charge.

Data sources and accounts above the limit are paused, not deleted. You choose which one stays active, so if you connected Google Ads, Meta, GA4 and Shopify during the trial, you keep whichever single source you pick and the rest go dormant rather than disappearing. Reconnecting after an upgrade doesn't mean rebuilding from scratch.

You can also buy more time. Log in, click your email address on the main dashboard and select **Extend trial, refer friends!**. Copy the invite link or enter a friend's email and hit send. You get two extra weeks of trial capacity, and so does the person you refer.

That's worth doing before day 30 rather than after, since the extra two weeks extend the trial window rather than reactivating a downgraded account.

## Is 15 accounts enough? How Windsor counts

The unit that trips people up is "account", not "data source".

A data source is one platform connector. A Google Ads connection is one data source no matter how many client accounts hang under it. An account is one ID inside that source: one Google Ads customer account, one GA4 property, one Search Console site, one Shopify store, one Amazon marketplace, one Facebook page, one Instagram profile, or one selected tab in a Google Sheet.

Some counting rules that surprise people:

- Facebook Ads, Facebook Pages and Instagram are three separate data sources, not one social connection.
- A Google Ads manager account (MCC) doesn't count as an account. Each client account you select underneath it does. Twenty clients under one MCC equals twenty accounts.
- Each selected Google Sheets tab counts as an account. A four-tab reporting sheet eats four.
- Google Business Profile locations count in blocks of ten: ten locations equal one account.
- Destinations never count. Claude, ChatGPT, Looker Studio, Power BI and Google Sheets are all free of charge on any tier.
- Campaigns, fields, rows and reports don't count either.

Three practical shapes:

**A small in-house team.** Google Ads (one MCC with six client accounts), Meta ads (one ad account, one page, one Instagram profile) and one GA4 property. That's five data sources and ten accounts, comfortably inside 10 and 15 during the trial.

**An agency with three clients.** One MCC holding three client Google Ads accounts, three Meta ad accounts, three GA4 properties. Three data sources, nine accounts. Fits the trial, and still fits Basic's three sources and 75 accounts afterwards.

**A Sheets-heavy reporting setup.** Two platforms and eight tabs across the reporting workbook. Two data sources, ten accounts. Fine on the trial; on Forever Free you'd need to keep one source and one tab.

## Where the price jumps

Two numbers move you up a tier, and neither is spend.

**The fourth platform costs $80 a month more.** Basic allows three data sources at $19. Standard allows seven at $99. If you connect Google Ads, Meta and GA4 and then add Shopify, you're on Standard. That's the single most common upgrade trigger.

**The 76th account is more expensive than the fourth platform.** Basic and Standard share the same 75-account ceiling. A 76th account pushes you to Plus at $249 even if you only run three platforms, because the plans apply whichever limit you hit first.

Organic social catches people out for the same reason. Facebook Pages and Instagram each consume a data source on top of Facebook Ads, so a brand that reports on paid plus organic social is already at three sources before it connects Analytics.

Four shapes and where they land, priced annually:

| Setup | Plan | Annual price |
| --- | --- | --- |
| Small business, 3 platforms, 3 accounts | Basic | $19 |
| Ecommerce brand, 5 platforms, 5 accounts | Standard | $99 |
| Agency, 4 platforms, 80 accounts | Plus | $249 |
| Brand testing 8 new channels, 8 accounts | Plus | $249 |

The fourth row is the one to think about. Ten data sources on Plus at $249 exists for teams that keep bolting on channels. If you add a platform every quarter, budget for Plus from the start rather than upgrading three times.

## Billing details that catch people later

Subscriptions are billed in advance and renew automatically. Monthly plans bill the coming 30 days; annual plans bill the coming 12 months in one go.

Upgrades and downgrades are prorated. Windsor's own example: you're on the $23 monthly Basic plan and upgrade to the $118 monthly Standard plan on 16 June. You get $11.50 back for the unused half of Basic, are charged $59.00 for the remaining half month of Standard, and pay $47.50 that day. From the next cycle you pay the full $118.

Downgrades take effect immediately and cost nothing at the moment you make the change. Unused time becomes account credit that pays future invoices. If you want your current limits to run to the end of the cycle, downgrade just before the renewal date.

There is no pause option. On annual billing, cancelling stops the next renewal but doesn't refund the remaining months. On monthly, the account stays live until the current period ends. Time a switch to your renewal date if you're evaluating alternatives.

Payment runs through Stripe and takes Visa, Mastercard and American Express. Manual invoicing and custom vendor onboarding are Enterprise only. Failed charges are retried automatically up to eight times within 30 days.

One administrative detail: when you subscribe, use the same email address you registered with on onboard.windsor.ai, or the subscription won't attach to the right account.

## Two technical limits worth knowing before you connect anything

The API allows 600 requests per minute and 10,000 per day. Going over returns a 429, and the response headers tell you how much quota is left and when it resets. Standard ad reporting never gets close; a custom script looping through dozens of queries might.

Query previews are cached and refresh every six hours. If you change a campaign and want to see it in the preview table straight away, hit **Clear Cache** in the app rather than waiting.

On security: Windsor.ai is GDPR compliant, holds SOC 2 Type II from an independent audit, and runs its servers in Germany. 👉 [See the current plan limits and prices](https://windsor.ai/pricing?fpr=li-353182)

## Which plan to pick

Only one or two platforms, under 15 accounts, no need for backfill or hourly data: stay on the free trial and then Forever Free. You'll never be charged.

Three or four platforms, still under 75 accounts, and you want history pulled in: Basic at $19 monthly-equivalent on annual billing. Add $80 a month and you're on Standard, which also buys hourly refreshes and unlimited destination tasks.

More than three platforms, or hourly refreshes matter: Standard at $99 annual. This is the tier most reporting teams end up on, because the source cap rather than the account cap usually bites first.

Between 76 and 200 accounts, or eight or more platforms: Plus at $249 annual.

Agency work with dozens of client accounts that change every month: Professional at $499 annual, mainly for auto-add all accounts and 15-minute syncs.

SSO, white-labeling or payment by invoice: Enterprise, quote only.

Two things to confirm before you pay: that you're using the same email address as your onboard.windsor.ai registration, and that you're comfortable with annual billing not being refundable mid-term. If either is uncertain, start monthly at $23 on Basic or $118 on Standard and switch to annual once the setup is proven.

👉 [Start the 30-day trial, or pick a paid plan from $19/month](https://windsor.ai/pricing?fpr=li-353182)
