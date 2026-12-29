---
name: harden-architecture
description: Run an autonomous multi-wave architectural hardening campaign on a repository — shared primitives, single-owned state machines, concurrency and lifecycle fixes, formal verification, CI ratchets. Heavy, long-running, rewrites production code. User-invoked only.
disable-model-invocation: true
---

# Harden Architecture

An autonomous, multi-wave campaign that converges a live codebase toward low architectural entropy without breaking working product behavior or external contracts. Every wave is a closed loop: pick one target, pin its behavior, fix it at the root, migrate every caller, delete the old path, verify, survive an adversarial review, log the outcome.

This skill is deliberately user-invoked. It rewrites production code over many hours. Never start it because a smaller task mentioned state machines or concurrency — those are single-wave jobs, not campaigns.

## Runtime requirements

Check these before the first wave. Where a capability is missing, use the fallback rather than silently dropping the step:

- **Isolated worktree or branch.** Required, no fallback. All work happens there; nothing merges without human review.
- **A fresh read-only review session per wave** for the adversarial review. Fallback: end each wave by handing the human the reviewer prompt in [references/adversarial-review.md](references/adversarial-review.md) to run themselves, and pause the campaign until findings come back.
- **Two independent limits.** Record the total campaign budget (default one wave) and the attempt limit per wave (default three) in `decisions-and-risks.md` at sizing. Apply defaults only to unspecified limits at sizing. Honor any tighter runtime or cost limit.
- **Formal-methods toolchains (TLA+, Lean 4).** Install only if the sizing step puts them in scope. If installation is not permitted, formal methods are out of scope for this campaign — say so in the log and use property tests instead.

## Step 0 — Size the campaign (once per campaign, before the first wave)

Read the human mandate and approved project records (defaults: `docs/design-principles.md`, `docs/project-goals.md`). Use `design-principles` for tradeoffs and `project-goals` for measures when available. Record in `decisions-and-risks.md` the scope, total budget, applicable constraints and which goals, if any, define completion. For each completion goal capture its source, baseline, target, check and guardrails. Distinguish an explicit outcome assignment from general hardening: unrelated goals never expand scope. With no governing skills or records, use the request, repository contracts and impact threshold. Ask only for missing decisions that block safe work.

1. Invoke the `find-implicit-state-machines` skill to map implicit and partial state machines. Its report is the campaign's state-machine inventory. If the skill is unavailable, produce the same map manually: persisted status columns and their writers, async client flows, coupled boolean ladders.
2. Pass the map and applicable records to `software-systems-bootstrap` in `audit` mode. Otherwise inspect CI, tests, and linting directly.
3. Map the remaining hotspots: backend concurrency risks (missing CAS/locks on writes, non-atomic JSON spreads, cache stampedes), client lifecycle risks (missing generation guards, uncancelled timers, double submits), dead code candidates, and test/CI bottlenecks (real-timer sleeps, missing sharding, duplicate passes).
4. Decide and record in the campaign state files (`decisions-and-risks.md` and the hotspot inventory) inside the worktree:
   - **Which layers are in scope** for this campaign: shared primitives, state ownership, concurrency, pure UI reducers, TLA+, Lean 4, property/chaos tests, CI ratchets, dead-code deletion, test/CI speedup. A repo with no CI gets no ratchets; a CRUD app with no concurrency hotspots gets no TLA+; a repo where toolchains can't be installed gets no formal methods.
   - **The impact threshold**: the minimum user impact a target must have to justify a wave. Rank live, user-facing code first — verify liveness through feature flags, active routes, and usage before spending a wave on any subsystem.
   - **The hotspot inventory**: every target above threshold, ranked. Carry forward the map's transition evidence, applicable principle/goal references and scorecard check or gap. Rank by approved priorities and observed impact before structural preferences.

**Done when** the log contains the scope decision per layer, the impact threshold, and a ranked hotspot inventory with every discovered hotspot dispositioned (in scope, deferred with reason, or out of scope with reason).

## The wave loop

Run one wave at a time. On entry restore both limits, completed wave count, open wave ID, step and attempts used from the log. Recover missing limits from the approved mandate or pause for clarification. If the mandate changed, reconcile affected evidence before continuing. Apply the stop rules below. Resume an open wave before selecting new work; charge it once at closure, successful or not.

### 1. Select one target

For an outcome assignment, consider only targets with a credible path to an unmet goal or required guardrail. Take the highest-ranked eligible hotspot above threshold. Verify callers, dynamic imports, configs, and live usage before touching anything. Break ties in this order unless repo risk says otherwise:

1. Shared primitives and state-machine ownership fixes that collapse N duplicated copies and fix systemic bugs at the root.
2. Backend concurrency and data-integrity fixes on live write paths.
3. Pure UI reducers and typed contracts that eliminate stuck-or-contradictory UI states.
4. Formalization and CI ratchets for flows already fixed or verified.
5. Dead-code deletion and test/CI speedups.

**Done when** one eligible target is selected, its callers and liveness are verified with evidence, and no higher-ranked eligible live target is unaddressed.

### 2. Pin behavior

Use `empirical-research` with the wave's original attempt limit and shared counter, or follow the same protocol here: record the predicted effect, a falsifiable wave acceptance check, current result, inputs and guardrails before edits. A wave may prove an intermediate invariant without meeting the whole goal. Keep criteria fixed. Before starting each candidate, check both limits and checkpoint the wave ID, step and incremented attempt count. Resuming the same candidate does not consume another attempt.

Write or extend characterization tests that pin the target's current externally visible behavior. Before deleting any legacy path, flag, or odd branch in live code, verify zero callers across static references, dynamic imports, routes, and configs.

**Done when** the pinned tests pass against the unmodified code, or the target is recorded as safe to change without pinning, with the reason.

### 3. Fix at the root

Build the canonical owner module, shared primitive, or pure core, and fix the systemic bug once inside it. Apply the target-state properties in [references/target-state.md](references/target-state.md) — consult that file whenever designing the owner, primitive, or reducer. Preserve the error handling and validation of any code moved or merged. Keep hot read paths lock-free.

### 4. Migrate every caller and delete the old path

A migration batch is not done at "primitive exists." Move all callers onto it, then delete the replaced code. Record net LOC for the wave.

**Done when** the old path has zero references, the deletion is committed, and net LOC is in the log.

### 5. Formalize and lock, if in scope

Add only what the sizing step put in scope, consulting the matching reference:

- TLA+ for concurrency, races, and recovery interleavings: [references/tla-plus.md](references/tla-plus.md)
- Lean 4 proofs over exported finite tables: [references/lean.md](references/lean.md)
- Property and chaos tests for pure cores and client boundaries: [references/property-chaos-tests.md](references/property-chaos-tests.md)
- CI ratchets that make the wave's invariant enforceable forever: [references/ratchets.md](references/ratchets.md)

A wave that fixes a systemic bug without adding the ratchet or test that keeps it fixed is incomplete — but the cheapest enforceable layer wins. A property test beats a prose rule; a ratchet beats a property test for drift; formal methods only where the sizing step justified them.

### 6. Verify

Run the repository's checks: typecheck, lint, format, unit and integration tests, build — plus TLC and Lean where formal artifacts changed. Never fabricate verification: report exact commands, exact counts, and state plainly anything that could not run.

Repeat the wave check and affected goal measures under the same conditions. Log each attempt, before/after results, uncertainties and remaining budget.

- **Unknown:** If a required check is unavailable or inconclusive, try to resolve it within budget. If still unknown, checkpoint the open wave at step 6 with the retained diff, exact check, blocker and counters. Emit `CAMPAIGN PAUSED`. Once unblocked, rerun verification on that candidate before review, even if no new candidate attempts remain.
- **Failed:** On a wave-check miss or regression, isolate or undo only this attempt's changes and retry within budget if evidence suggests a better approach. Pause if a safe baseline cannot be restored. If no viable retry remains, verify restoration, mark the target unsuccessful and go directly to step 8. Exclude it from reselection without new evidence.

**Done when** the wave check and guardrails pass and no new check fails. Document unrelated pre-existing failures separately. An unrun check is unknown, never a pass. Review any retained diff before closing.

### 7. Adversarial review

Dispatch the cold, read-only adversarial review exactly as specified in [references/adversarial-review.md](references/adversarial-review.md). Zero attachment to your edits; the reviewer tries to break the wave's diff across five lenses.

**Done when** every confirmed finding is fixed and step 6 repeated on the final diff. Record rejected findings with reasons. If review or fixes cannot finish, checkpoint the open wave and pause.

### 8. Log the wave

Append to `decisions-and-risks.md` in the campaign worktree, in three buckets:

1. Confirmed bugs fixed — root cause plus the regression test or proof.
2. Pure structural/DRY cleanups — behavior-preserving, with net LOC.
3. Ambiguous product behavior changes or deferred items requiring human sign-off — recorded clearly; keep moving on independent waves without resolving them unilaterally.

Update the inventory and log together: target disposition, principle/goal references, actual results versus targets, review status, both budgets spent and remaining, and the next justified action or stop reason. Apply the stop rules before returning to step 1.

## Convergence

Apply in order at entry and after each wave:

1. **CAMPAIGN PAUSED** if an open wave cannot safely resume, required verification is blocked, review is pending, or a necessary decision exceeds the mandate. Otherwise resume any open wave at its checkpoint; evaluate the remaining rules only when no wave is open.
2. **CAMPAIGN CONVERGED** only with current evidence across the full approved campaign, before filtering by category. For an outcome assignment, every assigned target and guardrail must pass. For general hardening, every hotspot must be dispositioned and no unresolved above-threshold work may remain. Unsuccessful targets remain unresolved even when ineligible for retry. Report deferred items, never as fixes.
3. **CAMPAIGN PAUSED** if the total budget is spent or no eligible campaign action remains without convergence. Report the blocker and what would permit resumption.
4. **CATEGORY EXHAUSTED** if eligible work remains only outside the requested category. Stop this scoped loop and report the remaining categories without switching scope.
5. **CAMPAIGN CONTINUE** otherwise. Name the next eligible target and why the evidence justifies it. Continue only within the invocation limit.

On stopping report goal status, waves completed, net LOC, tests/proofs/ratchets added per layer, exact verification commands, checks not run and outstanding inventory. End each iteration with the exact status on its own line.

## Hard guardrails

- Never sacrifice legibility for line count, rename or reorganize without reducing complexity, or merge concepts with different domain semantics. The Deletion Test governs every abstraction: if deleting the layer spreads complexity to callers rather than removing it, the layer earns its place; otherwise it goes.
- Never merge high-risk changes — auth, billing, data deletion, CI workflows, production migrations — without human approval. Finish them as clean, reviewable PRs with architecture summary, net LOC and metrics, deploy order, risks, and a verification table.
- Never weaken or delete an existing gate, test, or check to make a wave pass.
- Never claim runtime reachability from static analysis alone.
