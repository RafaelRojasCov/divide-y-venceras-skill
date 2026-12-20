# Divide y vencerás

A **Claude Code** skill that turns the main agent into a coordinator: it splits
a task into independent parts, delegates them to parallel subagents, and
integrates and verifies the result itself.

> **Language.** The instructions are in English, but the trigger phrase and the
> kickoff announcement are in Spanish. To change them, edit the `description`
> and section 2 of `SKILL.md`.

## Installation

```sh
git clone https://github.com/RafaelRojasCov/divide-y-venceras-skill.git
mkdir -p ~/.claude/skills
cp -R divide-y-venceras-skill/skills/divide-y-venceras ~/.claude/skills/
```

This overwrites the `SKILL.md` of any existing copy. Start a new session to load
the skill.

## Usage

Ask for the method along with your task:

> Usa el método divide y vencerás para migrar estos módulos a TypeScript.

You can also type `/divide-y-venceras`. Restrictions such as "máximo 3
subagentes" or "no modifiques archivos" override the defaults.

## How it works

1. **Decompose:** splits the work into scoped subtasks and fixes file ownership,
   shared contracts and acceptance criteria. If the task cannot be meaningfully
   parallelized, the agent says so and does it directly.
2. **Announce:** lists each subagent with its model and task.
3. **Delegate:** picks the cheapest viable model for each subtask.
4. **Integrate and verify:** reviews the actual diffs instead of trusting the
   subagents' reports, and checks the combined result.
5. **Report:** gives one consolidated summary.

| Model | Work |
|-------|------|
| Haiku | Searches, file discovery, simple or repetitive edits |
| Sonnet | Routine implementation, refactoring, tests, code review |
| Opus | Complex architecture, difficult debugging, critical design decisions |

Default limits: at most 4 active subagents (5 only if you ask) and one heavy
operation at a time. Subagents are told not to spawn other subagents, commit,
push or deploy.

## License

MIT © 2026 Rafael Rojas. See [LICENSE](LICENSE).
