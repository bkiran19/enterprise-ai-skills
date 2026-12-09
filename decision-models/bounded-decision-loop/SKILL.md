---
name: bounded-decision-loop
description:
  Run a decision model inside a multi-step agent loop that code controls.
  Keeps an append-only episode record, filters legal and previously failed
  actions before each call, requires an observable state change after each
  action, and stops on repeated state-action-result pairs, cycles, failed
  preconditions, unapproved irreversible actions or exhausted budgets.
  Scores session progress separately from step accuracy.

---

# Bounded Decision Loop

Single-step decision models do well on one-step choices and worse inside agent loops. This skill keeps memory, progress tracking and stop rules in code. The model only picks the next action from the options code allows.

---

## Why this exists

A sequence of reasonable-looking choices can leave the goal untouched. If the loop resends the same state after an action does nothing, the model makes the same choice again. This skill requires a visible change in state after every action, and when there isn't one it stops and escalates.

---

## Framework

### Episode record (append-only, outside the model)

| Field | Content |
|-------|---------|
| Goal | What done means, checkable in code |
| State + version | Structured, versioned on every change |
| Legal actions | Allowed now, given state and permissions |
| Step log | Action ID, idempotency key, precondition, expected effect, observed effect |
| Failed / visited | State-action pairs that failed or repeated |
| Budget left | Steps, time, cost |

### Each step
1. Compare the new observation with the last one
2. Remove actions that already failed in this state
3. Check preconditions in code
4. Ask the model to `choice` the next action from the remaining legal set (include `escalate`)
5. Route through `selective-router`
6. Execute with an idempotency key
7. Record observed effect

### Stop rules (any one stops the loop)
- Same state + action + result seen before
- Two-step cycle (A → B → A)
- Failed precondition
- Irreversible action without approval
- Budget exhausted
- **No observed effect:** recheck once with the same idempotency key in case the result is delayed. If the state is still unchanged, stop and ask for new evidence or a person.

**A high probability never resets a counter.**

### Scoring
- **Step accuracy:** was each chosen action right?
- **Session progress:** did the state move toward the goal?
- Report them separately, because a run can be right at every step and still make no progress.

---

## Inputs needed
1. Goal and a code check for "done"
2. Action list with preconditions and expected effects
3. Budgets
4. Router config

---

## Output format
1. Episode record schema
2. Controller loop code
3. Stop and escalation table
4. Eval: step accuracy + session progress on recorded episodes

---

## Process
1. **Define done** as a code check.
2. **List actions** with preconditions and expected effects.
3. **Write the controller** with the stop rules above.
4. **Replay recorded episodes** before going live.
5. **Release** under `decision-eval` rules for each costly action.

---

## Worked example: lead enrichment loop (synthetic)

**Goal:** lead has company size and owner assigned. **Actions:** `enrich_clearbit`, `enrich_linkedin`, `ask_sdr`, `assign_owner`, `escalate`. **Budget:** 5 steps.

| Step | State v | Action | Expected | Observed | Result |
|------|---------|--------|----------|----------|--------|
| 1 | v1 (size unknown) | `enrich_clearbit` | size filled | no data | Recheck once → still none. Mark failed in v1 |
| 2 | v1 | `enrich_linkedin` (Clearbit removed) | size filled | 450 employees | v2 |
| 3 | v2 | `assign_owner` (midmarket) | owner set | owner set | Goal met. Stop |

Session progress: goal reached in 3 of 5 steps. Step accuracy: 3/3.

---

## When to use
- Any agent that calls a decision model more than once per task

## When NOT to use
- Single-call routing (use `selective-router`)

---

## Pairs well with
- **`selective-router`:** gates each step's action
- **`decision-eval`:** release rules for costly actions in the loop
