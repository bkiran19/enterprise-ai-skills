---
name: forecast-bottom-up
description:
  Build forward from spend (or unpaid MQLs and product signups) per channel
  and segment to MQLs, opportunities, pipeline and bookings. Tests each
  channel against its segment's CAC ceiling at the channel's own rates,
  adjusts in-year bookings with close-timing curves, reports payback per
  segment and blended, the share of bookings resting on hypothesis rates,
  and marketing contribution as a range. Use to test a planned budget.
  
---

# Forecast Bottom-Up

Turns a channel budget into a bookings forecast by segment. It shows which channels pay back, which are hopeful, and how much of the number rests on unproven rates.

---

## Why this exists

Comparing every channel against one blended CPL ceiling gets the call wrong in both directions. A high-intent channel with a better conversion rate can afford a higher CPL. A low-converting channel can look cheap and still fail on payback. A blended payback number can also hide a segment that's over its target. This skill checks each channel at its own rates and reports payback for each segment.

---

## Inputs (per channel, per segment)

| Input | Tag |
|-------|-----|
| Monthly driver: spend (paid), MQLs (unpaid), signups (product) | Plan or `[M#]` |
| CPL or cost per signup | `[M#]` |
| MQL→opp %, opp→close % or trial→paid % | `[M#]` + coverage + SLA, else `[H]` |
| ACV | `[M#]` |
| Close-timing curve | From the segment, `[M#]` or `[H]` |
| Carry-in | Did this channel run last year at similar volume? `[M#]` |

Rates come from the definitions sheet in `forecast-top-down`.

---

## Formulas

| Row | Formula |
|-----|---------|
| MQLs | Spend ÷ CPL (paid). History `[M#]` (unpaid). Signups for self-close |
| Opps | MQLs × MQL→opp % |
| Deals | Opps × opp→close % (or signups × trial→paid %) |
| Pipeline $, bookings $ | Opps × ACV, deals × ACV |
| **Channel max CPL** | MQL→opp % × opp→close % × segment marketing max CAC |
| In-year bookings, new channel | Annual bookings × (1 − mean lag ÷ 12) |
| Payback per segment (months) | (Marketing spend ÷ deals + sales cost per deal) ÷ (ACV × contribution margin % ÷ 12) |

### Rules
1. **Flag any channel whose CPL exceeds its own channel max CPL.**
2. **Product signups are an unpaid driver.** Paid spend covers only the remaining gap.
3. **New channels, and new incremental spend, get no carry-in.** Apply the curve.
4. **Report payback per segment and blended.** A blended number under target can't clear a segment that's over its target.
5. **`[H]` share** = bookings resting on `[H]` rates ÷ total bookings.
6. **Contribution range:** logged credit at the low end, logged plus credit extracted from notes and calls at the high end. Use the range for diagnosis. The governing metric stays payback.
7. **Brand stays off this sheet.**

---

## Output format
1. Channel table by segment, with rate tags and the ceiling flag
2. Segment totals and the in-year lag adjustment
3. Payback per segment and blended
4. `[H]` share
5. Contribution range

---

## Process
1. List channels per segment, with drivers.
2. Pull rates with coverage and SLA.
3. Calculate each channel and flag it against its own ceiling.
4. Apply curves to new channels.
5. Compute payback, `[H]` share and the contribution range.

---

## Worked example: FY2027 channel plan (synthetic, ceilings from `forecast-top-down`)

| Segment | Channel | Spend | CPL | MQLs | MQL→opp | Opp→close | Deals | Bookings $ | Channel max CPL | Flag |
|---------|---------|-------|-----|------|---------|-----------|-------|-----------|-----------------|------|
| Mid-market | Google Ads | $96K | $160 | 600 | 12% | 12% | 8.64 | $259,200 | $180 | Pass |
| Mid-market | Events (new) | $120K | $600 | 200 | 15% | 9%* | 2.70 | $81,000 | $169 | **3.6x over** |
| Mid-market | Organic search | n/a | n/a | 400 | 10% | 12% | 4.80 | $144,000 | n/a | |
| Enterprise | LinkedIn ABM (new) | $60K | $800 | 75 | 15% `[H]` | 20% `[H]` | 2.25 | $101,250 | $1,069 | Pass |
| Enterprise | Direct / untracked | n/a | n/a | 30 | 15% `[H]` | 20% `[H]` | 0.90 | $40,500 | n/a | |
| Self-close | Product signups | n/a | n/a | 800 | trial→paid 5% | | 40 | $240,000 | n/a | |
| Self-close | Paid social | $40K | $200 | 200 | 5% | | 10 | $60,000 | $225 | Pass |
| **Total** | | **$316K** | | | | | **68.3** | **$925,950** | | |

\* Events close rate is `[M1]` but describes who attended. It can't size more events without a holdout.

**In-year lag (new channels)**
- Events: $81,000 × (1 − 4.3/12) = $51,975. Next year: $29,025.
- LinkedIn ABM: $101,250 × (1 − 7.9/12) = $34,594. Next year: $66,656.
- **In-year bookings: $830,269**

**Payback** (annual basis)

| Segment | Marketing cost/deal | Sales cost/deal | Payback | Target | Status |
|---------|--------------------|-----------------|---------|--------|--------|
| Mid-market | $13,383 | $10,000 | 12.5 mo | 12 mo | **Over** (Events alone: 29 mo) |
| Enterprise | $19,048 | $15,000 | 12.1 mo | 18 mo | Pass |
| Self-close | $800 | $0 | 2.1 mo | 12 mo | Pass |
| **Blended** | | | **9.1 mo** | | Hides mid-market |

**`[H]` share:** enterprise bookings of $141,750 make up **15.3%** of forecast bookings.

**Contribution range:** logged $926K (44% of $2.1M) to logged plus extracted $1.09M (52%), using a 40-deal note review `[SYN]`.

---

## When to use
- Testing a proposed budget
- Mid-year re-forecast with actual spend

## When NOT to use
- Setting the target (use `forecast-top-down`)

---

## Pairs well with
- **`forecast-reconcile`:** turns these flags into levers
- **`launch-funnel-analysis`:** actual channel rates come back as `[M#]`

---

## Changelog
**v1.1** (Dec 2026, panel review)
- Channels modeled per segment. Product signups added as an unpaid driver
- Ceiling flag now uses each channel's own rates
- Close-timing curves replace fractional lag
- Payback per segment and blended replaces sourced-ARR efficiency
- Coverage and SLA required for `[M#]` rates. Contribution reported as a range
forecast-reconcile/SKILL.md (v1.1)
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
