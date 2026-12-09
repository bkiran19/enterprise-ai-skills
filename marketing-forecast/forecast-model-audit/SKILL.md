---
name: forecast-model-audit
description:
  Audit a marketing forecast spreadsheet before anyone relies on it.
  Recalculates outputs from inputs, then checks splits, summary row
  references, ratio direction, lead-time logic, totals ranges, labels, the
  CAC basis, the governing metric, segment structure, the definitions
  sheet, rate coverage and close curves. Rates each finding blocking,
  misleading or cosmetic, with the fix. Use on any inherited template or
  before a board deck.
  
---

# Forecast Model Audit

Turns "the spreadsheet says $1.3M" into a list of what's wrong, how much it matters, and how to fix it.

---

## Why this exists

Forecast spreadsheets fail silently. An off-by-one row reference, an inverted ratio or a CAC ceiling with no margin in it all produce confident numbers. This skill re-derives the outputs from the inputs and checks the model's structure along with its arithmetic.

---

## Checks

| # | Check | Pass when |
|---|-------|-----------|
| 1 | Recalc | Key outputs match a hand rebuild from inputs |
| 2 | Splits | Each year's splits total 100% |
| 3 | Summary references | Each summary row sums the matching row in every channel |
| 4 | Ratio direction | CPL = spend ÷ MQLs. Cost per opp = spend ÷ opps |
| 5 | Lead-time references | Each stage uses its own lead time and its own channel's cell |
| 6 | Totals ranges | FY totals cover exactly the fiscal months |
| 7 | Blank references | No formula points at an empty cell |
| 8 | Labels | Period headers match the columns |
| 9 | CAC basis | Ceiling = ACV × contribution margin × payback, minus sales cost |
| 10 | Governing metric | Payback per segment. Sourced-ARR efficiency is gone |
| 11 | Segment structure | Contribution, rates, ACV, lead times and CAC share set per segment and motion |
| 12 | Lead-time limits | No lookup cap. Enterprise cycles can be entered |
| 13 | Definitions sheet | Present, signed, dated, inside its review date |
| 14 | Close curves | Curve shares sum to 100%. No single-shift lag outside `[H]` |
| 15 | Rate provenance | Every rate shows its source date, coverage and SLA |
| 16 | Channel ceilings | Each channel tested at its own rates |
| 17 | Brand | Outside the MQL chain and payback |
| 18 | Levers | Only `[HT]`/`[BQ]` levers counted in the committed number |

### Severity
- **Blocking:** produces a wrong number someone will use
- **Misleading:** the number is right, but the definition invites a wrong conclusion
- **Cosmetic:** labels and formatting

---

## Output format
1. Recalc: expected vs model
2. Findings: check #, location, issue, severity, fix
3. Verdict

---

## Process
1. Recalculate from inputs.
2. Run checks 2–8 (arithmetic and references).
3. Run checks 9–18 (structure).
4. Rate each finding and list fixes.

---

## Worked example: the Marketing Forecast Template (as shipped)

**Recalc:** derived targets match (35 deals, 291.7 opps, 2,916.7 MQLs). FY2024 New ARR of $1,315,755 against a $1,050,000 target traces to check 2.

| # | Location | Issue | Severity | Fix |
|---|----------|-------|----------|-----|
| 2 | Top-down splits | 2024 sums to 125.3%. 2025 to 120% | Blocking | Rescale to 100% |
| 3 | Bottom-up Bookings summary | Pulls opportunity rows | Blocking | Point to bookings rows |
| 3 | Bottom-up Pipeline $, Bookings $ | One row off for most channels | Blocking | Re-point rows |
| 6 | FY24 MQL total | Sums Dec–Feb (columns O–Q) | Blocking | Sum fiscal months |
| 4 | CPL, CPO | Inverted. Non-working spend has no inputs | Blocking | Spend ÷ MQLs, spend ÷ opps. Add rows |
| 5 | Google AdWords opps (Feb on) | Uses opp-to-close lead time | Blocking | Use MQL-to-opp |
| 5 | Organic search bookings | Uses Direct / untracked lead time | Blocking | Use its own |
| 7 | Organic directories opps (Feb on) | References blank cell C844 | Blocking | Point to the channel rate |
| 9 | Top-down Max CAC | Payback × ACV, no margin, no sales cost | Blocking | At 75% margin and $10K sales cost: max CPL $360 → $150. Ceiling $1.05M → $437,500 |
| 10 | Marketing efficiency | ARR target ÷ budget (1.38). Equals 1.0 by construction on sourced ARR | Blocking | Replace with payback per segment |
| 11 | Whole model | One contribution %, one funnel, one ACV | Blocking | Add segment and motion tables |
| 12 | Lead-time lookups | Only 30/60/90/120 days. Others error | Blocking | Remove the cap. Use curves |
| 13 | Whole model | No definitions sheet | Blocking | Add step 0 |
| 14 | All stage conversions | Single-month shift per stage | Misleading | Replace with cohort curves |
| 15 | Rate inputs | No source date, coverage or SLA | Misleading | Add columns. Tag `[H]` below threshold |
| 6 | 2025 columns | No FY2025 totals | Misleading | Add totals |
| 8 | 2025 header | Labeled 2020 | Cosmetic | Relabel |

**Verdict:** 13 blocking findings. Fix them before entering real data.

---

## When to use
- Any inherited or downloaded forecast template
- Before a board, finance or QBR deck

## When NOT to use
- Judging whether the assumptions are realistic (use `forecast-reconcile`)

---

## Pairs well with
- **`forecast-bottom-up`:** audit the sheet before trusting it
- **`forecast-reconcile`:** run after a clean audit

---
