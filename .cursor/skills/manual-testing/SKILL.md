---
name: manual-testing
description: Maintain human-readable manual test instructions for QA — use-cases, pipelines, discrepancies.
---

# Manual Testing (for testers)

## Purpose

`docs/testing/` is an **instruction for manual testers** — readable and editable without Cursor.

## Files

1. `README.md` — how to use the folder
2. `use-cases.md` — what to verify
3. `pipelines.md` — step-by-step how to verify
4. `discrepancies.md` — expected vs actual log

Reference example: `workflow/features/_example/docs/testing/`

## Writing rules

- Plain language, imperative steps
- **Ожидается:** after every step
- «Сценарий 1», not mandatory PIPE-001
- No YAML blocks in tester content
- Copy structure from templates in `workflow/_templates/feature/testing/`

## Add use-case + pipeline

1. Read spec AC and vision
2. use-case: Кто / Зачем / Дано / Основной поток / Альтернатива / Итог
3. pipeline: Перед началом → Шаги с Ожидается → Результат прогона
4. Cross-link by name: «Сценарий 1 в pipelines.md»
5. Set **Готово к тесту:** нет / частично / да

## Record discrepancy

1. Add under **Открытые** in discrepancies.md (use copy-paste template)
2. Fill: Ожидалось / Получилось / Как воспроизвести
3. If bug needed → propose `bugs/BUG-NNN-*.spec.md`
4. On fix → move summary to **Закрытые**, check «Закрыто»

## TESTING pass

1. Run all scenarios where **Можно тестировать сейчас: да**
2. Fill «Результат прогона» / «Проверено» tables
3. Resolve or explicitly defer open discrepancies
