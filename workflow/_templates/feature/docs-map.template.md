# Docs map: {feature-slug}

| File | Status | Description |
|------|--------|-------------|
| `arch.md` | current | Архитектура фичи |
| `design.md` | current | Дизайн и UX-предпочтения |
| `CHANGELOG.md` | current | Журнал изменений (what/why/how) |
| `decisions/` | — | Архитектурные решения (ADR) |
| `testing/README.md` | current | Как пользоваться testing-папкой (для тестировщика) |
| `testing/pipelines.md` | current | Пошаговые сценарии проверки |
| `testing/use-cases.md` | current | Что должно работать (use-cases) |
| `testing/discrepancies.md` | current | Журнал расхождений ожидание vs факт |

## Rules

- Устаревшие файлы → не удалять, а помечать `superseded` и переносить ссылку в `trash/` (если есть) или в CHANGELOG
- Каждое изменение кода → запись в `CHANGELOG.md`
- Появился тестируемый функционал → обновить `testing/pipelines.md` и `testing/use-cases.md`
- Найдено расхождение при тесте → запись в `testing/discrepancies.md` (не ждать финального TESTING)
