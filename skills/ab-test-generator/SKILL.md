---
name: ab-test-generator
description: "Reads page analytics, clicks and scroll depth from Humblytics, generates A/B test hypotheses with element selectors, and drafts no-code split tests via the Humblytics MCP for you to approve before they go live. Use when creating A/B tests, split tests, multivariate tests, or when you need to test headlines, CTAs, layouts, or pricing. Triggers: A/B test, split test, experiment, test hypothesis, launch test, variant."
metadata:
  version: 1.0.0
  author: Humblytics
---

# A/B Test Generator

## Purpose

Generate data-driven A/B test configurations from Humblytics analytics and heatmap data. This skill creates complete test definitions including hypotheses, variant specifications with CSS/element selectors, success metrics, sample size requirements, and can create the test as a draft through the Humblytics MCP. A person approves it before any visitor sees it.

Live data comes from the Humblytics MCP (server `humblytics`) — read tools like `get_page_details`, `get_heatmap`, and `get_split_test_recommendations`, and write tools like `create_split_test`, `activate_split_test`, `update_split_test`, and `stop_split_test`.

## When to Use

- Creating A/B tests from conversion data or heatmap insights
- Generating test hypotheses for a specific page or funnel step
- Creating no-code split tests via the Humblytics MCP, then launching them once approved
- Calculating required sample size and test duration
- Planning tests with several variants
- Reviewing and iterating on existing test results

## Setup

This skill calls the Humblytics MCP (server `humblytics`) for all live data and test launches — connect it once and the MCP handles auth, base URL, and property resolution. See the repo README for connection steps. The skill then calls `mcp__humblytics__*` tools directly; there is no per-run key to export.

Keep the security ethos: **never paste API keys directly into chat** and never commit a `.env` — the key now lives in the MCP connection headers, set once. For a single-property key the MCP auto-resolves the property; for a multi-property key call `list_properties` and pass the `propertyId` you want.

## Before You Start

1. **Confirm property and page** — Which page URL to test (the MCP resolves the property; use `list_properties` only for multi-property keys)
2. **Pull current data** — Retrieve page analytics, clicks and scroll depth, and the current conversion rate via the MCP
3. **Check existing tests** — Look for any running tests to avoid conflicts (`list_split_tests`)
4. **Understand the goal** — What is the primary conversion action on this page?
5. **Verify traffic volume** — Ensure enough traffic for statistical significance within a reasonable timeframe
6. **Check for context** — Look for product briefs, AGENTS.md, or existing CRO documents that inform test direction

## Core Workflow

### Step 1: Gather Page Intelligence

Pull data from Humblytics:

- **Page analytics**: Traffic volume, bounce rate, time on page, average scroll
- **Heatmap data**: Which elements get clicked, how far visitors scroll, and where most of them stop
- **Conversions**: CTA clicks and form submissions
- **Device split**: Mobile vs desktop differences
- **Source split**: Where this page's traffic comes from

MCP tools (the date-range tools take `start` and `end` (ISO-8601), and an optional `timezone`):
- `get_heatmap` (page param, optional `period` of `24h`, `7d`, `30d` or `90d`) — Clicks per element with a desktop/mobile split, clicks on areas that aren't clickable, and the share of visitors who reach each depth of the page. No dates needed
- `get_page_details` (page param) — Traffic, bounce rate and average scroll for one page, split by UTM, device and country
- `get_clicks_details` (page param) — Clicks per element with the traffic source of each
- `get_forms_details` (page param) — Form submissions on that page. Divide by the page's visitors for a conversion rate
- `list_split_tests` — List existing tests. Optionally filter by status (`draft`/`active`/`complete`)
- `get_split_test_recommendations` — Test ideas drafted from the page's own data, each with a `confidence_score`

### Step 2: Identify Test Opportunities

Analyze the data for signals:

**High-value signals from heatmaps:**
- A high share of clicks on areas that aren't clickable (`clicks.unlabeled`) — make them links or remove the confusion
- Most visitors stop before the CTA or the proof (`scroll.reach`, `scroll.biggestDrop`) — move it up
- Many visitors reach the CTA but few click it — copy, offer, or contrast issue
- The menu or logo takes more clicks than the CTA — too many ways out
- The CTA's share of clicks is much lower on one device — fix that layout first

**High-value signals from analytics:**
- High bounce rate from specific sources — message mismatch
- Mobile conversion significantly lower than desktop — responsive layout issue
- High time-on-page but low conversion — users are interested but not persuaded
- Low time-on-page and low conversion — page fails to engage

### Step 3: Formulate Hypotheses

For each opportunity, create a structured hypothesis:

```
Test Name: [descriptive-slug]
Page: [URL]
Hypothesis: IF we [specific change], THEN [primary metric] will [direction]
            BECAUSE [evidence from data]

Control: [current state description]
Variant: [proposed change description]

Primary Metric: [conversion event or goal]
Secondary Metrics: [engagement metrics to monitor]

Element Selector: [CSS selector for the element to modify]
Change Type: [text | css | html | image | delete | duplicate | redirect]
```

### Step 4: Calculate Sample Size and Duration

For each test, calculate statistical requirements:

**Inputs needed:**
- Baseline conversion rate (from current analytics)
- Minimum detectable effect (MDE) — typically 10-20% relative lift
- Statistical significance level — default 95%
- Statistical power — default 80%

**Sample size formula (per variant):**
```
n = (Z_alpha/2 + Z_beta)^2 * (p1(1-p1) + p2(1-p2)) / (p2 - p1)^2
```

**Duration estimate:**
```
Days = (n * number_of_variants) / daily_traffic_to_page
```

Present this clearly:
- Required sample per variant
- Total sample needed
- Estimated days to reach that sample at current traffic
- Recommendation: proceed, increase traffic first, or test a larger change

### Step 5: Define Test Configuration

Create the test spec and pass it as the `create_split_test` tool input. The result is a **draft**: no visitor sees it until the person approves it in Step 6.

A test that changes elements on the page (`type: "nocode"`):

```json
{
  "name": "pricing-hero-cta-copy",
  "page": "/pricing",
  "type": "nocode",
  "goal": "form_submissions",
  "auto_stop_days": 30,
  "variants": [
    {
      "label": "Variant B: new CTA copy",
      "changes": [
        { "selector": "#hero-cta", "op": "text", "value": "See Your Analytics" }
      ]
    }
  ]
}
```

A test that sends visitors to a different page (`type: "redirect"`) uses `url` instead of `changes`:

```json
{ "label": "Variant B: new page", "url": "/pricing-v2" }
```

- **Required:** `name` (up to 100 characters), `page`, `type` and `variants` (1 to 3). Do not add a control: Humblytics creates it from the current page.
- **`changes[]`:** each has a `selector`, an `op` (`text`, `css`, `html`, `image`, `delete`, `duplicate`) and a `value`. For `css`, `value` is an object of CSS properties. For `delete` and `duplicate`, pass an empty string.
- **`goal`** (optional): `click_through_rate`, `form_submissions`, `bounce_rate`, `session_time`, `page_funnel`, `external_page_funnel` or `revenue`. Use `form_submissions` when the conversion is a form. Only use `revenue` when a revenue source such as Stripe is connected for the property.
- **`auto_stop_days`** (optional): 1 to 30. A test stops after 30 days unless you set fewer.

`get_split_test_recommendations` returns fields that map straight onto a change: `element_selector` to `selector`, `change_type` to `op`, `variant_value` to `value`. One exception: a `change_type` of `layout` is not an `op`. Write it as a `css` or `html` change.

Check every selector against the page's HTML first. A `selector` from `get_heatmap` can be a tracking name, such as `nav-logo`, rather than working CSS.

### Step 6: Get Approval, Then Launch

**To launch via the MCP:**
1. `create_split_test` saves the draft. Nothing reaches visitors.
2. Show the person the plan: the page, every change, the goal and how long it will run.
3. `activate_split_test` (`experimentId`) asks the person to approve, then puts the test live. If they decline, nothing changes.
4. If the client can't show an approval prompt, the tool returns a link. Post it in the chat, ask them to press **Activate test**, then check `get_split_test` until `status` is `active`.

Never tell the person a test is live until `status` is `active`.

**If the tool refuses:**
- `too_many_drafts`: 10 drafts are already waiting. Ask which to discard.
- `plan_limit_reached`: the plan has no free slot for another running test. Stop one or upgrade.
- `launch_not_allowed`: the person turned off launching tests for this key. Don't retry. They can activate the draft in the app.

**To manage a test:**
- `get_split_test` (`experimentId`): details with each variant's visits and goal events. These are raw counts, with no confidence score. Work out each rate as goal events divided by sessions, and call it a progress check, not a result.
- `update_split_test` (`experimentId`): change the `name` or `auto_stop_days` of a draft or a running test.
- `stop_split_test` (`experimentId`, optional `reason`): stops a running test for good, after the person approves. It can't be restarted. Stopping a draft discards it.

**To call a winner:** send the person to the test's results page in Humblytics. It names a winner only when the chance to beat the control is at least 95%, the planned sample is in, and the minimum run has passed (3 days for a `nocode` test, 7 for a `redirect` test). Trials, payments and revenue also need 14 days to settle after the last visitor joins. Don't declare a winner from `get_split_test` counts alone. The `confidence_score` on a recommendation rates the idea, not a result.

**To document for manual launch:**
- Output the full test specification
- Include screenshot annotations if click-data informed the test
- Provide the hypothesis document for the team

## Test Type Selection Guide

| Scenario | Test Type | Notes |
|----------|-----------|-------|
| One element change | A/B test | Needs the least traffic |
| Two element changes | A/B/C test | Test both independently |
| Multiple interacting elements | Multivariate | Make each combination its own variant, up to 3 plus the control. Every extra variant needs more traffic |
| Completely different page | Split URL test | Redirect-based |
| Copy variations only | A/B test | Quick wins |
| Layout restructure | Split URL test | Build separate variant page |

## Common Test Categories

### Headlines and Copy
- Value prop rewording
- Specificity (add numbers, timeframes, outcomes)
- Emotional vs rational framing
- Length (short punchy vs detailed)

### CTAs
- Button text (action verbs, benefit language, urgency)
- Button color and size
- Button placement (above fold, after social proof, sticky)
- Single CTA vs multiple CTAs

### Social Proof
- Testimonials vs logos vs metrics
- Placement (near CTA vs header vs throughout)
- Specificity (named customers vs anonymous)

### Layout and Structure
- Long page vs short page
- Information hierarchy reordering
- Form length and field order
- Navigation presence vs removal

### Pricing
- Price anchoring (show higher price first)
- Plan naming
- Feature comparison layout
- Free trial vs freemium vs demo

## Avoiding Common Mistakes

1. **Testing too small a change** — If your MDE requires 50,000 visitors per variant, the change is too subtle. Test bolder.
2. **Running too many tests on one page** — Interaction effects corrupt results. One test per page at a time.
3. **Stopping early on positive results** — Checking early and stopping on a good day picks false winners. Commit to the sample size.
4. **Ignoring secondary metrics** — A variant that increases signups but increases churn is not a win.
5. **Not segmenting results** — A test can be flat overall but show strong wins on mobile. Segment to find the next test idea, not to rescue a losing one: small segments swing a lot.

## Output Format

For each generated test, present:

1. **Hypothesis** — One sentence: IF/THEN/BECAUSE
2. **Evidence** — What data supports this test
3. **Variants** — Control and variant descriptions
4. **Selectors** — CSS selectors and exact changes
5. **Metrics** — Primary and secondary goals
6. **Duration** — Estimated days to reach the sample size
7. **Expected Impact** — The lift range from the matching pattern, with its source. It is a guide from other companies' tests, not a forecast

## Related Skills

- **cro-optimizer** — Identify which pages and funnel steps need testing
- **page-cro** — Deep page-level audit to inform test hypotheses
- **copywriting** — Generate high-quality copy variants for tests
- **funnel-reporter** — Track how test results affect downstream funnel metrics

## Shared Frameworks (REQUIRED reading)

> Name the source next to every number you quote from these files. Lift ranges come from other companies' tests: use them as a guide, never as a forecast for this page. If the `_shared` files aren't available, for example because this skill was installed on its own, say so and carry on without quoting benchmark numbers.

Test design without grounding in base rates produces overconfident projections. Read these before generating test configs.

- **`_shared/frameworks/base-rate-priors.md`** — load-bearing for this skill. Anchor expected impact against:
  - **Only ~14% of CTA tests reach significance** (VWO/Wingify 2023 across thousands of tests)
  - **~31% of headline rewrites beat control** (73-test study)
  - Avg lift when a test wins: +49% — but most tests don't win
  - If you propose 10 tests, expect 2–3 to win meaningfully. Frame the roadmap that way.
- **`_shared/frameworks/ice-confidence-rubric.md`** — anchor Confidence on evidence quality from `_shared/benchmarks/patterns.json`, not on test-designer enthusiasm. 9–10 requires ≥2 independent sources with n≥1000 in the target vertical.
- **`_shared/frameworks/anti-patterns.md`** — critical pitfalls when designing tests:
  - **"Always multi-step" forms**: Baymard 2024 — step count exerts substantially less impact than total field count. A 15-field three-step form is worse than an 11-field three-step. Reduce fields BEFORE proposing step splits.
  - **Bundled changes masquerading as a single test**: a "headline" test that also moves the sub-headline, image, and CTA isn't a headline test. Strict isolation matters when projecting future lift.
  - **Underpowered tests stopped at the first peak**: regression-to-mean is severe in low-sample tests. Hold to the pre-computed sample size.
- **`_shared/benchmarks/patterns.json`** — when generating a test config, find the matching `pattern_id` and use the evidence-backed `lift_range_pct` as the basis for the Expected Impact field. Don't quote the +260% Docsend outlier — quote the median.
