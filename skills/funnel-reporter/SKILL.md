---
name: funnel-reporter
description: "End-to-end SaaS funnel reporting from live Humblytics data. Reports on traffic sources, page performance, signups and conversions, plus trials and revenue when a source such as Stripe is connected. Use when checking funnel metrics, building reports, analyzing traffic trends, or reviewing weekly/monthly marketing performance. Triggers: funnel report, traffic report, analytics report, weekly metrics, monthly report, dashboard, KPIs."
metadata:
  version: 1.0.0
  author: Humblytics
---

# Funnel Reporter

## Purpose

Pull live analytics data from Humblytics to generate comprehensive funnel reports. Covers the full journey from traffic acquisition through conversion and retention. Designed for SaaS businesses that need regular reporting on marketing and product metrics.

## When to Use

- Generating weekly or monthly marketing performance reports
- Analyzing traffic trends and source attribution
- Reporting on signup and trial-to-paid conversion rates
- Identifying changes in funnel performance over time
- Preparing board or stakeholder updates with marketing metrics
- Comparing period-over-period performance

## Connection

Live data comes from the **Humblytics MCP** (server `humblytics`). The skill calls `mcp__humblytics__*` tools — the MCP handles auth, base URL, and property resolution. Connect it once per the repo README; never paste API keys into chat. The API key lives in the MCP connection headers, set at connect time.

Property: for a single-property key the MCP auto-resolves the property. For a multi-property key, call `list_properties` and pass `propertyId` to each tool.

## Before You Start

1. **Confirm the property** — Which Humblytics property to report on (call `list_properties` if the key covers more than one)
2. **Define the time period** — This week, last 30 days, month-over-month, quarter, custom range
3. **Identify the audience** — Is this for the team, leadership, investors? This shapes detail level and framing.
4. **Check for comparison period** — Most useful reports compare current vs previous period
5. **Understand the funnel steps** — Confirm the key conversion events tracked in Humblytics
6. **Look for context** — Check project docs for business model, pricing, and target metrics

## Core Workflow

### Step 1: Pull Traffic Data

Retrieve top-of-funnel metrics via the Humblytics MCP traffic tools. They take `start` and `end` (ISO 8601), an optional `timezone` (IANA, default UTC), and `granularity` (`hour`/`day`/`month`) for time-series. Avoid `granularity=week` on `get_traffic_trends`: its buckets come back as zero even when the total is right (last seen December 2026). Use `day` and add the days up into weeks. Page views add up; unique visitors don't, so take weekly uniques from `get_traffic_summary` for that week.

**MCP tools:**
- `get_traffic_summary` — Aggregate metrics (`page_views`, `total_sessions`, `unique_visitors`, `bounce_rate` as a decimal, `avg_session_duration` in seconds)
- `get_traffic_trends` — Timeseries pageviews & unique visitors (use `granularity=day`)
- `get_pages_breakdown` — Page-level performance: views, visitors, average scroll, bounce rate
- `get_traffic_breakdown` — UTM source/medium/campaign + device + location dimensions, all from the same tool
- `get_entry_exit_pages` — Top entry and exit pages

**Key traffic metrics to pull:**
- Total sessions and unique visitors
- Page views and pages per session
- Average session duration
- Bounce rate

### Step 2: Analyze Traffic Sources

Break down where traffic is coming from:

| Source | Sessions | % of Total | Bounce Rate | Conv Rate | Trend |
|--------|----------|-----------|-------------|-----------|-------|
| Organic Search | — | — | — | — | up/down/flat |
| Direct | — | — | — | — | — |
| Paid Search | — | — | — | — | — |
| Paid Social | — | — | — | — | — |
| Organic Social | — | — | — | — | — |
| Referral | — | — | — | — | — |
| Email | — | — | — | — | — |

Flag any source with:
- Significant volume change (>20% vs previous period)
- Unusually high or low conversion rate
- High bounce rate (>70%) suggesting poor targeting or landing page mismatch

### Step 3: Page Performance

Identify top-performing and underperforming pages:

**Top pages by traffic** — Which pages attract the most visitors?
**Top pages by conversion** — Which pages drive the most signups/purchases?
**Highest bounce rate pages** — Where are people leaving immediately?
**Lowest engagement pages** — Short time-on-page, low scroll depth

For key landing pages, report:
- Sessions, bounce rate, avg time on page
- Conversion rate and total conversions
- Period-over-period change

### Step 4: Funnel Step Analysis

Pull the on-site steps with `query_funnel` (`steps: [{ page: "/" }, { page: "/pricing" }, ...]`, `mode: "sequential"`). `list_saved_funnels` shows the funnels the team already keeps. Each step's `conversion_rate` is measured from the **first** step; `drop_off_rate` is the share lost before the next one. Activation, paid and retained counts come from your product or billing data, not from page visits.

Map the full conversion funnel with data (example numbers):

```
Visitors → Signups → Activated → Trial → Paid → Retained

  10,000 → 500 → 300 → 200 → 80 → 65
         5.0%  60.0%  66.7%  40.0%  81.3%
```

For each transition, report:
- **Volume**: How many users at each step
- **Conversion rate**: Percentage moving to next step
- **Period comparison**: How this compares to the previous period
- **Trend**: Improving, declining, or stable

### Step 5: Conversion Events

Pull conversion data from the form and click tools:

- `get_forms_breakdown` — All form submissions across pages
- `get_forms_details` (pass `page: "/path"`) — Submissions for each form on a page. Divide by the page's visitors for a rate
- `get_clicks_breakdown` — Click data with top targets across all pages
- `get_clicks_details` (pass `page: "/path"`) — Clicks on a specific page with UTM attribution

Report on:
- Signup completions (`get_forms_breakdown` filtered to signup pages)
- CTA clicks (`get_clicks_details` by page and CTA target)
- Form submissions (`get_forms_breakdown`)
- Pricing page views (`get_page_details` with `page: "/pricing"`)
- Trials and purchases (`get_ads_attribution` for paid campaigns when a revenue source is connected; the billing tool for all of them). A form submission is not proof of a trial or a payment

### Step 5.5: Attach Paid Attribution (when reporting paid channels)

If the report needs to surface paid-channel performance, ROAS, or revenue-by-campaign, enrich the funnel with the `get_ads_attribution` tool (pass `startDate` and `endDate` as `YYYY-MM-DD`):

- `get_ads_attribution` — per-campaign attribution rows

Returns per-campaign rows with `spend`, `impressions`, `clicks`, `sessions` (always populated) plus `revenue`, `revenue_conversions`, `roas`, `trial_count` (from a connected revenue source such as Stripe), and `unmatched_ad_campaigns` (UTM hygiene gaps) / `unmatched_utm_campaigns` (organic/email traffic).

Read `data_availability` before you report trials or revenue. `null` means the number isn't available, usually because nothing is connected: say "not connected", never "0". A `0` means the source is connected and nothing matched.

Pair with `get_traffic_breakdown` source data to build a paid-vs-organic split (spend/sessions only).

For raw connector metadata (ad accounts, daily insights, ad creative), use the meta/google MCP tools — `list_meta_connections`, `get_meta_daily_insights`, `list_google_ads_connections`, and related — see `revenue-attributor` for the full workflow.

### Step 6: Period-over-Period Comparison

Always compare against the previous period (week-over-week or month-over-month):

| Metric | This Period | Last Period | Change | Trend |
|--------|------------|-------------|--------|-------|
| Sessions | — | — | +X% | — |
| Signups | — | — | +X% | — |
| Conversion Rate | — | — | +X pp | — |
| Bounce Rate | — | — | -X pp | — |

Highlight:
- Metrics that improved significantly (celebrate wins)
- Metrics that declined (flag for investigation)
- Metrics that are flat but should be growing (stagnation risk)

### Step 7: Insights and Recommendations

Do not just present data — interpret it:

**The Report Summary Structure:**

1. **Executive Summary** (3 sentences max)
   - Overall funnel health: healthy / needs attention / critical
   - Biggest win this period
   - Biggest concern this period

2. **Key Metrics Table** — The 5-8 most important numbers

3. **Traffic Analysis** — Sources, trends, notable changes

4. **Funnel Performance** — Step-by-step with conversion rates

5. **Page Performance** — Top and bottom performers

6. **Insights** (3-5 bullets)
   - What changed and why
   - What is working well
   - What needs attention

7. **Recommended Actions** (3 bullets)
   - One quick win
   - One strategic initiative
   - One thing to investigate further

## Report Templates

### Weekly Report (concise)
- Executive summary (3 lines)
- Key metrics table (5 numbers)
- Top 3 insights
- Top 3 actions

### Monthly Report (comprehensive)
- Executive summary
- Full traffic analysis with source breakdown
- Complete funnel with step-by-step conversion rates
- Page-level performance (top 10 pages)
- Channel-by-channel breakdown
- Month-over-month trends
- Insights and strategic recommendations

### Board/Stakeholder Report (high-level)
- 3 headline metrics (traffic, signups, revenue)
- Trend arrows and period comparison
- One paragraph narrative
- Strategic outlook

## Metric Benchmarks (SaaS)

These come from `_shared/benchmarks/baselines.json`. Each row there names its source: quote it with the number.

| Metric | Lower quarter | Median | Top quarter |
|--------|---------------|--------|-------------|
| SaaS landing page conversion | 2% | 3.5% | 11.5% (well-optimized pages) |
| SaaS demo requests | 1% | 2% | 3% |
| Trial-to-paid, no card up front | 4% | 10% | 15% |
| Trial-to-paid, card up front | n/a | 30% | 60% |
| Freemium-to-paid | 2% | 5% | 9% |

For bounce rate, activation and churn there is no sourced benchmark here. Compare them with the site's own previous period.

## Related Skills

- **cro-optimizer** — Take report findings and turn them into optimization actions
- **ab-test-generator** — Create tests based on underperforming pages or steps
- **marketing-strategist** — Use report data to inform strategic planning
- **page-cro** — Deep-dive into specific underperforming pages

## Shared Frameworks (REQUIRED reading)

> Name the source next to every number you quote from these files. Lift ranges come from other companies' tests: use them as a guide, never as a forecast for this page. If the `_shared` files aren't available, for example because this skill was installed on its own, say so and carry on without quoting benchmark numbers.

Two primitives are load-bearing for this skill. Without them, funnel reports fall back to flagging the highest-percentage drop and quoting raw decimals — both of which mislead.

- **`_shared/frameworks/largest-leak-first.md`** — rank funnel steps by **absolute people lost**, not percentage drop. A 10% drop on 10,000 visitors (1,000 lost) outranks a 50% drop on 100 visitors (50 lost) by 20×. Compute `absolute_loss_per_step = step_in - step_out` first; only sort by percentage as a secondary view. This often inverts the priority order.

- **`_shared/frameworks/percentile-framing.md`** — replace "your trial-to-paid CVR is low" with "your trial-to-paid rate is 7%. For trials without a card, the median is 10% and the top quarter reaches 15% (ChartMogul, OpenView and Sixteen Ventures, 2024)." Use the bands in `_shared/benchmarks/baselines.json`:
  - All sites desktop: p50 = 3.82% CVR
  - All sites mobile: p50 = 1.32% CVR (~3× desktop gap)
  - B2B SaaS pricing page: p50 = 3.8% CVR (well-optimized pages: 8–12%)
  - Ecommerce checkout fields: p50 = 11.3 fields (Baymard optimum = 8)

- **`_shared/frameworks/preflight-checklist.md`** — confirm time range and traffic volume *before* the report. Funnel diagnostics on <500 sessions are noise, not signal — flag rather than pretend the percentages are meaningful.

- **`_shared/benchmarks/baselines.json`** — full vertical baselines library. Cite the row's own `source` and `year` on every comparison.

If the library has no row for a metric, say there is no reliable benchmark and compare with the site's own history.
