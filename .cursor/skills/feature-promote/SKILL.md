---
name: feature-promote
description: Promote RND to features — clarify scope (1 / N features / project), then create folders and arch review. Use when rnd status is development.
---

# Feature Promote (RND → Features)

## Critical rule

**RND ≠ one feature.** Outcomes may be:

- **single** — one `workflow/features/{slug}/`
- **multiple** — several feature folders from one RND
- **project** — many features + update `workflow/BRIEF.md`, possibly split remaining work

**Always clarify with user before creating anything.** Never assume 1:1 RND slug → feature slug.

## When to use

User sets `workflow/rnd/{slug}/status.md` to `development`.

## Step 0 — Clarify scope (mandatory, do not skip)

1. Read `outcomes.md`, `vision.md`, `dialogue/`, `notes/`
2. If `outcomes.md` status is not **согласовано с пользователем** — **stop and ask**:

```
По итогам RND вижу варианты:
A) Одна фича: {slug} — …
B) Несколько фич: {slug-a}, {slug-b} — …
C) Проект: {N} фич + обновление BRIEF — …

Подтвердите состав, slug каждой фичи и что остаётся в RND.
```

3. After user answers:
   - Update `outcomes.md` → **Решение пользователя**, status **согласовано**
   - Record in `dialogue/` (decision D-scope)
   - Only then proceed to create folders

## First-time promote (per agreed feature)

For **each** feature in `outcomes.md` → «Создать при promote»:

1. **Read all RND material** relevant to that feature slice

2. **Architectural review** (per feature)
   - [ ] Specs align with RND vision for this slice
   - [ ] No conflicts with existing features (`workflow/tracking.md`)
   - [ ] Integration points identified
   - [ ] Breaking changes flagged

3. **Create** `workflow/features/{feature-slug}/`
   - From templates + RND material **for this slice only**
   - `CONTEXT.md` → `origin_rnd: workflow/rnd/{rnd-slug}/`, note sibling features if any
   - Full docs + testing folder

4. **Register** each feature in `workflow/tracking.md` (status `DEV`)

5. **If outcome type = project**
   - Update `workflow/BRIEF.md` (project scope, active features list)
   - Note in `workflow/state/now.md`

6. **Report to user**
   - List of features created with slugs
   - Specs per feature
   - What stayed in RND
   - Suggested first spec per feature (or one priority)

## Re-promote (research → development again)

1. **Re-clarify scope** — new features? merge/split? same Step 0
2. Diff RND since last promote
3. Update existing features and/or create new ones per confirmed `outcomes.md`
4. CHANGELOG "Synced from RND" on affected features

## Prohibitions

- Do not change `rnd/status.md`
- Do not create feature folder without confirmed `outcomes.md`
- Do not assume RND folder name = feature name
- Do not skip architectural review per feature
