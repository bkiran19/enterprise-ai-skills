---
name: decision-spec
description: >-
  Define a typed decision for a single-pass decision model (Jev,
  gemini-decision-1) before writing any code. Specifies the input, question
  type (yes/no, choice, score), criteria, the action each outcome triggers,
  the cost of a wrong action, and a required abstain path. Rejects option
  sets with no fallback. Use before calling a decision API or replacing a
  chat-LLM JSON classifier.
  
---

# Decision Spec

Turns "use AI to route this" into a contract: what the model sees, what it chooses between, what each answer triggers, and what happens when it shouldn't decide.

*Reference model: Google `gemini-decision-1`. It returns calibrated probabilities with zero output tokens, handles up to 1,000 questions per call over shared input up to 262,144 tokens, and accepts text, image, video, audio and PDF input. Check Jev's equivalents in its docs.*

---

## Why this exists

A `choice` question with poor or incomplete options still returns a confident winner, just the wrong one. Most decision bugs come from the spec, not from the model. This skill fixes the spec before any threshold is set.

---

## Question types

| Type | Use for | Returns (Gemini) |
|------|---------|------------------|
| Yes/no (`noul`) | Is a statement true? | Probability 0.01–0.99 + confidence |
| Choice | Pick one of 2–255 options | Winner, per-option probabilities, confidence |
| Score | Rate on 2–255 ordered levels | Expected score, per-level probabilities, confidence |

**Pick by the action, not the question.** If two outcomes trigger the same action, merge them.

---

## The spec (one per decision)

| Field | Rule |
|-------|------|
| Decision ID | snake_case, stable across versions |
| Input | Exact fields + free text + media. Structured fields as JSON. Name missing-field behavior |
| Type | Yes/no / choice / score |
| Instructions | One question, no compound "and/or" |
| Criteria | Mutually exclusive descriptions. Choice must include `other` or `abstain`. Score levels ordered, one-line anchor each |
| Action map | Each outcome → action. Plus `review` and `abstain` |
| Cost of error | Reversible / costly / irreversible, per action |
| Owner | Domain owner who sets the error budget |
| Required evidence | Facts that must exist in input before any automated action (e.g., verified account) |

### Rules
1. **Every choice question has a fallback option.** No fallback means the spec is rejected.
2. **One question per decision.** "Is this urgent and from an enterprise account?" becomes two questions.
3. **Irreversible actions need required evidence.** A probability alone never authorizes them.
4. **Score questions never authorize actions on their own.** Use them as inputs to the router.
5. **Version the spec.** Any change to criteria invalidates thresholds tuned on the old version.

---

## Inputs needed
1. The workflow and the decision points in it
2. The actions available at each point
3. Which actions are hard to undo
4. Sample inputs, including messy ones

---

## Output format
1. One spec table per decision
2. The API `questions` payload
3. List of required evidence checks to run in code before the call

---

## Process
1. **List the actions first.** Work back to the questions.
2. **Write criteria** that a person could apply without asking a follow-up question.
3. **Add the fallback** option and the abstain path.
4. **Tag error cost** per action, and get the owner's sign-off.
5. **Generate the payload.**

---

## Worked example: inbound demo-request triage (synthetic)

**Input:** form fields as JSON + the free-text "What are you trying to solve?"

| Decision | Type | Criteria / levels | Action map | Cost |
|----------|------|-------------------|-----------|------|
| `route` | Choice | `enterprise_ae`: 1,000+ employees or named target account. `midmarket_ae`: 100–999. `self_serve`: under 100, no sales need. `partner`: agency or reseller. `other`: student, job seeker, vendor, unclear | AE queue / self-serve email / partner team / `review` | Reversible |
| `is_competitor_or_spam` | Yes/no | True: competitor domain, vendor pitch, test entry | Suppress from CRM | Costly (lost lead) |
| `send_calendar_link` | Yes/no | True: clear buying intent and a work email | Auto-send AE calendar | Costly (AE time) |
| `intent` | Score | 0 Research, 1 Evaluating, 2 Shortlisting, 3 Ready to buy | Feeds router only | n/a |

**Required evidence before `send_calendar_link`:** work-email domain resolves to a company (checked in code, not by the model).

```python
questions = {
  "route": {"type": "choice",
    "instructions": "Which team should handle this demo request?",
    "criteria": {
      "enterprise_ae": "Company has 1,000+ employees or is a named target account.",
      "midmarket_ae": "Company has 100-999 employees.",
      "self_serve": "Under 100 employees with no stated need for sales help.",
      "partner": "Agency, consultant or reseller.",
      "other": "Student, job seeker, vendor pitch, or not enough information."}},
  "is_competitor_or_spam": {"type": "noul",
    "instructions": "Is this a competitor, vendor pitch, or test submission?"},
  "send_calendar_link": {"type": "noul",
    "instructions": "Does the request show clear buying intent from a work email?"},
  "intent": {"type": "score",
    "instructions": "How far along is this buyer?",
    "criteria": ["Research", "Evaluating", "Shortlisting", "Ready to buy"]},
}
```

---

## When to use
- Before any decision-model call
- Replacing a chat-LLM prompt that returns JSON labels

## When NOT to use
- Tasks that need generated text (summaries, replies)
- Open-ended choices with no fixed option set

---

## Pairs well with
- **`selective-router`:** turns this spec's outputs into actions
- **`decision-eval`:** tests the spec before release
