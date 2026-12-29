---
name: empirical-research
description: Empirically evaluate a new ask, proposal, or idea against project principles and goals before recommending or implementing it. Use when a claim needs evidence, a design choice is uncertain, or the user asks to research, test, validate, compare, or challenge an idea.
---

# Empirical research

Turn an idea into a bounded, reproducible decision. The human owns the mandate and final product choice; within it, investigate, test, adjust, and retry autonomously.

## 1. Bound the question

State the decision, claim, and what evidence could change it. Separate:

- **Research-only:** gather evidence and recommend; make no product/code changes.
- **Implementation:** research, then make only changes authorized by the ask.

If ambiguous, default to research-only. Ask only when a missing decision changes the test or risk; otherwise state a reversible assumption.

## 2. Load project intent

Reuse project records, decisions, and applicable skills. Prefer `docs/design-principles.md` (`P1`, etc.) and `docs/project-goals.md` (`G1`, etc.) when present. Otherwise use closest authoritative docs; never invent IDs. If intent is unavailable, say so and evaluate the explicit ask only.

Name applicable principles/goals and their effect. Don’t silently redefine a conflicting principle or goal.

## 3. Research and test

Start with direct evidence: local code, tests, traces or datasets. Cite paths and revisions. For external claims, read the original study, specification or first-party documentation and cite its URL. If evidence is unavailable, say what was checked and lower confidence.

Before acting, define hypothesis, outcome, baseline/control, inputs, and decision threshold. Use the cheapest falsifying test: inspect records, reproduce a case, compare controls, or measure a representative sample. Hold other conditions fixed; record versions, commands, sample, and environment for repeatability. Label exploratory results as such.

Use the assigned budget or default to three local attempts per question. On resumption, read the last checkpoint and count prior attempts. Run the test and check guardrails. If a candidate fails, isolate or undo only your own failed changes. Use the failure to choose a different approach or improve a noisy measurement. Keep the acceptance criteria fixed.

In implementation mode, verify the actual change against the original baseline and relevant regression checks before keeping it. Stop on verified success, exhausted budget, or when no remaining in-scope test could change the decision. Evaluate the approved comparison exactly: 3.8 s passes ≤4 s, while 98% misses ≥99%. Missing evidence is unknown.

## 4. Report and checkpoint

Report the finding (supported, refuted, mixed or unknown), cited evidence (observations vs inference), principle/goal IDs and tradeoffs, reproduction steps and next action with uncertainty and any decision needed.

After each attempt, save the question, mandate, evidence, remaining budget and next action in the existing task record or handoff. Mark terminal outcomes so a fresh session won’t restart them. Escalate when progress requires new authority or a change to approved principles or goals.

## Example

G1 requires a median import time ≤4 s; P1 requires identical rows and values. Against an 8 s baseline, attempt 1 takes 3.2 s but drops a quoted row. Reject it. Attempt 2 batches writes without changing parsing. Its median is 3.8 s on the same fixture, output matches, and regression checks pass. Keep it if authorized, record the evidence and stop with one attempt unused.

## Sources

- Vranješ & Niggemann, [Design Principles for Falsifiable, Replicable and Reproducible Empirical ML Research](https://arxiv.org/abs/2405.18077) (2024).
- van Miltenburg et al., [Preregistering NLP Research](https://arxiv.org/abs/2103.06944) (2021).
