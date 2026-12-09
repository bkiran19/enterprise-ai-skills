---
name: decision-eval
description:
  Build the labeled test set and release gate for a typed decision. Keeps a
  label manifest with source and adjudication, separates tuning and held-out
  sets, reports coverage vs. error, calibration and outcome accuracy by
  slice, and releases an automated action only when the held-out
  accepted-case error bound meets the owner's error budget. Thin slices stay
  in human review. Use before release and after any spec or model change.

---

# Decision Eval

Turns "the model looks accurate" into a release decision: which actions can run automatically, at which threshold, for which slices, with what evidence.

---

## Why this exists

When the same examples set the threshold and prove it safe, the reported safety is inflated. Twelve correct refunds out of twelve looks perfect, but it says little about the error rate. This skill separates the data used for each job and sizes the test to the cost of a mistake.

---

## Framework

### Step A: Label manifest

| Field | Rule |
|-------|------|
| Case ID, input snapshot | Frozen copy of the exact input |
| Label + source | `human_adjudicated` / `weak` (heuristic, model, rule) |
| Adjudicator, disagreement status | Unresolved disagreements can't enter the holdout |
| Slice tags | Language, segment, input type, action |
| Spec + model version | Labels tie to a spec version |
| Observed outcome | What happened after the action (from logs) |

Weak labels can help *find* candidate cases. Only human-adjudicated labels enter the calibration holdout.

### Step B: Split
- **Tuning set:** choose thresholds
- **Held-out set:** measure them, once, after freezing
- No case appears in both. Include hard cases: ambiguous, misspelled, long, low-resource languages, and cases where a person would disagree

### Step C: Report per decision and slice
- **Coverage vs. error** at each candidate threshold (how many cases the model accepts, and how many of those are wrong)
- **Calibration:** predicted probability vs. observed rate, in bins
- **Outcome accuracy:** was the action right, separate from whether the label was right

### Step D: Release gate

An automated action is released for a slice only if all of these hold:
1. Threshold frozen on the tuning set
2. **Upper bound on accepted-case error** (95%, on the held-out set) ≤ the owner's error budget
3. No unresolved label disagreements in the holdout
4. Holdout contains no tuning cases

**Sample size rule of thumb:** with zero errors in *n* accepted cases, the 95% upper bound on error is about 3/*n*. So 12/12 correct only bounds error at ~25%, and showing ≤2% needs ~150 clean accepted cases.

Slices that fail stay in **human review in shadow mode**. They log their decisions until enough adjudicated labels exist.

### Step E: After launch
Randomly audit **accepted** decisions, not just escalations. Reviewing only escalations misses confident mistakes.

---

## Inputs needed
1. `decision-spec`
2. Logged or collected cases
3. Error budget per costly action, from the domain owner

---

## Output format
1. Label manifest summary (counts by source, slice, adjudication)
2. Coverage-vs-error table per decision
3. Calibration table
4. Release table: action × slice → released / shadow / review, with the bound
5. Audit plan

---

## Process
1. **Collect cases** across slices. Over-sample hard and costly ones.
2. **Adjudicate.** Two reviewers on costly actions. Resolve disagreements.
3. **Split** tuning and holdout.
4. **Pick thresholds** on tuning. Freeze.
5. **Measure** on holdout. Compute bounds.
6. **Release** per the gate. Everything else stays in shadow.
7. **Schedule audits** and re-run on any spec or model change.

---

## Worked example: `send_calendar_link` (synthetic)

Error budget from the sales lead: ≤ 5% wrong auto-sends.

| Slice | Holdout accepted | Errors | 95% upper bound | Budget | Status |
|-------|------------------|--------|-----------------|--------|--------|
| English, work email | 140 | 1 | ~5.0% | 5% | **Released** at 0.85 |
| German | 18 | 0 | ~16% | 5% | Shadow |
| Spanish | 9 | 0 | ~30% | 5% | Shadow |

**Audit:** 20 random English auto-sends per week, checked by an SDR.

---

## When to use
- Before releasing any automated action
- After any spec, criteria or model version change

## When NOT to use
- Pure routing between reversible queues with no cost owner (a lighter check is fine)

---

## Pairs well with
- **`decision-spec`:** versions the criteria that labels attach to
- **`selective-router`:** consumes released thresholds and slices
