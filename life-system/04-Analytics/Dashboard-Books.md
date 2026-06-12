---
type: dashboard
tags: [аналитика, книги]
---

# Аналитика: Книги

## Книги по годам завершения

```dataview
TABLE length(rows) AS "Количество книг"
FROM "02-Life-Log/Books"
WHERE status = "прочитано" AND date_finished
GROUP BY date_finished.year AS "Год"
```

## Книги по жанрам

```dataview
TABLE length(rows) AS "Количество книг"
FROM "02-Life-Log/Books"
WHERE status = "прочитано"
GROUP BY genre AS "Жанр"
```

## Средняя оценка

```dataviewjs
const books = dv.pages('"02-Life-Log/Books"')
    .where(b => b.status === "прочитано" && b.rating);
const avg = books.length
    ? (books.array().reduce((sum, b) => sum + b.rating, 0) / books.length).toFixed(2)
    : "нет данных";
dv.paragraph(`Средняя оценка прочитанных книг: **${avg}** (на основе ${books.length} книг)`);
```

## Скорость чтения (книг в месяц)

```dataviewjs
const books = dv.pages('"02-Life-Log/Books"')
    .where(b => b.status === "прочитано" && b.date_finished);
if (books.length > 1) {
    const dates = books.array().map(b => b.date_finished).sort();
    const first = dates[0];
    const last = dates[dates.length - 1];
    const months = Math.max(1, last.diff(first, "months"));
    const rate = (books.length / months).toFixed(2);
    dv.paragraph(`Скорость чтения: **${rate}** книг/месяц (с ${first} по ${last})`);
} else {
    dv.paragraph("Недостаточно данных для расчёта скорости чтения.");
}
```

## Книги в процессе

```dataview
TABLE author, date_started
FROM "02-Life-Log/Books"
WHERE status = "в процессе"
```
