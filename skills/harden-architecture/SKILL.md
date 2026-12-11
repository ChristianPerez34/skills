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
- **A runtime budget.** If none is given, treat one wave as the budget and stop after it.
- **Formal-methods toolchains (TLA+, Lean 4).** Install only if the sizing step puts them in scope. If installation is not permitted, formal methods are out of scope for this campaign — say so in the log and use property tests instead.

## Step 0 — Size the campaign (once per repository, before the first wave)

1. Invoke the `find-implicit-state-machines` skill to map implicit and partial state machines. Its report is the campaign's state-machine inventory. If the skill is unavailable, produce the same map manually: persisted status columns and their writers, async client flows, coupled boolean ladders.
2. If the `software-systems-bootstrap` skill is available, run it in `audit` mode to learn which safeguard layers already exist. Otherwise inspect CI, tests, and linting directly.
3. Map the remaining hotspots: backend concurrency risks (missing CAS/locks on writes, non-atomic JSON spreads, cache stampedes), client lifecycle risks (missing generation guards, uncancelled timers, double submits), dead code candidates, and test/CI bottlenecks (real-timer sleeps, missing sharding, duplicate passes).
4. Decide and record in the campaign state files (`decisions-and-risks.md` and the hotspot inventory) inside the worktree:
   - **Which layers are in scope** for this campaign: shared primitives, state ownership, concurrency, pure UI reducers, TLA+, Lean 4, property/chaos tests, CI ratchets, dead-code deletion, test/CI speedup. A repo with no CI gets no ratchets; a CRUD app with no concurrency hotspots gets no TLA+; a repo where toolchains can't be installed gets no formal methods.
   - **The impact threshold**: the minimum user impact a target must have to justify a wave. Rank live, user-facing code first — verify liveness through feature flags, active routes, and usage before spending a wave on any subsystem.
   - **The hotspot inventory**: every target above threshold, ranked.

**Done when** the log contains the scope decision per layer, the impact threshold, and a ranked hotspot inventory with every discovered hotspot dispositioned (in scope, deferred with reason, or out of scope with reason).

## The wave loop

Run one wave at a time. Do not start the next wave until the current one is closed.

### 1. Select one target

Take the highest-ranked unaddressed hotspot above the impact threshold. Verify callers, dynamic imports, configs, and live usage before touching anything. Prefer targets in this order unless repo risk says otherwise:

1. Shared primitives and state-machine ownership fixes that collapse N duplicated copies and fix systemic bugs at the root.
2. Backend concurrency and data-integrity fixes on live write paths.
3. Pure UI reducers and typed contracts that eliminate stuck-or-contradictory UI states.
4. Formalization and CI ratchets for flows already fixed or verified.
5. Dead-code deletion and test/CI speedups.

**Done when** one target is selected, its callers and liveness are verified with evidence, and no higher-ranked live target is unaddressed.

### 2. Pin behavior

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

**Done when** every check passes or every failure is diagnosed to root cause and either fixed or logged as a deferred item.

### 7. Adversarial review

Dispatch the cold, read-only adversarial review exactly as specified in [references/adversarial-review.md](references/adversarial-review.md). Zero attachment to your edits; the reviewer tries to break the wave's diff across five lenses.

**Done when** every confirmed finding is fixed and re-verified, or logged as a deferred item requiring human sign-off. Unconfirmed findings are recorded with the reason for rejection.

### 8. Log the wave

Append to `decisions-and-risks.md` in the campaign worktree, in three buckets:

1. Confirmed bugs fixed — root cause plus the regression test or proof.
2. Pure structural/DRY cleanups — behavior-preserving, with net LOC.
3. Ambiguous product behavior changes or deferred items requiring human sign-off — recorded clearly; keep moving on independent waves without resolving them unilaterally.

Then return to step 1.

## Convergence

The campaign is **converged** when a full execution of wave step 1 surfaces no target above the impact threshold and every hotspot in the sizing inventory is dispositioned (fixed, deferred with human sign-off pending, or out of scope). Report convergence with the final metrics: waves completed, net LOC, tests/proofs/ratchets added per layer, exact verification commands, and anything that could not be run.

Reaching the runtime budget is not convergence — stop with the same report plus the unaddressed inventory.

## Hard guardrails

- Never sacrifice legibility for line count, rename or reorganize without reducing complexity, or merge concepts with different domain semantics. The Deletion Test governs every abstraction: if deleting the layer spreads complexity to callers rather than removing it, the layer earns its place; otherwise it goes.
- Never merge high-risk changes — auth, billing, data deletion, CI workflows, production migrations — without human approval. Finish them as clean, reviewable PRs with architecture summary, net LOC and metrics, deploy order, risks, and a verification table.
- Never weaken or delete an existing gate, test, or check to make a wave pass.
- Never claim runtime reachability from static analysis alone.
