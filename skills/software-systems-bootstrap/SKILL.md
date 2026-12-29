---
name: software-systems-bootstrap
description: Audit, bootstrap, or upgrade a repository's engineering safeguards when the user asks for a software factory, agent-ready codebase, deterministic workflow, repository bootstrap, or better feedback loop.
---

# Software Systems Bootstrap

Turn a repository into a more predictable engineering system by moving decisions from agent judgment into code, checks, and feedback loops. Treat “software factory” as shorthand only; use the concrete layers below in all output.

## Operating principles

- **Evidence before installation.** Inspect the repository, its commands, CI, architecture notes, and existing checks before proposing changes.
- **Determinism first.** Prefer a compiler, linter, architecture rule, test, invariant, build, or CI gate over a prompt or prose rule when either can decide the same question.
- **Smallest useful change.** Bootstrap one coherent layer at a time. Do not add expensive infrastructure merely because it is available.
- **Native tooling first.** Reuse the project’s language, package manager, test runner, formatter, CI provider, and conventions.
- **Public behavior.** Tests should exercise public interfaces and realistic paths. Avoid tests that only preserve implementation structure.
- **Measured judgment.** Rules, skills, prompts, and review guidance are the final layer. Record their purpose and define an evaluation before relying on them.
- **Respect local authority.** Read `AGENTS.md`, `CONTRIBUTING.md`, architecture records, domain glossaries, and CI instructions before editing.

## Modes

Choose one mode from the request. If the user does not specify one, use `audit` first and continue to `bootstrap` only when the repository has a clear, low-risk improvement.

### Audit

Produce a current scorecard without changing product code or configuration. Identify evidence, gaps, candidate improvements, and the next smallest useful upgrade.

### Bootstrap

Implement the safest high-value safeguards that fit the current stack. Keep the change narrow, preserve existing behavior, and verify every changed gate.

### Upgrade

Select one missing or weak layer from the scorecard, implement it, and update the scorecard with evidence and follow-up work.

## Workflow

Scope by mode: `audit` ends with the scorecard (§§1-3) plus a recommended next improvement (§4, proposal only) and report (§8); it makes no product-code or configuration changes. §§5-7 apply only to `bootstrap` and `upgrade` modes.

### 1. Establish repository context

Inspect:

- repository shape and workspace boundaries
- package manifests, lockfiles, language and framework versions
- existing build, format, lint, typecheck, test, coverage, and generation commands
- CI workflows, pre-commit hooks, containers, dev shells, and reproducibility controls
- architecture documentation, ADRs, domain terminology, and agent instructions
- current uncommitted changes; do not overwrite unrelated work

Record commands exactly as found. If a required concept is absent, record the gap instead of inventing project terminology.

Reuse any state-machine map supplied by the caller. Read approved project records (defaults: `docs/design-principles.md`, `docs/project-goals.md`). Apply `design-principles` for constraints and `project-goals` for measures, or read the records directly. Without either, continue from repository contracts and the request. Keep audit read-only even when consulting another skill.

**Completion criterion:** the report names the repository’s authoritative commands, CI entry points, architecture constraints, and current working-tree risk.

### 2. Classify safeguards by decision power

For each candidate safeguard, classify it:

1. **Static:** type checks, formatters, lint rules, import boundaries, dependency rules, dead-code detection, syntax-aware codemods.
2. **Behavioral:** integration, end-to-end, contract, snapshot/golden, property-based, fuzz, model-based, differential, and mutation tests.
3. **Formal:** contracts, invariants, model checking, SMT, or proof assistants.
4. **Runtime:** assertions, invariant checks, tracing, observability, feature flags, canaries, record/replay, and deterministic simulation.
5. **Feedback:** CI gates, hermetic builds, sandboxing, caching, reproducible environments, fast test loops, and evaluation harnesses.
6. **Judgment:** rules, prompts, skills, and code review for decisions no stronger layer can make.

For every gap, answer:

- Which approved principle, goal or mapped transition does it protect, if any? Carry its ID or source heading into the scorecard.
- What failure does this catch?
- Which layer can decide it most mechanically?
- What is the cheapest credible signal?
- What command or gate will run it?
- What evidence proves it is working?
- What cost, false-positive risk, or adoption burden does it add?

**Completion criterion:** every recommendation has a failure mode, decision layer, command or owner, cost, and verification signal.

### 3. Build the scorecard

Use the template in [references/scorecard.md](references/scorecard.md). Give each layer a status:

- `Present`: enforced and evidenced
- `Partial`: exists but has important gaps
- `Missing`: no meaningful mechanism
- `Not applicable`: explain why
- `Proposed`: candidate work, not yet implemented

Separate facts from recommendations. Never claim a gate exists because a configuration file merely mentions it; run or inspect the authoritative command when possible.

**Completion criterion:** the scorecard distinguishes current evidence from proposed work and identifies one prioritized next action.

### 4. Choose the next improvement

For each applicable constraint or goal, translate the observable failure into the cheapest reliable check. Use the approved measurement protocol for outcomes; keep noisy metrics observational and judgment calls in the register. A proxy test passing does not prove the goal. Prioritize verified risks to approved outcomes, then use this order:

1. A broken or missing feedback gate that lets existing checks be bypassed.
2. A cheap static check that prevents recurring defects.
3. A high-value integration or contract test for a critical path.
4. A reproducibility or environment improvement that makes signals trustworthy.
5. Runtime verification for a failure that tests cannot observe.
6. Formal methods for a small, high-consequence state space or invariant.
7. Agent judgment rules, only after checking that a tool cannot enforce the rule.

Prefer one small vertical slice. Do not combine a broad refactor, tooling migration, and test rewrite in one bootstrap change.

**Completion criterion:** the selected improvement has a bounded file list, a red or failing proof before the change where feasible, a green proof after it, and a rollback path. In audit mode describe the expected proofs only.

### 5. Implement safely

Before editing:

- read relevant architecture decisions and domain terms
- preserve unrelated working-tree changes
- identify generated files and edit their source instead
- use syntax-aware codemods for repo-wide structural changes
- avoid secrets, credentials, destructive commands, and dependency upgrades without need

Implement the smallest useful change. Add configuration only when it is connected to a command or CI gate. If a check cannot run locally, document the environment requirement and add the strongest local substitute.

**Completion criterion:** each changed file maps to the selected improvement, and the repository can run the new check using a documented command.

### 6. Verify the feedback loop

Run the narrowest relevant checks first, then the repository’s required checks. Confirm:

- the new check fails for the targeted defect or invalid state when a negative test is practical
- the check passes for valid existing behavior
- CI invokes the same command or an explicitly stronger equivalent
- output is actionable and does not depend on hidden agent context
- repeated runs are stable enough for an engineering gate

For tests, favor integration or contract coverage through public interfaces. For expensive checks such as mutation testing, fuzzing, formal proofs, or deterministic simulation, establish a bounded target and record runtime and scope.

For uncertain effectiveness use `empirical-research` if available, or compare a known failure and valid control under identical conditions. Record both results and any unmeasured outcome in the scorecard. Stay within the selected mode and budget.

**Completion criterion:** verification results include exact commands, pass/fail status, scope, and any environment limitation.

### 7. Record residual judgment and evaluation

Only add an agent rule when static, behavioral, formal, runtime, and feedback mechanisms cannot decide the issue. For every rule record:

- the decision it governs
- why a stronger mechanism cannot govern it
- a concise instruction
- examples and counterexamples
- an evaluation case or metric
- the owner and review date

Keep rules close to the codebase convention that they govern. Remove rules when a deterministic check replaces them.

**Completion criterion:** every new agent rule has an evaluation, and every unautomated risk is explicitly named.

### 8. Report completion

Summarize:

- what was inspected
- what changed
- exact verification commands and results
- scorecard status changes
- known limitations
- the next highest-value upgrade

Do not call the repository “factory-ready” or “agent-ready” as a binary claim. Report the concrete safeguards and evidence instead.

## Safety boundaries

- Do not install a new language, framework, CI provider, proof assistant, solver, or observability platform without a concrete repository need.
- Do not enable mutation testing, fuzzing, formal verification, or deterministic simulation across an unbounded scope; start with a bounded target.
- Do not weaken, delete, or bypass an existing gate to make the new check pass.
- Do not rewrite tests merely to match an implementation unless the behavior contract has changed.
- Do not make a prompt or skill responsible for a rule that a compiler, linter, test, or CI check can enforce.
