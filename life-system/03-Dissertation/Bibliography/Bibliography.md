---
type: overview
tags: [библиография]
---

# Библиография

Автоматически собранный список всех источников из `03-Dissertation/Literature`.
Чтобы добавить источник — создай заметку по шаблону
`Templates/Template-Literature-Note.md` в папке `Literature`.

```dataview
TABLE authors AS "Авторы", year AS "Год", publication AS "Издание", status AS "Статус"
FROM "03-Dissertation/Literature"
WHERE type = "literature"
SORT year DESC
```
