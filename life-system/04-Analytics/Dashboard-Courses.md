---
type: dashboard
tags: [аналитика, обучение]
---

# Аналитика: Обучение

## Курсы по годам завершения

```dataview
TABLE length(rows) AS "Количество курсов"
FROM "02-Life-Log/Courses"
WHERE status = "завершено" AND date_finished
GROUP BY date_finished.year AS "Год"
```

## Курсы по категориям

```dataview
TABLE length(rows) AS "Количество курсов"
FROM "02-Life-Log/Courses"
GROUP BY category AS "Категория"
```

## Суммарное количество часов обучения

```dataviewjs
const courses = dv.pages('"02-Life-Log/Courses"')
    .where(c => c.hours);
const total = courses.array().reduce((sum, c) => sum + c.hours, 0);
dv.paragraph(`Суммарно пройдено: **${total} часов** обучения (${courses.length} курсов с указанной длительностью)`);
```

## Курсы в процессе vs завершённые

```dataview
TABLE length(rows) AS "Количество"
FROM "02-Life-Log/Courses"
GROUP BY status AS "Статус"
```
