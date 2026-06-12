---
type: dashboard
tags: [аналитика, дневник]
---

# Аналитика: Дневник и настроение

> Чем регулярнее заполняются поля `mood` (1-5) и `themes` в дневниковых
> записях (`01-Daily`), тем точнее будет эта аналитика.

## Среднее настроение по месяцам

```dataviewjs
const entries = dv.pages('"01-Daily"')
    .where(p => p.type === "diary" && p.mood !== undefined && p.mood !== null);

const byMonth = {};
for (const e of entries) {
    const key = `${e.date.year}-${String(e.date.month).padStart(2, "0")}`;
    if (!byMonth[key]) byMonth[key] = [];
    byMonth[key].push(e.mood);
}

const rows = Object.keys(byMonth).sort().map(key => {
    const moods = byMonth[key];
    const avg = (moods.reduce((a, b) => a + b, 0) / moods.length).toFixed(2);
    return [key, avg, moods.length];
});

dv.table(["Месяц", "Среднее настроение (1-5)", "Записей"], rows);
```

## Частота тем дня (themes)

```dataviewjs
const entries = dv.pages('"01-Daily"')
    .where(p => p.type === "diary" && p.themes);

const freq = {};
for (const e of entries) {
    for (const theme of e.themes) {
        freq[theme] = (freq[theme] || 0) + 1;
    }
}

const rows = Object.entries(freq).sort((a, b) => b[1] - a[1]);
dv.table(["Тема", "Количество упоминаний"], rows);
```

## Количество дневниковых записей по месяцам (регулярность)

```dataviewjs
const entries = dv.pages('"01-Daily"')
    .where(p => p.type === "diary");

const byMonth = {};
for (const e of entries) {
    const key = `${e.date.year}-${String(e.date.month).padStart(2, "0")}`;
    byMonth[key] = (byMonth[key] || 0) + 1;
}

const rows = Object.entries(byMonth).sort((a, b) => a[0].localeCompare(b[0]));
dv.table(["Месяц", "Записей"], rows);
```
