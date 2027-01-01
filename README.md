# skills

Personal agent skills for `t0dorakis`.

## Skills

- [`design-stepback`](skills/design-stepback/SKILL.md): Step back from an overengineered system and find a simpler shape through blind, competing redesigns judged against shared baselines.
- [`experiment-setup`](skills/experiment-setup/SKILL.md): Define optimization variables and guardrails, build a tight benchmark harness, and hill-climb toward the target.
- [`research`](skills/research/SKILL.md): Investigate a non-trivial question against primary sources using adaptive parallel read-only subagents and return a grounded synthesis.
- [`writing-tests`](skills/writing-tests/SKILL.md): Write, refactor, or prune tests so every assertion proves real behavior at the right boundary without brittle implementation coupling.

## Install

```sh
npx skills add t0dorakis/skills
```

Or install a single skill:

```sh
npx skills add t0dorakis/skills --skill research
npx skills add t0dorakis/skills --skill experiment-setup
npx skills add t0dorakis/skills --skill writing-tests
npx skills add t0dorakis/skills --skill design-stepback
```

Or link locally on a machine with this clone:

```sh
ln -sfn /Users/minimi/dev/skills/skills/design-stepback ~/.agents/skills/design-stepback
ln -sfn /Users/minimi/dev/skills/skills/experiment-setup ~/.agents/skills/experiment-setup
ln -sfn /Users/minimi/dev/skills/skills/research ~/.agents/skills/research
ln -sfn /Users/minimi/dev/skills/skills/writing-tests ~/.agents/skills/writing-tests
```
