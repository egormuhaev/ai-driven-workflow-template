# Context: {feature-slug}

```yaml
status: DEV
last_updated: YYYY-MM-DD
origin_rnd: workflow/rnd/{rnd-slug}/
sibling_features: []   # другие фичи из того же RND, если было N features
```

## 60-second summary

Кратко: что делает фича, на каком spec сейчас, что уже сделано.

## Key files in codebase

- `path/to/file` — описание

## Documentation map

| File | Trust level | Last verified |
|------|-------------|---------------|
| docs/arch.md | current | YYYY-MM-DD |
| docs/design.md | current | YYYY-MM-DD |

## Open questions

- Q1: ...

## Read before coding

1. `vision.md`
2. `tracking.md`
3. `roadmap.md`
4. Актуальный spec из `specs/`
5. `docs/CHANGELOG.md` (последние 5 записей)
6. `docs/testing/README.md` — перед ручным тестом

## Origin

RND: `workflow/rnd/{rnd-slug}/` (один RND мог породить несколько фич — см. `outcomes.md`)
Ключевые решения: `workflow/rnd/{rnd-slug}/dialogue/index.md`
Связанные фичи из того же RND: см. `sibling_features` в frontmatter выше
