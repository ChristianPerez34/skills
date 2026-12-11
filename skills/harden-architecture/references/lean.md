# Lean 4 — proofs over finite decision matrices and state tables

Consult when a wave touches a finite table whose universal properties unit tests can only sample. If there is no finite table in production code, there is nothing for Lean to prove — stop.

## When a Lean proof is justified

- Exhaustiveness and totality of multi-factor decision/eligibility/routing matrices: every cell maps to a valid action, zero unreachable or stuck combinations.
- Disjoint, complete partitions of statuses (e.g. `terminal ∪ active ∪ retryable = All`, pairwise disjoint).
- External-status → internal-status mapping soundness and precedence rules.
- Transition-table invariants: terminal states have no outgoing edges, monotonic progression, symmetry/antisymmetry of comparators.

## Strict rules

1. **Prove theorems only over tables exported directly from production source code** — `export-state-tables` → `Generated.lean`, guarded by the CI drift check (see [ratchets.md](ratchets.md)). Never hand-transcribe a table into Lean. Never keep a disconnected toy model; if the export pipeline does not exist, building it is part of the wave.
2. Prefer `decide` proofs over finite domains: they are fast, robust, and need no manual proof script.
3. Pin `lean-toolchain` and cache the toolchain in CI so verification stays fast.

## What Lean replaces — and what it does not

Replace hand-copied brute-force table tests **only** when a `decide` proof over the exported production table completely supersedes them. Keep tests that exercise runtime wiring, I/O, or error shapes — a proof about the table says nothing about whether the table is wired into the handler correctly.

## Completion check

The wave's formal step is done when: the export pipeline runs from real source, the drift check fails on a deliberately un-exported table change (verified once, negative test), the theorems build green in CI with the pinned toolchain, and exact theorem counts are in the log.
