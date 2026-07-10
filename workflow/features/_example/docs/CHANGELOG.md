# Changelog: _example

Журнал изменений фичи.

---

## [2026-07-10] testing-human-readable — QA-friendly testing docs

### What changed

- Testing docs переписаны для тестировщика: простой язык, шаги с «Ожидается:», без YAML
- Добавлен `docs/testing/README.md` — инструкция для QA

### Why

- Папка testing должна быть человекочитаемой и человекоредактируемой

### How

- Формат «Сценарий N», чекбоксы, копируемый шаблон расхождения

### Files touched

| File | Change |
|------|--------|
| `docs/testing/*` | rewritten |

### Verification

- [x] Тестировщик может работать без Cursor

### Supersedes

- Прежний формат PIPE-/UC-/DISC-кодов (необязателен)

---

## [2026-07-10] testing-docs — Manual testing structure

### What changed

- Добавлены `docs/testing/pipelines.md`, `use-cases.md`, `discrepancies.md`

### Why

- Ручное тестирование в формате pipelines + use-cases
- Фиксация расхождений по мере тестирования, не только на финальном этапе

### How

- Шаблоны в `workflow/_templates/feature/testing/`
- Skill `manual-testing`, rule `manual-testing.mdc`

### Files touched

| File | Change |
|------|--------|
| `docs/testing/*` | created |

### Verification

- [x] Структура соответствует шаблону

### Supersedes

- —

---

## [2026-07-10] template — Initial structure

### What changed

- Создана демонстрационная feature-папка `_example`

### Why

- Показать формат CHANGELOG и структуру docs

### How

- Скопировано из `workflow/_templates/`

### Files touched

| File | Change |
|------|--------|
| `workflow/features/_example/**` | created |

### Verification

- [x] Структура соответствует шаблону

### Supersedes

- —
