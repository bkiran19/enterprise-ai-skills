---
name: forecast-top-down
description: 
  Work back from a new-ARR target to deals, opportunities, MQLs and the
  maximum marketing budget, one segment and motion at a time. Starts from a
  signed definitions sheet, caps CAC on contribution margin after sales
  cost, schedules stages on close-timing curves with no lead-time cap, and
  reports prior-year lead-in, a separate brand line and payback. Rates need
  a dated source with coverage and SLA, or are tagged a hypothesis. Use at
  annual planning or when the target changes.
  
---

# Forecast Top-Down

Turns "marketing owns part of a $2.1M ARR target" into the MQLs each segment needs, when they must exist, and the most marketing can pay for them.

---

## Why this exists

Top-down plans break in four predictable places:
- One contribution % hides several different funnels.
- Payback × ACV ignores margin and sales cost.
- A fixed lead time can't represent enterprise sales cycles.
- Rates pulled under different definitions get mixed in one model.

This skill fixes all four before it does any math.

---

## Step 0: Definitions sheet (required)

| Field | Value |
|-------|-------|
| MQL | Explicit hand raise: demo or contact-sales request |
| Sourced, sales-led | Hand raise + rep-qualified opp with a dollar value |
| Sourced, product-qualified | Usage trigger: ___ . Owner: ___ |
| Sourced, self-close | Self-serve signup valued at booked ARR. No opp stage |
| Sourced, outbound | Credited to the team that owns the sequence |
| Sales follow-up SLA | ___ hours |
| Marketing CAC share | ___ % `[T]`, set by finance against the attribution range, with logged credit as the floor. Frozen for the fiscal year |
| Signed by / date / review date | Marketing lead, sales lead, ___ , next planning cycle |

If a definition or the SLA changed during a CRM export window, every rate from that window is `[H]`.

---

## Inputs (per segment and motion)

| Input | Tag |
|-------|-----|
| New ARR target, contribution % | `[T]` |
| ACV | `[M#]` |
| MQL to opp %, opp to close % (or trial to paid %) | `[M#]` with coverage + SLA, else `[H]` |
| Close-timing curve (share of a cohort closing each month) | `[M#]` from cohort close dates, else `[H]` |
| Contribution margin %, payback months | `[T]` from finance |
| Sales cost per deal | `[M#]` or `[T]` |

**Coverage rule:** a rate earns `[M#]` only when the share of won deals in the export with a known source and more than one contact meets the owner's threshold (example: 70%). Below that threshold, the rate is `[H]`.

---

## Formulas (per segment)

| Measure | Formula |
|---------|---------|
| Marketing ARR target | ARR target × contribution % |
| Deals | Marketing ARR target ÷ ACV |
| Opps | Deals ÷ opp to close % |
| MQLs | Opps ÷ MQL to opp % |
| Max CAC (fully loaded) | ACV × contribution margin % × payback years |
| Marketing max CAC | Max CAC − sales cost per deal (or × marketing CAC share) |
| Max cost per opp | Opp to close % × marketing max CAC |
| Max CPL | MQL to opp % × max cost per opp |
| Max budget | Deals × marketing max CAC |
| Payback (months) | (Marketing cost per deal + sales cost per deal) ÷ (ACV × contribution margin % ÷ 12) |

Self-close skips the opp stage: max cost per signup = trial to paid % × marketing max CAC.

### Close-timing curves and lead-in
- Combine the MQL→opp curve and the opp→close curve into one MQL→close curve per segment.
- **With bookings spread evenly over 12 months, the share of the year's MQLs that must come from the prior year = mean lag ÷ 12.** This holds when the longest lag is 12 months or less. For uneven splits, compute month by month.
- No lead-time cap. A single fixed shift is allowed only as an `[H]` placeholder.

### Brand line
Brand spend sits on its own line, outside the MQL chain and outside the CPL ceilings and payback. Value it by awareness: survey awareness by region or segment, then correlate it with CAC and growth to get a dollar value per point. Until that value exists, it's `[H]`.

### Rules
1. Run every table per segment and motion, then roll up.
2. Splits total 100% per segment.
3. Print the uncorrected ceiling (payback × ACV) next to the corrected ceiling.
4. At the ceiling, payback equals the target by construction. Bottom-up tests the actual payback.
5. Every `[H]` rate gets a ±1 point sensitivity line.

---

## Output format
1. Signed definitions sheet
2. Rate table with source, coverage, SLA and tag
3. Segment targets: deals, opps, MQLs
4. Ceilings, corrected vs uncorrected
5. Close curves, mean lag, prior-year lead-in
6. Brand line
7. Sensitivity for `[H]` rates

---

## Process
1. Get the definitions sheet signed.
2. Tag every rate with coverage and SLA.
3. Derive targets per segment.
4. Derive ceilings on contribution margin after sales cost.
5. Build close curves. Compute lead-in.
6. Set the brand line outside the chain.
7. Run sensitivity and roll up.

---

## Worked example: FY2027 plan (synthetic)

**Rates**

| Rate | Source | Coverage | SLA | Tag |
|------|--------|----------|-----|-----|
| Mid-market MQL→opp 10%, opp→close 12% | CRM export Dec 1, 2026 | 78% | 24h | `[M1]` |
| Enterprise MQL→opp 15%, opp→close 20% | CRM export Dec 1, 2026 | 52% | 24h | `[H]` (below 70%) |
| Self-close trial→paid 5% | Product analytics Dec 1, 2026 | 100% | n/a | `[M2]` |

**Segment targets**

| Segment | ARR target | Contribution | Marketing ARR | ACV | Deals | Opps | MQLs |
|---------|-----------|--------------|---------------|-----|-------|------|------|
| Mid-market | $900K | 50% | $450,000 | $30K | 15 | 125 | 1,250 |
| Enterprise | $900K | 15% | $135,000 | $45K | 3 | 15 | 100 |
| Self-close | $300K | 100% | $300,000 | $6K | 50 | n/a | 1,000 signups |
| **Total** | **$2.1M** | **42.1%** | **$885,000** | | **68** | **140** | |

**Ceilings** (75% contribution margin. Payback: 12 months mid-market and self-close, 18 months enterprise)

| Segment | Sales cost/deal | Max CAC | Marketing max CAC | Max CPO | Max CPL | Max budget | Uncorrected CPL | Uncorrected budget |
|---------|-----------------|---------|-------------------|---------|---------|-----------|-----------------|--------------------|
| Mid-market | $10K | $22,500 | $12,500 | $1,500 | $150 | $187,500 | $360 | $450,000 |
| Enterprise | $15K | $50,625 | $35,625 | $7,125 | $1,069 | $106,875 | $2,025 | $202,500 |
| Self-close | $0 | $4,500 | $4,500 | n/a | $225/signup | $225,000 | $300 | $300,000 |
| **Total** | | | | | | **$519,375** | | **$952,500** |

**Close curves and lead-in** (bookings spread evenly `[H]`)

| Segment | MQL→close curve | Mean lag | Lead-in share | Prior-year MQLs | Prior-year budget |
|---------|-----------------|----------|---------------|-----------------|-------------------|
| Mid-market | 3 mo 18%, 4 mo 42%, 5 mo 32%, 6 mo 8% | 4.3 mo | 35.8% | 448 | $67,188 |
| Enterprise `[H]` | 5–6 mo 10% each, 7–10 mo 20% each | 7.9 mo | 65.8% | 66 | $70,359 |
| Self-close | 0 mo 60%, 1 mo 40% | 0.4 mo | 3.3% | 33 signups | $7,500 |
| **Total** | | | | | **$145,047** |

That $145K has to come from the FY2026 budget. Enterprise lead-in starts up to 10 months before the fiscal year.

**Brand line:** $60K `[T]`, with a target of +3 points of aided awareness in target accounts. The value per point hasn't been measured, so it's `[H]`. Brand is excluded from the ceilings and from payback.

**Sensitivity (enterprise `[H]`)**
- MQL→opp at 14%: 107 MQLs (+7). Max CPL falls to $998.
- Opp→close at 19%: 105 MQLs (+5). Max CPL falls to $1,015.

---

## When to use
- Annual or quarterly planning
- When the ARR target or the segment mix changes

## When NOT to use
- Testing what a planned budget delivers (use `forecast-bottom-up`)

---

## Pairs well with
- **`forecast-bottom-up`:** tests the plan at channel level
- **`forecast-reconcile`:** explains the gap
- **`launch-brief`:** launch pipeline goals roll up here

---
