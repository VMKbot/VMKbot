---
type: dashboard
tags: [аналитика, проекты]
---

# Аналитика: Проекты

## Проекты по статусам

```dataview
TABLE length(rows) AS "Количество"
FROM "02-Life-Log/Projects"
GROUP BY status AS "Статус"
```

## Проекты по категориям

```dataview
TABLE length(rows) AS "Количество"
FROM "02-Life-Log/Projects"
GROUP BY category AS "Категория"
```

## Завершённые проекты по годам

```dataview
TABLE length(rows) AS "Количество"
FROM "02-Life-Log/Projects"
WHERE status = "завершён" AND date_finished
GROUP BY date_finished.year AS "Год"
```

## Активные проекты по приоритету

```dataview
TABLE title AS "Проект", date_started AS "Начат"
FROM "02-Life-Log/Projects"
WHERE status = "активен"
SORT priority DESC
```
