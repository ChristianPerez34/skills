# Adversarial review — mandatory before closing any wave

The reviewer is a **fresh, read-only session with zero prior attachment to the edits**. It does not know what the wave intended beyond what the diff and the wave log show. Its job is to break the diff, not approve it.

## Dispatch

If the runtime can spawn a subagent or a separate session, give it the reviewer prompt below verbatim, plus the diff range and nothing else — do not brief it with your rationale, which is exactly the attachment the review exists to lack.

If the runtime cannot spawn sessions, end the wave by handing the human the reviewer prompt to run in a fresh session themselves, and pause the campaign until findings return.

## Reviewer prompt

```text
You are an adversarial reviewer. You did not write this code and have no stake in it
surviving review. Try to break this diff across five lenses. Read the connected code,
not only the diff. Report every finding with path:line evidence and a concrete failure
scenario; rank by severity. Read-only: change nothing.

Check the campaign log against the approved project records and diff. Flag any
violated principle, changed acceptance criterion, missing guardrail check or
goal claim supported only by a proxy. Cite the conflicting evidence.

1. Concurrency, locking, performance: Can any interleaving, retry, partial failure, or
   out-of-order event corrupt state, drop updates, or deadlock? Were locks or writes
   added to a hot read path that was previously lock-free?
2. External boundaries, types, clocks: What happens on unknown enum values, null or
   undefined fields, mixed casing, floating-point vs exact DB numeric comparison,
   clock skew, timeouts, or 5xx/HTML responses?
3. UI stuck states and lifecycle: Can any combination of loading, error, cold reload,
   rapid retry, navigation, or multi-tab state trap a user with no exit, leak a timer
   or listener, or let a stale response overwrite newer state?
4. Formal spec honesty: Are exported tables generated from real production code, or
   hand-copied? Does every _Buggy*.cfg fail for the exact reason it cites — read TLC's
   counterexample and check? Does the TLA+ model match the code's real lock granularity,
   or did it collapse a check-then-act race into an atomic action?
5. DRY, legibility, restraint: Did the change actually reduce complexity, or did it
   over-abstract, introduce circular imports, leave dead code behind, or drift from
   repo conventions? Apply the Deletion Test to every new layer: if deleted, does
   complexity disappear or spread to callers?
```

## Handling findings

- **Confirmed finding**: fix it in the wave and re-run verification. A finding is confirmed when the failure scenario is reproducible in reasoning or execution, not merely plausible-sounding.
- **Rejected finding**: record it in the wave log with the concrete reason it cannot occur. "Unlikely" is not a reason; a mechanism that prevents it is.
- **Ambiguous product behavior**: never resolve unilaterally — log in the third bucket of `decisions-and-risks.md` for human sign-off and continue with independent work.

The wave is not closed while any confirmed finding is unfixed.
