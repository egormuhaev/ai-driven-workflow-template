---
name: session-protocol
description: Run session start/work/end checklists for context continuity. Use at start and end of every agent session.
---

# Session Protocol Skill

## START

Execute in order:

1. Read `workflow/BRIEF.md`
2. Read `workflow/state/now.md`
3. Read `workflow/tracking.md`
4. If `@workflow/features/{slug}` → read `CONTEXT.md`
5. If `@workflow/rnd/{slug}` → read `dialogue/index.md` (latest)
6. Confirm status allows work (DEV / research)

Briefly tell user what you understood: active feature, current spec, blockers.

## WORK

- Decisions → `docs/decisions/` or `rnd/dialogue/`
- Code → spec Implementation log
- New notes → ask user first
- Never trust `stale`/`superseded` without code verification

## END

Before finishing response:

1. Update `workflow/state/now.md`:
   - `updated` timestamp
   - In progress / waiting on user
   - Last 3 actions
   - Next suggested step

2. Update `workflow/BRIEF.md` — Active work section

3. If feature work: CHANGELOG, CONTEXT, tracking

4. If RND work: new dialogue file + index

5. If notes changed: `workflow/notes/map.md`

## Cold start

New agent with zero context should reach full orientation in 3–5 files:
`BRIEF.md` → `now.md` → `tracking.md` → `CONTEXT.md` or `rnd/dialogue/`
