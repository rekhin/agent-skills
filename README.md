# agent-skills

A collection of global agent skills (SKILL.md files) shared across projects.

## Skills

| Skill | Purpose |
|---|---|
| [go-ddd-architecture](go-ddd-architecture/SKILL.md) | Layered Go architecture conventions: consumer-defined ports, dependency direction, CQRS use cases, domain-owned vocabulary |
| [go-code-quality](go-code-quality/SKILL.md) | General Go code hygiene: no dead types, derived quantities from a shared implementation, no one-method wrapper structs |
| [unit-tests](unit-tests/SKILL.md) | Table-driven Go tests with testify, mockery (.EXPECT() API) and project test helpers, strict AAA structure |
| [self-review](self-review/SKILL.md) | Review the diff against the other skills' conventions before declaring a change complete |
| [update-skills](update-skills/SKILL.md) | Fold human code review findings into the owning skill |

## Structure

```
<skill-name>/SKILL.md
```

Each skill lives in its own directory with a single `SKILL.md` entry point.

## Installation

Clone this repository directly into the global skills directory:

```bash
git clone git@github.com:rekhin/agent-skills.git ~/.agents/skills
```

Or, if `~/.agents/skills` already exists, clone elsewhere and copy/symlink
the skill directories into it.