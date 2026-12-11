# CI ratchets — making invariants enforceable forever

A ratchet is a check whose violation count can only stay flat or go down. The baseline count lives in a committed file; CI fails when a PR increases it, and the baseline is lowered as waves burn violations down. Prefer the cheapest implementation that cannot be accidentally bypassed: a grep-based script with a baseline file beats a custom linter framework the repo will not maintain; a real linter plugin beats grep only when the repo already has plugin infrastructure.

## The five ratchets

### 1. Non-owner state-write linter

Flags direct status mutations outside owner modules. Implementation: the owner modules declare themselves (naming convention or a registry file); the check greps for writes to persisted status columns outside them. Baseline: count of violating write sites.

### 2. JSON/metadata spread linter

Flags non-atomic read-spread-write patterns on concurrent columns (`UPDATE ... SET meta = { ...old, ...new }` shapes) that clobber concurrent writes. Baseline: count of spread-write sites.

### 3. Cross-layer import linter

Keeps DB/server internals out of client/UI layers and business logic out of thin transport layers. Implementation: import-graph rules using the repo's existing tooling (eslint import boundaries, dependency-cruiser, or language equivalent). Never invent a layering the codebase does not already believe in — encode the layers the architecture documentation names.

### 4. Strict-typing ratchet

Baseline count of `any` (or language equivalent) on hot paths, plus a hand-copied enum/error-code detector: the check greps for literal re-declarations of values that exist in the canonical generated source. Count can only decrease.

### 5. Model-sync and table-drift check

Fails PRs when a file named in a `.tla` spec's `Models:` header changes without the spec changing in the same PR, unless a commit message carries `Model-unchanged: <reason>`. Same mechanism for exported state tables: if source tables change but `Generated.lean` does not regenerate cleanly, CI fails.

## Rules

- **Negative-test every ratchet once**: deliberately introduce a violation on a scratch branch and confirm the check fails for the intended reason. An untested ratchet is assumed decorative.
- **Never lower a baseline implicitly.** Baseline decreases happen in the wave that burns the violations down, in the same commit as the fixes.
- **Never ratchet what sizing excluded.** A ratchet over a layer the campaign did not establish just adds noise.
- Record in the wave log: ratchet name, baseline before and after, exact CI invocation.
