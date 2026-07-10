# Notes Map

Реестр архитектурных заметок агента. Агент поддерживает актуальность при изучении кодовой базы.

| File | Status | Last verified | Summary |
|------|--------|---------------|---------|
| — | — | — | Заметок пока нет |

## Trust levels

| Status | Agent may cite? |
|--------|-----------------|
| `current` | Да |
| `needs_review` | Только после проверки в коде |
| `stale` | Нет |
| `superseded` | Нет — читать `superseded_by` |

## Rules

- Перед созданием новой заметки — **спросить пользователя**
- При противоречии код ↔ заметка → `needs_review` + запись в `workflow/state/now.md`
- Устаревшее → `workflow/notes/trash/` + статус `superseded` в `map.md`
- После работы над фичей — обновить `last_verified` у связанных topics
