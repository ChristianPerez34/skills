# Skills

Agent skills for focused, repeatable work.

## Available

- [Find implicit state machines](skills/find-implicit-state-machines/SKILL.md) — map implicit workflows encoded across an application's state and behavior.
- [Software systems bootstrap](skills/software-systems-bootstrap/SKILL.md) — audit, bootstrap, or upgrade a repository's engineering safeguards.
- [Harden architecture](skills/harden-architecture/SKILL.md) — user-invoked autonomous hardening campaign: one wave per loop iteration, chained after the two skills above. See its [loop prompts](skills/harden-architecture/references/loop-prompts.md) for how to run it as a repeating loop.

## Install

Install a skill for OpenCode with:

```bash
npx skills@latest add ChristianPerez34/skills --skill <skill-name> -a opencode
```

For example:

```bash
npx skills@latest add ChristianPerez34/skills --skill find-implicit-state-machines -a opencode
npx skills@latest add ChristianPerez34/skills --skill software-systems-bootstrap -a opencode
npx skills@latest add ChristianPerez34/skills --skill harden-architecture -a opencode
```

Add `-g` to install it globally across projects.
