# avelikiy/ai-agent-skills

Personal library of AI agent development skills.

Each skill is a directory under `skills/<name>/` with a `SKILL.md` describing
when to use it, the pattern, and concrete code/configuration. Skills are
discoverable by the [great_cto plugin](https://github.com/avelikiy/great_cto)
v1.0.139+ via `~/.great_cto/skills-registry.json`.

## Format

```yaml
---
name: <skill-slug>
description: One-sentence what this skill does
when_to_use: When the LLM should invoke / consult this skill
applies_to:
  - ai-system
  - agent-product
sources:
  - https://link.to.original.pattern
---

## Pattern
<the actual pattern in plain text + code>

## Why
<reasoning + alternatives considered>

## How
<step-by-step>

## Anti-patterns
<what NOT to do>
```

## Adding a new skill

1. `mkdir skills/<new-skill-name>`
2. Write `SKILL.md` per format above
3. Optional: add supporting `scripts/`, `examples/`, `templates/`
4. Commit + push
5. Next session start picks it up via great_cto SessionStart hook

## Skills index

| Skill | Archetypes | Last reviewed |
|---|---|---|
| `rag-cascading-search` | ai-system, agent-product | 2026-04-27 |

## License

MIT — fork freely.
