---
name: rnd-research
description: Conduct RND research — explore codebase, propose notes, clarify outcomes (1/N features/project), write dialogue logs.
---

# RND Research

## When to use

User works in `workflow/rnd/{slug}/` and `status.md` is `research`.

## Remember

RND may end as **one feature**, **several features**, or a **whole project**. Never assume 1:1 mapping to a single feature folder.

## Steps

1. **Orient**
   - Read `status.md`, `vision.md`, `outcomes.md`, `map.md`, `tasks.md`
   - Read last entry in `dialogue/index.md`

2. **Explore codebase** (read-only)
   - Find relevant files for the RND topic
   - Note impact on existing system

3. **Discuss with user**
   - Propose options, trade-offs, integration points
   - When scope becomes clearer — propose outcome variants (A/B/C)
   - Never write to `notes/` without asking: "Добавить заметку `{name}.md`?"
   - Never update `outcomes.md` without asking: "Зафиксировать в outcomes.md: …?"

4. **Scope questions to ask over time**
   - Это одна фича или несколько?
   - Нужен ли отдельный slug для каждой части?
   - Это уровень проекта (обновить BRIEF)?
   - Что остаётся в RND после promote?

5. **After user approval**
   - Create/update note in `notes/`
   - Update `outcomes.md` (draft or согласовано)
   - Update `vision.md` if direction changed
   - Update `map.md`
   - Check off items in `tasks.md` if done

6. **End session — dialogue log**
   - Create `dialogue/YYYY-MM-DD-session-NNN.md`
   - Update `dialogue/index.md`
   - Update `workflow/state/now.md` and `workflow/BRIEF.md`

## Prohibitions

- No production code
- No editing `status.md`
- No auto-creating notes or outcomes
- No assuming single feature output

## Output

User should have clear decisions (or deferred items), scope direction in `outcomes.md`, and searchable dialogue history.
