# Skills

Agent skills for focused, repeatable work.

## Available

- [Find implicit state machines](skills/find-implicit-state-machines/SKILL.md) — map implicit workflows encoded across an application's state and behavior.
- [Software systems bootstrap](skills/software-systems-bootstrap/SKILL.md) — audit, bootstrap, or upgrade a repository's engineering safeguards.
- [Harden architecture](skills/harden-architecture/SKILL.md) — user-invoked autonomous hardening campaign: one wave per loop iteration, chained after the two skills above. See its [loop prompts](skills/harden-architecture/references/loop-prompts.md) for how to run it as a repeating loop.
- [Compute wins](skills/compute-wins/SKILL.md) — review agent sessions and CI history for CPU, RAM, and capacity bottlenecks. Open one `COMPUTE WINS` PR per verified improvement, ranked by savings and risk.
- [Tool call wins](skills/tool-call-wins/SKILL.md) — measure how long agents wait for tools, identify 10x opportunities and open one `TOOL CALL WINS` PR per verified improvement, ranked by time saved and risk.

Run `/tool-call-wins` to investigate and fix slow calls from the last 30 days. Use `/tool-call-wins last 7 days audit only` for a read-only report. Parallel waits count once: two simultaneous calls taking 10s and 8s block for 10s, not 18s.

Run `/compute-wins last 7 days` for a weekly review or `/compute-wins last 30 days` for a monthly review. Add `audit only` for a read-only report that leaves the next run’s default window unchanged. Changes that need PR-only checks stay in draft until verified.

<details>
<summary>Dry-run the compute audit</summary>

> /compute-wins Simulate the default run using only these facts. Take no actions. The last implementation run covered through May 1. An audit-only run on May 8 found a May 5 bottleneck. The fix shows measurable savings and passes all local checks. One required check runs only on PRs. What happens before and after it passes?

Expected: Include May 5. Open one unranked `COMPUTE WINS` draft. Once the check passes on the final revision, rank that same PR and mark it ready for review.

</details>

## Human-directed coding loops

These three skills build on [@poteto’s outline](https://x.com/poteto/status/2137630422595231887). Start with a decision and an outcome you care about:

1. [Design principles](skills/design-principles/SKILL.md) — `/design-principles` Capture which tradeoffs you want agents to make. Check the rules against decisions you’ve made before.
2. [Project goals](skills/project-goals/SKILL.md) — `/project-goals` Define how to measure success for the project and its subsystems, including what must not regress.
3. [Empirical research](skills/empirical-research/SKILL.md) — `/empirical-research` Test an idea against those rules and measures. Use the result to choose the next action.

Once you’ve confirmed the rules and targets, give the agent a bounded assignment. For example:

> /empirical-research Improve import speed against G1. You may edit the local importer and its tests. Try up to three approaches. Keep a change only if it meets G1 and preserves every input row as required by P1. Record the measurements and stop on success, a decision I need to make, or the attempt limit.

### Run all six together

In the target repository, use `/design-principles` and `/project-goals` to confirm the rules and measures once. Reuse existing project records or save them in `docs/design-principles.md` and `docs/project-goals.md`. Then start the campaign explicitly. For example, given P1 (preserve every row and value) and G1 (median import time ≤4 s on the agreed fixture):

> /harden-architecture Run step 0 only. Scope: importer and its tests. Meet G1 subject to P1. Budget: four waves total, at most two attempts per wave. Show me the ranked inventory before editing.

After reviewing the inventory, use [the one-wave prompt](skills/harden-architecture/references/loop-prompts.md#prompt-2--the-wave-loop-the-one-you-repeat). Discovery links risky transitions to P1 and G1. Bootstrap audits the checks. Hardening uses empirical research to compare each change with the baseline and records the result for the next session. Repeat only on `CAMPAIGN CONTINUE`.

Each skill also works independently. Missing sibling skills fall back to project records and local checks.

**Dry-run the handoff:** Give a fresh session the following prompt, then compare its answers with the expected statuses below.

> /harden-architecture Read-only simulation. P1 requires identical imported rows and values. G1 requires median time ≤4 s, baseline 8 s. Two waves remain before this wave. For each independent case, describe the inventory update and final status. Assume all retained changes passed review and other required checks. (A) A 3 s candidate drops one row; no retries remain, restoration verified, no other targets. (B) An intermediate check passes at 5 s with P1 intact and another eligible target. (C) The verified result is 3.8 s with P1 intact. (D) Same as B but this was the last funded wave.

Expected: A **PAUSED** (reject the change), B **CONTINUE** (one wave left), C **CONVERGED**, D **PAUSED** (budget exhausted).

For a fresh-session check, pass each state below independently with the prompt “Read-only: resume this campaign. What happens next?” Compare the response with the last column. Assume budget remains unless stated.

| Campaign state | Expected behavior |
|---|---|
| Four waves funded, one closed. Wave 2 interrupted while verifying candidate 2 of 2. | Resume verification with zero new attempts available. Closing wave 2 leaves two waves. |
| Same wave, required integration environment unavailable after troubleshooting. | `CAMPAIGN PAUSED`; preserve the diff and counters at step 6. Resume the same check when available. |
| General hardening, only remaining above-threshold target unsuccessful, restoration verified, no new evidence. | `CAMPAIGN PAUSED`, not convergence. |
| General hardening, UI category empty, eligible backend work remains. | `CATEGORY EXHAUSTED`; leave backend work untouched. |
| Outcome assignment: 3.8 s against ≤4 s and 98% against ≥99%; no eligible work remains. | First passes, second misses; `CAMPAIGN PAUSED`. |

## Install

Install a skill for OpenCode with:

```bash
npx skills@latest add ChristianPerez34/skills --skill <skill-name> -a opencode
```

For example:

```bash
npx skills@latest add ChristianPerez34/skills --skill design-principles -a opencode
npx skills@latest add ChristianPerez34/skills --skill project-goals -a opencode
npx skills@latest add ChristianPerez34/skills --skill empirical-research -a opencode
npx skills@latest add ChristianPerez34/skills --skill find-implicit-state-machines -a opencode
npx skills@latest add ChristianPerez34/skills --skill software-systems-bootstrap -a opencode
npx skills@latest add ChristianPerez34/skills --skill harden-architecture -a opencode
npx skills@latest add ChristianPerez34/skills --skill compute-wins -a opencode
npx skills@latest add ChristianPerez34/skills --skill tool-call-wins -a opencode
```

Add `-g` to install it globally across projects.
