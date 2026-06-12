---
type: overview
tags: [обзор]
---

# Жизненный лог — взгляд сверху

Эта страница — точка входа в твой жизненный лог. Здесь собраны сводки по
всем категориям: обучение, книги, фильмы, проекты и другие события.
Для глубокой аналитики и графиков см. раздел [[Dashboard-Life-Overview|Аналитика]].

## Заметки об актуальном фокусе

> Здесь можно вести короткое текстовое описание текущих жизненных приоритетов
> и фаз — заполняй и обновляй вручную, например раз в месяц.

-

## Активные проекты

```dataview
TABLE status, date_started, priority
FROM "02-Life-Log/Projects"
WHERE status = "активен"
SORT date_started DESC
```

## Последние прочитанные книги

```dataview
TABLE author, rating, date_finished
FROM "02-Life-Log/Books"
WHERE status = "прочитано"
SORT date_finished DESC
LIMIT 10
```

## Книги в процессе

```dataview
TABLE author, date_started
FROM "02-Life-Log/Books"
WHERE status = "в процессе"
```

## Завершённые курсы

```dataview
TABLE provider, date_finished, hours
FROM "02-Life-Log/Courses"
WHERE status = "завершено"
SORT date_finished DESC
```

## Последние события (отношения, путешествия и др.)

```dataview
TABLE category, date
FROM "02-Life-Log/Events"
SORT date DESC
LIMIT 10
```

## Все недавно изменённые записи жизненного лога

```dataview
TABLE type, file.mtime AS "Изменено"
FROM "02-Life-Log"
SORT file.mtime DESC
LIMIT 10
```
