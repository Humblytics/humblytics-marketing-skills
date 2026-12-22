# Percentile framing for reported metrics

Always frame a user's current metric against a sourced baseline for its vertical, not as a raw number with vague qualitative judgment.

---

## Bad framing (what to avoid)

> Your pricing-page CVR is **2.4%**. This is **lower than average** and there's a lot of room to improve.

Problems:
- "Lower than average" is ambiguous — average of what?
- "A lot of room to improve" is vibes — how much room?
- The user can't tell whether 2.4% is bad, mediocre, or roughly fine

---

## Good framing

> Your landing page converts at **2.4%**. For SaaS landing pages the lower quarter sits at 2%, the **median is 3.5%**, and well-optimized pages reach 11.5% (above-fold research synthesis, 2026). You're above the lower quarter and below the median. Reaching the median would mean about 45% more conversions from the same traffic.

Why this is better:
- Anchors against a specific row in `baselines.json`, with its source and year
- Gives the user a sense of where realistic ceiling is
- Headroom math sets reasonable expectations on lift magnitude

---

## How to compute the band

1. **Open `_shared/benchmarks/baselines.json`** and find the row matching `vertical × stage × metric`
2. Read `p25`, `p50`, `p75`. Many rows have only `p50`: then say "above the median" or "below the median" and stop there. `p75_optimized` describes well-optimized pages, not the true top quarter. **Never fill in a missing percentile or an exact one like "p35"**
3. Classify the user's value:
   - **value < p25** → "below p25 — significant headroom, treat as priority"
   - **p25 ≤ value < p50** → "between the lower quarter and the median, meaningful headroom"
   - **p50 ≤ value < p75** → "above median but below top quartile, moderate headroom"
   - **value ≥ p75** → "at or above top quartile, gains will be marginal — focus elsewhere"

Use the same band labels across all skills so users build a consistent mental model.

---

## When to NOT use percentile framing

- **Sub-segment metrics with small N.** Don't say "your mobile paid-search visitors convert in the bottom quarter" if the segment has 87 sessions. The denominator noise overwhelms the band.
- **Net-new product categories** where the benchmarks library doesn't have data. Say so explicitly: *"No reliable baseline available for this vertical-stage combination — reporting absolute value only."*
- **Metrics where direction is ambiguous.** Bounce rate at p50 isn't necessarily "average" — some product pages benefit from short visits (quick decisions); others don't.

---

## Reasonable improvement framings

Once you've placed the user in a band, frame the *recommended target* against the next band:

| Current band | Reasonable target | Stretch target |
|---|---|---|
| Below p25 | p50 | p75 |
| p25–p50 | p50 | p75 |
| p50–p75 | p75 | top decile |
| Above p75 | Maintain | Test net-new optimizations (lower expected lift) |

**Don't promise "we'll get you to p75" from a below-p25 baseline without showing the chain of changes that compound there.** Most users won't double their CVR with one test. Reach p50 first.

---

## Example phrasings to reuse

- *"Your pricing page converts at 2.4%, below the 3.8% SaaS median (Monetizely and OpenView, 2024)."*
- *"14% of your trials become paid. For trials without a card, the median is 10% and the top quarter reaches 15% (ChartMogul, OpenView and Sixteen Ventures, 2024). The lever here is signup volume, not trial conversion."*
- *"There's no sourced benchmark for your bounce rate, so I compared it with your own last 30 days: 71%, up from 64%."*

---

## Use this with

- `_shared/benchmarks/baselines.json` — the actual p25/p50/p75 numbers
- `_shared/frameworks/base-rate-priors.md` — realistic lift expectations once you've placed the user in a band
- `_shared/frameworks/largest-leak-first.md` — combine percentile framing with absolute-loss math for full prioritization
