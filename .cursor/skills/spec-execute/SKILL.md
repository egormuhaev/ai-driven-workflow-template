---
name: spec-execute
description: Execute a feature spec end-to-end — implement, test, journal changes. Use when implementing specs in workflow/features/.
---

# Spec Execute

## When to use

User asks to implement a spec, or feature is `DEV` and next spec is ready.

## Preconditions

- Feature status is `DEV` in `workflow/tracking.md`
- Spec `depends_on` specs are done
- Read `CONTEXT.md`, `vision.md`, target spec

## Steps

1. **Plan**
   - List files to change
   - Identify decisions needed → create `docs/decisions/` if non-trivial
   - Update spec status to `in_progress` in frontmatter

2. **Implement**
   - Follow project code conventions
   - Log progress in spec **Implementation log**

3. **Verify**
   - Run relevant tests
   - Manual checks from spec **Validation** section
   - Check all **Acceptance criteria**
   - If manually testable: update `docs/testing/use-cases.md` and `pipelines.md` (plain-language «Сценарий N», **Ожидается:** per step)

4. **Document** (mandatory)
   - `docs/CHANGELOG.md` — full What/Why/How entry
   - `docs/arch.md` / `design.md` — if changed
   - `docs/decisions/` — if new decisions
   - `docs/testing/` — pipelines + use-cases when behavior is testable
   - `CONTEXT.md` — update summary and dates
   - `tracking.md` — mark spec done
   - `workflow/notes/` — update related topics `last_verified`

5. **Close spec**
   - Frontmatter `status: done`
   - All AC checkboxes checked
   - Implementation log final entry

6. **Session end**
   - `workflow/state/now.md`, `workflow/BRIEF.md`

## If blocked

- Note blocker in Implementation log and `state/now.md`
- Do not mark spec done

## If feature PENDING

Ask user to update `workflow/tracking.md` to `DEV` before starting.
