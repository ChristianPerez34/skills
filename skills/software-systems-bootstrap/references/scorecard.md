# Engineering Safeguards Scorecard

Repository: `<name>`  
Date: `<YYYY-MM-DD>`  
Mode: `audit | bootstrap | upgrade`  
Scope: `<packages, services, or whole repository>`

## Status vocabulary

- **Present**: enforced and evidenced by a command, configuration, or runtime signal.
- **Partial**: present but incomplete, bypassable, slow, flaky, or poorly scoped.
- **Missing**: no meaningful mechanism.
- **Not applicable**: explain the repository-specific reason.
- **Proposed**: planned work with no implementation evidence yet.

## Current commands

| Purpose | Command | Source of truth | Evidence | Status |
|---|---|---|---|---|
| Install | `<command>` | `<file>` | `<result>` | `<status>` |
| Format | `<command>` | `<file>` | `<result>` | `<status>` |
| Static analysis | `<command>` | `<file>` | `<result>` | `<status>` |
| Build | `<command>` | `<file>` | `<result>` | `<status>` |
| Tests | `<command>` | `<file>` | `<result>` | `<status>` |
| CI | `<command or workflow>` | `<file>` | `<result>` | `<status>` |

## Layer assessment

| Layer | Status | Evidence | Failure it catches | Gap or limitation |
|---|---|---|---|---|
| Codebase shape | `<status>` | `<paths and commands>` | `<failure>` | `<gap>` |
| Static analysis | `<status>` | `<paths and commands>` | `<failure>` | `<gap>` |
| Behavioral testing | `<status>` | `<paths and commands>` | `<failure>` | `<gap>` |
| Formal methods | `<status>` | `<paths and commands>` | `<failure>` | `<gap>` |
| Runtime verification | `<status>` | `<paths and commands>` | `<failure>` | `<gap>` |
| Feedback loop | `<status>` | `<paths and commands>` | `<failure>` | `<gap>` |
| Agent judgment | `<status>` | `<paths and commands>` | `<decision>` | `<why it cannot be automated>` |

## Project evidence (when applicable)

| Principle or goal reference | Transition or failure | Check or proposed check | Observed result vs target | Gap |
|---|---|---|---|---|
| `<ID or heading>` | `<map entry or risk>` | `<command or protocol>` | `<evidence or unknown>` | `<uncovered case or limitation>` |

## Prioritized improvements

| Priority | Improvement | Decision layer | Bounded scope | Cost | Proof of success | Status |
|---|---|---|---|---|---|---|
| 1 | `<improvement>` | `<layer>` | `<files or target>` | `<low/medium/high>` | `<command and expected signal>` | `<status>` |
| 2 | `<improvement>` | `<layer>` | `<files or target>` | `<low/medium/high>` | `<command and expected signal>` | `<status>` |
| 3 | `<improvement>` | `<layer>` | `<files or target>` | `<low/medium/high>` | `<command and expected signal>` | `<status>` |

## Judgment register

| Rule | Decision | Why tooling cannot decide | Evaluation | Owner | Review date |
|---|---|---|---|---|---|
| `<rule>` | `<decision>` | `<reason>` | `<case or metric>` | `<owner>` | `<date>` |

## Verification log

| Command | Result | Scope | Notes |
|---|---|---|---|
| `<command>` | `pass/fail/not run` | `<scope>` | `<limitations>` |

## Next action

`<single bounded engineering action>`
