# Property and chaos tests — proving the implementation, not the model

Formal specs prove the model; property and chaos tests prove the implementation under messy real-world inputs. Use the repository's native property-testing library (`fast-check`, Hypothesis, Proptest, or whatever the project already uses — do not add a new dependency ecosystem for this).

## Pure-core invariants

Fuzz domain rules, planners, parsers, comparators, merge functions, and reducers against algebraic invariants:

- **Idempotency**: applying twice equals applying once (merge functions, migrations, normalization).
- **Monotonicity**: adding input never decreases output (counters, progression through statuses).
- **Conservation**: nothing is created or destroyed (totals across partitions, balances).
- **Boundedness**: output stays inside domain limits for arbitrary input.
- **Round-trip fidelity**: encode ∘ decode = identity for codecs, within documented tolerance.
- **No illegal state combinations**: generated inputs never produce states the discriminated union declares impossible.
- **Totality**: the reducer/decision matrix returns a defined output for every generated input — no throws, no `undefined` leaks.

## Client/UI and boundary chaos

Fuzz the edges where external reality enters:

- Randomized latency and out-of-order responses racing each other.
- `AbortError`, timeouts, 5xx and HTML error bodies, empty bodies.
- Cold reloads mid-flow, missing/null/unknown optional fields, unknown enum values, mixed casing.
- Clock skew between client and server.
- Multi-tab races where the same record is mutated in two tabs.

The standing assertion for every chaos suite: **no user ever gets stuck** — no infinite spinner, no blank screen, no dead CTA, no contradicting state across sibling views. Every terminal failure mode produces a visible, actionable state.

## Calibration

- Size runs so suites stay fast: hundreds of cases per property in CI, thousands locally. A property suite slower than the unit suite it guards will be bypassed and rot.
- Shrinking must be enabled or emulated — a failing property that cannot shrink to a minimal case is a debugging dead end; fix the harness before trusting the suite.
- Record seed counts, runtimes, and any invariants you could not express in the wave log.
