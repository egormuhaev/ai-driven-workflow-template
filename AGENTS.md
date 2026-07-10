# AGENTS.md — AI Agent Entry Point

> Для Cursor (Claude, Codex и др.). Читай этот файл, если не знаешь с чего начать.

## Что это

Проект использует **AI-driven workflow** в папке `workflow/`. Задачи, исследования и документация живут в markdown-файлах, а не в голове агента.

## Быстрый старт (cold start)

```
1. workflow/BRIEF.md          — обзор проекта и активной работы
2. workflow/state/now.md      — что происходит прямо сейчас
3. workflow/tracking.md       — реестр фич и статусов
4. Контекст задачи:
   - feature → workflow/features/{slug}/CONTEXT.md
   - rnd     → workflow/rnd/{slug}/dialogue/index.md + outcomes.md
```

## Две фазы работы

| Фаза | Путь | Код? | Skill |
|------|------|------|-------|
| **RND** | `workflow/rnd/{slug}/` | Нет | `rnd-research` |
| **Development** | `workflow/features/{slug}/` | Да | `spec-execute` |

Переход RND → Feature(s): skill `feature-promote`. **Сначала уточнить scope** в `outcomes.md` — итог может быть 1 фича, несколько фич или проект.

## Правила (`.cursor/rules/`)

| Rule | Когда |
|------|-------|
| `workflow-core.mdc` | Всегда |
| `session-protocol.mdc` | Всегда |
| `rnd-workflow.mdc` | `workflow/rnd/**` |
| `feature-dev.mdc` | `workflow/features/**` |
| `documentation-journal.mdc` | `workflow/features/**/docs/**` |
| `manual-testing.mdc` | `workflow/features/**/docs/testing/**` |
| `notes-trust.mdc` | `workflow/notes/**` |

## Skills (`.cursor/skills/`)

| Skill | Назначение |
|-------|------------|
| `session-protocol` | START / WORK / END чеклисты |
| `rnd-research` | Исследование, dialogue, outcomes, notes |
| `feature-promote` | RND → 1 / N features / project (уточнить scope!) |
| `spec-execute` | Выполнение spec |
| `manual-testing` | Pipelines, use-cases, discrepancies |

## Запреты

- **Не редактировать** `workflow/rnd/*/status.md` — только пользователь
- **Не менять** статус фичи в `tracking.md` без подтверждения (особенно PENDING → DEV)
- **Не создавать** feature из RND без согласованного `outcomes.md` и подтверждения scope (1 / N / проект)
- **Не предполагать** что RND = одна фича с тем же slug
- **Не создавать** заметки в `notes/` и `workflow/notes/` без вопроса пользователю
- **Не закрывать** spec без записи в `CHANGELOG.md`
- **Не откладывать** расхождения до TESTING — фиксировать в `docs/testing/discrepancies.md` сразу
- **Не цитировать** файлы со статусом `stale` / `superseded`

## Статусы

### Фичи (`workflow/tracking.md`)

`DEV` | `PENDING` | `TESTING` | `SUCCESS` | `DEPRECATED`

### RND (`workflow/rnd/{slug}/status.md`)

`research` | `pending` | `development`

### Доверие к документам

`current` | `needs_review` | `stale` | `superseded`

## Примеры

- RND: `workflow/rnd/_example/`
- Feature: `workflow/features/_example/`
- Шаблоны: `workflow/_templates/`

## Конец сессии (обязательно)

1. `workflow/state/now.md`
2. `workflow/BRIEF.md`
3. CHANGELOG / dialogue — по типу работы

Подробная инструкция для пользователя: **README.md**
