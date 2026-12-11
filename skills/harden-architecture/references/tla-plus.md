# TLA+ — concurrency, races, and recovery

Consult when a wave touches interleavings that unit tests never find. Do not formalize trivial CRUD, and never write disconnected toy models.

## When a TLA+ spec is justified

- Concurrent writes to shared records, counters, balances, quotas, rankings, or stateful workflows.
- Out-of-order or duplicate events/webhooks racing local DB writes or background workers.
- Queue/job leases, expiry/rollover transitions, idempotent retries, concurrent claim races.
- Multi-tab, multi-device, or offline/reconnect client recovery flows.

If the flow has no genuine interleaving risk, use a property test instead — a spec is the expensive layer.

## Strict rules

1. **Every spec MUST include at least one negative `*_Buggy*.cfg` config** that reproduces a real bug or concrete failure mode and **MUST FAIL** in CI. A spec with only passing configs can be vacuously true. The fixed config (`*_Fixed*.cfg`) must pass; the buggy config must fail for the exact intended invariant.
2. **Model honestly.** Never collapse a real check-then-act race into one atomic TLA+ action unless the production code genuinely serializes it under a lock or unique constraint. Document every narrowing assumption explicitly in the spec header.
3. Every `.tla` spec declares `Models: <comma-separated source files>` in its header, enforced by the CI `check-model-sync` ratchet (see [ratchets.md](ratchets.md)).
4. Every `_Buggy*.cfg` cites the exact bug, test, or invariant it guards, in a comment.
5. Pin `tla2tools.jar` by SHA256 and cache it in CI so verification stays fast and reproducible.

## Wave integration

- The spec models the flow **as fixed by the wave** (`_Fixed`) and **as found before the fix** (`_Buggy`), when the pre-fix behavior was a real bug. For hardening of already-correct code, the buggy config reproduces the nearest plausible failure mode instead — record which in the log.
- TLC runs belong in CI on the same trigger as the modeled source files, not on every PR unconditionally if they are slow — but never weaken an existing trigger to make a wave pass.
- Report exact TLC results: configs run, states explored, distinct states, depth, runtime.

## Completion check

The wave's formal step is done when: the fixed config passes, every buggy config fails for its cited invariant (verified by reading TLC's counterexample, not assumed), the `Models:` header names the real source files, and CI runs both.
