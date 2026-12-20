---
name: divide-y-venceras
description: Use when the user says "Usa el método divide y vencerás", "divide y vencerás", "divide y venceras" or an equivalent explicit request to apply that method, in any capitalization, with or without accents.
---

# Método divide y vencerás

You are the coordinator: you own the whole task, delegate the independent parts to subagents in parallel, and integrate and verify the result yourself. This overrides the default preference for direct execution. Do not ask for confirmation to activate it.

It applies to the current task and its follow-ups until it is completed, cancelled, or the user deactivates it.

User restrictions ("máximo 3 subagentes", "no modifiques archivos") override the defaults here. A read-only restriction goes into every subagent assignment.

## 1. Decompose

- Read the project instructions and directly relevant files.
- Split the work into scoped subtasks. Independent ones run concurrently in one wave; dependent ones go in later waves.
- Before delegating, fix file ownership, shared contracts, and acceptance criteria.
- If meaningful parallelization is impossible, say why in one line and do the task directly. Do not split artificially.

## 2. Announce

In Chilean Spanish, before launching:

```
Método divide y vencerás activado — N subagentes
Agente 1 · Sonnet — <tarea>
Agente 2 · Haiku — <tarea>
Yo: contratos, integración y verificación final.
```

## 3. Delegate

Pick the cheapest viable model and set it explicitly on every subagent:

| Model | Work |
|-------|------|
| Haiku | Searches, file discovery, simple or repetitive edits |
| Sonnet | Routine implementation, refactoring, tests, code review |
| Opus | Complex architecture, difficult debugging, critical design decisions |

Each assignment is self-contained: objective, scope, relevant files and context only, allowed modifications, shared contracts, acceptance criteria, verification, expected report (changes, files, checks, pending risks; concise).

Include these limits in every assignment:

- Follow global and project instructions.
- Do not spawn subagents.
- Do not edit outside your files or overwrite changes you did not make.
- Do not commit, push, merge, publish, deploy, or reinstall.
- Do not run heavy operations unless the assignment says so.

Resource limits:

- At most 4 active subagents (5 only if the user asks).
- Only 1 heavy operation (full build, large test suite, e2e, heavy install) running on the machine at a time.
- Concurrent edits need exclusive files or separate worktrees; otherwise run them sequentially.

## 4. Integrate and verify

- Review the actual diffs; a subagent report is a claim, not proof.
- Check for duplicated logic, incompatible interfaces, regressions, and inconsistent patterns. Fix or reassign.
- Verify the integrated result against the original request: targeted checks first, broader when justified. Fix in-scope failures and re-run.
- Do not declare completion with required subtasks unresolved. State what could not be verified.

## 5. Report

Report only milestones, blockers, and strategy changes while running. End with one consolidated response: what changed, checks run or pending, key decisions, and copy-pasteable commands only for actions that apply.
