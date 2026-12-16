# Infinity UQL: синтаксис, который пришлось выяснить тестами

Плагин `yesoreyeram-infinity-datasource` 4.1.9. Документация по UQL разрозненная,
ниже — синтаксис, проверенный исполнением запросов против библиотеки `uql`
(та, что встроена в плагин). Рабочие примеры — на дашбордах
`iris-ops-overview` (MTTR) и `graylog-health`.

## Главные правила

1. **UQL исполняется на фронте.** Через `/api/ds/query` его не проверить —
   сервер вернёт пустой фрейм. Тестировать только на дашборде в браузере.
2. **Алиас — только в кавычках и БЕЗ пробелов вокруг `=`:**
   - ✅ `extend "dur"=div("ms",3600000)`
   - ✅ `summarize "m"=mean("dur")`
   - ❌ `extend dur = div(...)` — Syntax error
   - ❌ `summarize "m" = mean(...)` — Syntax error (пробелы вокруг `=`)
3. **Имена полей внутри функций — в кавычках:** `todatetime("closed_at")`.
4. **Вложенные вызовы функций запрещены.** Разворачивайте цепочкой `| extend`:
   - ❌ `tounixtime(todatetime("closed_at"))`
   - ✅ `extend "cd"=todatetime("closed_at") | extend "c"=tounixtime("cd")`
5. **Агрегаты `summarize`:** `count, mean, min, max, sum, dcount, first, last, latest`
   и условные `countif/sumif/minif/maxif`. **`avg` и `median` ОТСУТСТВУЮТ** —
   среднее — это `mean`.
6. **`where` с датами:** сравнивайте только числа (`tounixtime`). Строковые
   ISO-сравнения и сравнение Date-объектов не работают (молча дают 0 строк).
7. **stat-панель рендерит из UQL только СКАЛЯРЫ.** Объект `{"m": 9.7}`
   от summarize без `scope` покажет «No data». Всегда завершайте запрос
   `... | summarize "m"=mean("x") | scope "m"`.
8. **Строки и скаляры из JSON** backend-парсер с `root_selector` отдаёт
   пустым; надёжный серверный обход — `parser: backend` БЕЗ root_selector
   (вся таблица объекта) + в stat-панели `reduceOptions.fields: "^имя$"`
   (выбор колонки по имени).

## Рабочие примеры

MTTR по кейсам IRIS (среднее время открытия до закрытия, часы):

```
parse-json | scope "data"
| extend "cd"=todatetime("closed_at")
| extend "id"=todatetime("initial_date")
| extend "dur_ms"=diff("cd","id")
| extend "dur_h"=div("dur_ms",3600000)
| summarize "mttr_avg"=mean("dur_h")
```

Кейсы, закрытые за последние 30 дней (порог — константа, см. ограничение):

```
parse-json | scope "data"
| extend "cd"=todatetime("closed_at")
| extend "c"=tounixtime("cd")
| where "c" > 1794854726557
| summarize "closed_30d"=count()
```

Строки из JSON через stat+fields (серверный обход, рекомендуется):

```
# target: parser=backend, url /_cluster/health, без root_selector
# панель stat: reduceOptions.fields = "^status$"
```

## Ограничение: нет now()

UQL не умеет `now()`, поэтому «последние 30 дней» — это константа-порог
unixtime в тексте запроса. Константу надо сдвигать раз в ~месяц (в редакторе
панели: изменить число в `where "c" > ...`).

Обходные пути, если нужна живая динамика:

- фильтр по дате на стороне API (IRIS v2 его не поддерживает — проверено);
- cron-скрипт, считающий метрику и кладущий её в node_exporter textfile /
  Pushgateway, дальше обычный Prometheus;
- Infinity с `parser: jsonata` (исполняется там же, где UQL, тоже на фронте).

## Полезные функции (есть в uql 4.x)

`todouble toint tolong tostring tobool todatetime tounixtime diff div mul sum
min max mean first last strcat strlen replace_string split substring trim
round floor ceil abs pow format_datetime add_datetime startofday startofmonth
unixtime_seconds_todatetime ...`
