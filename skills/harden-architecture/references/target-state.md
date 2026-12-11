# Target state — the eight properties

The standard against which entropy is measured. Consult this when designing an owner module, shared primitive, pure core, or reducer during wave step 3 — and when judging whether a candidate target is worth a wave at all.

Focus on live, user-facing code first. Before spending effort on any subsystem, verify whether it is live: check feature flags, active routes, ADRs, and usage. Live user flows, hot APIs, shared UI/domain primitives, and core infrastructure outrank dormant or dark features.

## 1. Explicit state machines, single owners, stronger typing

Every persisted status column and every multi-step client/async flow has **one authoritative owner module** containing its transition table or total pure reducer. Nothing else mutates that status directly. Replace coupled boolean flags (`isLoading` + `isErrored`, `solved` + `lost`, `hasSubmitted` + `busy`) and deep `if`-ladders with discriminated unions (`status: 'loading' | 'error' | 'ready'`) and exhaustive `switch` checks, so illegal states are unrepresentable at compile time. Eliminate `any` and stringly-typed boundaries on hot paths.

## 2. Functional core, imperative shell

State transitions, rules, planners, scoring/eligibility matrices, recovery logic, and codecs are **pure, zero-I/O, zero-SDK functions**. HTTP handlers, webhooks, background workers, and UI components only read inputs, call the pure core, and perform side effects at the thin outer edges.

## 3. DRY through shared primitives — the Deletion Test

When N sibling features, routes, or screens repeat the same async loader, lifecycle, persistence, retry, or state-machine boilerplate, lift **one** clean, strongly-typed shared primitive instead of patching N copies. Apply the Deletion Test to every abstraction, wrapper, barrel file, flag, and compatibility layer:

> If this layer is deleted, does complexity disappear, or does it spread to callers?

Keep only what genuinely encapsulates complexity or serves verified live callers. Every migration batch is a closed loop: build canonical primitive → migrate all callers → delete the old path, net-negative LOC where possible.

## 4. One source of truth — generated, never hand-copied

Every enum, error code, transition table, cap constant, and API contract lives in one canonical place. Generate downstream artifacts from it (schema/OpenAPI → client types and enum constants; production pure tables → Lean/TLA+ constants) and fail CI on drift. Exported constants must be environment-independent: separate pure defaults from runtime env overrides.

## 5. Deep modules, legibility, locality of change

Encapsulate complexity behind small, clear, well-named interfaces. Changing one domain rule should touch one logical module, not five copies across backend, frontend, workers, and tests. Eliminate circular dependencies, hidden mutable module state, and side effects invisible from the call site. Readable, obvious code beats clever indirection.

## 6. Concurrency, races, clean lifecycles

**Backend:** compare-and-swap (`WHERE status IN (...)`), atomic single-statement SQL/JSONB updates, idempotency keys, single-flight dedup on cold caches, explicit row/advisory locks **only on write paths** — preserve unlocked, zero-write fast paths on hot reads. Emit side effects (events, emails, notifications) **post-commit**, gated on actual state transitions.

**Frontend / clients:** every async request guarded by monotonic generation/version tokens and disposal checks; every timer and listener cancelled on reset and unmount; double-submits blocked; stale responses never overwrite newer state or strand users in stuck UI.

## 7. Enforceable architecture

Never rely on prose to keep entropy out. Every invariant a wave establishes becomes an automated check whose violation count can only stay flat or go down — see [ratchets.md](ratchets.md). A property test beats a prose rule; a ratchet beats a test for drift over time.

## 8. Evidence over confidence

Pin existing behavior with characterization tests before touching risky flows. Before deleting any legacy path, flag, or odd branch in a live product, verify callers, dynamic imports, configs, and live usage read-only. Never claim runtime reachability from static analysis alone; distinguish observed transitions from inferred ones.
