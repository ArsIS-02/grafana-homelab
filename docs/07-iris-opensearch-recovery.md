# Восстановление интеграций Grafana: IRIS и OpenSearch

Дата: 30 ноября 2026 года. Задокументированы два независимых исправления: прямые ссылки из Grafana в DFIR-IRIS и восстановление доступа Grafana к Graylog OpenSearch.

## Прямые ссылки на алерты и инциденты IRIS

Дашборд **IRIS: оперативная сводка** (`iris-ops-overview`) обновлён до версии 8. В таблицах добавлены field overrides типа `links` для ID и названий записей:

- алерты: `https://iris.apps.monitoring.test/alerts/${__data.fields.ID}`;
- инциденты: `https://iris.apps.monitoring.test/case/${__data.fields.ID}`;
- параметр `targetBlank: true` открывает запись в новой вкладке.

Пример override:

```json
{
  "matcher": {"id": "byName", "options": "ID"},
  "properties": [{
    "id": "links",
    "value": [{
      "title": "Открыть алерт в IRIS",
      "url": "https://iris.apps.monitoring.test/alerts/${__data.fields.ID}",
      "targetBlank": true
    }]
  }]
}
```

Проверено:

- маршрут `/alerts/1733` открывает **Alert #1733**;
- клик по ID `1733` в таблице Grafana открывает этот алерт в новой вкладке;
- маршрут `/case/1` открывает инцидент **#1 — Initial Demo**.

Если активных инцидентов нет, таблица остаётся пустой и клик по ней проверить нельзя. Сам override уже настроен и появится на строках после открытия кейса.

## Восстановление Graylog OpenSearch для Lab Score

### Симптомы

На дашборде **Зрелость лаборатории (Lab Score)** (`ds-labscore`) все панели показывали `No data`. Запросы `/api/ds/query` возвращали ошибку:

```text
Post "https://opensearch.apps.monitoring.test/_msearch?...": remote error: tls: internal error
```

### Причина

В активном `/home/redos/n8n-docker-caddy/caddy_config/Caddyfile.apps` отсутствовал сайт `opensearch.apps.monitoring.test`. TLS-соединение завершалось ещё до HTTP-запроса: Caddy не имел маршрута и сертификата для этого имени. Сам OpenSearch был исправен и отвечал HTTP 200 на `127.0.0.1:9200` и из контейнера Caddy через `host.containers.internal:9200`.

Рабочий блок найден в резервной конфигурации от 20 ноября и восстановлен без изменения остальных маршрутов:

```caddy
opensearch.apps.monitoring.test {
    tls internal
    reverse_proxy http://host.containers.internal:9200
}
```

### Безопасное применение

1. Сохранить текущий `Caddyfile.apps` в резервную копию.
2. Проверить синтаксис кандидата: `podman exec caddy caddy adapt --config /config/<candidate> --adapter caddyfile`.
3. Установить кандидат и выполнить `podman exec caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile`.
4. Применить: `podman exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile`.
5. При ошибке вернуть резервную копию и повторить `reload`.

Резервная копия перед этим восстановлением: `/home/redos/n8n-docker-caddy/caddy_config/Caddyfile.apps.bak-opensearch-restore-20261130T095033Z`.

### Проверка результата

- `https://opensearch.apps.monitoring.test/` возвращает HTTP 200, кластер `graylog`, OpenSearch `2.19.5`.
- Health check источника **Graylog OpenSearch**: `Elasticsearch data source is healthy`, статус `OK`.
- Все 11 панелей Lab Score с запросами получают данные без ошибок.
- Последний еженедельный отчёт на момент проверки: 273 правила, 3 срабатывания, 95 % рунбуков, 104 техники MITRE, 1080 активных блокировок, 145 открытых тикетов GLPI.

Конфигурация дашборда Lab Score не менялась: его версия осталась `3`. Правки запросов и увеличение `search.max_buckets` не потребовались.

## Быстрая диагностика аналогичного сбоя

1. Выполнить реальный `/api/ds/query` для одной панели, а не ориентироваться только на `No data`.
2. Проверить TLS к постоянному имени OpenSearch отдельно от Grafana.
3. Проверить backend напрямую с хоста и из контейнера Caddy.
4. Сверить активный Caddyfile с резервными копиями: отсутствие сайта с нужным именем может выглядеть как TLS-ошибка клиента.
5. После восстановления повторить health check и запросы всех панелей.
