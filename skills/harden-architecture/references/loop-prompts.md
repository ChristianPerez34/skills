# Loop prompts — running the campaign as a repeating loop

The skills chain in a fixed order, and the chain state lives in files — not in any conversation. This is what makes looping safe: every loop iteration can be a fresh session, because `decisions-and-risks.md` and the hotspot inventory in the campaign worktree are the baton.

## The ordering

```text
find-implicit-state-machines   (once per campaign; refresh if the map goes stale)
  → software-systems-bootstrap audit   (once; feeds the sizing decision)
    → harden-architecture wave loop    (one wave per loop iteration, never more)
      → CONVERGED → stop looping
```

Never skip ahead: formalization waves before ownership waves prove properties of tables that are about to be replaced. Deletion waves before migration waves break callers. The wave loop's priority order exists to prevent this — the loop prompts below enforce it by limiting each iteration to exactly one wave.

## Prompt 1 — Iteration zero (run once)

```text
Invoke the harden-architecture skill and run ONLY its step 0 (sizing) for this
repository:

1. Invoke the find-implicit-state-machines skill for the state-machine inventory.
2. Invoke the software-systems-bootstrap skill in audit mode for the safeguard
   layer map. If either skill is unavailable, produce the equivalent manually.
3. Complete the sizing decision: which layers are in scope, the impact threshold,
   and the ranked hotspot inventory.
4. Write everything to decisions-and-risks.md and the inventory file in an
   isolated worktree or branch.

Then STOP. Do not start wave 1. Report the ranked inventory and the scope
decision so I can adjust it before the loop starts.
```

Why stop here: the sizing decision is the one human-judgment moment in the whole campaign. A wrong impact threshold wastes every subsequent wave. Review the inventory once; the loop runs unattended after that.

## Prompt 2 — The wave loop (the one you repeat)

```text
Invoke the harden-architecture skill and run EXACTLY ONE wave in this repository.

1. Read decisions-and-risks.md and the hotspot inventory first — they are the
   campaign state. If they do not exist, STOP and tell me to run iteration zero
   first.
2. Take the highest-ranked unaddressed hotspot above the impact threshold and
   run one complete wave: pin behavior, fix at the root, migrate every caller,
   delete the old path, formalize and ratchet if in scope, verify, adversarial
   review, log.
3. Update the inventory with the outcome.

Hard limits for this iteration:
- ONE wave only. Do not start a second wave even if time remains.
- If the highest-ranked target turns out to be dead, dark, or lower-impact than
  the threshold, disposition it in the inventory and end the iteration WITHOUT
  substituting another target — I want visibility into inventory drift.
- If step 1 of the wave surfaces no target above threshold and every hotspot is
  dispositioned, print exactly: CAMPAIGN CONVERGED — plus the final metrics —
  and do no further work.
```

The `CAMPAIGN CONVERGED` token is the loop kill-switch: when it appears, stop scheduling iterations. The no-substitution rule is deliberate — silent target substitution is how a loop drifts from your ranked priorities into whatever the agent found convenient.

## Prompt 3 — Conservative variant (human reviews between iterations)

Use when the runtime cannot spawn review sessions, or when you want eyes on every wave:

```text
Invoke the harden-architecture skill and run ONE wave, stopping after wave step 6
(verify). Then:

1. Print the reviewer prompt from references/adversarial-review.md verbatim so I
   can run it in a separate session myself.
2. Print the exact diff range and files changed for me to paste into that session.
3. STOP. Do not fix anything further, do not log the wave as closed — the wave
   stays open until I bring back findings.
```

Follow-up iteration once findings exist:

```text
Here are the adversarial review findings for the open wave:

<paste findings>

Process them per references/adversarial-review.md: fix confirmed findings,
record rejections with their mechanisms, log the wave closed, then STOP.
Do not start the next wave in this iteration.
```

## Prompt 4 — Scoped loop (single layer)

When you want to burn down one category only — e.g. the frontend stuck-UI inventory — narrow the target selection:

```text
Invoke the harden-architecture skill and run EXACTLY ONE wave, restricted to
targets in this category only: client lifecycle and stuck-UI hotspots (missing
generation guards, uncancelled timers or listeners, double-submit races, error
states masked by loading flags). All other rules of the wave loop apply unchanged.
If no target in this category remains above threshold, print exactly:
CATEGORY EXHAUSTED — and stop.
```

Same shape works for `backend concurrency`, `dead-code deletion`, or `test/CI speedup` categories. Run categories in the wave loop's priority order unless you have a reason: primitives/ownership first, concurrency second, UI third, formalization fourth, deletion and speedup last.

## Prompt 5 — Map refresh (run occasionally, not every iteration)

After many waves — or after large external merges — the inventory drifts:

```text
Invoke the find-implicit-state-machines skill and produce a fresh map. Diff it
against the hotspot inventory in the campaign worktree: new implicit or partial
machines enter the inventory ranked by impact; inventory entries whose machines
no longer exist get dispositioned as fixed-or-deleted with evidence. Update
decisions-and-risks.md. Do NOT run any wave in this iteration.
```

## Scheduling notes

- **One iteration = one fresh session** wherever possible. Context from prior waves is attachment, and attachment is what the adversarial review exists to cancel. The files carry everything forward.
- Frequency matters less than isolation. A nightly loop of fresh sessions outperforms a continuous session that accumulates its own rationalizations.
- Keep the runtime budget inside the prompt if your runner supports it ("if you cannot complete the wave within this session, log partial progress in the inventory and stop cleanly") — an interrupted wave with no log entry is the worst state for the next iteration to inherit.
- Every loop variant ends with an explicit STOP or a printed token. A loop prompt without a termination signal will either do too much per iteration or never tell you it is finished.
