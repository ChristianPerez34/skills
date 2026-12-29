---
name: project-goals
description: Define or use measurable success criteria for a project or subsystem; establish baselines, targets, guardrails, and reproducible checks so agents can choose work autonomously within a human-set mandate.
---

# Project Goals

Define success measures for the project and its subsystems. The human owns outcomes, priorities, tradeoffs, and mandate boundaries. The agent measures progress and chooses useful work within that mandate; goals do not prescribe implementation.

## Find the source of truth

1. Reuse existing project-goal records and measurement conventions. If none exist, use `docs/project-goals.md`.
2. Read applicable principles (default `docs/design-principles.md`, P1, P2…). Use `/design-principles` for unsettled tradeoffs and `/empirical-research` to test proposals.
3. Confirm new outcomes, priorities, targets and guardrails with the human. Keep proposals separate from approved goals. Update observations independently; keep the approved criteria fixed across attempts.

## Define each goal

- **ID and outcome:** change sought. **Scope and owner:** project or subsystem, permitted changes.
- **Measure:** metric, unit, population, source, calculation and window. **Baseline:** value, date and method; mark missing or unreliable data unknown.
- **Target and horizon:** threshold, assessment date and proxy rationale. **Guardrails:** measures and principles that must hold.
- **Check:** reproducible command or protocol, environment and results. **Unknowns:** confounders, attribution limits, weak proxies and open decisions.

Prefer user-value outcomes over activity. Link subsystem measures to project outcomes as leading indicators; do not claim causality without evidence. Use guardrails to catch gaming and hidden regressions.

## Work and evaluate

For each bounded assignment, identify relevant goal IDs, inspect evidence, then choose a useful in-scope experiment or change. Run the same check before and after. Report values, method, guardrails, uncertainty, and target status. Fix or disclose irreproducible measurement; never claim unsupported progress.

**Example:** G1 — Reduce median first-import time for valid 10 MB CSV files from 8.0 s (three runs, same machine, dated) to ≤4.0 s by Q2; check with `npm run bench:import -- --file fixtures/10mb.csv`; guardrail: row count and values remain identical. Report environment and runs; mark G1 unverified if its baseline cannot be reproduced.

Reject a candidate that breaks a guardrail. If results are noisy, improve the check or repeat it within budget. Continue with the next viable in-scope approach. Stop when the target passes with guardrails intact, the budget runs out, or no viable approach remains. Report why. Ask only if progress requires resolving conflicting goals, changing a tradeoff, or expanding the mandate.

## Sources

- Lauren Tan (@poteto), [post defining `/project-goals`](https://x.com/poteto/status/2137630422595231887) — measure success of the project and its subsystems.
- Martin Fowler, [“Outcome Over Output”](https://martinfowler.com/bliki/OutcomeOverOutput.html) — prioritize user/customer outcomes over shipped activity; disclose attribution limits.
