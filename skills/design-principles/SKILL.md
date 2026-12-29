---
name: design-principles
description: Apply a project's durable decision principles when choosing implementation, product, or design tradeoffs; help the human establish and evaluate them early, then decide autonomously within their bounds.
---

# Design principles

Use durable principles as decision rules, not as a checklist or a substitute for project goals. The human sets direction early; once principles are explicit and tested against prior decisions, apply them without repeatedly asking for approval on ordinary tradeoffs.

## Establish or locate

1. Reuse the project's existing principles or decision records. If none exist, use `docs/design-principles.md`; don't create another file if an established equivalent exists.
2. Help the human state a small set of durable, actionable principles. Each should guide a recurring choice, not prescribe one task's steps. Give principles stable IDs (`P1`, `P2`…) and include a short name, rule, rationale, and boundary/exception where useful.
3. Keep project success measures separate: use sibling `/project-goals` and `docs/project-goals.md` (`G1`, `G2`…). For a new or disputed idea that needs evidence, use `/empirical-research` rather than treating a principle as proof.
4. Replay each candidate against a prior human decision. If there’s no history, ask the human to choose between two plausible options before applying the rule. Compare the predicted and actual choices. Resolve mismatches, then record confirmed rules separately from proposals. Reuse confirmed rules without repeating setup.

## Apply

For each meaningful choice:

1. Identify the actual alternatives and constraints; read applicable project records.
2. Name the relevant principle IDs and explain briefly how each bears on the choice. Prefer the option that best fits the principles and goals, including their stated boundaries.
3. Apply explicit scope, exceptions and recorded priorities. If a conflict remains, recommend the most reversible option and continue only work that satisfies both rules.
4. Proceed autonomously when the choice is within approved direction and has a clear best fit. Do not ask the human to re-approve a tradeoff already settled by an applicable principle.
5. Ask before acting when direction is missing, a high-impact choice is irreversible, a principle would be violated, principles remain in genuine conflict, or a decision changes the principles themselves. Offer the smallest concrete decision needed.

**Example:** P1 says “keep personal data on-device unless sync is essential”; P2 says “recovery must work after device loss.” For a notes app, choose local-first storage, but investigate encrypted sync or export for recovery. Don’t ask whether to use a hosted database merely because it is familiar. Ask the human if recovery requirements imply a new trust boundary or a material privacy tradeoff.

## Keep current

When a human corrects a decision, compare it with the governing principle. If the principle was misapplied, fix the application; if the decision reveals a durable rule or exception, propose a focused update and get approval. Preserve prior decision records and rationale; mark superseded guidance rather than silently rewriting history.

Sources: [@poteto’s outline](https://x.com/poteto/status/2137630422595231887) on durable principles; Michael Nygard, [“Documenting Architecture Decisions”](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (2011), on recording rationale and revisiting decisions when context changes.
