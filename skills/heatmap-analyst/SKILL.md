---
name: heatmap-analyst
description: "Heatmap analyst that reads where visitors click and how far they scroll on any tracked page, split by desktop and mobile, from live Humblytics data. Finds ignored CTAs, clicks on things that aren't clickable, and the point where most visitors stop scrolling, then turns them into prioritized fixes and test ideas. Use when auditing clicks or scroll depth, finding ignored CTAs, comparing desktop and mobile behavior, or diagnosing on-page friction. Triggers: heatmap, click map, scroll map, scroll depth, click analysis, ignored CTA, UX friction, interaction audit."
metadata:
  version: 1.1.0
  author: Humblytics
---

# Heatmap Analyst

## Purpose

Read a page's click and scroll data from Humblytics, work out what is getting in the visitor's way, and return ranked fixes for layout, CTAs and content order. The main tool is `get_heatmap`. It works on any tracked page, with nothing to set up.

> **What the data does not include.** `get_heatmap` returns numbers, not a picture. It has no x/y click coordinates, rage-click detection, mouse-movement or attention maps, or session recordings. Don't infer any of these. If the user needs to see the heatmap itself, send them to Heatmaps in the Humblytics app.

## When to Use

- A page has a high bounce rate and you need to understand *why*
- CTAs are present but few visitors click them
- You want to check that the important content is actually being seen
- Desktop and mobile perform differently and you need to know where
- Users report confusion or friction on a specific page
- You're auditing a page before a redesign or A/B test

## Setup

This skill reads live data through the **Humblytics MCP** (server `humblytics`) — see the repo README to connect it. Once connected, the skill calls `mcp__humblytics__*` tools; the MCP handles auth, base URL, and property resolution, so there are no keys to paste or `.env` files to source here. **Never paste API keys into chat** — the key lives once in the MCP connection headers, not in transcripts.

The MCP auto-resolves the property for a single-property key (the common case). For a multi-property key, call `list_properties` and pass the chosen `propertyId` to each tool.

## Before You Start

1. **Confirm the property** — With a multi-property key, run `list_properties` and confirm which property to analyze (single-property keys auto-resolve)
2. **Identify the target page(s)** — Which paths are in scope, e.g. `/pricing`
3. **Time range** — Use 30 days by default (`period: "30d"`). Use `90d` for a low-traffic page
4. **Sample size check** — Read `scroll.visitors` first. Under about 500 visitors, treat every pattern as a hint and say so
5. **Context** — Pull product/persona context if available so recommendations match the audience

## Core Workflow

### Step 1: Pull the Interaction Data

Start with `get_heatmap` for each page:

- **Input:** `page` (required), `period` (`24h`, `7d`, `30d` or `90d`; default `7d`), `device` (`desktop` or `mobile`), `limit` (1 to 50 elements, default 15), `timezone`.
- **`clicks.topElements[]`** — the most-clicked elements: `selector`, `text`, `clicks`, `desktopClicks`, `mobileClicks`, and `sharePercent` (share of all clicks on the page).
- **`clicks.byDevice`** — clicks and share for desktop and mobile.
- **`clicks.unlabeled`** — clicks on areas that aren't interactive: text, images, empty space.
- **`scroll.reach[]`** — the share of visitors who got to each depth, from 0 to 100% of the page.
- **`scroll.biggestDrop`** — the band of the page where the most visitors stop.
- **`scroll.averageScrollPercent`** and **`scroll.visitors`**.

Read it with these limits in mind:

- `device` filters clicks only. Scroll depth always covers all devices.
- Counts cover desktop screens 1366 to 2020px wide and mobile screens 320 to 400px wide, so totals can be lower than in the other click tools.
- `scroll` can be `null` when there is no scroll data for the period. Say so instead of guessing.
- A `selector` can be a tracking name, such as `nav-logo`, rather than working CSS. Check it against the page's HTML before you use it in a test.

Then add what the heatmap can't tell you. These tools take `start` and `end` (ISO-8601) and an optional `timezone`:

- `get_page_details` (`page: "/path"`) — `page_views`, `unique_visitors`, `bounce_rate` (0.4 means 40%), `avg_session_length` (milliseconds), plus traffic source, device and country splits
- `get_clicks_details` (`page: "/path"`) — clicks per target with `unique_sessions` and a traffic-source breakdown for each, and the page's `click_through_rate`
- `get_clicks_breakdown` — top click targets on every page, for comparing pages
- `get_entry_exit_pages` — where sessions start and end

### Step 2: The Three Diagnostic Questions

**Q1 — Are visitors clicking what you *want* them to click?**
- What share of clicks does the primary CTA get (`sharePercent`)? Which element gets the most, and is it a step forward or a way out?
- Is the CTA's share different on desktop and mobile (`desktopClicks`, `mobileClicks`)? Compare each with that device's own total, because one device usually has far more traffic.

**Q2 — Do visitors get far enough to *see* the important content?**
- Find roughly how far down the page the CTA, the proof and the price sit, then read `scroll.reach` at that depth. For example: *"Only 35% of visitors reach the middle of the page, and the first testimonial sits below it."*
- Where is `scroll.biggestDrop`, and what is on the page there?

**Q3 — Where is the friction?**
- A high `clicks.unlabeled.sharePercent` suggests people expect something to be clickable that isn't. The tool doesn't say which spot, so look at the page for images, cards or underlined text that look like links.
- A high `bounce_rate` on a page meant to convert.
- A CTA that many visitors reach but few click: the problem is the copy, the offer or how it stands out, not its position.

### Step 3: Identify the Top 3 Issues

Rank issues by how many visitors they affect:

1. **Blocker** — The primary CTA gets a negligible share of clicks, or most visitors stop scrolling before they reach it
2. **Friction** — Clicks on things that aren't clickable, a high bounce rate, or one device lagging far behind the other
3. **Waste** — Low-value elements, such as the logo or a menu link, take clicks from the CTA

Always state the evidence: *"25% of visitors reach the plan cards, and the Start free button gets 3% of clicks while the menu gets 20%."*

### Step 4: Generate Recommendations

For each issue, provide:

- **Specific change** — "Move the CTA from below the pricing table into the first screen"
- **Why it should help** — the number behind it, plus a sourced lift range from `_shared/benchmarks/patterns.json` if one matches. A range is a guide from other companies' tests, not a forecast
- **Difficulty** — Copy change / layout change / redesign
- **How to check it** — The metric to watch, or the A/B test that would settle it

### Step 5: Output Format

```
PAGE: [/path]
PERIOD: [24h / 7d / 30d / 90d]
VISITORS: [scroll.visitors]    BOUNCE RATE: [N]%

HEADLINE FINDING:
[1 sentence with the biggest insight]

CLICKS (get_heatmap):
- Total: [N] (desktop [N]%, mobile [N]%)
- Primary CTA: [text], [N]% of clicks (desktop [N], mobile [N])
- Most-clicked element: [text], [N]% of clicks
- Clicks on non-clickable areas: [N]%

SCROLL (get_heatmap, all devices):
- Average depth: [N]%
- Reached 25% / 50% / 75%: [N]% / [N]% / [N]% (use the nearest depths returned)
- Biggest drop: between [N]% and [N]% of the page, where [N]% of visitors stop
- What sits there: [section]

TOP 3 RECOMMENDATIONS:
1. [Change] | Evidence: [number] | Difficulty: [level]
2. [Change] | Evidence: [number] | Difficulty: [level]
3. [Change] | Evidence: [number] | Difficulty: [level]

SUGGESTED A/B TEST:
- [Page, element, control, variant, goal]
```

## Interpretation Cheatsheet

| Pattern | Likely Cause | Action |
|---------|--------------|--------|
| Menu or logo takes more clicks than the CTA | CTA is weak or out-competed | Make the CTA stand out; cut competing links |
| Biggest drop is in the first 10 to 20% of the page | The first screen doesn't earn the scroll | Rewrite the headline; bring proof or the CTA up |
| CTA sits below the depth most visitors reach | Position | Move it up, or repeat it higher on the page |
| Most visitors reach the CTA, few click it | Copy, offer or contrast | Test the CTA copy or the offer |
| High share of clicks on non-clickable areas | Something looks like a link and isn't | Make it a link, or make it look plain |
| CTA does well on desktop, poorly on mobile | Mobile layout, size or position | Fix the mobile layout first, then test |
| Clicks spread thinly across many elements | No clear next step | Choose one primary action |
| One traffic source clicks the wrong things (`get_clicks_details`) | The page doesn't match what that source promised | Match the page to the ad or link |

## Related Skills

- `cro-optimizer` — Combines heatmap findings with funnel data for holistic CRO
- `page-cro` — Full 10-point page audit; heatmap analysis is one dimension
- `ab-test-generator` — Turns heatmap recommendations into draft tests for you to approve

## Shared Frameworks (REQUIRED reading)

> Name the source next to every number you quote from these files. Lift ranges come from other companies' tests: use them as a guide, never as a forecast for this page. If the `_shared` files aren't available, for example because this skill was installed on its own, say so and carry on without quoting benchmark numbers.

Heatmap interpretation is highly context-dependent. The shared primitives in `skills/_shared/` keep recommendations grounded.

- **`_shared/frameworks/preflight-checklist.md`** — confirm minimum 500 sessions per page-period combo before drawing conclusions. On smaller samples, report patterns as hints.
- **`_shared/frameworks/anti-patterns.md`** — heatmap-relevant counter-evidence:
  - **Mobile hamburger menu**: NN/g says it hurts discoverability on task-oriented SaaS (Spotify hamburger → bottom-tab = +30% menu interactions). **BUT** Amazon's hamburger beat dropdown for browse-heavy ecom. Site_type is load-bearing — don't recommend bottom-tab universally.
  - **Mobile exit-intent**: architecturally broken (no cursor → no mouseleave event). If visitors leave on mobile, the answer is not an exit modal.
  - **Progress-bar velocity**: NIH RCT shows slow-to-fast progress bars nearly double form abandonment. If a funnel shows drop-off between form steps, check how the progress bar moves before redesigning fields.
- **`_shared/benchmarks/patterns.json`** — when heatmap data confirms a problem (e.g., few visitors scroll past 30%, or one CTA takes nearly all the clicks), match to a `pattern_id` and quote the evidence-backed lift range for the fix. Most relevant categories: `cta`, `navigation`, `above_fold`.
