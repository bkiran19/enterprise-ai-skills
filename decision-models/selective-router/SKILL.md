---
name: selective-router
description:
  Turn decision-model probabilities into actions. Applies frozen,
  per-decision thresholds, runs veto checks in a fixed order in code, routes
  missing evidence to review, and logs the full probability vector with
  model and spec version. Never multiplies probabilities as if independent.
  Use after decision-spec and decision-eval, when wiring outputs to actions.
  
---

# Selective Router

The decision model returns probabilities and leaves the cutoffs to you. This skill writes those cutoffs and the order of checks in code you can audit.

---

## Why this exists

A single global cutoff such as "auto-act above 0.80" treats a reversible routing choice and an irreversible refund the same way. Batching checks in one call creates a second risk: a confident "eligible" can skip past a failed safety check. This skill sets the order of checks and requires a threshold for each action.

---

## Framework

### Step A: Thresholds per action
- Each action has its own threshold, chosen in `decision-eval` on a tuning set and then **frozen**
- Store as config: `{decision_id, spec_version, model_version, threshold, set_on, holdout_bound}`
- A threshold without a held-out bound can only route to `review` or shadow mode

### Step B: Veto order (fixed, in code)

```
1. Required-evidence checks (code, not model)    → missing = REVIEW
2. Safety vetoes (injection, PII, abuse)         → QUARANTINE / REDACT
3. Policy exceptions (legal, chargeback, VIP)    → ESCALATE
4. Costly actions (threshold + slice released)   → AUTO or REVIEW
5. Reversible routing (choice winner)            → ROUTE
6. Anything else                                 → REVIEW
```

### Rules
1. **Earlier checks always win.** A high score at step 4 can't override a veto at step 2.
2. **Don't multiply probabilities.** Batched answers aren't proven independent. Gate each one on its own threshold.
3. **Missing evidence routes to `review`**, even when every score is high.
4. **Score answers feed rules.** They never trigger actions alone.
5. **Slice check.** If the input's language or segment isn't released in `decision-eval`, route to `review`.
6. **Log everything:** input hash, full probability vectors, thresholds, spec and model version, chosen action, later human decision and outcome.

---

## Inputs needed
1. `decision-spec` output
2. Released thresholds and slices from `decision-eval`
3. Action list with error cost

---

## Output format
1. Threshold config table
2. Router code
3. Log schema

---

## Process
1. **Load the frozen thresholds.**
2. **Write evidence checks** that run before the model call.
3. **Order the vetoes** as above.
4. **Add the slice check.**
5. **Write the log.** It must capture enough to replay any decision.

---

## Worked example: demo-request triage (synthetic thresholds)

| Action | Decision | Threshold | Held-out bound | Status |
|--------|----------|-----------|----------------|--------|
| Suppress as spam | `is_competitor_or_spam` | ≥ 0.90 | Error ≤ 2% `[M1]` | Released |
| Auto-send calendar | `send_calendar_link` | ≥ 0.85 | Not yet measured | **Shadow** |
| Route to queue | `route` confidence | ≥ 0.70 | Error ≤ 5% `[M1]` | Released (English only) |

```python
def decide(lead, a, cfg):
    if not domain_resolves(lead["email"]):
        return "REVIEW_UNVERIFIED_EMAIL"
    if a["is_competitor_or_spam"].noul >= cfg["spam"]:
        return "SUPPRESS"
    if lead["language"] not in cfg["released_languages"]:
        return "REVIEW_UNRELEASED_SLICE"
    if a["send_calendar_link"].noul >= cfg["calendar"] and cfg["calendar_released"]:
        return "AUTO_SEND_CALENDAR"
    if a["route"].confidence >= cfg["route"] and a["route"].choice != "other":
        return f"ROUTE_{a['route'].choice.upper()}"
    return "REVIEW"
```

The calendar action stays in shadow mode: the router logs what it *would* have done, and an SDR decides.

---

## When to use
- Wiring any decision output to an action
- Auditing an existing router after an incident

## When NOT to use
- Before thresholds come from a held-out test (run `decision-eval`)

---

## Pairs well with
- **`decision-eval`:** source of thresholds and released slices
- **`bounded-decision-loop`:** calls this router at each step
