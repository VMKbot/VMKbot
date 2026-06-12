---
type: overview
tags: [глоссарий]
---

# Глоссарий терминов

Автоматический список всех терминов глоссария, отсортированный по алфавиту.
Чтобы добавить новый термин — создай заметку по шаблону
`Templates/Template-Glossary-Term.md` в этой папке.

```dataview
TABLE definition_short AS "Определение", term_en AS "EN"
FROM "03-Dissertation/Glossary"
WHERE type = "glossary"
SORT term ASC
```
