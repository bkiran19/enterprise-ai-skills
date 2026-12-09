---
name: forecast-reconcile
description: 
  Compare top-down and bottom-up forecasts by segment. Checks the
  definitions sheet first, covers the gap with the product path before
  paid levers, walks the gap through lag, low-coverage rates, conversion,
  ACV mix and volume, and sizes only holdout-tested or buyer-quoted levers,
  each with a land-by date from the segment's close curve. Checks payback
  after levers. Use at planning and each quarterly re-forecast.
  
---

# Forecast Reconcile

Turns "bottom-up is 5% over target" into the true gap, the downside risk, and the levers that close the gap without breaking payback.

---

## Why this exists

Forecasts that roughly agree often agree for the wrong reasons. Lag that nobody modeled cancels out rates nobody sourced, and a lever sized on a guess fills the rest. This skill puts the drivers in a fixed order and won't size a lever on a hypothesis.

---

## Framework

### Step 0: Validity check
- Definitions sheet signed and inside its review date
- SLA and definitions unchanged during each export window
- If either check fails, every affected rate becomes `[H]` before anything else happens

### Gap drivers (in this order)
1. **Product path:** how much of the gap self-close and product-qualified motions already cover
2. **Lag:** curves applied to new channels and new incremental spend
3. **Low-coverage rates:** `[H]` rates reported as a downside range, never netted out
4. **Conversion, ACV mix, volume**

### Lever rules
- Tag every lever `[HT]` holdout-tested, `[BQ]` buyer-quoted, or `[H]`
- **Only `[HT]` and `[BQ]` levers are sized and counted in the committed number**
- A CRM event close rate describes who attended. It can't size a second event
- **Land-by date:** the last month in which at least 50% of the resulting bookings land in-year, read from the segment's curve
- Recheck payback per segment after the levers

---

## Output format
1. Validity check result
2. Gap walk by driver
3. Downside range from `[H]` rates
4. Lever table: impact, spend, tag, land-by date, sized yes/no
5. Payback after levers
6. Decision: commit / commit with levers / reset target

---

## Process
1. Run step 0.
2. Credit the product path.
3. Apply lag. Recompute the gap.
4. Put `[H]` rates in a downside range.
5. Size `[HT]` and `[BQ]` levers with land-by dates.
6. Recheck payback. Decide.

---

## Worked example: FY2027 (from the two skills above)

**Step 0:** definitions signed Nov 15, 2026. SLA held at 24h through the export window. Rates stand.

**Gap walk** (target: $885,000 marketing-sourced)

| Step | Bookings | vs target |
|------|----------|-----------|
| Bottom-up as planned (annual) | $925,950 | +$40,950 (+4.6%) |
| Product path: self-close $300K, on target, existing channels | no change | |
| Lag: Events, new (−$29,025) | $896,925 | +$11,925 |
| Lag: LinkedIn ABM, new (−$66,656) | $830,269 | **−$54,731 (−6.2%)** |

**Downside:** enterprise rates are `[H]` (52% coverage). At a 15% close rate in place of 20%, in-year enterprise bookings fall by $18,773, so the gap could reach **−$73,504**.

**Payback before levers:** mid-market is at 12.5 months, over its 12-month target. Events is the cause.

**Levers** (land-by: mid-market Aug 31, enterprise Apr 30, self-close Dec 31)

| Lever | In-year impact | Spend change | Tag | Land by | Sized |
|-------|---------------|--------------|-----|---------|-------|
| A. Shift $48K from Events to Google Ads at $190 incremental CPL | +$49,240 | $0 | `[HT]` Q3 2026 geo holdout `[M3]` | Aug 31 | Yes |
| B. Add $4K Google Ads at $190 | +$5,836 | +$4K | `[HT]` | Aug 31 | Yes |
| C. Trial→paid 5% → 6% via onboarding | +$60K annual | Eng time | `[H]` | Holdout by Jun 30 | No |
| D. Second event | n/a | +$120K | Attendee rate | n/a | No |

Lever A breaks down as follows. Events drops to $72K, which costs $20,790 in-year. The extra $48K of Google spend creates new volume, so it gets no carry-in: $109,137 annual becomes $70,030 in-year.

**After A + B:** in-year bookings of $885,345, which is +$345 against target. Mid-market payback falls to **11.5 months** and passes. The remaining $72K of Events spend stays flagged: keep it only with a holdout planned, otherwise cut it in H2.

**Decision:** commit $885K with levers A and B. Disclose the $18.8K enterprise downside until coverage reaches 70%. Test lever C, with its upside left out of the committed number. Report brand ($60K) separately.

---

## When to use
- After both forecasts exist
- Quarterly re-forecast

## When NOT to use
- Before a clean `forecast-model-audit`

---

## Pairs well with
- **`forecast-top-down`** and **`forecast-bottom-up`:** inputs
- **`top-down-memo`:** present the decision to finance answer-first

---
