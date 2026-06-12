---
type: dashboard
tags: [аналитика, обзор]
---

# Аналитика: Общий обзор

Сводная страница со ссылками на остальные дашборды и общими цифрами по
жизненному логу.

## Разделы аналитики
- [[Dashboard-Books|Книги]]
- [[Dashboard-Courses|Обучение]]
- [[Dashboard-Projects|Проекты]]
- [[Dashboard-Diary-Mood|Дневник и настроение]]

## Количество записей по категориям

```dataview
TABLE length(rows) AS "Количество записей"
FROM "02-Life-Log"
WHERE type
GROUP BY type AS "Тип"
```

## Этот год vs прошлый год — книги и курсы

```dataviewjs
const now = new Date();
const thisYear = now.getFullYear();
const lastYear = thisYear - 1;

function countByYear(folder, statusFilter) {
    const pages = dv.pages(`"${folder}"`)
        .where(p => p.status === statusFilter && p.date_finished);
    return {
        thisYear: pages.where(p => p.date_finished.year === thisYear).length,
        lastYear: pages.where(p => p.date_finished.year === lastYear).length,
    };
}

const books = countByYear("02-Life-Log/Books", "прочитано");
const courses = countByYear("02-Life-Log/Courses", "завершено");

dv.table(
    ["Категория", `${lastYear}`, `${thisYear}`],
    [
        ["Книги прочитано", books.lastYear, books.thisYear],
        ["Курсы завершено", courses.lastYear, courses.thisYear],
    ]
);
```

## Недавно обновлённые записи (вся система)

```dataview
TABLE type AS "Тип", file.mtime AS "Изменено"
FROM "02-Life-Log" OR "03-Dissertation" OR "01-Daily"
SORT file.mtime DESC
LIMIT 15
```
