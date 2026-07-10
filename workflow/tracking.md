# Feature Registry

Глобальный реестр всех фич. Агент читает перед работой, обновляет при promote из RND или смене статуса (с подтверждением пользователя для PENDING → DEV).

| Feature | Status | Updated | Reason |
|---------|--------|---------|--------|
| `_example` | DEV | 2026-07-10 | Демонстрационная фича шаблона |

## Status definitions

| Status | Agent behavior |
|--------|----------------|
| **DEV** | Выполняет задачи из `tracking.md` и `roadmap.md` |
| **PENDING** | Не работает автономно; при запросе пользователя — спросить о смене статуса на DEV |
| **TESTING** | Ручной прогон pipelines/use-cases, bugs, закрытие discrepancies |
| **SUCCESS** | Заморожена; изменения только через новый spec или bug |
| **DEPRECATED** | Read-only; код и docs не менять |

## Status change log

| Date | Feature | From | To | Reason | By |
|------|---------|------|-----|--------|-----|
| 2026-07-10 | `_example` | — | DEV | Initial template | user |
